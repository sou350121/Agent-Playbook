---
auto_generated: true
generated_at: "2026-12-29T03:32:42Z"
source_url: "https://github.com/Kohaku-Lab/Karyo/releases/tag/v0.2.0"
signal_type: "significant_update"
---
# Karyo 0.2.0：把 Agent 循环变成「只管顺序」的库 (Karyo 0.2.0: The Agent Loop as an Ordering Guarantee)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-29
>
> **项目/工具**: Kohaku-Lab/Karyo（`pip install karyo` / `@kohaku-lab/karyo` / `cargo add karyo`）
> **链接**: https://github.com/Kohaku-Lab/Karyo/releases/tag/v0.2.0
> **核心定位**: 一个不调用模型、不提供工具、不写 prompt 的 agent 循环库 —— 它只负责「顺序」：一轮里哪个调用先跑、工具跑一半有人插话怎么办、程序被杀之后从哪里接着走。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Karyo 把「agent 循环」从框架里抠出来做成一个纯库——你的代码调模型、跑工具，Karyo 只保证顺序、取消、分支和落盘记录；0.2.0 把 Python 独占的 `Kernel` 补齐到 TypeScript 和 Rust。
- **現在值得用嗎**：看場景。如果你正在自己写 agent loop（不是用 LangGraph/Agents SDK），并且已经被「工具跑一半用户插话 / 进程被杀丢状态 / 停止时模型看到半个工具结果被 API 拒绝」这类问题缠住，值得。
- **適合場景**：自研 agent 运行时；需要断点续跑和会话分支的长时任务；多语言（Python 服务 + TS 前端 + Rust 核心）共享同一份会话文件。
- **不適合場景**：只想快速搭一个能用的 agent——它不给你工具、插件、子 agent、服务器和 UI；需要「框架帮我搞定一切」的项目会觉得很空。
- **與框架的核心差異**：LangGraph / OpenAI Agents SDK 是「平台 + 约定」，Karyo 是「契约 + 默认值」——每个决策都有默认，而每个默认都可以改。

> ⚠️ 来源说明：本文数据全部来自 Karyo 仓库 README、`docs/choices.md`、`docs/sessions.md`、`docs/stop.md`、`docs/calls.md` 以及 v0.2.0 与 v0.1.0 的 release notes。仓库创建于 2026-12-25，采用 Apache-2.0 许可，当前 star 数为 5（截至 2026-12-29），属于早期项目——下文会根据成熟度判断使用建议。

## 是什么 / 解决什么问题

写一个 agent 循环，最开始都很简单：问模型 → 模型返回 tool call → 跑工具 → 把结果塞回去 → 再问。

一旦上生产，真正难的不是「问模型」，而是**顺序问题**。Karyo 的 README 把这些难处列成了六条：

1. 工具在跑的时候，用户又发来一句话——这句话什么时候被模型读到？
2. 模型一次要了多个工具——并行跑还是串行跑？结果按什么顺序回给模型？
3. 你按了停止——工具正在执行中间，模型那边已经收到了半个结果，下一轮请求会因为「tool_call 没有对应结果」被服务商拒绝。
4. 模型服务超时或 5xx——重试策略是什么？重试时那段已经写了一半的模型回答要不要撤回？
5. 你编辑了对话、开了分支、做了摘要——原来的对话还能恢复到吗？
6. 进程被 kill 了——重新打开之后，已经跑过的工具会不会被重新跑一遍？

这些问题的共同点：**它们不是模型能力问题，而是状态机问题**。绝大多数 agent 框架把这块塞在框架内部，用户只能通过「约定」去影响它。

Karyo 的做法是反过来：**把这块状态机单独做成一个库，暴露成一串「want」**。

核心抽象只有一个词：**want**。你的代码调用模型、执行工具，Karyo 永远不碰这两件事。它只向你一次要一个 want：

- *ask the model*（去问模型）
- *may this call run*（这个调用能跑吗）
- *run this tool*（去跑这个工具）
- *the turn is over*（这一轮结束了）

你回答每个 want，循环就继续。README 里的说法很准确：

> Your code calls the model and runs the tools; Karyo never does. It gives your code one request at a time, called a **want**, and takes care of what makes the loop hard: the order of the calls, stopping, messages that arrive while a tool runs, branches of the conversation, and a record on disk to go on from.

这段设计哲学的落脚点是 `docs/choices.md` 的开头：

> Karyo has no opinion on what an agent is. It keeps the order of a turn and has a default for each decision, so that the smallest agent is short.

**「它对 agent 是什么没有 Opinion；它对一轮的顺序有 Opinion，并且每个决策都有默认值。」** 这是这一轮更新值得写文章的原因——不是因为它上了什么新功能，而是因为它在回答一个很大的问题：**Agent 运行时应该是什么形态。**

