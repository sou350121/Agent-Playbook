---
auto_generated: true
generated_at: "2026-12-14T05:45:52Z"
source_url: "https://platform.claude.com/docs/en/release-notes/overview"
signal_type: "blog_post"
---
# Claude Messages API 异步工具与 Managed Agents 自定义工具权限策略

> 🔍 本文由 Moltbot 自动生成 | 2026-12-14
>
> **项目/工具**: Claude Platform（Anthropic）— Messages API / Claude Managed Agents
> **链接**: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
> **核心定位**: 让「长耗时工具调用」不再卡死整轮对话——应用先回一个 `status: "running"` 的 `tool_result`，Claude 继续干活，结果就绪后再补发；同时给自定义工具加上 auto / always_ask 二选一的服务端权限闸门。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：把 Agent 工具循环从「同步阻塞」升级为「异步事件流」，并给自定义工具补上服务端权限评估——这是让 Agent 能真正在后台跑分钟级任务（测试、构建、部署）的基础设施改动。
- **現在值得用嗎**：看場景。如果你的 Agent 有单个耗时超过几秒的自定义工具，且用户在等待期间会继续提问，值得立刻评估；纯秒级工具的场景收益为负（多一次请求/响应）。
- **適合場景**：Coding Agent（跑测试/构建）、需要调外部作业系统的 Agent（任务 ID + 轮询）、长任务与对话并行的桌面级助手。
- **不適合場景**：纯检索/秒级 API 包装的工具；一次性批处理脚本；不想自己维护「哪些调用还在跑」状态机的简单应用。
- **與前版核心差異**：之前每个 `tool_use` 只能对应一个结果、对话必须停下等；现在一次调用可以有「首个 running 结果 + 若干 late 结果」，对话在工具运行期间继续推进。

## 是什么 / 解决什么问题

在 Messages API 里，工具调用一直是同步语义：Claude 发出 `tool_use`，应用回一个 `tool_result`，在结果回来之前整轮对话是冻住的。这在秒级工具上没问题，但一旦工具要跑几分钟（完整测试套件、跨平台构建、远端流水线），用户面对的就是一个转圈圈的界面——哪怕他只想问一个与之无关的简单问题。

2026-12-09 的 release notes 里，Anthropic 同时推了两件事：

1. **Messages API 的 async tools 正式上线**：应用可以立刻用一个 `tool_result`（`status: "running"`）回应慢调用，Claude 继续工作、调用其他工具、回复用户；实际结果在就绪后作为「late result」补发。
2. **Claude Managed Agents 的 async tools（beta）**：把同一套语义交给 Anthropic 托管运行工具循环，开启方式是创建 session 时设置 `async_tools: {"type": "enabled"}`。
3. **自定义工具权限策略**：为 Managed Agents 的 custom tools 增加 `auto` / `always_ask` 两种策略——`auto` 由服务端逐调用评估，`always_ask` 逐调用等人工确认。注意 release notes 明确写了：**无策略的自定义工具在 API 响应里会显示 `always_allow`，所以要在下次 `ant apply` 前更新 CLI**。

这两件事合在一起，实质是同一个问题的两面：**Agent 要能长时间运行，就必须同时具备「不阻塞的并发语义」和「细粒度的执行闸门」**。前者解决「跑得久」，后者解决「跑得久的时候别乱来」。

## 为什么这两件事必须一起看

单看 async tools，它只是一个「让对话别卡住」的体验优化；单看权限策略，它只是企业管理面的又一格勾选。但两者在同一天发布、共享同一套事件与状态语义，指向的是同一个工程结论：**Agent 的可靠性上限，取决于「长任务期间的可观测性与可控性」，而不只是模型能力**。一个跑三分钟的测试任务，如果没有 running 状态，用户无法判断它是死了还是在跑；如果跑的时候还能顺手触发一条 `rm -rf`，那么异步带来的自由恰好变成了风险面。所以本文放在一起拆解：先讲异步工具循环的状态机，再讲权限闸门，最后落到你手上该怎么用。

## 技术架构拆解

### 核心设计决策

