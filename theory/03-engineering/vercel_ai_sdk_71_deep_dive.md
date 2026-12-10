---
auto_generated: true
generated_at: "2026-12-10T06:45:35Z"
source_url: "https://vercel.com/blog/ai-sdk-7-1"
signal_type: "significant_update"
---
# Vercel AI SDK 7.1：长任务 Agent 的"控制面"补全 (Vercel AI SDK 7.1 — The Control Plane for Long-Running Agents)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-10
>
> **项目/工具**: Vercel AI SDK 7.1
> **链接**: https://vercel.com/blog/ai-sdk-7-1
> **核心定位**: 在 AI SDK 7 的 agent primitives 之上，补齐了"运行中干预、规模化工具集、流中错误恢复、跨进程单 trace"四类控制能力——这是长任务 agent 从 demo 走向生产的工程化拐点。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: 它不是新框架，而是一次大规模"运行时控制面"扩展——让已经跑起来的 agent 可以被中途纠正、可以被限流、可以在流中断后只重跑失败的那一步。
- **現在值得用嗎**: 看場景。如果你在 AI SDK 7 上跑 ≥10 步的工具循环或 durable agent，7.1 的 `streamRetries`、`toolCallConcurrency`、`firstChunkMs` 几乎是必需品；如果只是单轮 chat，升级价值有限。
- **適合場景**: 长流程 coding agent、多工具编排、语音/实时对话 UI、批量分类任务、视频生成流水线。
- **不適合場景**: 只想调一次模型拿文本的小工具；对 `experimental_` 前缀 API 稳定性有硬要求的合规场景。
- **與 7.0 核心差異**: 从"能跑起来"到"跑崩了能只修坏掉的那一步"——`streamRetries` 保留已完成 step 与已发流内容，这是 7.0 的 `maxRetries` 做不到的。

## 是什么 / 解决什么问题

AI SDK 7 提供的是构建端到端生产 agent 与框架的 **primitives**：HarnessAgent、ToolLoopAgent、WorkflowAgent 各自把一种 agent 运行形态抽象出来。但 blog 里对 7.1 的定位非常直白：

> "AI SDK 7 gave you the primitives to build end-to-end production agents and frameworks, and 7.1 adds the controls you need to manage the long-running tasks and loops they run at scale."

换句话说，7.0 解决的是 **"agent 怎么写"**，7.1 解决的是 **"agent 跑长了之后怎么管"**。官方把新增能力分为 9 类：harness 与工具、typed decisions、批处理、steering、实时与流式音频、code mode 与 tool search、异步视频生成、agent 与流控制、durable agent。

这个切分方式本身就是一条重要的产品信号：Vercel 认为 agent 工程化的痛点已经从"缺 API"转移到"缺控制"。三个具体痛点被直接点名：

1. **用户中途发现跑偏** —— 过去只能等这一轮跑完，或者 abort 重来。现在可以 `steer()`。
2. **工具太多塞爆 prompt** —— 每个工具定义都占上下文，不管模型用不用得上。现在可以 `deferLoading: true` + `toolSearch()`，或直接进 code mode 把编排搬到上下文外。
3. **流式响应中途断掉** —— `maxRetries` 只在响应开始前生效，流开始后 provider 报错就全盘皆输。现在有 `streamRetries`。

## 技术架构拆解

### 核心设计决策

- **Harness 契约统一化，而非自建 runtime**：新接入 Cline、Cursor、fx、GitHub Copilot、Grok Build 五个适配器，每个都把该 runtime 的 sessions、stream events、tools、usage **归一化到 harness contract**。设计目标是"换 harness 不改集成层"——承认团队会固化在不同 coding agent 上，与其说服他们迁移，不如做一层适配。
- **Steering 与 queue 分离语义**：`steer()` 在下一个 step 边界插入用户消息，**不打断正在执行的工具**；`queue()` 则把 follow-up 挂起到当前任务完成。这两个语义分开，意味着"纠正"和"追加需求"是两种不同操作，不该共用一条通道。
- **重试粒度下沉到 step**：`streamRetries` 的每一次重试**只重跑失败的 model step**，保留此前完成的 step、其 tool results、以及已经 emit 出去的输出。这是整个 7.1 里最工程化的一项。
- **Durable trace 保留原始时间戳**：WorkflowAgent 可以跨进程 suspend/resume，7.1 的 OpenTelemetry bridge 把这些碎片 stitch 成**一个 agent operation**，且保留每个 model/tool span 的原始 timestamp——否则 trace 里的延迟数据会完全失真。
- **类型化决策单次调用完成**：`experimental_decide` 一次调用回答一组具名的 choice / score / boolean / bounding-box 问题，答案带类型（choice 是 option keys 的 union）。Boolean 答案附带 probability，可直接按阈值路由。
- **固定发布节奏**：每月一个 minor（每月 1 日最近的周一，1 月除外），每年 6 月一个 major（替代该月 minor）。前一个 major 提供一年全量支持，之后六个月仅关键安全修复。**AI SDK 5 支持于 2026 年底结束，AI SDK 6 于 2027-06-01 结束。**

