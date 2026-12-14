---
auto_generated: true
generated_at: "2026-12-14T09:00:29Z"
source_url: "https://github.com/cloudflare/agents/releases/tag/agents%400.35.0"
signal_type: "significant_update"
---
# cloudflare/agents 0.35.0：ThinkHarness + Code Mode，harness 正在收敛 (cloudflare/agents 0.35.0: ThinkHarness, Code Mode and the Converging Harness)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-14
>
> **项目/工具**: cloudflare/agents
> **链接**: https://github.com/cloudflare/agents/releases/tag/agents%400.35.0
> **核心定位**: Cloudflare 的 Agent 运行时；0.35.0 把 `AiSdkHarness` 移除、由 `ThinkHarness` 接棒，并顺手把 Code Mode、OTel tracing、多实例 Tasks/Sessions 一次推上台面

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一个跑在 Workers 上的 durable agent 框架，这一版把"多个 harness 各玩各的"收敛成共享 durable chat engine + 统一 ThinkHarness
- **現在值得用嗎**：看場景——你在 Cloudflare Workers 上做长时程 agent，值得；只是写个聊天框，没必要
- **適合場景**：Durable 长跑 agent、多 tab 实时协作的 chat UI、需要 browser automation 的 agent
- **不適合場景**：单机一次性脚本、不想被 Workers 绑定（存储迁移是单向的）
- **與前版核心差異**：`AiSdkHarness` 被删除，`ThinkHarness`（experimental）+ Code Mode 取代；SQLite 单行上限 2MB → 8MB

## 是什么 / 解决什么问题

先说清楚这一版的性格：它不是"加功能"，是**做减法 + 收敛**。

`@cloudflare/ai-chat` 和 `@cloudflare/think` 之前各自踩自己的 durable chat 引擎，harness 层也有 `AiSdkHarness` 这种半独立的存在。0.35.0 把两者挪到**同一个共享引擎**上，同时用 `ThinkHarness`（`agents/harness/think`）把 `AiSdkHarness` 彻底移除——`#3112` 做删除，`#3295` 让它和 Think 跑同一套 turn 引擎。

第二个主线是 **Code Mode**：新入口 `agents/harness/think/extensions` 给出 `codemode()`、`CodemodeSandbox`、`sandboxExecutor()`。模型不再一次性拿到几十个 tool 定义，而是拿到**一个 code tool**，用脚本去调你其它工具，每一次调用被记成一个 step（`#3294`）。

第三个主线是**可观测性**：`piTracing()`（`agents/observability/pi`）把 Pi harness 的 run、model request、tool call 导出成 OpenTelemetry GenAI span，送到 otlp binding（`#3619`）。

说白了，0.35.0 在回答一个问题：**当 agent 框架从"能跑"走向"能跑很久、能观测、能恢复"，harness 该长成什么样？**

## 技术架构拆解

### 核心设计决策

- **一个 code tool 取代 N 个 tool schema** — Code Mode 的核心不是"让模型写代码很酷"，是把 tool 调用变成可记录、可沙箱化的 step。`CodemodeSandbox` + `sandboxExecutor()` 是配套的执行边界。
- **统一 turn 引擎** — ThinkHarness 与 Think 共用引擎，意味着 harness 不再是"外挂适配层"，而是同一台机器的另一个入口。
- **存储层扩容换延迟** — 单行 SQLite 从 2MB 提到 8MB，但 event-log replay、Sessions search、`getAgentToolChunks()` 都改成**每页 16 MiB 的分页读取**。代价是 API 变成"传上次的 `afterSequence` 直到返回空"。
- **恢复语义写死** — reset 打断的工作 5 秒内恢复（原 30 秒），即使 alarm 丢了也能恢复；失败 job 不再无限重试，而是走到 `onJobError()`（`#3023`）。
- **安全收紧而非放松** — MCP client 对每一个发出的请求（消息、SSE、OAuth discovery、token、redirect）都做 URL 校验，封掉带内嵌凭据、`.internal`、CGNAT、保留/组播段、IPv4-mapped / NAT64 / 6to4 私有 IPv6；localhost 和 loopback 仍可用（`#3110`）。

### 与前版/竞品的关键差异

| 维度 | 0.34 及之前 | 0.35.0 |
|------|------------|--------|
| Harness | `AiSdkHarness` | `ThinkHarness`（experimental），AiSdkHarness 移除 |
| Tool 暴露方式 | 直接给 tool schema | Code Mode：单一 code tool + step 记录 |
| SQLite 单行上限 | 2 MB | 8 MB（`ROW_MAX_BYTES` / `enforceRowSizeLimit` 移除，改用 `ROW_VALUE_BYTES`） |
| 长历史冷读 | 50k 消息读 260k–390k 行 | 约 40k 行（`#3056`） |
| Reset 后恢复 | ~30 秒，alarm 丢了可能不恢复 | ≤5 秒，alarm 丢失也能恢复 |
| OTel | 无（Pi harness） | `piTracing()` 导出 GenAI span |
| 握手等待 | 4 秒 | 15 秒（`useAgent` / `AgentClient`），首连重试 jitter 1–5 秒 |

### 架构/信息流图

