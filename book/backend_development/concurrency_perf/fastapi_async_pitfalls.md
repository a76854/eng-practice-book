---
kernelspec:
  name: book-venv
  display_name: Python 3 (book)
---

# FastAPI 异步陷阱

前一节我们讲了 asyncio 协作式调度：事件循环在单线程中驱动所有协程，每个协程通过 `await` 主动让出控制权。这个模型高效的前提是**所有协程都遵守约定，及时让出**。FastAPI 的异步路由跑在同一个事件循环上，如果路由函数接过控制权之后不让出，比如在 `async def` 里调用了 `time.sleep()`，整个事件循环都会被它卡住。

FastAPI 是一个异步优先的 Web 框架。它允许你用 `async def` 定义路由，也允许用普通的 `def`。但这个选择不是简单的性能高低，用错了，一个 `time.sleep(5)` 就会让事件循环在这 5 秒内无法调度其他协程，所有并发请求的响应都被推迟。理解二者的差异，是正确使用 FastAPI 的关键。

## 两种路由的处理方式

FastAPI 对 `def` 和 `async def` 路由的处理方式不同。

**`def` 路由（同步）**：FastAPI 不会直接在事件循环中执行它，而是将其提交给一个**外部线程池**，在单独的线程中运行。主事件循环不会被阻塞。

**`async def` 路由（异步）**：FastAPI 直接在事件循环中执行它。所有请求共享同一个事件循环线程。

```mermaid
graph TD
    subgraph FastAPI 处理流程
        REQ[请求到达] --> ROUTE{路由类型?}
        ROUTE -->|def| TP[提交到线程池]
        TP --> T1[线程1执行] --> RES1[返回响应]
        TP --> T2[线程2执行] --> RES1
        ROUTE -->|async def| EL[事件循环线程执行]
        EL -->|await 非阻塞操作| SW[切换到其他协程]
        EL -->|阻塞调用| B[卡住整个事件循环]
    end
```

这个差异决定了什么代码能放在 `async def` 中，什么不能。

## 阻塞调用的代价

在 `async def` 路由中执行阻塞操作，会导致整个事件循环被卡住。以下是三种常见的阻塞操作：

**1. 同步 sleep**

```python
import time

@app.get("/slow")
async def slow_endpoint():
    time.sleep(5)  # 阻塞！整个事件循环卡住 5 秒
    return {"message": "done"}
```

`time.sleep()` 不会让出事件循环。在它执行的 5 秒内，服务器无法处理任何其他请求。

**2. 同步 HTTP 请求**

```python
import requests

@app.get("/fetch")
async def fetch_endpoint():
    response = requests.get("https://api.example.com/data")  # 阻塞！
    return response.json()
```

`requests.get()` 是同步阻塞的。在等待 HTTP 响应期间，事件循环被占用，无法处理其他请求。

**3. 同步数据库操作**

```python
from sqlalchemy.orm import Session

@app.get("/users")
async def get_users(db: Session = Depends(get_db)):
    users = db.query(User).all()  # 阻塞！
    return users
```

SQLAlchemy（同步版本）的查询操作是阻塞的。在查询执行期间，事件循环被占用。

## 阻塞的代价

下面用代码直观展示阻塞调用的影响。

```{code-cell} ipython3
import asyncio
import time

async def non_blocking_task(name: str, delay: float):
    """非阻塞任务：主动让出"""
    print(f"{name} 开始")
    await asyncio.sleep(delay)
    print(f"{name} 结束")
    return name

async def blocking_task(name: str, delay: float):
    """阻塞任务：不让出"""
    print(f"{name} 开始")
    time.sleep(delay)  # 阻塞！不释放事件循环
    print(f"{name} 结束")
    return name

async def main():
    print("=== 非阻塞并发 ===")
    t0 = time.perf_counter()
    await asyncio.gather(
        non_blocking_task("A", 0.3),
        non_blocking_task("B", 0.1),
        non_blocking_task("C", 0.2),
    )
    print(f"非阻塞总耗时: {time.perf_counter() - t0:.3f}s")
    
    print("\n=== 阻塞并发 ===")
    t0 = time.perf_counter()
    await asyncio.gather(
        blocking_task("A", 0.3),
        blocking_task("B", 0.1),
        blocking_task("C", 0.2),
    )
    print(f"阻塞总耗时: {time.perf_counter() - t0:.3f}s")

await main()
```

非阻塞版本三个任务并发执行，总耗时约等于最长的那一个（0.3 秒）。阻塞版本三个任务串行执行，总耗时等于三者之和（0.6 秒）。**在 `async def` 中调用阻塞代码，让“并发”退化为“串行”**。

## `def` 路由的安全边界

FastAPI 把 `def` 路由提交到共享线程池执行，线程复用且有数量上限。某个请求执行 `time.sleep(5)` 只占用一个工作线程，不影响事件循环；但大量阻塞请求会把线程池占满，后续请求只能排队。

