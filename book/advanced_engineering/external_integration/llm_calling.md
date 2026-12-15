---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# 大模型调用方法

前面三节分别解决了文件存放、高频读取与慢任务异步化，这一节补上第四种外部能力：调用大模型，为文档生成摘要。大模型由服务提供商托管，通过网络 API 调用，本章沿用 HTTP 这一条路。本节从一次普通调用讲起，再依次看流式响应、结构化输出与函数调用。

## 普通调用

调用大模型就是往它的接口发一条 HTTP 请求，把问题装进去，把答案取出来。本节用 DeepSeek 的接口做示例（模型 `deepseek-chat`）：它兼容 OpenAI 协议，同类厂商与本地部署方案大多遵循同一协议，换一家只改地址与模型名。这些服务通常按用量付费，因此需要密钥鉴权。密钥从环境变量或 `.env` 文件读取，任何时候都不要把密钥写进代码，更不允许放进前端：前端代码会完整发到浏览器，写进去的密钥等同公开。

```{code-cell} ipython3
import os
import httpx

api_key = os.environ.get("LLM_API_KEY")
base_url = os.environ.get("LLM_BASE_URL", "https://api.deepseek.com")
model = os.environ.get("LLM_MODEL", "deepseek-chat")

if not api_key:
    print("未配置 LLM_API_KEY")
else:
    resp = httpx.post(
        f"{base_url}/chat/completions",
        headers={"Authorization": f"Bearer {api_key}"},
        json={"model": model, "messages": [
            {"role": "user", "content": "用一句话介绍 pydantic，不得超过200字"},
        ]},
        timeout=30.0,
    )
    resp.raise_for_status()
    print(resp.json()["choices"][0]["message"]["content"])
```

配置 key 后，返回的内容是一句 Pydantic 用法介绍；未配置时打印提示并跳过。

## 流式响应

调用能通之后，还有一个体验问题：大模型的答案是一个字一个字生成的，短则几秒，长则几十秒。等全量返回再渲染，用户只能对着空白页面等待，也分不清是模型在生成还是服务卡住了。

流式的思路是边算边回：模型每生成一小段就把这一小段推给客户端，界面渐渐长出来，首字时延从秒级降到百毫秒级。协议上通常用 SSE（Server-Sent Events），服务器持续输出若干行文本，每行以 `data:` 开头携带一段增量，最后用 `[DONE]` 收尾。

```{code-cell} ipython3
# 流式调用
import json
import os
import httpx

api_key = os.environ.get("LLM_API_KEY")
base_url = os.environ.get("LLM_BASE_URL", "https://api.deepseek.com")
model = os.environ.get("LLM_MODEL", "deepseek-chat")

if not api_key:
    print("未配置 LLM_API_KEY")
else:
    parts = []
    with httpx.stream(
        "POST",
        f"{base_url}/chat/completions",
        headers={"Authorization": f"Bearer {api_key}"},
        json={"model": model, "stream": True, "messages": [
            {"role": "user", "content": "用三句话介绍 pydantic，每句不得超过200字"},
        ]},
        timeout=60.0,
    ) as resp:
        resp.raise_for_status()
        for line in resp.iter_lines():
            if not line.startswith("data:"):
                continue
            payload = line[len("data:"):].strip()
            if payload == "[DONE]":
                break
            chunk = json.loads(payload)
            if not chunk["choices"]:
                continue
            delta = chunk["choices"][0]["delta"] or {}
            parts.append(delta.get("content") or "")
    print(f"收到 {len(parts)} 个增量，拼出 {sum(len(p) for p in parts)} 字")
```

书页上只能看到拼接后的统计，流式的逐段效果要把这段代码复制到本地真实运行一次才能看到。

## 结构化输出

前面几节里，大模型的结果只能给人看：程序需要固定结构的输入，而模型输出的是自然语言。解决办法是规约输出格式，要求模型返回结构化字段，也就是 JSON。

光要求 JSON 还不够，字段与类型也要约束。接口支持声明 `response_format`：要求输出合法 JSON，这叫 JSON 模式；进一步可以用 JSON Schema 约定字段、类型与必填，缺字段、类型错在服务端就被拒绝。

```python
# 结构化：声明 response_format，再拿 Pydantic 校验（展示代码）
resp = httpx.post(
    f"{base_url}/chat/completions",
    headers={"Authorization": f"Bearer {api_key}"},
    json={
        "model": model,
        "response_format": {"type": "json_object"},
        "messages": [{"role": "user", "content": "把下面这段介绍抽成 JSON，字段为 title 与 points 数组"}],
    },
    timeout=30.0,
)
summary = DocSummary.model_validate_json(resp.json()["choices"][0]["message"]["content"])
```

大模型的输出比固定程序自由，代价是不保证形状。让模型执行特定任务时，收到数据要先解析再校验，失败视为生成失败，走重试或降级。结构化程度越高，结果越可靠，模型的发挥空间越小，按任务需要权衡。

## 函数调用

