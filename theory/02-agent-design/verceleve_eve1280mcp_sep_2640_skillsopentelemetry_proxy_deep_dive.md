---
auto_generated: true
generated_at: "2026-12-26T06:54:13Z"
source_url: "https://github.com/vercel/eve/releases/tag/eve%401.28.0"
signal_type: "blog_post"
---
# vercel/eve 1.28.0：Agent 运行时补齐技能发现、OTel 观测与沙箱网络策略 (vercel/eve eve@1.28.0: MCP Skills Discovery, Built-in OpenTelemetry, Sandbox Proxy Rules)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-26
>
> **项目/工具**: vercel/eve
> **链接**: https://github.com/vercel/eve/releases/tag/eve%401.28.0
> **核心定位**: 一个"文件系统优先"的 TypeScript Agent 框架。这次发布把三件生产必需的东西一次性补齐：MCP 上的技能发现（SEP-2640）、内置 OpenTelemetry 声明、以及沙箱防火墙的"代理应答"规则。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：eve 的常规迭代，但这一版生产化信号很浓——把"技能 / 可观测性 / 网络出站策略"三层从"自己拼"变成"框架自带"。
- **現在值得用嗎**：**看场景**。你已经在用 eve，且跑 MCP + 多 Channel + 沙箱出网，这一版必须跟；你只想写个本地 LLM 小工具，这里没有一条对你有用。
- **適合場景**：长驻、可恢复（durable）的 Agent 服务；需要生产级 OTel 观测；需要多个 agent 共享远端 MCP 技能并控制沙箱出网。
- **不適合場景**：纯单轮脚本；对 Vercel 平台栈零容忍的团队；坚持用 Python 的人。
- **與前版 1.27.0 核心差異**：MCP 连接可是用 `skills: true` 发现 SEP-2640 技能并在需要时才拉正文；`otel()` 从 `eve/instrumentation` 直接导出；沙箱网络规则新增 `response` 代理应答；**同时引入一个破坏性变更**——自定义路由前缀部署的会话身份会变。

## 是什么 / 解决什么问题

eve 是 Vercel 的"filesystem-first"Agent 框架：一个 agent 目录下用 `instructions.md` 写常驻 prompt，`tools/` 放类型化工具，`skills/` 放按需加载的流程文档，`connections/` 接 MCP/OpenAPI，`channels/` 接 Slack/Telegram/Discord/HTTP，`schedules/` 挂定时任务。

它押注的是"Agent 不是一个 prompt，而是一个可部署的服务"这条路。1.28.0 的主题是**把 Agent 的外扩接口收拢到框架层**：

1. **技能发现（SEP-2640）**：以前 eve 的 `skills/` 只是本地文件。现在如果 MCP server 自己声明了 SEP-2640 技能，eve 可以用 `skills: true` 把它们发现进来，并通过 `eve__skill` 按需读取指令与相关文本文件。技能因此可以放在远端，由多个 agent 共享。
2. **可观测性**：`otel()` 与 `OtelDeclaration` / `OtelOptions` 从 `eve/instrumentation` 导出，不必再为"声明进程级 OTel 设置"而单独依赖 `@vercel/otel`。同时，模型调用除 AI Gateway 成本外还会提取 OpenRouter 的美元成本，BYOK 调用在持久化用量记录里保留 `marketCostUsd`。
3. **沙箱网络策略**：`SandboxNetworkRule` 新增 `response` 规则并导出 `SandboxNetworkResponse`——被防火墙匹配或"未认领"的请求可以由代理直接应答，不回源。
4. **稳定性一批**：模型调用失败（认证/账单/4xx）不再打死整个 session，只失败当前 turn；默认流超时收紧为首块 4 分钟、块间 6 分钟，`ModelStreamStalledError` 重试上限 2 次，使卡住的流在 800 秒的服务端函数预算内能收敛；工具输出预算提到 100,000 UTF-8 字节，`eve__skill` 的输出豁免截断。

## 技术架构拆解

### 核心设计决策