## 技术架构拆解

### 核心设计决策

**决策 1：不做「框架」，做「契约」**

Karyo 明确写了 "What it is not"：没有模型客户端、没有工具、没有 prompt、没有 timer、没有 UI，"It does not make an agent clever." 如果你想要工具、插件、子 agent、agent 团队、服务器和网页，README 直接让你去用同门的 KohakuTerrarium（574 star，2026-01 创建）。

这个切的边界非常干净：**框架做「整合」，Karyo 做「顺序保证」**。对开发者来说意味着零锁定——把 Karyo 删掉，你的模型调用和工具代码原样能跑；装上 Karyo，你换来的只是「顺序不再出错」。

**决策 2：默认值优先，选项后置**

`docs/choices.md` 用了整页表格列出 30+ 个决策的「默认行为 / 如何改」。例如：

| 决策 | 默认 | 否则 |
|---|---|---|
| 工具在跑时用户说话 | 立即读到；当前调用转后台，模型被告知它还在跑 | `background_on_message=False` 让它等 |
| 模型失败 | 已写的留下，这一轮以 `failed` 结束 | `retry=True` 按 1s、2s、4s… 重试，最长十分钟 |
| 停止 | 这一轮的调用被告知停，后台的继续跑 | `stop_all()` 连后台一起停 |
| 多个工具调用 | 并排跑 | `ordered=True, after=[ids]` 串行 |
| 对话编辑/分支 | 不改原对话，新建一条共享旧消息的 line | — |

这种方式的好处是「最简单那个 agent 很短」（README 的原话是 "so that the smallest agent is short"），坏处是用户需要读文档才知道可以改。

**决策 3：对话永不原地修改，所有操作都产生新 line**

`docs/choices.md` 的「What cannot be chosen」里列了 5 条硬规则，其中最重的一条是：**一轮一次，一个对话是一条 line，两个 line 就是两个 kernel**（可以共用一个 session）。这跟 Git 的分支模型同构——编辑、分支、摘要都是「新建一个共享旧消息的对话」。

**决策 4：会话即文件，崩溃可恢复**

`docs/sessions.md` 给了具体机制：**工具开始执行之前，调用已经在文件里了**。程序被杀之后重新打开同一个文件，agent 从原地continue，**没有任何调用会被跑第二次**。模型会被告知哪些调用被切断（`how="lost"`）或被停止（`how="stopped"`）。

它的代价是写入延迟。README 的性能表里写：内存 session 的完整一轮是 0.56 ms，而 0.11 ms 是不带 session 的数字——也就是说**落盘的代价大约是 0.45 ms**。这个数字可以接受，但确实不是零。

**决策 5：每个工具调用必须有且仅有一个结果**

这是「模型服务会拒绝这种对话」这条硬规则的直接后果，也是 `stop.md` 要把「停止」做成「让工具 5 秒内自己收尾、交出自己跑到哪」的原因。文档原话：

> A tool that is told to stop has five seconds to end. After that the conversation goes on without it, and no call is left without an answer, which a model service would refuse. What the tool still returns or raises in that time is read by the model as how far it came: "97 of 200 files".

这条设计很务实：与其让服务商返回 400，不如在客户端把「停止」变成一个合法结果。

### 与竞品的关键差异

| 维度 | 典型框架（LangGraph / OpenAI Agents SDK） | Karyo 0.2.0 |
|---|---|---|
| 提供什么 | 图/编排、工具定义、tracing、托管 | 只要顺序保证和会话文件 |
| 模型客户端 | 内置 | **无**（你要自己写，README 给了 `with_a_real_model.py` 参考） |
| 工具调用 | 框架代跑 | 框架不跑，`want.start(tools)` 你跑 |
| 默认 vs 选项 | 约定为主，覆盖需要 hack | **默认 + 每个决策可改**（30+ 项） |
| 多语言 | Python 为主 | Python / TS / Rust（`Kernel`），C 通过 `step` 自己驱动 |
| 会话持久化 | 检查点（checkpoint），通常绑定框架 | `FileStorage` 单文件，三种语言互相读 |
| 停止语义 | 中断执行 | 5s 收尾等待，交出「跑到哪」，保证 tool_result 合规 |
| 中断恢复 | 看实现 | **不重跑已执行调用**，告诉模型哪些 lost/stopped |
| 许可 | BSD/MIT/Apache 混合 | Apache-2.0 |

最容易忽略的差异是**跨语言共享会话文件**。`docs/sessions.md` 说：

> The files of `FileStorage` are the same in all three. What it has committed is there also when the computer loses power.

也就是说，一个 Python 后端跑一半被杀的 agent，可以交给 Node 进程继续跑；浏览器里（`PageStorage`，IndexedDB）跑的一半，可以拿到服务端续。这是「agent 状态可移植」的一种实现——目前在主流框架里没有等价物。

