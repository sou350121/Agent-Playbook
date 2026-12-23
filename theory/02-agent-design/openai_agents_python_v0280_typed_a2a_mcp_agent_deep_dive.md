---
auto_generated: true
generated_at: "2026-12-23T08:01:47Z"
source_url: "https://github.com/openai/openai-agents-python/releases/tag/v0.28.0"
signal_type: "significant_update"
---
# OpenAI Agents SDK v0.28.0：A2A 客户端、MCP 会话续期与按 agent 审批进主线 (openai-agents-python v0.28.0: Optional Typed A2A Client, MCP Session Renewal and Per-Agent Approval)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-23
>
> **项目/工具**: openai-agents-python (OpenAI Agents SDK)
> **链接**: https://github.com/openai/openai-agents-python/releases/tag/v0.28.0
> **核心定位**: 把「跨厂商 agent 互通 (A2A)」「长连接 MCP 掉线自愈」「按 agent 粒度的本地工具审批」三件生产环境刚需，一次性收进 SDK 主线。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Agents SDK 从一个「编排自家 agent 的库」，补上 A2A 客户端后正式转成「能对外说话、也能被别人调用」的节点。
- **現在值得用嗎**：看場景 — 如果你的 agent 已经跨进程/跨厂商调用，值得；单机单 agent 项目，这次更新基本与你无关。
- **適合場景**：多 agent 跨进程编排（买方/卖方式 agent 互调）、长期运行且频繁遇到 MCP session 超时的服务、多子 agent 共享本地 MCP 工具但需要不同审批策略的系统。
- **不適合場景**：只跑单 agent + 本地工具的脚本、需要强事务/幂等保证的金融级调用（见下文「消息 ID 不等于幂等」）。
- **與 v0.27.0 核心差異**：新增可选 typed A2A 客户端（`openai-agents[a2a]` extra）、MCP Streamable HTTP 过期会话 opt-in 续期、MCP 本地工具按 agent 审批。

---

## 是什么 / 解决什么问题

OpenAI Agents SDK 从 v0.26 起就在做「长跑 agent 的可恢复性」——checkpoint、跨 worker 恢复中断会话、待审批状态持久化。v0.28.0（2026-12-18 发布）沿着同一条线往下补了三个洞，每一个都对应一类真实的线上故障。

**第一个洞是「agent 只能被自己调」。** 之前 SDK 里的 handoff 是进程内的，一个 OpenAI agent 想调用别的框架（LangGraph、Google ADK、甚至 Java/Go 写的）的 agent，只能自己卷一层 HTTP。v0.28.0 引入了 **可选 typed A2A 客户端**（PR #6725），装 `openai-agents[a2a]` 后可以发文本或官方 `Part` 对象，收到的是 typed `Message` 或 `Task` —— 而不是一段要自己 parse 的 JSON。

**第二个洞是 MCP 的 Streamable HTTP 会话会过期。** MCP 的 streamable HTTP 传输有 session 生命周期，长时间空闲后 session id 失效，下一次 `tools/list` 或 `tools/call` 直接报错。v0.28.0 加了 **opt-in 的过期会话续期**（PR #6658）：不是默认开启，而是显式打开后自动重建会话，并且重放前要求「唯一 tool definition」（PR #6676）。

**第三个洞是审批粒度。** MCP 的本地工具（local MCP tool calls）之前是全局策略。v0.28.0 支持 **per-agent approval**（PR #6660）：同一个 MCP server 暴露的 shell / patch 类工具，可以让 A agent 自动放行、B agent 必须人工确认。配套的还有一批安全修补：prefetched 工具也要走审批规则（#6678）、hosted 工具的配置不再落进已保存的审批记录（#6634）、resume 时重新检查 shell/patch 工具（#6692）。

## 技术架构拆解

### 核心设计决策

