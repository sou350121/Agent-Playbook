---
auto_generated: true
generated_at: "2026-12-16T06:46:20Z"
source_url: "https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.2"
signal_type: "significant_update"
---
# OpenAI Agents SDK v1.0.0-alpha.2 → alpha.6：跨 Worker 恢复待审批会话，v1 在「状态、安全、默认值」三条线上同时转向 (OpenAI Agents SDK v1.0.0-alpha.2–alpha.6: Resumable Sessions, Approval Recovery, and the Defaults That Bite)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-16
>
> **项目/工具**: OpenAI Agents SDK for Python（v1 预览线，包名 `openai_agents`）
> **链接**: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.2
> **核心定位**: 把"长跑 agent 中途挂掉 / 换机器"从「重跑整轮」变成「读检查点续跑」，代价是持久化格式不兼容——必须先升读端，再升写端

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：v1 预览线 4 周内从 alpha.2 推到 alpha.7，主线是把会话状态（含**待人工审批的工具调用**）做成可跨 worker 迁移的检查点，并补上工具执行钩子、文本脱敏、逐 agent 模型 provider。
- **現在值得用嗎**：**生产不要用**——这是 GitHub-only 的 alpha 轮子，不发布 PyPI；但如果你的团队在做「agent 需要人审批才能继续」或「多 worker 跑长任务」这类架构，**现在就该读 release notes 抄设计**。
- **適合場景**：需要 human-in-the-loop 的自动化流水线（审批后可能隔几小时才决定）、多副本部署的常驻 agent、要在自己的沙箱/executor 里跑 codex 式命令的团队
- **不適合場景**：依赖稳定 API 的线上服务、必须走 PyPI 的 CI、用 Windows 或 Alpine/musl 的构建环境（部分 alpha 不提供对应 wheel）
- **與 v0（0.26/0.27）核心差異**：v0 是同一进程里的 Python agent loop，v1 是把 Codex 的 Rust 运行时塞进 wheel，agent loop 换成原生引擎，会话状态变成显式可序列化的快照——**代价是快照格式每次 alpha 都可能改，且旧版读不了新快照**

## 是什么 / 解决什么问题

`openai-agents-python` 的 v1 线不是 v0 的增量升级，是**换引擎**。v1.0.0-alpha.1（11-20）把 Codex Core 通过 PyO3 嵌进 wheel，让 Python 进程直接跑 Codex 的 agent loop；alpha.3（12-02）进一步把 `from openai_agents import Agent, Runner` 默认指向 Codex，旧行为被挪到 `openai_agents.classic`。

在这个背景下，**alpha.2（11-23）的那句 "Upgrade checkpoint readers before writers" 是整个 v1 线的标志性句子**：release notes 原文写着「Alpha.2 reads alpha.1 `RunState` schema 1.22 and always writes schema 1.24, even with redaction disabled. Alpha.1 cannot read new snapshots.」，以及「Protected `ResumableSession` checkpoints use version 2」。

它解决的痛点很具体——**长任务 agent 的「半路状态」过去无处安放**：

1. agent 发起一个需要人工批准的命令 → 进程被重启 / 换了个副本 → 审批决策丢失，只能从头跑；
2. 会话历史和待审批项分散在两个存储里 → 一个写入成功、另一个失败，状态就对不上；
3. 多 worker 共享一个会话库时，没有版本化快照，滚动升级就是踩雷。

alpha.2 的答案是 `ResumableSession`：**把对话历史和待审批项存在同一个快照里**，配合「原子条件写入」的 `ResumableSessionStore` 或官方给的 `RedisSessionStore`，worker 挂掉后换一台机器 `resume` 即可继续，包括恢复 **Codex 原生命令/编辑审批**（`exec_command` 或 `apply_patch`，单条挂起、单个本地环境）。

后续几个 alpha 把这条线补完：alpha.5 允许「worker 重启后恢复挂起的本地工具审批」并新增按需会话压缩；alpha.6 做了破坏性默认值调整（突破 10 次模型调用上限）并引入服务端会话历史。

## 技术架构拆解

### 核心设计决策