- **技能清单可缓存、正文每次读**：#8256 明确说明——相同调用者与凭据下，未过期的技能清单会复用（少发请求），但文件内容仍每次向服务器索取。这是"一致性 vs 请求数"的一个明确取舍，拒绝用 stale 的 skill body 换性能。
- **把失败边界从 session 收到 turn**：provider 4xx / 鉴权 / 账单失败只结束本轮。对长驻 agent 是必需——凭证过期不该让整条对话不可恢复。
- **OTel 提到声明层**：agent 自己声明进程级配置，而不是要求宿主应用去加载另一个包。与"可一键部署"的定位一致。
- **出站默认收紧，但给代理留应答口**：`response` 规则让运维在不触及目标域名的前提下，让代理把已知无效流量直接应答或挡回。
- **上下文窗口从编译期元数据补齐**：#8337 修了静态模型的过早压缩——用编译期模型元数据补全 context window，从 token 估算中剔除不透明的 provider thought signature，未知窗口的回退阈值从 100k 提到 200k。
- **抹掉每轮偷跑的一小段延迟**：memory recall 与动态 instructions 现在并行（#8323）；channel 批量派发用 shallow copy 保持未变行的对象身份以命中快照缓存（#8288）。

### 与前版 1.27.0 的关键差异

| 维度 | 1.27.0 | 1.28.0 |
|------|--------|--------|
| 技能来源 | 本地 `skills/` 目录 | 本地 + MCP 侧 SEP-2640 发现（`skills: true`），经 `eve__skill` 按需读正文 |
| OTel 配置 | 需自行引入 `@vercel/otel` | `eve/instrumentation` 导出 `otel()` 及类型 |
| 成本采集 | AI Gateway 成本 | 增加 OpenRouter USD 成本；BYOK 保留 `marketCostUsd` |
| 沙箱出网 | allow / deny 类规则 | 新增 `response` 代理应答规则 + `SandboxNetworkResponse` |
| 模型失败影响面 | 可能打穿整个 session | 仅当前 turn 失败，session 存活 |
| 流超时 | 原默认值 | 首块 4 分钟 / 块间 6 分钟，stalled 重试 ≤2 |
| 工具输出预算 | 原默认值 | 100,000 UTF-8 字节；`eve__skill` 豁免截断 |
| 会话身份 | 单 agent 默认 | workspace 成员 / 自定义 `publicRoutePrefix` 部署 → `route:<prefix>` 或 `workspace:<name>`（破坏性） |

### 架构/信息流图

```
  ┌──────────── Agent 目录（文件系统即作者界面） ─────────────┐
  │  agent/instructions.md   agent/agent.ts                    │
  │  agent/tools/  agent/skills/  agent/connections/           │
  │  agent/subagents/  agent/channels/  agent/schedules/       │
  └──────────────┬─────────────────────────────┬──────────────┘
                 │                             │
      ┌──────────▼──────────┐        ┌─────────▼─────────────┐
      │  MCP 连接 (1.28)    │        │  沙箱 / Sandbox       │
      │  skills: true       │        │  SandboxNetworkRule   │
      │   → SEP-2640 清单   │        │   allow / deny        │
      │   → eve__skill      │        │   + response (新)     │
      │     (按需拉正文)    │        │   → proxy 直接应答    │
      └──────────┬──────────┘        └─────────┬─────────────┘
                 └──────────────┬──────────────┘
                                ▼
            ┌──────────────────────────────────────────┐
            │ 运行时：durable session / turn 隔离       │
            │  · 模型失败 → 只失败 turn                 │
            │  · 流超时 4min/6min，stalled 重试 ≤2      │
            │  · memory recall ∥ 动态 instructions      │
            └──────────────────┬───────────────────────┘
                               ▼
            ┌──────────────────────────────────────────┐
            │ 观测：eve/instrumentation otel()          │
            │  costUsd + marketCostUsd (BYOK)          │
            └──────────────────────────────────────────┘
```

## 实用评估

### 什么场景值得用

- **多 Channel、多 agent 的 eve 服务**：`sessionKey` resolver（Telegram / Slack / Teams）、`continuationToken` override、Slack `action_id` 255 字符预算内容纳 HITL 卡片、按 agent 隔离 continuation session 与事件订阅——这几条合起来解决"多 agent 共用一个 Workflow store 时串会话"的问题。
- **要做成本归因**：`costUsd` 与 `marketCostUsd` 并存，BYOK 也能看到市场价。
- **沙箱要挡某些出站流量**：`response` 规则由代理直接应答，省去回源延迟，也避免真的访问那个域名一次。
- **长驻 agent 的容错**：turn 级失败隔离 + 流超时收紧，是"服务端函数 800 秒预算"这类现实约束下的必需。