### 与前版/竞品的关键差异

| 维度 | AI SDK 7.0 | AI SDK 7.1 |
|------|-----------|------------|
| Harness 适配器 | Claude Code、Codex、Pi | 再加 Cline、Cursor、fx、GitHub Copilot、Grok Build（共 8 个） |
| 中途干预 | 无（等 turn 结束或 abort） | `steer()` step 边界插话 / `queue()` 排队 follow-up |
| 流中错误恢复 | `maxRetries` 仅覆盖流开始前 | `streamRetries` 中途重试，只重跑失败 step |
| 工具集规模 | 全量定义进 prompt | `deferLoading` + `toolSearch()` + code mode（QuickJS sandbox） |
| 视频生成 | `generateVideo` 阻塞式 | `startVideo` / `getVideoStatus` 异步 + 首尾帧 + reference |
| 实时连接 | turn-based，浏览器直连 + 短期 token | + 连续 Live 会话（WebSocket relay / WebRTC）、server-owned、provider-managed |
| 图像/文本批处理 | 无 | `startBatch` / `getBatchStatus` / `getBatchResults` |
| Durable 执行 | WorkflowAgent 仅 stream | + `generate()` 非流式；单 OTel trace |
| 发布节奏 | 无明示固定节奏 | 每月 minor、每年 6 月 major |

### 架构/信息流图

```
                    ┌──────────────────────────────────────┐
                    │          应用层 / UI 层                │
                    │  useChat + WebSocketChatTransport     │
                    │  useRealtime (连续 Live 会话)          │
                    └───────────────┬──────────────────────┘
                                    │ steer() / queue()
                    ┌───────────────▼──────────────────────┐
                    │        Agent 控制面 (7.1 新增)         │
                    │  toolCallConcurrency  prepareStep     │
                    │  onStepError  firstChunkMs            │
                    │  streamRetries                        │
                    └───────────────┬──────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
┌───────▼────────┐        ┌─────────▼─────────┐       ┌─────────▼─────────┐
│ HarnessAgent   │        │   ToolLoopAgent    │       │   WorkflowAgent   │
│ 8 个适配器      │        │  直接工具调用        │       │  可跨进程 suspend  │
│ (Cursor/Codex  │        │  + code mode       │       │  generate()/stream │
│  /Cline/...)   │        │  + toolSearch      │       │  单 OTel trace     │
└───────┬────────┘        └─────────┬─────────┘       └─────────┬─────────┘
        │                           │                           │
        └───────────────┬───────────┴───────────────────────────┘
                        │
        ┌───────────────▼───────────────────────────────┐
        │  Sandbox 层（bash / web-fetch / QuickJS）       │
        │  @ai-sdk/tool-bash · @ai-sdk/tool-web-fetch    │
        │  @ai-sdk/code-mode · Vercel / just-bash sandbox│
        └───────────────────────────────────────────────┘
```

关键观察：**三个 agent 形态收敛到同一条"控制面"**。steering、retries、concurrency、timeout 这些参数在 `generateText`、`streamText`、`ToolLoopAgent`、`HarnessAgent` 上语义一致，这意味着底层 loop 实现已经统一——这是 Vercel 在 7.x 系列里做的最重要的架构收敛。

## 实用评估

### 什么场景值得用

- **跑 ≥10 步的 coding / research agent**：`streamRetries: 2` + `firstChunkMs: 10000` 的组合，直接解决"跑了 8 步，第 9 步 provider 超时全废"这个最常见的生产事故。官方明确说明每次重试保留已完成 step 与 tool results。
- **工具数量超过 ~15 个的 agent**：`deferLoading: true` 让工具定义不占 prompt，`toolSearch()` 在搜索后的下一个 step 才让匹配工具可用。对 RAG 类"工具即 API"的架构是明显的 token 节省。
- **需要用户在生成过程中纠正的 chat UI**：`steer()` 的消息会以 `steering-message` parts 流式返回，并被 `useChat` 加进 assistant message，同时列在每个 step 上——这意味着对话历史是可完整落盘的，不是易失的。
- **语音助手 / 实时翻译**：`streamSpeech` 接受 `streamText` 的 `textStream`，播放可以在模型写完之前开始；`streamSpeechTranslation` 输出 `output-text-delta` 增量。
- **批量分类 / catalog 图片生成**：`startBatch` 返回可序列化 batch reference，不占住请求。

