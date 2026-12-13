---
auto_generated: true
generated_at: "2026-12-13T05:45:33Z"
source_url: "https://simonwillison.net/2026/Dec/11/gpt-63-astra/"
signal_type: "blog_post"
---
# GPT-6.3 Astra 的真正看点：Responses API 的 persistent reasoning (Persistent Reasoning Is The Real Story Of GPT-6.3 Astra)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-13
>
> **项目/工具**: OpenAI GPT-6.3 Astra（Responses API 新能力）
> **链接**: https://developers.openai.com/api/docs/guides/persistent-reasoning
> **核心定位**: 一个能「自己管理时间预算」的推理模式——模型不再被单次 reasoning effort 卡死，而是可以在最长 24 小时的窗口内反复尝试、自我修正、循环验证，直到任务收敛或超时。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句话定位**：把「推理深度」从一个静态旋钮（高/中/低 effort）变成一段**有时限的自主工作时间**，模型可跨多次工具调用持续推进同一个目标。
- **现在值得用吗**：看场景。如果你的任务是**可自我验证**的（调度、迁移、约束求解、长跑监控），值得立刻做 A/B 测试；如果你跑的是短对话或高频低延迟接口，先别碰。
- **适合场景**：代码迁移、复杂约束的排程、游戏/关卡设计迭代、长时间运行作业的监控、需要反复试错的设计优化。
- **不适合场景**：延迟敏感型 API、按 token 计费的规模调用、Conversations API 或多 Agent 编排（官方明确不支持）。
- **与高 effort 模式核心差异**：高 effort 是「这次多想一点」；persistent 是「给我 24 小时，让我试、让我改、让我自己验」。

## 是什么 / 解决什么问题

过去两年，「推理模型」的调参基本围绕一个旋钮：`reasoning.effort`。设成 high 或 xhigh，模型会在一次回答里多花推理 token；但无论多高，它仍然只能**跑一趟**——给出一个答案，然后停下。

问题出在真实复杂任务的结构上：它们往往不是「想一遍就能想对」，而是「想 → 试 → 发现错 → 换个思路 → 再试」。电池仓排程会撞约束，代码迁移会在第二个文件炸掉，关卡设计会有一处几何穿模。这些都需要**多轮攻防**，而静态 effort 模型没有这个能力。

persistent reasoning 本质上是把这个循环交给模型自己管：给它一个截止时间，允许它反复尝试、根据每次失败的反馈调整、并在收尾前自己核验约束。Simon Willison 在评测中说得很到位——**Astra 值得关注的不是 benchmark 数字，而是这个接口形态的变化**。

它目前是 Responses API 中的 **beta**，官方明确「API 可能变更」，而且 `"24h"` 是**唯一支持的值**。

## 技术架构拆解

### 核心设计决策

- **effort 与 persistent 互斥**：同一请求里只能二选一。这是有意的设计分野——effort 是「单轮内想多深」，persistent 是「跨轮管理时间」。混用会破坏语义。
- **依赖 hosted clock 工具**：启用时必须带 `tools=[{"type": "clock"}]`，模型靠它感知剩余时间。API 会回传 `clock_call` / `clock_call_output`，`call_id` 相同，**开发端不需要自己回传工具结果**。
- **绝对 UTC 截止时间**：响应里返回 `reasoning_deadline` 项，含绝对 UTC cutoff（如 `2026-12-08T14:00:00Z`）。判断依据是比对 deadline 与前一 cutoff + `reason` 字段。
- **截止时间会「续命」但不会白给**：新 turn 开始（`turn_start`）、显式 `configuration_update`（`updated`）都续 24h；但模型压缩上下文后即便再出现 `activated`，**不会重发 24 小时**。
- **排队与工具等待都算时间**：background 模式的队列等待计入 deadline；工具调用耗时也算。第 23 小时调的工具、第 25 小时才回结果 → HTTP 400。
- **中途可「方向盘」**：WebSocket 模式下用 `response.steer` 在模型跑动中注入指令，且 steer 消息不续 deadline——这防止无限续命。

### 与对照基线的关键差异

| 维度 | 高 effort 模式（旧） | persistent reasoning（新） |
|------|---------------------|---------------------------|
| 时间单位 | 单次回答的推理 token 预算 | 最长 24 小时的真实墙钟时间 |
| 自我修正 | 无，一次成型 | 有，跨多次尝试迭代 |
| 时间感知 | 无 | 有（hosted clock + `reasoning_deadline`）|
| 中途干预 | 只能等结果 | WebSocket `response.steer` 实时转向 |
| 失败可恢复 | 重发整轮 | 可按 `call_id` 续接 / 重放历史 |
| 成本行为 | 固定偏高 | 可能显著更贵，需 A/B 对比 token 用量 |
| 支持范围 | 广 | 不支持 Conversations API / truncation / multi-agent |

> 注：上表「基线」指 Astra 自身的 `reasoning.effort` 路径，非与其他厂商模型对照。

### 架构/信息流图

