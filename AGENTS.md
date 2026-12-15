# AGENTS.md — 《python编程工程实践》教科书

面向"从算法与课程作业走向真实软件交付"的工程实践教材，MyST（mystmd v1）构建。
全书 = 前言 + 13 章正文 + 实验指导书（6 实验）+ 附录。

## 环境与构建

- 包管理用 **uv**（Python 3.12），依赖在 `pyproject.toml` 的 `book` / `dev` extra 里（不再有 requirements.txt，也不再有教学包）。
- 安装：`uv sync --extra book --extra dev`，然后 `source .venv/bin/activate`。
- **构建门禁（唯一验收）**：`myst build --html --execute --strict` 必须 EXIT=0 且零警告。当前 90 页，输出在 `_build/html/`。
- 执行内核 `book-venv`（新环境需先注册）：
  `python -m ipykernel install --user --name book-venv --display-name "book-venv"`。
- CI 在 `.github/workflows/book.yml`：`astral-sh/setup-uv` + `uv sync` + `echo "$PWD/.venv/bin" >> "$GITHUB_PATH"`（因为 myst 是 node CLI，靠 PATH 找 python/jupyter）。
- 要跑真实外部调用（搜索/大模型）：`set -a && source .env && set +a`（`.env` 里只填要用的 key，**其余必须留空**，占位文本会被当真值导致鉴权失败），然后 **`myst clean --execute -y` 清执行缓存**再构建：环境变量变化不会使缓存失效，不清就还是旧输出。

## 目录结构与编号（已重构定稿）

- 编号由 `myst.yml` 里 `numbering: { title: true, headings: true }` **自动生成**，不在文件名或正文里手写编号。
- **已去掉“篇”层级**：章直接挂在 toc 顶层，全局编号 1~13；节 = `X.Y`，小节 = `X.Y.Z`（三级，不再有四级）。
- 章文件夹仍在 part 目录下（`software_engineering / backend_development / frontend_collaboration / advanced_engineering`），但**只为文件管理，不进 toc**。
- 文件名、章文件夹名、篇文件夹名均无编号前缀（例：`backend_development/persistence_sql_orm/database_modeling_er.md`）。

13 章 → 文件夹映射：

| 章 | 目录路径 |
|---|---|
| 1 开发者的元技能 | `book/software_engineering/dev_meta_skills/` |
| 2 构筑代码质量的护城河 | `book/software_engineering/code_quality/` |
| 3 后端开发到底是什么 | `book/backend_development/backend_essence/` |
| 4 HTTP 与 RESTful 架构 | `book/backend_development/http_restful/` |
| 5 数据持久化 | `book/backend_development/persistence_sql_orm/` |
| 6 并发模型与性能工程 | `book/backend_development/concurrency_perf/` |
| 7 综合实战（文档查询的分层实现） | `book/backend_development/backend_synthesis/` |
| 8 前端开发概况与工程化演进 | `book/frontend_collaboration/frontend_overview/` |
| 9 Vue3 核心机制与状态设计 | `book/frontend_collaboration/vue3_core/` |
| 10 前后端通信与联调 | `book/frontend_collaboration/communication_debugging/` |
| 11 与外部世界的集成 | `book/advanced_engineering/external_integration/` |
| 12 健壮性与安全底线 | `book/advanced_engineering/robustness_security/` |
| 13 部署、容器化与持续集成 | `book/advanced_engineering/deploy_cicd/` |

- 实验在 `book/lab_guide/` 下：“实验指导书”分组 index（`numbering: false`）+ 6 个实验文件，实验页 `numbering: false`，标题为“实验一 / 实验二 …”。
- 附录在 `book/appendix/`（“附录”分组，`numbering: false`，手动“附录A/B/C”标题）。

## 写作规范