### 什么场景不值得用

- **单轮简单调用**：7.1 的绝大多数价值在 control 面，单轮场景你用不到 steering / retries / concurrency，反而增加心智负担。
- **对 API 稳定性有硬要求的场景**：注意命名——`experimental_steer`、`experimental_decide`、`experimental_startBatch`、`experimental_streamTextLowMemory`、`experimental_streamSpeech`、`experimental_useRealtime` 全是 experimental 前缀。Vercel 的惯例是这些签名会变。
- **平台绑定风险**：`@ai-sdk/sandbox-vercel`、`createVercelNetworkSandboxSession` 是 Vercel 自家 sandbox；harness 适配器也依赖各家 runtime 的 app-server。跨云可移植性不如原生 SDK。
- **需要精确成本预测的场景**：blog 未给出 `streamRetries` 与 `toolSearch` 的成本影响数字，待验证——重试会重复计费失败的 step，toolSearch 本身是一次额外 model step。

### 迁移成本

- **7.0 → 7.1**：minor 升级，`streamRetries`、`toolCallConcurrency`、`firstChunkMs` 都是 opt-in 参数，不改默认行为。`onStepError` 与 `onStepEnd` 的分工需要检查现有回调用的是哪个。
- **6.x → 7.x**：属于 major 跨越。blog 未在本页列出 breaking changes，需要另查 migration guide。注意 AI SDK 6 支持到 2027-06-01，7.1 发布后仍有约 6 个月窗口。
- **引入 HarnessAgent 体系**：新增 `@ai-sdk/harness` + 具体适配器包 + sandbox 包三层依赖，需要先建 sandbox 会话管理。粗估一次性的集成工作量在 1-2 天量级（待验证，取决于是否已有 sandbox infra）。

## 对你的意义

对 Agent + UI 这条线，`WebSocketChatTransport` 是这一版里被低估的一项：它让 `useChat` 走一条持久 WebSocket，支持取消与 **sequence-based resume**。结合 steering，这基本凑齐了"可中断、可续传、可中途改主意"的 chat UI 三件套——这正是 agent builder / visual workflow 类产品最难做、也最容易被用户骂的部分。

具体建议：**立即试用 `streamRetries` + `firstChunkMs` + `toolCallConcurrency` 这三个稳定参数**（它们不是 experimental），它们对现有 ToolLoopAgent 是纯增量收益。HarnessAgent 的五个新适配器建议先观望——除非你的团队确实固化在 Cursor 或 Copilot 上，否则引入 harness 抽象层是在为"可能永远不会发生的迁移"付税。code mode 值得单独做个 spike：把 20+ 工具的工具箱塞进 QuickJS sandbox 由模型写 JS 编排，效果和 token 节省需要实测（待验证）。

另外记一笔发布节奏：**每月 minor、每年 6 月 major**。这意味着从今年起 AI SDK 的升级节奏是日历化的，可以提前排进维护窗口，不必等版本号跳变才发现。

## 关键代码/配置片段

流式中途重试（官方示例，`app.ts`）——注意会重复计费失败的 step：

```ts
const result = streamText({
  model,
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  streamRetries: 2,
});
```

限制工具并发为顺序执行（当后续调用依赖前序副作用时）：

```ts
const result = await generateText({
  model,
  tools,
  prompt: 'Update the file, then read it.',
  toolCallConcurrency: 1,
});
```

首内容超时 + 按 step 覆盖采样参数：

```ts
const result = streamText({
  model,
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: {
    firstChunkMs: 10000, // 10 seconds for first content in each step
  },
});

const agent = new ToolLoopAgent({
  model,
  temperature: 0.7,
  tools,
  prepareStep: async ({ stepNumber }) => {
    if (stepNumber === 0) {
      return { temperature: 0, maxOutputTokens: 300 };
    }
    return {};
  },
});
```

运行中纠正，不打断正在执行的工具：

```ts
const steering = experimental_createSteering();
const result = streamText({
  model: 'openai/gpt-6.2-astra',
  tools: { weather },
  stopWhen: isStepCount(10),
  prompt: 'What is the weather in Paris?',
  experimental_steering: steering,
});

await steering.steer('I meant Paris, Texas.');
steering.queue('Then compare it with the weather in Austin.');
```

Durable agent 的单 trace 配置：

```ts
import { OpenTelemetry, OpenTelemetryIdGenerator } from '@ai-sdk/otel';
import { NodeSDK } from '@opentelemetry/sdk-node';
import { registerTelemetry } from 'ai';

const durable = new OpenTelemetryIdGenerator();
new NodeSDK({ idGenerator: durable, sampler: durable }).start();

registerTelemetry(new OpenTelemetry({ durable }));
```

---
[← Back to Deep Dives](./README.md)