- **A2A 不做成默认依赖，做成 extra。** `pip install openai-agents[a2a]`，主包不引 A2A 协议类型。理由：绝大多数单 agent 用户不需要它，协议类型跟进 A2A 规范演进会拖慢主包节奏。
- **客户端用官方 A2A SDK 的协议类型 + 轻量自研 HTTP 实现。** PR #6725 明确写了这是在 #6666 的方案上做取舍——用官方协议的 typed 对象保证兼容，但不引入官方 SDK 的完整运行时。这和同仓库的 executor PR #6670 共用同一个 extra 和 lock。
- **不自动重试。** 这是最关键的一条。PR 原文：「A lost reply can leave a remote action complete. The client exposes `A2AError.reason` and `outcome_unknown` and **never retries automatically**.」——发出去但没收到的请求，远端可能已经执行完了。SDK 把「结果不确定」显式暴露给应用层，由应用用 `GetTask` 去对账，而不是替你做幂等假设。
- **一个操作一个 deadline。** 客户端会把单次操作的 deadline 贯穿 card 拉取 + RPC 调用，避免「先卡在 discovery，再卡在 RPC」的双重超时。
- **card 凭证与 RPC 凭证分离。** 拉 Agent Card（发现阶段）和真正发 RPC 用不同的凭证，降低把 RPC 凭证泄露给不该看到的 endpoint 的风险。
- **强制请求 A2A 1.0。** PR 描述说 获取 Agent Card 时显式请求 A2A 1.0，包括 discovery 阶段，并对 Java / JS / Go / Python 四个官方 SDK 做了互操作验证（Python SDK 1.4.0 和 1.4.1 都测了）。

### 与前版/竞品的关键差异

| 维度 | v0.27.0 / 传统做法 | v0.28.0 |
|------|------------------|---------|
| 跨框架 agent 调用 | 自己写 HTTP，自己 parse JSON | 可选 typed A2A 客户端，返回 typed `Message` / `Task` |
| 协议版本 | 不固定，容易撞版本 | 显式请求 A2A 1.0，含 discovery 阶段 |
| MCP session 过期 | 手工重建 session | opt-in 自动续期（重放前校验 tool definition 唯一） |
| MCP 工具审批 | 全局策略 | 按 agent 审批（per-agent approval） |
| prefetched 工具 | 可能绕过审批 | 审批规则同样适用（#6678） |
| 请求失败 | 常见做法是重试 | 显式不重试，暴露 `outcome_unknown`，由应用对账 |
| 流式运行中的失败归因 | 混在一起 | 流式 run 里可区分 model 失败与 guardrail 失败（#6727） |
| trace 后处理 | 不可观测 | 集成可 inspect / remove trace processors（#6688） |

### 架构/信息流图

```
                     ┌─────────────────────────────┐
                     │  Application (你的业务逻辑)   │
                     └───────────┬─────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
   ┌────▼─────┐          ┌───────▼────────┐        ┌──────▼──────┐
   │ Runner    │          │ A2A Client      │        │ MCP Client  │
   │ (本地编排) │          │ (可选 extra)     │        │ (本地/远端)  │
   └────┬─────┘          └───────┬────────┘        └──────┬──────┘
        │                        │                        │
        │ handoff                │ Agent Card (A2A 1.0)    │ tools/list
        │                        │ + RPC (凭证分离)         │ tools/call
        │                        │                        │
   ┌────▼─────┐          ┌───────▼────────┐        ┌──────▼──────┐
   │ 子 agent  │          │ 远端 agent      │        │ MCP Server  │
   │          │          │ (Java/Go/JS/Py)│        │ (streamable │
   └──────────┘          └────────────────┘        │  HTTP)      │
                                                   └──────┬──────┘
                                                          │
                                            ┌─────────────▼─────────────┐
                                            │ session 过期 → opt-in 续期 │
                                            │ 重放前校验 tool 定义唯一    │
                                            │ per-agent 审批闸门         │
                                            └───────────────────────────┘

  失败语义：A2AError.reason + outcome_unknown ⟶ 应用层 GetTask 对账（SDK 不自动重试）
```

## 实用评估

### 什么场景值得用

- **多 agent 跨进程编排**：买方/卖方式的 agent 互调（PR 里的 `examples/a2a/client/` 就是 buyer + stock desk 两个独立进程，各装各自 SDK）。如果你的系统里有「一个 agent 负责决策、另一个负责执行」的边界，且两个边界不同团队/不同语言维护，A2A 客户端省掉协议对接。
- **长期运行的 MCP 服务**：session 过期是必然事件不是异常。opt-in 续期 + 重放前 tool definition 唯一性校验，比自己写重连逻辑安全（至少它堵住了「session 重建后工具列表变了还继续执行」这个坑）。
- **多子 agent 共享本地 MCP 工具**：按 agent 审批是这一版最「工程成熟」的信号——说明 SDK 假设你会并行跑多个 agent，而不是一个万能 agent。

### 什么场景不值得用

