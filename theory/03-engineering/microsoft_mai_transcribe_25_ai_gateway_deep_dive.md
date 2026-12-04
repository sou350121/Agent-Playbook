---
auto_generated: true
generated_at: "2026-12-04T11:01:42Z"
source_url: "https://vercel.com/changelog/mai-transcribe-2-5-now-available-on-ai-gateway"
signal_type: "blog_post"
---
# Microsoft MAI-Transcribe-2.5 上架 Vercel AI Gateway：一小时音频 6 秒转写，语音前端正式生产化 (MAI-Transcribe-2.5 on Vercel AI Gateway: 1-Hour Audio in Under 6 Seconds)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-04
>
> **项目/工具**: Microsoft MAI-Transcribe-2.5（通过 Vercel AI Gateway 调用）
> **链接**: https://vercel.com/changelog/mai-transcribe-2-5-now-available-on-ai-gateway
> **核心定位**: 微软自研的语音识别模型正式进入 AI Gateway，把「录音转文字」从独立服务变成可直接嵌进 AI SDK 流水线的标准模型调用——带说话人分离、万级自定义关键词、65 语种，且一小时音频 6 秒内出结果

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句話定位**：MAI-Transcribe-2.5 是微软 AI 出品的语音转写模型，现通过 Vercel AI Gateway 以 `microsoft/mai-transcribe-2.5` 模型名调用，一次 `transcribe()` 就拿回全文与分段。
- **現在值得用嗎**：值得——前提是你已经在用 Vercel AI SDK / AI Gateway 生态，且主要处理「录音文件批量转写」而非毫秒级实时字幕（实时另有 Streaming 版本）。
- **適合場景**：会议纪要、访谈转写、客服通话分析、需要专有名词高准确率的垂直领域（医疗/法务/产品名）。
- **不適合場景**：需要完全离线/私有部署的强合规场景；只做极短句、对单价极度敏感的高并发场景（应做成本实测）。
- **與前版/同类核心差異**：说话人分离 + 单请求 10,000 自定义关键词 + 多语种榜单第一，且是「网关里的一等公民」，不再需要单独对接一家 ASR 厂商。

## 是什么 / 解决什么问题

语音转写长期是 AI 应用里最"脏活"的一环：你有一个清晰的文本 LLM 流水线，但一旦要处理音频，就得另接一家 ASR 服务、另学一套 SDK、另管一份鉴权与配额，再把结果拼回主流程。Vercel 这次的动作，本质是把这块"外部依赖"收编进 AI Gateway——和文本模型一样，用同一个 `ai` 包、同一个网关密钥、同一套用量与成本报表来调用。

模型侧，MAI-Transcribe-2.5 来自 Microsoft AI。它不是一个通用"语音助手"，而是定位在"录音转写"这个具体任务上，并针对生产环境的三个老痛点做了明确强化：**多语种准确率、说话人分离、专有名词识别**。Vercel 在 changelog 里直接给出了量化口径：「一小时音频在六秒内处理完成，覆盖 65 种语言」「支持单请求最多 10,000 个自定义关键词」「面向会议、访谈、客服通话等多说话人录音提供说话人分离」。

这三条合起来，解决的其实是"转写结果能不能直接进下游"的问题——没有说话人分离，会议纪要要人工标注谁说的；没有关键词，医疗/法务术语会被同音词吞掉；没有速度，批量处理几百小时录音的账单和等待都难以接受。

## 技术架构拆解

### 核心设计决策

- **双模型分层：文件版 + 流式版。** 文件批量用 `microsoft/mai-transcribe-2.5`（65 语种），实时字幕走 `microsoft/mai-transcribe-2-streaming`（WebSocket、60 语种、逐段返回 partial transcript）。把"高精度离线"与"低延迟在线"拆成两个模型，而不是让一个模型两头兼顾。
- **说话人分离（diarization）内建，而非后处理。** 转写结果直接带 speaker 归属，省掉"先转写再用另一模型做 diarization"的两段式流水线。
- **关键词注入（up to 10,000/request）作为准确率杠杆。** 针对产品名、医学术语、法务名词、客户名等"领域专有词"场景做定向纠偏——这是把"通用 ASR 错专有名词"的行业顽疾交给用户显式配置解决。
- **网关层统一治理。** AI Gateway 提供重试、故障转移、用量与成本追踪、预算上限（budget for API keys）、路由规则、零数据保留（ZDR）等能力；模型价格反映厂商原价、不加价，BYOK 亦不收平台费。

### 与前版/竞品的关键差异