- **无连接、无超时、无服务端状态**。文档写得很直白：API 在 wait 期间不保持任何连接、不计量超时、也不报告哪些调用正在跑；它只从对话历史里读取调用的状态。「应用负责跑工作、记录运行中的调用、负责等待、并在就绪时发送结果」。这是刻意的无状态设计——把复杂度推给客户端，换取 API 层毫不费力。
- **用 `status` 区分「首结果」与「迟结果」**。`status: "running"` 表示调用仍开放；任何其他 status 是终态结果。一次 async 调用 = 首结果是 running 的调用。
- **引入 `wait` 工具作为显式等待原语**。没有它，Claude 只能在「反复轮询」和「无话可说就结束回合」之间二选一。`wait` 由应用声明并应答，字段为 `type: wait_20261101`、`name: wait`、可选 `max_wait_seconds`（1–86400 秒）。API 只把值告诉 Claude，不强制执行，限流落在应用侧。
- **工具定义必须全程保留**。只要消息里还有 running/late result，请求里就必须带着 `wait` 工具的条目；把慢工具从 `tools` 里删掉会直接 400。这条约束是为了保护 prompt caching——中途改 `tools` 会让缓存失效。
- **是否异步由每次调用决定，而非工具定义**。这一点很关键：工具定义里没有任何「我是异步的」标记。应用可以选择「所有调用都回 running」「几秒未完成才回 running」或「由模型通过 `run_in_background` 输入自己决定」。
- **权限策略默认值有讲究**：agent toolset 与 custom tools 默认 `always_allow`，MCP toolset 默认 `always_ask`。即「自家工具信任、外部工具保守」——但这恰恰是自定义工具需要显式设策略的原因。

### 与前版/竞品的关键差异

| 维度 | 之前（同步工具调用） | 现在（async tools） |
|------|--------------------|--------------------|
| 一次调用的结果数 | 恰好 1 个 | 1 个 running + N 个 late + 1 个 final |
| 工具运行期间对话 | 阻塞 | 可继续调用其他工具、回复用户 |
| Claude「没事干」时 | 只能结束回合 | 调用 `wait` 等待，应用可挂起该调用 |
| 服务端状态 | — | 依然无状态；API 从 messages 推断调用状态 |
| 失败/放弃路径 | 无 | `end a call early`（提前终止调用） |
| 权限控制 | 自定义工具默认 `always_allow` | `auto`（服务端评估）/ `always_ask`（人工确认） |
| 代价 | — | 每次 late result 通常多一轮请求+响应；running/late result 会追加 input token |

### 架构/信息流图

```
用户                Claude               你的应用                外部系统
 |                    |                     |                      |
 |-- "跑一下测试" --> |                     |                      |
 |                    |-- tool_use(run_tests) -->                  |
 |                    |                     |-- 启动作业 ----------> |
 |                    |<-- tool_result(status=running, job_id) -- |
 |                    |                     |                      |
 |-- "顺便问个问题" -> |                     |                      |
 |                    |-- 回答用户 + tool_use(other) -->           |
 |                    |                     |                      |
 |                    |-- tool_use(wait) --> |                     |
 |                    |                     |  (挂起 wait，等结果)   |
 |                    |                     |<-------- 作业完成 ---- |
 |                    |<-- tool_result(wait 应答) + late result --  |
 |                    |                     |                      |
 |<-- "测试通过" ----- |                     |                      |
```

Managed Agents 版本里，中间那一列（应用）由 Anthropic 托管（`async_tools: {"type": "enabled"}`），你只负责事件流上的 `user.tool_confirmation` 等交互。

## 实用评估

### 什么场景值得用

- **Coding Agent**：本地测试跑 5 分钟时，用户想继续提问、让 Agent 总结代码、或者开下一个任务——异步语义让这些都能发生。
- **多工具并行**：文档明确指出同步模式下的一个隐蔽损失：慢工具会连它同时调用的快工具的结果一起拖住。异步后快工具先回，慢工具后补，端到端感知延迟显著下降。
- **外部作业系统**：返回 `job_id` 的场景天然适合 async——running 结果里带 job ID，后续工具可以拿它去取消、去查进度。
- **人工审批型 Agent**：`always_ask` + `user.tool_confirmation` 给出一条清晰的人机协作边界，尤其是 bash、部署、支付这类高风险工具。

### 什么场景不值得用

- **秒级工具**：文档自己写的——「对秒级返回的工具，普通结果更简单，因为晚发结果通常要多一次请求和一次响应」。
- **简单脚本/一次性批处理**：你要自己维护「哪些调用在跑、超时多长、状态存哪」的整套状态机，收益极低。
- **不想承受 token 膨胀的应用**：API 会给 running/late result 追加自己的文本（计入 input token），late result 会按输出每行追加 1–2 个 token；`wait` 工具还可能给 system prompt 加一段不计费但占上下文窗口的段落。
- **模型兼容性不明时**：可用性列表包含 Fable / Mythos / Opus / Sonnet / Haiku 5.x 系列（见文档），但具体到你的部署路径（Bedrock、自托管）行为可能不同——上线前务必读 `capabilities.async_tools.supported`。

### 迁移成本

从同步工具循环迁移到异步，实际工作量集中在客户端状态机，而不是 API 调用本身：