- **单 agent + 本地工具**：v0.28.0 的六个 feature 里，五个你用不到。升级的必要性只剩 bug fix（但 bug fix 里有几条安全相关，见下）。
- **需要强幂等保证的调用**：PR 明确「A message ID alone cannot guarantee idempotency」。如果你把 A2A 用在会扣款/下单/写库的场景，必须自己实现 idempotency key + 对账，SDK 只帮你把问题标出来，不帮你解决。
- **对 A2A 1.0 生态的成熟度有疑虑**：PR 作者自己标注这是「draft implementation for design discussion」，虽然已经合并，但设计共识是围绕 #6666 / #6670 三个 PR 拼出来的，后续 API 可能仍有调整。待验证：v1.0.0-alpha 系列会怎么收敛这块。
- **Python 3.9 及以下**：PR 的测试矩阵是 3.10 和 3.13。

### 迁移成本

- **pip 层面**：`pip install "openai-agents[a2a]"`。不加 extra 的现有代码零改动。
- **MCP 续期**：opt-in，默认行为不变，老代码不受影响（但也就拿不到自愈）。
- **审批改动**：如果你之前依赖全局审批策略，需要检查 per-agent 审批规则是否会与现有配置冲突；特别是 prefetched 工具现在也受审批约束（#6678），可能出现「原来能跑现在要审批」的情况。
- **升级必看的 bug fix**（即使不用新 feature）：
  - `approvals: recheck shell and patch tools when resuming a run`（#6692）—— resume 路径上的审批绕过，属于安全修补；
  - `honor tool data redaction on validation errors`（#6675）、`logging: keep redaction enabled for unrecognized settings`（#6633）—— 日志脱敏的旁路；
  - `codex: keep host credentials out of explicit tool environments`（#6685）、`realtime: redact session context on malformed WebSocket frames`（#6684）—— 凭证泄漏面。
  - 工作量：直接升 patch/minor，预计半天到一天做回归。

## 对你的意义

对 Agent-Playbook 的读者来说，这版更新的价值不在「又一个 A2A 客户端」，而在 **SDK 开始显式承认分布式 agent 的失败语义**。

`outcome_unknown` + 「never retries automatically」这个设计选择，和过去两年大家在 prompt 层反复强调的「让模型知道它不知道」是同构的——只是这次上升到了传输层。如果你在做 Agent + UI 方向，这意味着 UI 需要新增一个状态：**「已发送，结果未知」**。不是 success 也不是 error，而是一个需要用户去确认/对账的中间态。这个状态在设计 RAG / workflow 的聊天界面时很容易丢掉。

具体建议：
- **立即做**：把 SDK 升到 v0.28.0，至少拿那几条脱敏/审批的 bug fix（#6692 / #6675 / #6633 / #6685）。
- **观望**：A2A 客户端先不接。等 executor（#6670）和 client 的 API 在 v1.0.0-alpha 里收敛一轮，再看示例和实际互操作案例。
- **现在就想清楚**：如果你的 agent 系统将来会跨进程，`outcome_unknown` 这个状态要提前进你的 UI 状态机。事后补是设计债。

## 关键代码/配置片段

安装（PR #6725 原文）：

```bash
pip install "openai-agents[a2a]"
```

> TODO: A2A 客户端的 Python API 具体签名（client 构造参数、`send_message` / `get_task` 方法名）在 release notes 与 PR 描述中未给出完整代码示例，需查 `src/agents/extensions/a2a/__init__.py` 或官方文档后补。本文不编造签名。

A2A 客户端的关键行为约束（PR #6725 原文摘录）：

```
- Applications control conversation IDs, follow-up input, polling and cancellation.
- The client validates the configured endpoint and reply IDs,
  separates card and RPC credentials, and applies one deadline across each operation.
- The client exposes A2AError.reason and outcome_unknown and never retries automatically.
- A message ID alone cannot guarantee idempotency.
```

本次 release 的 Features 完整清单（v0.28.0 release notes，2026-12-18）：

```
- add an optional typed A2A client for Python agents (#6725)
- add optional speech synthesis limits to VoicePipeline (#6730)
- identify model and guardrail failures in streamed runs (#6727)
- let integrations inspect and remove trace processors (#6688)
- mcp: add opt-in renewal for expired Streamable HTTP sessions (#6658)
- mcp: support per-agent approval for local MCP tool calls (#6660)
```

---
[← Back to Deep Dives](./README.md)

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | MCP 的投入从「接得上」转向「长连接自愈 + 按 agent 审批」，是协议进入生产期的特征；同一版本里 MCP 相关变更数量（6 条 feature/fix）显著高于其他子系统。 |