```
用户 / tab
   │  useAgent (握手 ≤15s, jitter 1–5s)
   ▼
AIChatAgent ──→ Think / ThinkHarness
                    │  (共享 durable chat engine)
                    ├─→ extensions: codemode()
                    │      └─ CodemodeSandbox ← sandboxExecutor()
                    │              └─ 调其它 tool，每次记 1 step
                    ├─→ tracing option / piTracing()
                    │      └─ OTel GenAI span → otlp binding
                    └─→ SQLite（单行 ≤8MB，分页 16MiB）
                           └─ reset 后 ≤5s 恢复
```

## 实用评估

### 什么场景值得用

- **长会话 chat agent**：50k 消息冷读从几十万行降到 ~4 万行，这个量级的差距在前端体感上是能感知的。
- **tool 数量爆炸的 agent**：Code Mode 的单一 code tool 是把"几十个 schema 塞进 context"换成"一段脚本 + step 记录"，在 tool 多、调用链长的场景里更省也更可审计。
- **需要可观测性的生产 agent**：`piTracing()` 直接把 GenAI span 送 otlp binding，不用自己埋点。
- **多 tab 协作的实时 UI**：新加的握手规则——连接时最多回放 10,000 条已完成 run 的 chunk（握手之后发），长 run 不再卡死握手（`#3548`、`#3955`、`#3960`）。

### 什么场景不值得用

- **不想被 Workers 绑定**：整个 durable 语义（SQLite 存储、alarm、reset 恢复）都是 Workers 的平台能力，迁出去等于重写。
- **还停留在 0.34 且依赖 `AiSdkHarness`**：它被删了。要跟着升级就得换成 `ThinkHarness`，而且 ThinkHarness 标注为 **experimental**。
- **担心回滚**：release notes 明确写了——上一版的 agent 会在首次启动时**原地迁移存储**，迁移后**不支持回滚**。这是硬约束。
- **依赖 `@cloudflare/shell`**：包已从仓库移除，最后的 npm 版本 0.5.0 仍已发布但 deprecated，官方指向 `@cloudflare/computer`。

### 迁移成本

- `agents`、`@cloudflare/ai-chat`、`@cloudflare/think` **要一起升级**，且 ai-chat / think 要求 agents ≥ 0.35.0。
- `agents/chat` 变成内部模块，导出变少（external API 收紧）。
- Tasks 的 `state` 字段改名为 `status`（`failed`→`error`、`cancelled`→`aborted`、`waiting`→`pending`），stored runs 会迁移——这属于**破坏性改名**，类型定义要跟着改。
- `freezeSystemPrompt()` / `refreshSystemPrompt()` / `reminder()` 从 `ContextBlocks` 搬到新的 session-backed `Context` 类（experimental）。
- `getAgentToolChunks()` 从一次拿完变成**分页**：调用方要循环传 `afterSequence` 直到空。
- OpenCode harness 升到 2.4.3，配套 `@opencode/sdk` / `@opencode/plugin` ≥ 2.2.3。
- 实际工作量取决于你踩了几个 experimental API（Tasks / Context / ThinkHarness / piTracing 全是 experimental，随时可能再变）。

## 对你的意义

给你的判断是：**观望，但盯住 Code Mode 这一条**。

具体理由：

1. **Code Mode 是方向性的信号**，不只是 Cloudflare 一家的选择——"给模型一个 code tool，让脚本调工具并逐步记账"正在成为 harness 层的主流做法。如果你的 agent 正在被 tool schema 数量撑 context，这条值得动手做一个最小验证。
2. **实验性 API 太多**：ThinkHarness、Code Mode、Tasks 多实例、Context、piTracing 全部标了 experimental。现在重仓跟进，等于给自己赌一个可能改名 2–3 次的接口。
3. **存储迁移单向**：如果已有线上 agent，先别在关键时刻升级。等 0.36 把 experimental 标签摘掉一部分再说。

## 关键代码/配置片段

来自 release notes 的 API 形态（原文摘录，未改）：

```js
// 一个对象里放多个 Tasks / Sessions / Streams
new Tasks({ name: "imports" })
```

```js
// 实验性 tracing（Pi harness）
// import { piTracing } from "agents/observability/pi"
// 导出 pi-durable runs / model requests / tool calls 为 OTel GenAI spans
```

```js
// 浏览器 CDP 事件：CdpConnection 新增 on() / waitFor()，send() 按 devtools-protocol 补类型
// Browser 新增 hostObserver：每个 tab 开一次，可订阅 CDP 事件、给模型追加通知、回答阻塞性 dialog
```

Code Mode 的三个导出名（原文）：`codemode()`、`CodemodeSandbox`、`sandboxExecutor()`，入口是 `agents/harness/think/extensions`。

> TODO: Code Mode 的完整调用示例与 `CodemodeSandbox` 配置项未在 release notes 中展开，需查 `docs/agents/harnesses/think.md` 确认。

---

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-004: 推理模型在 Agent 任务展现持续优势 | 支持 | ThinkHarness 把"思考/推理"设为与 Think 同引擎的默认路径，并配 tracing 去观测 model/tool spans——推理不再是一次性调用，而是 harness 的一等公民 |

---
[← Back to Deep Dives](./README.md)