- 全书写作契约见 `book/STYLE.md`（章骨架、围栏规范、构建校验清单），改书前先读它。
- 硬性红线：无 emoji、无口语化表达、无破折号“——”、无感叹号堆砌、不用直角引号「」、小节标题不用“术语：一句话定义”的公式模板（如“Node.js：前端的运行时与工具宿主”）。另有 AI 味禁例：不用“第 A 章讲 X、第 B 章讲 Y、本章讲 Z”的章节预告公式，不用“本节在整章的位置是 X”这类 meta 模板，不用“翻车/玄学/人肉/帮手/才是真正的交付”等口语化表达与比喻（这些在 2026 年的一轮排查中已清）。
- 每节骨架：承上导言（标题后一段，点明本节在整章中的位置）→ 概念分节（定义 + 对比表格 + 代码）→ 每 cell 做一件事（前置 1-2 句说明 + 后置观测小结）→ 小结 3-5 点。**已取消“学完本节，你能回答”开篇设问与哲理引言/金句**，正文不得再出现这两种。
- 可执行代码用 `{code-cell} ipython3`；Shell 用 ````bash` 围栏（仅展示）；配置文件用 ````dockerfile` / ````yaml` / ````json` 围栏（仅展示）。以声明式配置为主的小节（如第 13 章）不强制 code-cell，示例用展示围栏 + 本地校验命令。
- 正文**不出现** `meetingtotext` / `m2t` / `TaskStore`（教学包已整体删除，正文、实验脚手架与文档均已清理）。
- 图片文件名不能用空格（用连字符），.md 里引用不要写 `%20`。
- **不要用 subagent 做创作型修改**（用户反复强调：subagent 不清楚上下文、创作型工作必须主代理亲自做）。

## 当前状态（本次会话记忆）