- **会话 = 单一快照，而不是两张表**：`ResumableSession` 同时持久化 conversation history 与 pending approvals。官方明确约束：**检查点存储要保护、每个会话只能有一个 writer**（用原子条件写实现互斥）。
- **恢复需要「重建环境」而不是「恢复内存」**：在替换 worker 上，调用顺序是固定仪式：

  ```
  session = await ResumableSession.resume(store, session_id)
  state   = await session.load_state(agent)
  # 用对应的 model provider / 工具声明 / 授权策略 / hooks / redactor 重建 config
  # 通过 RunState 批准或拒绝原来的中断点
  await Runner.run(agent, state, session=session, run_config=config)
  ```

  alpha.2 特别指出：用 `CodexProvider` 来恢复挂起的原生 Codex 审批。
- **原生恢复有苛刻前提**：只支持「一个挂起的直接 `exec_command` 或 `apply_patch` 审批 + 一个本地环境」；**必须恢复同一个 workspace 路径、权限和所需 hooks**；受影响文件必须与保存状态一致；**缺少必需的 SDK 工具或 hooks 时，审批保持挂起**。
- **恢复 ≠ 回滚外部副作用**：原文警告「After failure or worker loss, inspect the checkpoint and workspace. Reconcile partial edits and other external effects before retrying. Recovery cannot restart terminated commands or recover alpha.1 approvals that ended the model call.」——**恢复的是对话，不是世界**。
- **工具执行钩子在审批前后各插一刀**：`RunConfig.tool_execution` 里的 `ToolExecutionConfig`，`prepare_tool_input` 在审批**之前**改参数，`prepare_tool_output` 在执行**之后**改结果；`prepare_tool_declaration` 可以改写或**隐藏**函数声明，Runner 会在执行前（含审批后）**再次校验**。注意边界：**Responses 托管的 hosted tools 不走这些回调**。
- **脱敏是 opt-in 且覆盖面有洞**：`RunConfig.redact_text` 接受你自己的同步回调，作用于发给模型的文本、SDK 工具、回复、流式输出和持久化状态；但原文明确「Binary media and native Codex operations remain outside its protection.」
- **内嵌 Codex Core 打了补丁**：`rust-v0.166.0` 的构建包含一个 patch——**任何同步 `PreToolUse` handler 失败或超时时，阻止原生 dispatch**；审批通过后新 worker 跑 `on_tool_start` 但**复用已批准的输入，不再重跑 `prepare_tool_input`**。
- **取消有一个 250ms 宽限**：manager run 被取消时，活跃的 `Agent.as_tool()` 调用有最多 250 ms 清理，**重复取消不会重置该截止时间**；超时的工具可能继续跑并产生副作用。
- **默认值变得保守，然后又被放开（alpha.5 → alpha.6）**：alpha.5 把每次 run 的模型调用上限默认设为 10；alpha.6 改为**无默认上限**（`max_turns=None`），classic 仍是 10。官方给的迁移动作是显式 `await agent.run(prompt, max_turns=10)`，并提示 handoff 共享这个额度、每次模型调用只计一次、「The limit excludes native child agents and resets on the next turn」。

### 与前版/竞品的关键差异

| 维度 | v0（0.26.x / 0.27.0） | v1 预览线（alpha.2–alpha.6） |
|------|------------|------------|
| 运行时 | 纯 Python agent loop | 内嵌编译后的 Codex 运行时（PyO3，无需 Rust 工具链） |
| 发行渠道 | PyPI `openai-agents` | GitHub Releases wheel（4 个平台），非 PyPI |
| 会话状态 | Session 抽象 + RunState | `ResumableSession` 快照，含 pending approvals，带显式版本号 |
| 跨 worker 恢复 | 无（Alpha.1 的审批直接结束模型调用、无法恢复） | alpha.2 起支持；需重建 path/权限/hooks 且文件需一致 |
| 快照兼容性 | — | **只前向**：alpha.2 写 schema 1.24，alpha.1 读不了；alpha.5 拒读需要 blocking hooks（settings version 11/12/13）的快照 |
| 工具调用上限 | v0 默认 10 turns（`max_turns`） | alpha.5 默认 10 → **alpha.6 默认无上限**（`max_turns=None`） |
| 工具结果上限（alpha.6） | — | `code_mode_max_output_tokens` 默认 10,000 tokens；`tool_output_token_limit` 视模型/配置 |
| 文本脱敏 | — | `RunConfig.redact_text` 回调；对二进制媒体与原生 Codex 操作**无效** |
| 遥测 | 默认 SDK tracing（会带出敏感 payload） | `trace_include_sensitive_data=False`、``tracing={"operation_detail": "metadata"}` 或 `"content"``、可选 OpenTelemetry processor |

### 架构/信息流图（alpha.2 起）