```python
# 运行在线程池中
@app.get("/safe")
def safe_endpoint():
    time.sleep(5)  # 只阻塞当前线程，不影响事件循环
    return {"message": "done"}
```

这也是 FastAPI 官方文档的建议：**如果路由中使用了不支持 `await` 的同步库（如大多数数据库驱动），就用 `def` 而不是 `async def`**。

## `async def` 的适用场景

`async def` 适合以下场景：

1. **纯计算、不涉及 I/O**：直接返回数据，没有等待
2. **使用异步 I/O 库**：`httpx.AsyncClient`、`asyncpg`、`aiofiles` 等
3. **需要并发执行多个异步操作**：用 `asyncio.gather()` 并行发起多个请求

```python
import httpx
import asyncio

# 使用异步 HTTP 客户端
@app.get("/fast")
async def fast_endpoint():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
    return response.json()

# 并发执行多个异步操作
@app.get("/parallel")
async def parallel_endpoint():
    async with httpx.AsyncClient() as client:
        results = await asyncio.gather(
            client.get("https://api1.example.com"),
            client.get("https://api2.example.com"),
        )
    return [r.json() for r in results]
```

## 当必须使用阻塞代码时

先分清阻塞来自哪里。同步 I/O（数据库驱动、`requests`）在等待时会释放 GIL，把调用放进线程池可以让事件循环继续调度其他协程；CPU 密集型计算不同，线程池里的线程仍要抢 GIL，多开线程不会加速。两类情况要用两套办法。

**同步 I/O：改用 `def` 路由**

如果路由中大部分操作都是同步的，直接把 `async def` 改成 `def`：

```python
# 从 async def 改为 def
@app.get("/users")
def get_users(db: Session = Depends(get_db)):
    users = db.query(User).all()
    return users
```

FastAPI 会把 `def` 路由提交到共享线程池执行。线程池容量有限且线程复用，大量阻塞请求仍会排队，但它不会卡住事件循环。

**同步 I/O：用 `asyncio.to_thread()` 卸载**

如果必须在 `async def` 中调用同步 I/O 函数，可以把它交给线程池：

```python
import asyncio

@app.get("/process")
async def process_endpoint():
    # 将同步 I/O 函数卸载到线程池
    result = await asyncio.to_thread(sync_io_work, data)
    return {"result": result}
```

`asyncio.to_thread()` 返回一个可 `await` 的 Future，事件循环在等待期间可以调度其他协程。

**同步 I/O：使用 FastAPI 的 `run_in_threadpool`**

FastAPI 内部封装了类似的功能：

```python
from fastapi.concurrency import run_in_threadpool

@app.get("/process")
async def process_endpoint():
    result = await run_in_threadpool(sync_io_work, data)
    return {"result": result}
```

`run_in_threadpool` 与 `asyncio.to_thread()` 类似，将同步 I/O 函数提交到线程池执行。

**CPU 密集型：交给进程池**

CPU 密集型计算放进线程池没有用：线程仍要持有 GIL，同一时刻只有一个线程执行字节码。要让多核参与，需要把任务放到进程里：

```python
from concurrent.futures import ProcessPoolExecutor
import asyncio

pool = ProcessPoolExecutor(max_workers=2)

@app.get("/compute")
async def compute_endpoint():
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(pool, cpu_intensive_work, data)
    return {"result": result}
```

进程池要求参数与返回值可序列化，进程启动与内存复制也有成本。计算量大、调用频繁时，更常见的做法是把任务交给独立 worker（如 Celery），请求只负责入队与查询结果；短小的计算留在请求里反而更划算。

## 对比总结

| 路由定义 | 执行位置 | 阻塞调用的影响 | 适用场景 |
|---|---|---|---|
| `def` | 线程池 | 只阻塞当前线程 | 使用同步 I/O 库 |
| `async def`（非阻塞） | 事件循环 | 不阻塞，协程让出 | 使用异步 I/O 库 |
| `async def`（阻塞） | 事件循环 | **卡住整个事件循环** | 永远不要这样做 |

## 本节小结

FastAPI 对 `def` 和 `async def` 路由的处理方式不同。`def` 路由运行在线程池中，阻塞操作只影响当前线程；`async def` 路由直接在事件循环中执行，任何阻塞操作都会卡住整个服务器。

“异步”不等于“自动更快”，在 `async def` 中调用阻塞代码，会让并发退化为串行，甚至比同步版本更慢。正确的做法是：使用异步库时用 `async def`，同步 I/O 用 `def` 或 `asyncio.to_thread()` 卸载到线程池，CPU 密集计算交给进程池或独立 worker。

选择 `async def` 还是 `def`，关键看路由内的操作是否会阻塞事件循环：使用异步客户端时用 `async def`，调用同步 I/O 库时用 `def`，CPU 密集计算交给进程池或独立 worker。