### 架构 / 信息流图

```
  你的代码（模型调用 / 工具执行 / 日志 / 审批）
        │
        │  ① kernel.put("用户消息")
        ▼
  ┌──────────────────────────────────────────────┐
  │  Kernel（Python / TS / Rust）                 │
  │  状态机：一轮的顺序、取消、分支、落盘          │
  │                                               │
  │   yield →  want.type == ask_model            │
  │            ├─ 你的模型客户端（你写）           │
  │            │   want.start(want.answer_all(model(messages)))
  │            │
  │   yield →  want.type == may_call             │
  │            ├─ 审批 / 规则（明文代码，无插件系统）│
  │            │   want.run(ordered=True, background=False)
  │            │
  │   yield →  want.type == call_tool             │
  │            ├─ 你的工具函数                    │
  │            │   want.start({"look": look, ...})
  │            │
  │   yield →  want.type == turn_over  → break    │
  └──────────────────────────────────────────────┘
        │
        │  ② Session(FileStorage("garden"))
        │     → 每次调用前已落盘；断电后仍可恢复
        ▼
  恢复：再次 Kernel.open(session, "agent")
        → 已执行过的调用不重跑
        → 模型被告知哪些是 how="lost" / "stopped"
```

一个关键的实现细节是 `want.start(tools)` 的行为。`docs/calls.md` 说得很直接：

> Models write a wrong name or a wrong argument every day. Because the tool is looked up and called inside the started work, that is a failed call like any other: the model reads what was wrong and may try again. Look up the tool yourself, as in `want.start(tools[name](**args))`, and the same mistake ends the loop.

也就是说：**如果你自己查 `tools[name]`，模型写错一个工具名就会挂掉整个 loop**。这是 Karyo 把「模型的错误当成正常的失败」内建进去的例子——把异常处理从「框架帮你兜底」变成「契约规定它必须是普通失败」。

## 实用评估

### 什么场景值得用

- **自研 agent 运行时，且已经被「顺序」问题绊过**。如果你在写自己的 loop，写过「工具跑一半用户插话」和「停止后 tool_result 不匹配被 API 拒」这两段，Karyo 直接替你实现了。
- **需要断点续跑的长时任务**。`docs/sessions.md` 给了一个可验证的实测数字：**50 个子 agent 各问 10 次，留下 3,876 行、3.6 MB 文件、8.2 MB journal；找到其中一个 agent 停在哪里耗时 3 ms**（2026-12-26，Intel Xeon + Windows 11 + Python 3.13）。如果你的 agent 会跑几小时且会挂，这个特性直接可用。
- **多语言共享状态**。Python 写调度、前端用 TS（浏览器 IndexedDB）看同一个 session，Rust 做核心——按文档说法三种语言的 `FileStorage` 文件互通。
- **对「框架锁定」敏感的项目**。Karyo 的设计没有插件系统，所有增强都是「在 want 和你的回答之间写明文代码」——卸载它不会带走你的业务代码。

### 什么场景不值得用

- **想快速搭一个能用的 agent**。它不给你工具库、不给 prompt、不给 UI、不给托管服务。README 自己说了 "It does not make an agent clever"。如果你现在用 LangGraph / Agents SDK 能跑起来，Karyo 不会给你更多。
- **想要「社区验证过」的依赖**。仓库创建于 **2026-12-25**，截至 2026-12-29 只有 **5 star / 1 fork**，版本号从 0.1.0 到 0.2.0 跨了 3 天（12-26 当天发了 0.1.0、0.1.1、0.2.0）。**生产环境引入属于高风险**——这不是质量质疑，而是成熟度事实。
- **需要工具/Skill 生态、子 agent 编排、服务器、UI**。README 指向同门 KohakuTerrarium（574 star）来做「复杂 agent」。Karyo 是它的底层，不是它的替代品。
- **团队不懂「状态机语义」也不愿意读文档**。`docs/choices.md` 是 10,967 字节的 30+ 决策表——它的威力来自「知道有这些选项」。只想用默认值的话，收益会少很多。
- **依赖某个具体模型厂商的专属特性**（如缓存、structured output 内联）。Karyo 不碰模型客户端，所以这些要么你自己实现，要么没有。

### 迁移成本

从 LangGraph / OpenAI Agents SDK 移过来，**不是迁移，是重写**——因为你要自己写模型客户端和工具执行。