- 分支：**`fix/narrative-flow`**（`main` 与 `origin/main` 一致）。叙事核对 57 文件已提交；本轮全书审计修复约 72 文件，**尚未提交**。
- 本次会话依序完成：第 3/4 章三节化重写 → 第 5 章四点重写（建模/建库/SQL/ORM，加教师角色与范式例子）→ 第二篇综合实战节 → CI/依赖迁移到 uv + pyproject `[book]` extra → 全书去编号与去篇级的大重构。
- 二次修订的偏好：内容要有故事、循循善诱、先"为什么"后"怎么做"，不能罗列概念（用户多次纠正）。
- 本轮（叙事主线整理·小批量）进行中：用户定调“通识为主、第 5 章保留选课、先小后大”。已做：第 7 章导言去“第X章给了”公式、`Repository 层`/`FavoriteRepository 层`改对称标题（搜索仓库/收藏仓库）、`朝花夕拾`改`小结`且回扣表去章号并补并发视角行；第 3 章小结思考题“任务创建到查询”改“搜索请求到响应”；第 6 章 index 认领贯穿的失实句改为“通用题目讲透再落回 I/O 场景”。待办：第 2 章孤立 Task 簇、第 1 章工厂插曲的去留、第 5 章选课摆渡段。
- 本轮（全书 AI 味与事实审计·C 批）完成：22 文件，清理剩余高置信度文风项，包括假数字（几百、成千、五年、几秒）、绝对化（天然、最可靠、决定一切、必然）、口号与“真正的/正是”、比喻（面条、门卫、燃料、拼图、账单、流水账、后悔药），并重写第 3 章语言优势、第 2 章 typing 总结、第 8 章演进表、第 9 章组件与 Store、第 12 章授权与日志等段落。单句对仗与第 5 章连续设问保留：前者按 STYLE 每文件一处允许且后文有支撑，后者承担叙事功能。`check_style` 0/0，`myst build --html --execute --strict` EXIT=0 零警告。剩余低严重度项仅为附录 A 选题模板等低收益内容。
- 本轮（全书 AI 味与事实审计·A/B 批）完成：7 个只读 explorer 分段覆盖 81 个正文文件，约 140 条发现（高 32 / 中 95 / 低 13）。主代理修复硬错误与高严重度文风 70 余处：技术事实（GIL 3.13/3.14 无 GIL 构建、CPU 密集用进程池、line_profiler 真实输出、`student.score` 列不存在、实验三/四迁移归属、Dockerfile `USER` 指令与 `PYTHONPATH`、Compose `healthcheck`、CI 门禁顺序、日志 WARNING 口径、JWT 版本号查库、命名空间包）、代码与正文一致性（Vue `:key`、响应式登录态、`useSearch` 命名、`api_testing` 的 `Query`、setuptools/hatchling、`openpyxl` 第三方、tab-set 截断、Makefile 默认目标、Git 快照模型）、结构引用（第 10 章→第 11 章、第 12 章、附录 B Ch07、实验四→本实验、实验一 src 布局、实验二生成命令）与高严重度文风（伪数字、二元归因、口号收尾、越界比喻）。`STYLE` §15/§16 与 `check_style` 红线补“吓人”。`check_style` 0/0，`myst build --html --execute --strict` EXIT=0 零警告。
- 本轮（第 11 章新增 Agent 循环一节）完成：新建 `external_integration/agent_loop.md`（277 行）。正文不引用课程章节号，主线为循环骨架（调用模型、检查工具请求、回填结果、无请求即退出）与工具分发表（新增能力只改工具定义与映射，循环不变）；两段 code-cell 用固定剧本模型离线跑通，不依赖 API key。循环外的约束展开为四个小节：执行前的许可（风险分级、路径边界、审批与审计）、循环外沿的钩子（预算、日志、脱敏、验收）、计划与上下文（待办、子代理、压缩、记忆）、失败与并行（失败分类、重试前提、任务板、后台、多成员），并收在约束取舍上。章首页学习目标、章序与学时（3→4）同步，summary 新增一条小结与一道思考题，`myst.yml` toc 已加。`check_style` 全绿，`myst build --html --execute --strict` EXIT=0 零警告。
- 本轮（叙事与内容核对）完成：应作者“读起来不顺畅、过渡不自然”做全书核对，主代理亲自修复 57 文件，无结构改动。五类问题：①病句/run-on（deployment_evolution 与 llm_calling 开头、fastapi_async_pitfalls 悬空“如果”、language_and_framework 无主语句、auth_jwt“印出来/也有一些库”、frontend_overview 与 communication_debugging index 标点丢失、dependencies_virtualenv 链接粘连）；②越界比喻与金句（粉条火锅、自行车、洛基 TVA、栈道扶手+“限制从来不是目的”、redis“几百年传下来”、framework_troika“逼出来”）；③错位/悬空引用（第三篇残留、前六章×2、后续十章、database_modeling_er“第三章读写分离”不存在、frontend_engineering_foundation“上一节用 Vite”已移第 9 章、contract_alignment 四态→三态、logging_design“前三节都在处理故障”、api_testing“每一节都有 assert”、shell/dependencies 本章→本节、第 7 章本节→本章）；④标题/标签错位（第 7/8/9 章 H1 对齐前言与附录 B；第 1/2/5 章 index bullet 标签对齐实际 H1）；⑤事实与一致性（deepseek-flash→deepseek-chat、秘钥→密钥、卸载→写进、进去前端→放进前端、SliverBullet→银弹、协程切换“纳秒级”→远低于线程切换、第 6 章任务状态→收藏记录、第 11 章补“文档上传”升级动机、第 12 章去重复四钩子、附录 B 补第 7 章并纠正《代码大全》“反面教材”）。另统一 code-cell `python`→`ipython3`（10 文件，待办 #2 清）。check_style 全绿（红线 0/频次 0），`myst build --html --execute --strict` EXIT=0 零警告。**结构决策（作者已定）**：第 7 章单文件章保持现状（仅作 prose 修复，§6/§8 的有意例外）；第 12 章 summary 尾部“端到端演练”code-cell 已删除，summary 回归纯两节。
- 本轮（第 9 章路由/Pinia 加厚）完成：`routing_management.md`（226→326 行）补齐登录闭环（双向守卫、`redirect` 回跳、完整 `LoginView`、导航栏联动、`computed` 跟踪同组件切参）；`cross_component_state_pinia.md`（210→361 行）由单个混合 store 拆为 `auth`/`documents`/`favorites` 三个领域 store（与实验四一致），补持久化、三态 Getter、单例与 `storeToRefs` 说明；`summary_and_questions.md` 同步一行。难度保持新手向（完整可运行代码先行），未动其他已定稿节。构建方面：`uv sync` 修复了坏掉的 `.venv` 并注册 `book-venv` 内核。
- 本轮（第 9 章新手向重写 + 扩写）完成：`frontend_collaboration/vue3_core/` 七节全部按“先给可运行代码，再逐行解释”的写法重写，难度降到入门：第 1 节用单 HTML + CDN 跑通，其后转 `.vue`；砍掉 Proxy 原理、Vite 两阶段策略、组合式/选项式论证、懒加载深入、前后端状态边界、插槽与组合函数等。随后按“能讲 2 小时”扩写：七节合计约 1490 行（166/240/212/210/226/210/226），每节补齐完整组件代码、运行结果、常见错误表、动手改一改、排错顺序/断言表；`index.md` 学习目标与小结、`summary_and_questions.md` 同步重写。**内容依据 Vue 官方文档（CC BY 4.0），章末已加署名与许可证链接；不得直接复制菜鸟教程（未见开放许可，且其内容本身多转译自官方文档）。**
- 本轮（AI 味排查）完成：全库删除「学完本节，你能回答」开篇设问 54 处与引用块金句 76 处（含节首哲理引言与节末金句），`book/STYLE.md` §3/§4/§15 与本节骨架构同步（改为 承上导言 → 概念分节 → 代码 → 小结）；改写第 10 章“第 4 章讲…第 9 章讲…本章讲…”公式、各章 index 的“才是真正的交付/缝合/翻车/玄学”、各节“本节在整章的位置是 X”模板，以及“帮手/闭门造车/人肉/翻车/玄学”等口语化表达；另去 1 处 emoji。过程中一次脚本 bug 误删了 12 处 index 的“为什么需要掌握本章”正文段，已全部还原。
- 本轮（实验重构）完成：实验指导书从 8 个按章实验改为 **6 个按域实验**（一 元技能、二 代码质量保留；三 后端查询、四 前端、五 大模型摘要+Redis、六 容器化部署与持续交付），示例统一为“文档查询”，**不提供 starter**（仅实验一/二保留数据生成脚本）；删除 `book/lab_guide/` 六篇旧实验文档与 `labs/lab03`~`lab08`，`myst.yml` 的 lab_guide toc 同步为 7 个文件；`book/lab_guide/index.md` 重写。
- 修了一个长期隐患：`book/lab_guide/` 下指向正文的相对链接**多写了一级 `../`**（该目录离 `book/` 只有一级，应为 `../<part>/...`），此前站内链接从未真正解析（构建 HTML 里仍带 `.md` 后缀）；本轮改为 `../` 后已验证解析为站内页（`/backend`、`/http-and-restful` 等）。
- `book/STYLE.md` §7 配置围栏口径补上 `nginx`；实验二的 3 处破折号（红线）已清理。
- 本轮（后续会话）完成：第 11 章按新骨架重写（补密码与密钥存放、日志移到末位）→ 教学包 `m2t` 整体删除（`m2t/`、`m2t_tests/` 移除，`pyproject.toml` 改名为 `eng-practice-book` 并清理依赖，正文与实验全部去 m2t/MTT）→ 第 12 章按新骨架重写、依赖口径统一到 uv、新增"发布与回滚"、**整章不留 code-cell**（作者要求：声明式配置为主，示例用 `dockerfile`/`yaml`/`bash` 展示围栏）→ 补 `favicon.ico` 并在 `myst.yml` 声明（此前站点自检因 `/favicon.ico` 404 让构建 EXIT=1，`myst clean` 清掉遗留文件后暴露）。