```
  Worker A                                              Worker B (replacement)
  ┌──────────────────────────────┐                     ┌──────────────────────────────┐
  │ Agent.run() (Codex harness)  │                     │ 1. resume(store, session_id) │
  │   ├─ prepare_tool_input      │                     │ 2. load_state(agent)         │
  │   ├─ approval required  ────┐│                     │ 3. rebuild config:           │
  │   └─ exec_command / apply_patch                      │     provider / 工具声明 /   │
  │                            ││                     │     授权策略 / hooks /       │
  │ ResumableSession snapshot  ││                     │     redactor                 │
  │  (history + pending approval)├──► ResumableSessionStore ◄── 4. 批准/拒绝 via RunState
  │  快照版本: ResumableSession v2│   (原子条件写 / Redis)       5. Runner.run(agent, state,…)
  └──────────────────────────────┘                     │ 6. on_tool_start → 复用已批准 │
          ▲                                            │    输入(不再跑 prepare_tool_input)
          │ 崩溃/被驱逐                                 └──────────────────────────────┘
     ⚠ 恢复前必须：核对 checkpoint 与 workspace、对账部分编辑与外部副作用、重启已终止的命令不可能
```

## 实用评估

### 什么场景值得用

- **审批要等很久的自动化流水线**：一个 agent 要改生产配置，等人点批准；人可能在 6 小时后、在另一个副本上点。alpha.2 的 `ResumableSession` 正是为这个设计，官方给了 Redis 实现。
- **多副本部署的常驻 agent**：滚动发布时旧 worker 被驱逐，新 worker `resume` 同一 `session_id` 继续——比「整轮重跑」省 token，也比「等用户重新提问」体验好。
- **要在自己的 executor 里跑命令的团队**：alpha.5 的 `inherit_env="all"` 让沙箱命令能读到 `DOCKER_HOST` 这类 executor 级变量（默认 `"core"` 仍受限），对远程 executor 场景是必须项。
- **强审计需求**：`tracing={"operation_detail": "metadata"}` + `trace_include_sensitive_data=False`，可以在保留 span 结构的同时不把文件内容送进 trace。

### 什么场景不值得用

- **任何线上生产**：alpha 版本，PyPI 上 `pip install openai-agents` 拿到的是 **v0**，v1 必须用 GitHub release 的 wheel 并且**装进独立 venv**（两者包名都是 `openai-agents`）。
- **要求快照/备份可回滚**：官方原文「Before you roll back, check the snapshot version」——alpha.5 **拒绝** 读需要 blocking hooks（settings version 11）、显式 Codex home（12）或二者（13）的快照，而且「Even if alpha.5 can open a session, saving it again can discard cache, handoff, and tool output settings.」回滚等于丢配置。
- **依赖 hosted tools 做安全拦截**：`prepare_tool_input/output` 对 Responses 托管的 hosted tools **不生效**；`redact_text` 也**不覆盖**原生 Codex 操作和二进制媒体。
- **安全要求「取消后一定暂停副作用」**：`Agent.as_tool()` 取消只有 250ms 宽限，超时工具**可能继续执行**。
- **CI/构建环境受限**：alpha.3+ 要求 glibc 2.28+；alpha.6 明确「有 3 个平台 wheel 与 SHA256SUMS」，早先的 alpha 不提供所有平台；Linux 必须用官方 wheel（含 Codex runtime），不能用源构建省事。

### 迁移成本

从 v0 迁到 v1，官方给了两套文档（`MIGRATION.md#update-existing-imports`、`docs/models/codex.md`），实际改动量取决于你用了多少 v0 特性：

| 你用了什么 | v0 → v1 要做什么 |
|------|------|
| `from agents import Agent, Runner` | 改为 `from openai_agents import Agent, Runner`（alpha.3 起根导入**一律走 Codex**）；legacy 用 `openai_agents.classic` |
| `RealtimeRunner` | 弃用，改 `agent.start()` |
| 对话历史 | 想保留可 `await storage.import_classic(session_id, agent=agent)` 一次性导入（**先备份 DB、先停 Classic writer**）；只拷 user/assistant 文本，工具调用/媒体/特权消息会报 `unsupported_classic_history` |
| 迁移配置默认值的差异（alpha.5/alpha.6） | 显式写 `max_turns`；显式写 `instructions_mode="codex"` 才**追加**指令（alpha.4 起默认是**替换** Codex 基础 prompt）；alpha.6 起 `Agent(guardian=True)` 会**连只读 MCP 工具也审**，需用 `mcp_tools(..., guardian={"lookup": False})` 豁免 |
| 回滚预案 | 存好快照版本号；记住 alpha.5 会丢 `prompt_cache_key` 等设置；恢复备份前先查有没有后续 turn |