```
Client
  │  responses.create(model, background=True,
  │    reasoning={experimental:{persistent:{deadline:"24h"}}},
  │    tools=[{type:"clock"}])
  ▼
Responses API ──► reasoning_deadline(UTC cutoff) + current_time_reminder
  │
  ├─► 模型尝试 step 1 ──► tool_call（你执行，返回 function_call_output）
  │                            │
  ├─► 模型根据结果自我修正 ◄────┘
  │
  ├─► clock_call ──► API 内回 clock_call_output（无需你处理）
  │
  ├─► WebSocket: response.steer(中途注入，不续 deadline)
  │
  └─► response.completed  或  response.incomplete(reasoning_deadline_exceeded)
```

## 实用评估

### 什么场景值得用

- **可自评的约束求解**：排程、资源分配、拼图类问题——模型能「跑一遍对着约束检查」，这正好是 persistent 的甜区。
- **代码迁移**：改一处、跑测试、发现挂、回头改。文档点名的典型场景。
- **长跑作业监控**：让模型在 24h 内盯一个 job，符合「monitor long running jobs」的官方描述。
- **设计/游戏迭代**：反复渲染、发现穿模（如 Simon 提到的 max pelican 前景腿穿插后轮）、再调整。

### 什么场景不值得用

- **延迟敏感 API**：即便 standard/fast 模式快了 25%（OpenAI 自述），persistent 跑的是「小时级」任务，不适合交互式端点。
- **规模化的按 token 计费调用**：官方自己提示「可能增加 token 用量与成本」，且建议在上量前对比 quality 与 token usage。
- **Conversations API / 多 Agent**：官方明文不支持，强行接会出现架构错位。
- **需要严格可复现的审核流**：beta 阶段接口可能变更，生产合同场景需谨慎。

### 迁移成本

- 从纯 effort 迁移：把 `reasoning={"effort":"high"}` 换成 `{"experimental":{"persistent":{"deadline":"24h"}}}`，**加上 clock 工具**，并改用 background 模式轮询或 WebSocket。
- 无状态 HTTP 需带 `store:false` + `reasoning.encrypted_content`，并**按顺序完整重放 `response.output`**，保留 timing、encrypted reasoning、tool calls 等项。
- 断点续接要自己做 durable 记录：外部副作用（如改文件、发请求）先记 operation + `call_id`，完成时落盘结果；恢复时用存的 `function_call_output` 而不是重跑。
- 工作量估计：简单接入约半天；做稳「崩溃恢复 + 幂等副作用」通常需要 1-2 天。

## 对你的意义

对 Ken 的 Agent + UI / RAG 方向来说，这个接口变化的意义大于模型本身：

1. **它是「长时 Agent」的原语**。过去做长任务 Agent，你得自己写调度器、重试、状态机；现在模型层提供了「时限内的自主重试」这一层抽象。值得在你的 Agent 框架里观察「persistent reasoning 会不会成为长任务编排的默认底座」。
2. **和 A-004（推理模型在 Agent 任务展现持续优势）有直接关联**——它把推理模型的优势从「单轮更准」扩展到「多轮更会自我修正」，是这条假设的接口级证据。
3. **建议**：先做一个**小范围对照实验**——选一个你现有的可验证任务（比如某种 schema 迁移或 eval 集上的修复），effort=high vs persistent 各跑一遍，比 quality、token 成本、墙钟时间。数据出来再决定是否纳入常规。

## 关键代码/配置片段

以下均摘自 OpenAI 官方文档（persistent-reasoning guide）与 Simon Willison 原文，未经改写。

最小启用方式（Python）：

```python
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-6.3-astra",
    background=True,
    input=(
        "Schedule an 11-week soccer season for 12 teams. Each team plays once a week "
        "and faces every other team once. Balance home and away games and check for conflicts."
    ),
    tools=[{"type": "clock"}],
    reasoning={"experimental": {"persistent": {"deadline": "24h"}}},
)
```

响应中的 deadline 项（判断时间预算的依据）：

```json
{
  "output": [
    {
      "type": "reasoning_deadline",
      "id": "rd_1",
      "deadline": "2026-12-08T14:00:00Z",
      "reason": "activated"
    },
    {
      "type": "current_time_reminder",
      "id": "ctr_1",
      "current_time": "2026-12-07T14:00:00Z"
    }
  ]
}
```

中途续命（在当前 turn 内延长 24h，需保留原 tools 含 clock）：

```json
{
  "type": "configuration_update",
  "reasoning": { "experimental": { "persistent": { "deadline": "24h" } } }
}
```

WebSocket 中途转向（不延长 deadline）：

```python
ws.response.steer(
    previous_response_id=original_id,
    input="Make sure no team plays three consecutive away games.",
)
```

> TODO: OpenAI 官方未给出 persistent reasoning 的独立成本/延迟基准，仅提示「可能增加 token 用量与成本」。Astra 的 Terminal-Bench 4.1、成本优势等均为 OpenAI 自报，或来自 Artificial Analysis，未经独立复现。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-004: 推理模型在 Agent 任务展现持续优势 | 支持 | persistent reasoning 让推理模型在多轮自我修正与长时任务上具备结构性优势（时限内自主重试、自我核验约束），是 Agent 场景中推理模型价值的新证据。 |

---
[← Back to Deep Dives](./README.md)