### 什么场景不值得用

- **本地单机小工具**：技能发现、OTel、沙箱网络规则三块都用不上。
- **必须保留旧路由前缀的存量部署且不能接受会话失效**：见迁移表。
- **不想沾 Vercel 家族包**：`otel()` 只是声明层解耦，eve 与 Vercel 部署栈耦合仍深。
- **对慢速推理模型长输出敏感**：默认超时被收紧，可能更早触发 `ModelStreamStalledError`。（`allowEmptyStop` 解决的是另一件事：让根 session 对"空 stop"做恢复重试，不是放宽超时。）

### 迁移成本

| 变更 | 需要做什么 | 工作量 |
|------|-----------|--------|
| 自定义 `publicRoutePrefix` / workspace 成员部署 | 运行时 agent ID 变为 `route:<prefix>` 或 `workspace:<name>`；会话访问按 agent 身份 fail-closed，**升级前未打标的 session、continuation、event subscription 在新身份下不可达** | 需评估：清空旧会话或写迁移脚本 |
| 默认路由单 agent 部署（`/` 或 `/eve`，含 `withEve({})`） | 不变 | 无 |
| 启用 SEP-2640 技能 | 连接上加 `skills: true`，调用侧用 `eve__skill` | 小 |
| 启用 OTel | 从 `eve/instrumentation` 引 `otel()` 并声明 | 小 |
| 使用沙箱代理应答 | 在 `SandboxNetworkRule` 里加 `response` 规则 | 小 |

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | MCP 连接从"调工具"升级为"发现并分发技能"（SEP-2640 + `eve__skill`），MCP 的语义面从 tools 扩到 skills |

## 对你的意义

**观望，先别全量升**，但列入下一次 Agent 栈盘点。

三块里最值得跟踪的是**技能发现**：如果 MCP 侧的 SEP-2640 被广泛实现，"技能"这个抽象会从"每个 agent 本地一份 md"变成"由 MCP server 统一分发"——这是"信号与资产分离"在 agent 协议层的投影。注意目前已知的落地实现者基本只有 eve 自己在用（SEP-2640 本身是 MCP 规范一侧的提案，实际采用度待验证）。

其次值得记进笔记的是**turn 级失败隔离**：凭证过期、账单、模型 4xx 都是可恢复错误，把它们升级成"整条对话死亡"是过度反应。

给 Ken 的具体建议：Agent-Playbook 里若要写"Agent 运行时生产化清单"，1.28.0 这四条——技能下发、OTel 声明、出站代理应答、turn 级容错——可以直接当 checklist 骨架。

## 关键代码/配置片段

摘自 GitHub Release eve@1.28.0（2026-12-25）：

- `allowEmptyStop`（新增于 `HarnessModelOptions` 与 `HarnessRequest`），通过 `defineHarness({ request })` 或 `defineHarness({ call })` 打开根 session 的空-stop 恢复重试（#8288）。
- MCP 连接以 `skills: true` 发现 SEP-2640 技能，以 `eve__skill` 按需载入其指令与相关文本文件（#8254）。
- `otel()`、`OtelDeclaration`、`OtelOptions` 从 `eve/instrumentation` 导出（#8269）。
- `SandboxNetworkRule` 新增 `response` 规则；`SandboxNetworkResponse` 从 `eve/sandbox` 导出（#8229）。
- 默认流超时：首块 4 分钟、块间 6 分钟；`ModelStreamStalledError` 重试上限 2（#8288）。
- 默认工具输出预算：100,000 UTF-8 字节；`eve__skill` 输出不做截断（#8289）。
- 上下文压缩修复：#8337 用编译期模型元数据补全 context window，剔除不透明 provider thought signature 的 token 估算，未知窗口回退阈值 100k → 200k tokens。
- 破坏性变更（#8258）：workspace 成员与自定义 `publicRoutePrefix` 部署，运行时 agent ID 变为 `route:<prefix>` 或 `workspace:<name>`；session 访问按 agent 身份 fail-closed，升级前未打标的会话在新身份下不可达。默认路由的独立单 agent 部署（`/` 或 `/eve`，含 `withEve({})`）不受影响。

> TODO: 上述 API 的完整类型定义与配置示例需从 eve 官方文档 / 对应 PR 补齐（本次未抓取）。

---

[← Back to Deep Dives](./README.md)