一个务实的路径：**先在独立 venv 里做 spike，只跑 `ResumableSession` 的崩溃恢复路径**，确认「重启 worker → 恢复 pending approval → 继续跑」在你自己的存储上成立，再考虑把主链路切过去。

## 对你的意义

对我们目前的系统（确定性脚本编排 + LLM 生成、每个 job 独立跑完即结束、没有跨进程的会话状态）来说，**v1 的诱惑不在 SDK 本身，而在它承认了一件事：agent 的难点是「状态把哪份、谁写、怎么读」**。我们现在的 job 是「失败重跑」，因为没有可恢复的中间状态——这在小 job 上没问题（重跑成本低），在长 job（比如 14:00–14:45 那种带多轮 LLM 调用的）上就要看。

结论建议：**观望，但现在抄设计**。三条可以立刻借的：

1. **快照要带版本号，并且只前向兼容**——这跟我们 `memory/*.json` 没有 schema 版本、字段靠约定是同一个问题；哪天某个字段从 list 改成 dict，旧脚本读到就是静默错。
2. **「恢复 = 重建环境」而不是「恢复内存」**——我们如果将来做间歇性 job 的断点续跑，不能只存数据，要把「用哪个配置、哪个工具、哪个授权」一起存。
3. **默认值必须写出来**——alpha.5 默认 10、alpha.6 默认不限，这类「默认值变动」是最容易在生产上翻车的地方；我们的 `active-config.json` 里凡是「省略即默认」的键，都应该显式化。

不做的事：不要为之建迁移计划。v1 还在 alpha，且不发布 PyPI。

## 关键代码/配置片段

恢复一个跨 worker 的待审批会话（alpha.2 release notes 原文步骤的代码化）：

```python
# Worker B: resume a session that paused for approval (ResumableSession v2)
session = await ResumableSession.resume(store, session_id)
state = await session.load_state(agent)

# Recreate config with the SAME model provider, tool declarations,
# authorization policy, hooks, and redactor.
# For pending native Codex approvals, use CodexProvider.
config = RunConfig(model_provider=CodexProvider(), hooks=hooks, redactor=redactor)

# Approve or reject via RunState, then continue
result = await Runner.run(agent, state, session=session, run_config=config)
```

工具输入/输出的钩子（alpha.2 新增 `RunConfig.tool_execution`）：

```python
from openai_agents import agent  # ToolExecutionConfig lives under RunConfig.tool_execution

run_config = RunConfig(
    tool_execution=ToolExecutionConfig(
        prepare_tool_input=...,   # runs BEFORE approval and execution (experimental)
        prepare_tool_output=...,  # runs AFTER execution (experimental)
        prepare_tool_declaration=...,  # can change or WITHHOLD a function declaration
    ),
    redact_text=my_sync_redactor,  # opted-in; not applied to binary media / native Codex ops
    tracing={"operation_detail": "metadata"},
    trace_include_sensitive_data=False,
)
```

> TODO: `ToolExecutionConfig` 的完整构造签名与 `prepare_tool_input` 的形参（alpha.2 notes 只说「modifies arguments before approval and execution」，未给函数签名）需在 v1.0.0-alpha.2 的 `docs/` 或源码核对；上面只按 notes 的字段名写。

alpha.5 → alpha.6 的默认值回归（原文）：

```python
# alpha.5: run defaulted to 10 model calls
# alpha.6: max_turns=None by default — tool/handoff loops can run forever
await agent.run(prompt, max_turns=10)      # 显式恢复 alpha.5 的上限
# handoff 共享这个额度；native child agents 不计入；下一 turn 重置
```

服务端会话历史（alpha.6，注意默认关）：

```python
agent = Agent(model=model, tool_mode="direct", subagents=False)
first = await agent.run("Remember Seattle.", store_response=True)
second = await agent.run(
    "Which city did I name?",
    previous_response_id=first.usage.responses[-1].response_id,
)
```

> 原文限制：服务端历史**排除** handoffs、Guardian、model input filters、output guardrails、结构化输出；只能用 direct function tools；`auto_compact_token_limit` 必须留空。

---
[← Back to Deep Dives](./README.md)
