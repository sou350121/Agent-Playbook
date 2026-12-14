---
auto_generated: true
generated_at: "2026-12-14T03:30:46Z"
source_url: "https://github.com/openclaw/openclaw/releases/tag/v2026.12.10"
signal_type: "blog_post"
---
# OpenClaw 2026.12.10：把「思考」变成 24 小时预算 (OpenClaw v2026.12.10 — Persistent Reasoning as a Turn-Level Budget)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-14
>
> **项目/工具**: OpenClaw（开源 Agent 运行时，装机量级开源 agent gateway）
> **链接**: https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.10.md
> **核心定位**: 一个 patch release，但带来了推理预算模型的根本改变——`/think persistent` 让「思考」从单次请求参数变成一个覆盖整回合所有 tool call 的 24 小时期限。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：OpenClaw 2026.12.10 修复 GPT-6.3 Astra 订阅版聊天，并引入 `/think persistent`——一个覆盖「一回合 + 其全部 tool call」的 24 小时推理期限。
- **現在值得用嗎**：看場景。如果你的 agent 流程是「长工具链 + 中间步骤需要持续推理」，值得试；日常短对话纯属浪费钱。
- **適合場景**：多步 tool calling 编排、长时运行的 coding agent、需要跨工具调用保持推理连续性的任务。
- **不適合場景**：单轮问答、成本敏感批量任务、对延迟敏感的交互式产品。
- **與 [前版] 核心差異**：以前推理预算绑定单个请求；现在在 direct OpenAI Responses API 上，一个 24h deadline 横跨整个回合及其所有工具调用，且「摘要或重放对话不会重启期限」。


## 是什么 / 解决什么问题

OpenClaw 是一个开源 agent 运行时（本项目下称 gateway），负责把模型调用、tool calling、会话管理、多通道投递（Telegram/WhatsApp 等）统一编排。它的版本号采用日期制，2026.12.10 是一个 patch 级发布——官方 changelog 明确定位为 "a patch release"。

但 patch 不等于不重要。这次发布的核心是一条新的推理控制路径：`/think persistent`。官方描述为：在 direct OpenAI Responses API 上，一个 24 小时 deadline 覆盖一个 turn 及其所有 tool call；在 Codex 中则由 Codex 自行设定预算。

这解决的是一个真实痛点。在多步 agent 流程里，模型往往需要「想—调工具—再想—再调工具」。如果推理预算按请求计时，每次工具返回后的新请求都是一次重新起步，之前累积的推理上下文在预算意义上被清零。persistent 把这个预算从「请求粒度」抬升到「回合粒度」，让长链任务不至于在中途被推理预算掐断。

## 技术架构拆解

### 核心设计决策

- **预算作用域 = turn，而非 request**：官方原文是 "On the direct API, one 24-hour deadline covers a turn and all its tool calls." 这是本次最关键的设计选择——预算的生命周期对齐业务语义（一个用户回合），而不是对齐 HTTP 请求。
- **不因摘要/重放而重置**：原文 "Summarizing or replaying the conversation does not restart the deadline." 这条堵住了「靠压缩上下文变相续命」的漏洞，保证预算不可绕过。
- **仍可人工中止 + 常态超时保留**："You can still stop a request, and normal timeouts still apply." 说明 persistent 不是无限量，而是期限拉长，终止手段仍在。
- **降级路径清晰**："Choose another reasoning level to switch back." 换一个 reasoning level 即退出 persistent，无需额外开关。
- **非 OpenAI 直连场景不统一**：Codex 走自己的预算（"Codex sets its own budget"），说明这一能力目前是 provider-specific 的，尚未抽象成通用层。
- **成本明示**："Persistent reasoning can cost more." 官方主动标注成本风险，是负责任的设计披露。

### 与前版/竞品的关键差异

| 维度 | 之前（按请求预算） | 现在（`/think persistent`） |
|------|------------|------------|
| 预算作用域 | 单次请求 | 一个 turn + 其全部 tool call |
| 期限长度 | 常规请求超时 | 24 小时（direct Responses API） |
| 跨工具调用是否续期 | 否，每次请求重新计价 | 是，同一期限覆盖全链 |
| 摘要/重放是否重置 | — | 否，明确不重置 |
| 人工中止 | 支持 | 支持（保留） |
| 成本 | 基线 | 更高（官方明示） |
| Codex 场景 | — | Codex 自设预算，不统一 |

### 架构/信息流图

```
用户 turn 开始
   │
   ├─ /think persistent  (仅 GPT-6.3 Astra；direct Responses API / Codex)
   │
   ├─ 启动单一时钟：24h deadline  ────────────────┐
   │                                              │
   ├─ 模型推理 → tool call #1 → tool result      │
   ├─ 模型推理 → tool call #2 → tool result      │  全链共享同一 deadline
   ├─ 模型推理 → tool call #3 → ...              │  （摘要/重放不重置）
   │                                              │
   ▼                                              │
 turn 结束 / 人工中止 / 常态超时 ◄────────────────┘
   │
   └─ 或：切换其他 reasoning level → 退出 persistent
```

与此同时，同版本还顺带修了一组与本主题强相关的上下文问题：