## 待办（tech debt / 下一步）

1. **硬编码章号引用**：本轮核对已把错位/悬空的全部修正（database_modeling_er“第三章”、附录 B“本章”、static_check“第一章”等），其余“第 2/4/5/8 章”引用核实正确。长期仍建议改相对链接，免再编号时维护。`book/lab_guide/` 指正文链接的 `../` 层级此前已修好。
2. ~~code-cell 标识不一致~~ 本轮已统一为 `{code-cell} ipython3`（10 文件），待办清。
3. 第 6 章（并发与性能）与第 10 章（前后端通信与联调）正文保留但**刻意不设实验**，由课堂讲解与随堂练习承担，`book/lab_guide/index.md` 已注明。
4. 第 1 章运行示例是 `audio_tool`（音频处理），但 index 承诺通用项目名 `myproject`/`mypackage`/`demo`；插图依赖 audio_tool，本轮未重写，待作者决定是否统一案例名。
5. dev_meta summary 个别思考题超 STYLE §8 的 200 字上限（Q4/Q8 等），本轮未改写。
6. 第 7 章单文件章：作者决定**保持现状**（§6/§8 的有意例外，不再补骨架）。第 12 章 summary 尾部演示已按作者决定删除。两项均已结。

## 安全/纪律提醒

- 只 commit 被显式要求的内容；不 `--force push`、不空提交。
- 构建出现 EXIT != 0 或警告必须修到干净再交。
- 改动后跑 `lsp_diagnostics`（对 .md 意义有限）+ 完整 `myst build --html --execute --strict` 验证。