结构化解决了结果可用，还剩一个问题：模型不知道的东西，它会生成一个看似合理的答案，也就是幻觉。算术是最常见的例子。1+2 等于几，人脱口而出，模型却未必答对位数更多的加法。每当新模型发布，这类简单算术题都会被拿来测试，因为它暴露的不是知识多少，而是生成答案的方式：模型给出的始终是“最可能出现的下一个词”，而不是真的执行一遍加法。位数一多，凭印象生成的错误就越明显。在提示词里写“请仔细计算”能缓解，但不能根治。

换个角度就清楚了：加法与其让模型硬算，不如交给确定会算的程序。给模型一个 `calculator` 工具，由它判断“这个问题需要计算”，实际的计算由后端执行，准确性由代码保证。

这就是函数调用（function calling）：请求里附带一份工具清单，说明每个工具叫什么、参数是什么、什么时候用；模型判断需要时，返回的是“我要调用 `calculator`，参数是 `...`”，此时并不作答；后端执行计算，把结果塞回对话，模型再拿着结果组织语言。一次问答因此变成两次往返，消息列表多了一进一出。

| 角色 | 谁写的 | 作用 |
| --- | --- | --- |
| `system` | 开发者 | 设定身份与规则，如“只根据工具返回值回答” |
| `user` | 用户 | 提出问题 |
| `assistant` | 模型 | 直接回答，或提出工具调用 |
| `tool` | 后端 | 工具的执行结果，带回给模型 |

工具结果是以 `tool` 角色塞回对话的，模型下一条回复才能引用它。

下面这段代码给模型一个真实的 `add` 工具，让它算 3+3+3：模型自己不心算，改为开口要调工具，后端算完把结果塞回，模型再据此给出答案。没有配置 key 时这段会跳过，配置好之后可以真实跑一次。

```{code-cell} ipython3
# 给模型一个加法工具，让它算 3+3+3
import json
import os

import httpx

api_key = os.environ.get("LLM_API_KEY")
base_url = os.environ.get("LLM_BASE_URL", "https://api.deepseek.com")
model = os.environ.get("LLM_MODEL", "deepseek-chat")

TOOLS = [{"type": "function", "function": {
    "name": "add",
    "description": "计算两个数之和，遇到加法必须调用它，不要心算",
    "parameters": {
        "type": "object",
        "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
        "required": ["a", "b"],
    },
}}]

def add(a: float, b: float) -> float:
    return a + b

def ask_model(messages: list[dict]) -> dict:
    resp = httpx.post(
        f"{base_url}/chat/completions",
        headers={"Authorization": f"Bearer {api_key}"},
        json={"model": model, "tools": TOOLS, "messages": messages},
        timeout=30.0,
    )
    resp.raise_for_status()
    return resp.json()["choices"][0]["message"]


if not api_key:
    print("未配置 LLM_API_KEY")
else:
    messages = [{"role": "user", "content": "请计算 3+3+3，每一步都要用 add 工具，不要自己心算"}]
    answer = None
    for round_no in range(1, 5):
        reply = ask_model(messages)
        messages.append(reply)
        calls = reply.get("tool_calls") or []
        if not calls:
            answer = reply.get("content")
            break
        for call in calls:
            args = json.loads(call["function"]["arguments"])
            print(f"第 {round_no} 轮：模型要调 {call['function']['name']}{args}")
            result = add(**args)
            print(f"  后端执行 add 得到 {result}，塞回对话")
            messages.append({"role": "tool", "tool_call_id": call["id"], "content": str(result)})
    print("模型回答:", answer if answer else "（轮次用尽，模型仍未给出最终答案）")
    print("消息序列:", [m["role"] for m in messages])
```

模型并没有“算”这道加法，它只负责判断“该调 add”并把参数递过来，实际的求和发生在代码里。3+3+3 要两次调用才走得完，这也说明函数调用为什么得写成循环，而不是发一次请求就完事。模型给的参数也要校验。参数是模型生成的，它可能把数字写成字符串 `"3"`，也可能少传一个字段，后端在执行前先校验类型与必填，不通过就拒绝执行并把错误塞回对话，让它重给。这实际上就是最简单的 agent 形态：模型负责决策，工具负责执行。

## 用量与成本

每次调用的响应里带 `usage`：提示 token、补全 token 与总数。账单按 token 计价，输入与输出单价通常不同。下面用一组示例用量算一次账：

```{code-cell} ipython3
usage = {"prompt_tokens": 1200, "completion_tokens": 300}
price_in = 1.0   # 元 / 百万 token，示例价
price_out = 2.0

cost = usage["prompt_tokens"] / 1e6 * price_in + usage["completion_tokens"] / 1e6 * price_out
print(f"本次成本约 {cost:.6f} 元")
print("总 token:", usage["prompt_tokens"] + usage["completion_tokens"])
```

生产里把 `usage` 与 `request_id`、用户、接口一起写日志，按天聚合；设置单请求 `max_tokens` 与用户预算；相同请求可以缓存。单价随厂商与模型变化，部署前查最新价目表。

## 本节小结

- key 只放服务端：前端调自己的后端，后端带 key 访问外部服务，密钥读取收敛在一处。
- 流式让答案边生成边回来，增量逐段解析；结构化输出让结果能被程序校验和使用。
- 模型不掌握的信息交给工具查询：函数调用按“模型要调、后端执行、结果塞回、模型再答”循环，工具参数同样要校验，不通过就拒绝执行。