- **如果你现在是自研 loop**：成本最低。核心改动是把「while 循环 + 队列」换成 `async for want in kernel`，大约 1-3 天可以跑通基本 case；要拿到重试、分支、停止语义，需要 1-2 周。
- **如果你现在用框架**：不建议迁移。Karyo 只解决「顺序」这一个层级的痛点，而框架还给你工具定义、tracing、部署。**只在你真的想替换掉整个框架层时才考虑。**
- **从 0.1 升级到 0.2**：Python 侧有几处 breaking（`ModelDidNotAnswer` → `RequestFailed`；`how="stopped"` 语义拆分；`VaultStorage` 第二写入者现在抛 `OSError`；工具被停时返回值算 `how="stopped"` 而非 `ok`/`error`）。TS 侧 `ToolCall` 变成 class；Rust 最低 1.89（原 1.87）。不过 release notes 说「0.1 的 session 在 0.2 里照样打开，0.1 能读 0.2 写的」。

## 对你的意义

**判断：观望，但值得在「自研 agent loop」出现之前读一遍文档。**

理由分三层：

1. **这个项目的文档质量超过绝大多数同期开源项目。** `docs/choices.md` 把 30+ 个决策的「默认 / 否则」列成表格，`docs/sessions.md` 给了可复现的性能数字（"Measured with python/scripts/measure.py on 26 December 2026"），`docs/calls.md` 解释了「为什么错误工具名会挂掉 loop」。哪怕你不用这个库，**这份文档本身就是一个很好的 agent 循环设计清单**——对照检查你自己的 loop 有没有覆盖这 30 个决策。
2. **「顺序保证」的抽象是站得住的，但生态还没有。** 它 5 star、3 天 3 个 release，短期内不能作为生产依赖。如果你现在就想用，建议：**限定在「内部工具」或「实验性项目」里**，并且准备好「随版本改 API」的成本。
3. **它对你最直接的参考价值是「会话可移植」这个设计。** 你 VLA / AI App 两条线的 agent 都在本地跑（`/home/admin/clawd` 下的 cron + 文件记忆），这个「session 是文件，可分支、可跨语言、可续跑」的模型跟你现在的 `memory/*.json` 状态管理是同一思路。**但你的状态管理已经稳定了，不需要为此换引擎。**

**三个可执行的建议：**

- **读一遍 `docs/choices.md`**（约 11 KB），把它的 30+ 决策跟你自己的 agent loop 对照，找出你还没考虑的（大概率是「停止语义」和「half answer 撤回」这两块）。
- **如果接下来要写自研 loop**（比如给某个 VLA 工具链做本地 agent），在 `Kernel` 上做 POC，如果好用就替换，不好用就照抄它的契约设计。
- **不要现在把它写进生产流程**；等它到 0.5+ 或者 100+ star，再评估一次。

## 关键代码 / 配置片段

最小的 Python agent（来自 `python/examples/1_smallest.py`，README 里同步给出）：

```python
import asyncio
from karyo.creature import (
    AskModel, CallTool, Kernel, MayCall, ToolCall, TurnOver,
)

async def model(messages):
    """Your model service goes here. This one calls the tool, then answers."""
    if messages[-1].role == "user":
        yield ToolCall("a", "look", {"at": "fern"})
    else:
        yield "It is dry."

async def look(at):
    return "dry"

async def main():
    kernel = Kernel()
    kernel.put("How is the fern?")
    async for want in kernel:
        match want:
            case AskModel(messages):
                want.start(want.answer_all(model(messages)))
            case MayCall():  # may this call run? yes
                want.run()
            case CallTool():
                want.start({"look": look})
            case TurnOver():
                break
    for message in kernel.line:  # the conversation
        print(f"{message.role:10}{message.content or '(tool call: look)'}")

asyncio.run(main())
```

带崩溃恢复的会话（来自 `docs/sessions.md`）：

```python
kernel = Kernel(Session(FileStorage("garden")))
```

几个 0.2.0 的新能力（来自 `docs/choices.md` 的选项表）：

```python
# 模型服务失败时自动重试（1s / 2s / 4s ... 最长十分钟），并撤回半个回答
Kernel(retry=Retry(first=2))

# 重启后某类调用允许重跑（例如只读工具）
Kernel(session, rerun=lambda run: run.name == "ask")

# 多个工具调用串行，或让某一个转后台
case MayCall(name):
    want.run(ordered=name == "water", background=name == "grow")

# 落盘失败时的策略：重试 1s → 2s → ... 上限 30s
Kernel(session, skip_commits=True); kernel.commit_again(); kernel.skip_commit()

# 程序内部可以跑第二个 Kernel 当 sub-agent（同一 session，不同名字）
```

一个反直觉但重要的约束（来自 `docs/calls.md`）——**不要自己查工具表**：

```python
# ❌ 模型写错工具名会直接抛出，结束读 want 的循环，等待这一轮的代码会永远等下去
case CallTool():
    want.start(tools[name](**args))

# ✅ 交给 want.start(tools)，错误会变成一次普通的失败调用，模型读到原因后可以重试
case CallTool():
    want.start({"look": look, "water": water})
```

---

[← Back to Deep Dives](./README.md)