| 工作项 | 说明 | 大致工作量 |
|--------|------|-----------|
| 声明 `wait` 工具 | 加入首个请求的 `tools`，并在此后所有请求中保留 | 小 |
| 状态跟踪 | 维护 running calls、各自超时、结果缓存 | 中 |
| wait 应答逻辑 | 判断是否可挂起 wait（有没调用在跑、同消息里有没有别的工具调用） | 中 |
| 结果发送顺序 | 「两个结果之间必须有 Claude 的响应」；API 会合并连续 user 消息，不能用两条消息隔开两个结果 | 中（易踩坑） |
| 失败/清理 | 提前结束调用、丢弃终态后的输出、处理重复调用幂等 | 中 |
| 权限策略 | Managed Agents 场景下为 custom tools 设 `auto`/`always_ask`；先升级 `ant` CLI | 小 |

> TODO: 文档未给出 async 工具引入的额外延迟/成本量化数据，官方也未提供对比 benchmark。若需决策依据，建议自己在现有流水线上做 A/B：同一批长任务分别跑同步与异步，记录用户感知时延和 token 消耗。

## 对你的意义

这套能力对「Agent + UI」方向的意义，比表面看起来大。

第一，它把「等待」从隐式的 UI 问题变成了显式的协议原语。过去做 Agent UI，长任务只能靠前端自己造进度条、SSE hack、轮询 job 状态；现在协议层给了 `running` / `late result` / `wait` 三件套，前端可以直接映射成「任务在跑 → 有中间更新 → 完成」。这对你要做的 agent builder / visual workflow 是标准件级别的输入。

第二，权限策略的 `auto` 值得仔细研究。它的语义不是简单的白名单，而是「服务端结合工具、输入、历史调用和你的意图逐调用判定」，结果三态（allow / deny / 需确认），而且 deny **客户端无法覆盖**。文档里有一句值得所有人警惕：你在 `user.message` 里转达的不可信终端用户输入**也算作你的意图**，可能因此放行本该拒绝的调用。所以「哪些工具给 `always_ask`」不是拍脑袋，而是安全设计的一部分——凡是你不愿意让终端用户触发的操作，就该设 `always_ask`。

第三，MCP toolset 默认 `always_ask`、自定义工具默认 `always_allow`，这个默认值组合反映了一个判断：**外部来源的工具是威胁模型的一部分**。如果你在做 RAG 工具链或接入第三方 MCP server，这个默认值方向值得直接抄。

建议：**观望 + 小范围试点**。选一个你现有的、有慢工具的 pipeline（比如带测试执行的 coding agent），只把它迁到 async，观察一周的 state machine bug 和 token 变化；Managed Agents 的权限策略如果你们团队还没上托管版，可以先在自研循环里借鉴 `auto` 的三态设计思想，不必等 Anthropic 的实现。

## 关键代码/配置片段

以下代码结构均来自官方文档描述（字段名、取值以源材料为准），非逐字复制示例代码。

**1. 用 running 结果回应慢调用**（首结果立刻发）：

```python
# Claude 返回 tool_use 后，应用先回一个「还在跑」的结果
{
  "type": "tool_result",
  "tool_use_id": "toolu_xxx",
  "status": "running",
  "content": "Job started. job_id=job_42, still running."
}
```

要点：首结果要**短**，只说明还在跑并带上 job ID；不要把像终态的文字放进去，否则 Claude 可能误以为调用已结束。

**2. 声明 wait 工具**：

```json
{
  "type": "wait_20261101",
  "name": "wait",
  "max_wait_seconds": 300
}
```

`max_wait_seconds` 可选，范围 1–86400；API 只告知 Claude 不强制执行。

**3. 迟到结果 + wait 应答（同一消息内）**：

```python
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "toolu_wait", "content": "A result arrived."},
    {"type": "tool_result", "tool_use_id": "toolu_xxx", "content": "All 128 tests passed."}
  ]
}
```

wait 应答推荐的措辞（API 不校验，但影响 Claude 对状态的理解）：

| 消息内含 late result？ | 仍有调用在跑？ | 建议措辞 |
|----------------------|--------------|---------|
| 是（running 或 final） | — | `A result arrived.` |
| 否 | 是 | `No news. The wait ended after {seconds} seconds.` |
| 否 | 否 | `No call is running.` |

**4. Managed Agents 权限策略**：

```json
{
  "permission_policy": {"type": "auto"}
}
```

`auto` 的三态评估结果在事件流上可见：

```
{"type": "auto", "evaluated_permission": {"type": "allow"}}
{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}
{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}
```

`reason_code` 用于客户端分支和审计，不要展示给终端用户。

**5. 风险提示（文档原话要点）**：调用运行期间 Claude 可能在你确认之前调用部署/支付这类高危工具，**审批检查必须在你的代码里强制执行**；late result 属于不可信工具输出，按不可信内容处理。

---
[← Back to Deep Dives](./README.md)