| 维度 | 传统做法（自接 ASR 厂商） | 现在（MAI-Transcribe-2.5 on AI Gateway） |
|------|--------------------------|------------------------------------------|
| 接入方式 | 单独 SDK + 单独密钥 + 单独配额 | 同一个 `ai` 包、同一个网关密钥 |
| 说话人分离 | 常需额外模型或后处理拼接 | 内建，输出直接带 speaker |
| 专有名词 | 依赖模型固有词表，常错 | 单请求可注入最多 10,000 个关键词 |
| 实时 vs 批量 | 往往单一产品取舍 | 文件版 + Streaming 版各司其职 |
| 成本与观测 | 各自仪表盘 | 网关统一用量/成本报表 + 预算上限 |
| 数据保留 | 因厂商而异 | 网关支持 Zero Data Retention |

### 架构/信息流图

```
录音文件 (mp3/wav/...)
        │
        ▼
  Vercel AI SDK: transcribe({ model, audio })
        │
        ▼
   Vercel AI Gateway  ──(重试/故障转移/预算/ZDR)──►  Microsoft MAI-Transcribe-2.5
        │
        ▼
  { text, segments }  ← 全文 + 分段(含说话人归属)
        │
        ├─► 直接喂给下游文本 LLM 做会议纪要/摘要
        └─► 落库 / 检索 / 客服质检

实时路径（可选）:
麦克风流 ──WebSocket──► MAI-Transcribe-2 Streaming ──► partial transcripts
```

## 实用评估

### 什么场景值得用

- **会议与访谈纪要自动化**：说话人分离 + 多语种，让"谁说了什么"直接结构化，人工只需校对。
- **客服通话分析**：批量转写 + 关键词注入（品牌、产品线、法律话术），可直接做质检与意图抽取。
- **垂直领域转写**：医疗、法务等专有名词密集场景，用 10,000 关键词列表显著降低同音误识。
- **已在 Vercel AI Gateway 上的团队**：几乎零迁移成本，复用现有网关治理即可上线。

### 什么场景不值得用

- **需要本地/私有部署**：这是托管 API，数据要出机房；强合规离线需求不适用（网关虽支持 ZDR，但仍为第三方处理）。
- **极致低延迟实时字幕**：文件版面向"转写录音"，实时要切 Streaming 版且为 60 语种，能力/精度口径不同。
- **对单价极度敏感的高并发短句**：长音频吞吐强、但短句高频调用的单位成本需自行实测；关键词/说话人分离等能力也会影响计费口径（待确认）。

### 迁移成本

- 若已在用 Vercel AI SDK：基本是把模型名换成 `microsoft/mai-transcribe-2.5`、`transcribe()` 调用即成，迁移成本接近于零。
- 若从其他 ASR 厂商迁入：需要重写调用层、重建鉴权与配额、以及把输出格式（尤其是 speaker segments 与关键词配置）对齐；工作量取决于现有后处理逻辑，预估 1–3 天。

## 对你的意义

对 Ken 的两条线来看，这条更新更贴近 **AI 应用工程线**：

- 如果你在做 Agent + RAG 类应用，且链条里有语音输入（语音笔记、会议、客服），现在可以用「一个 SDK 打通文本 + 语音」，少维护一座"外部 ASR 服务"的孤岛——这是典型的"少一个依赖就少一类故障"。
- 对 **VLA / 具身**方向，短期内关系不大；但"多模态输入的转写前端"在未来若涉及语音指令 + 视频理解，可作为参考组件，而不是主线。

**建议**：立即小试。用一段真实会议录音跑一次 `transcribe()`，把 speaker segments 直接喂给你的文本模型做纪要，验证"转写+分离"能否省掉人工标注环节；若命中率高，再考虑批量化。

## 关键代码/配置片段

以下引自 Vercel changelog 原文的调用示例（真实代码，未改编）：

```ts
import { experimental_transcribe as transcribe } from 'ai';
import { readFile } from 'node:fs/promises';

const { text, segments } = await transcribe({
  model: 'microsoft/mai-transcribe-2.5',
  audio: await readFile('meeting.mp3'),
});

console.log(text);
```

> 注：`segments` 内含分段信息（据 changelog，支持说话人分离的录音场景）。关键词注入与 Streaming 的具体参数字段，官方 changelog 未给出代码示例。

## 📌 收尾校验（数据来源与不确定项）

- 语言数、速度、关键词上限、榜单名次均引自 Vercel changelog 原文（「一小时音频六秒内」「65 语种」「10,000 自定义关键词」「FLEURS 64 语种第一 / David AI 多语种榜第一 / WildASR 最低错误率」）。
- `> TODO: 具体定价（每音频分钟费用）、关键词参数 API 字段名、Streaming 版价格需查 Vercel AI Gateway 模型页确认。`
- `> TODO: #1 榜单口径为 Vercel 引用第三方 benchmark，未附论文，属厂商/平台宣称，宜以自有样本复核。`

---
[← Back to Deep Dives](./README.md)