- **上下文容量修正**：Astra 之前只显示 128K context，且缺失 XHigh / Max 推理档；修复后 Auto 使用 272K，可选 1M 长对话，用户自设的更小上限仍然生效。
- **去掉不支持的 `top_p`**：官方在发往 Astra 的 OpenAI 请求中省略 `top_p`，并可在多次回复间复用缓存的 instructions。
- **默认并行 tool call**：GPT-6 及以后模型直连 OpenAI 时，默认开启 parallel tool calls 与更短回复（显式设置优先）。
- **Ultrafast 不再误现**：模型或账户不支持时不再显示 Ultrafast；已保存 Ultrafast 的会话需手动改回 Standard 或可用的 Fast，官方会停止请求而不是静默切到付费 Fast 模式。

## 实用评估

### 什么场景值得用

- **长工具链 agent**：一个 turn 内串接 5–20 次 tool call（检索、代码执行、文件读写）。persistent 让推理在步骤间保持连续，减少「每步重来」的浪费与断裂。
- **长时运行 coding agent**：任务本身可能持续数十分钟到数小时，24h 窗口实际上等于「不设实际约束」，把人盯着会话的成本降下来。
- **需要防作弊的受控流程**：因为「摘要/重放不重置期限」，适合做预算审计——你不能靠压缩历史来偷预算。

### 什么场景不值得用

- **单轮问答 / 短交互**：24h 预算毫无意义，只会抬高成本（官方明示 "can cost more"）。
- **成本敏感的批量任务**：persistent 的计价方式会让批量作业的账单更难预测。
- **非 OpenAI 直连架構**：注意这个能力只在 direct OpenAI Responses API 与 Codex 中生效；走代理或第三方路由时不适用（代理保持自己的费率，changelog 在成本估算条中明确写 "Proxies keep their own rates"）。
- **依赖未支持档位的旧会话**：若会话里存着 Ultrafast，需手动改档，否则请求会被停止。
- **多模态/音频转录场景**：录音转写若显式选 Astra 作为音频模型，需要 OpenAI Platform API key，仅 ChatGPT 订阅不够，且会按 Astra 请求计费。

### 迁移成本

- **极低**：升级到 2026.12.10 后，只需在会话中发送 `/think persistent` 即启用；退出则切换回其他 reasoning level。
- **需要检查的配置**：(1) 是否直连 OpenAI Responses API（否则能力不可用）；(2) 会话中是否残留 Ultrafast 档；(3) 若在 batch 场景使用，重新评估成本预算。
- **上下文默认值变更**：Astra 的上下文默认从「128K 显示」变为 Auto 272K、可选 1M，团队若依赖固定上限做成本控制，需要显式设置更小值。

## 对你的意义

对 Ken 的 Agent + UI 方向，这次更新有两个可直接落地的启发：

**第一，推理预算是产品层的 UX 变量，不是纯后端参数。** OpenClaw 把「预算作用域」从请求抬升到 turn，本质是把「用户的等待心理」编码进了运行时。做 agent builder / visual workflow 时，同样的抽象可以复用：把预算挂在 workflow 的节点或整个 run 上，而不是挂在每次 LLM 调用上。这会直接改变 UI 该怎么提示「还要多久」。

**第二，"不可绕过"比"额度大"更重要。** 官方特意写「摘要/重放不重置期限」——这是一种对抗性设计。任何做 agent 成本治理的产品都该学这条：用户（甚至 agent 自己）一定会尝试压缩上下文来续命，规则要能挡住。

**具体建议**：观望 1–2 周再在生产启用。理由是这是 patch release，且 persistent 仅在 direct OpenAI 路径生效，跨 provider 的语义不一致。先在内部 coding agent 的一个长任务上试 `/think persistent`，对比同一任务的完成率与 token 成本，再决定是否推广到面向用户的 workflow 层。

## 关键代码/配置片段

版本验证与完整性（来自官方 release 页）：

```
npm package: https://www.npmjs.com/package/openclaw/v/2026.12.10
registry tarball: https://registry.npmjs.org/openclaw/-/openclaw-2026.12.10.tgz
integrity: sha512-oERunOShJYs4NPndCVGsui/QwZAKuDCgTC8UprOh4tC6Ifk9ZutMIqHVVHlEb8zyBKUyI+MZiyZdmE0V4WEliQ==
release SHA: 0f68edcaed4adacaf1ce2df4d887bf603949b664
```

启用/退出 persistent reasoning（依据 changelog 原文语义）：

```
# 启用：让单个 24h deadline 覆盖本回合所有 tool call
/think persistent

# 退出：切换回其他 reasoning level 即可
/think <other-level>
```

官方关键约束原文（直接引用，未改写）：

```
On the direct API, one 24-hour deadline covers a turn and all its tool calls.
Codex sets its own budget. Persistent reasoning can cost more.
You can still stop a request, and normal timeouts still apply.
Summarizing or replaying the conversation does not restart the deadline.
Choose another reasoning level to switch back.
```

> TODO: 官方 docs（https://docs.openclaw.ai/releases/2026.12.10）在本次采集中未逐页核对，具体 reasoning level 名称与 Codex 预算数值待确认。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-004: 推理模型在 Agent 任务展现持续优势 | 支持 | OpenClaw 专门为 agent 回合链引入 persistent reasoning，说明推理模型在多步 tool calling 中的价值已被工程侧确认为需要「延长预算」的稀缺资源，而非可随意截断的开销。 |

---
[← Back to Deep Dives](./README.md)
