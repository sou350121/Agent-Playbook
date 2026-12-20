---
auto_generated: true
generated_at: "2026-12-20T08:00:45Z"
source_url: "https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/"
signal_type: "significant_update"
---
# Gemini Decision 2：把「判断」从生成为里抽出来，单步打分登顶 Artificial Analysis Decision Index (Gemini Decision 2: A Frontier Decision Model)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-20
>
> **项目/工具**: Gemini Decision 2（Google DeepMind / DeepMind Blog）
> **链接**: https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/
> **核心定位**: 一个「不生成文字」的判定模型——输入文本/图像/音频/视频/PDF，直接返回每个选项的概率分，一次请求可并行打上百个 yes/no、多选或 rubric 题，主打 agent 路由、工具选择、重排与合规打分。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：Decision 2 是 Gemini 的「判定层」新版本——不进生成环节，毫秒级对一堆固定问题输出概率分，官方称登上 Artificial Analysis Decision Index 榜首（79 分，+13 分）。
- **现在值得用吗**：看场景。你的 pipeline 里有大量「分类 / 质检 / 排序 / 路由」这类是非题，且这些调用目前用大生成模型在烧 token → 值得立刻试；如果你的任务本质是「写」而不是「判」→ 不相关。
- **适合场景**：Agent 工具选择与模型路由、RAG 重排、合同/PDF 与长对话的 rubric 合规检查、音视频内容打分、图像/视频屏幕状态核验。
- **不适合场景**：需要产出自由文本的生成任务；需要多轮推理链才给结论的复杂任务；对单次输入 256K 以上上下文的需求。
- **与前版核心差异**：AA Decision Index 79 分（并列第一，官方称较前版 +13 分）、端到端 API 延迟 120–170ms、原生支持文本/图像/音频/视频/PDF 多模态判定；价格不变（$0.10/1M 输入 token，输出 $0）。

## 是什么 / 解决什么问题

生成式模型回答一个问题的方式是「逐字写出来」——哪怕你只想知道「这个文档是不是合同」「这条评论该不该拦」，它也要先生成一段文字，再让你从文字里解析出 yes/no。这条路径在规模化场景里有两个硬伤：**慢**（token 一个接一个）、**贵**（输出 token 要计费，thinking token 还可能浮动）。

Gemini Decision 2 走的是另一条路。它接受你的输入（文本、图像、音频、视频或 PDF）加上一组**固定问题**，然后**一步**直接返回每个选项的概率分。你可以对**同一份共享输入**问几百个 yes/no、多选或 rubric 打分题，全部在毫秒内返回。官方原话：Unlike generative models that write out text word by word, a decision model takes your input ... along with fixed questions and directly returns probability scores for each option in one step.

这个方向并不是今天才开始。Google 上个月才上线 Gemini Decisions API，官方称上线至今（含 Google 内部团队与外部开发者）已经通过 API 打了 **超过 300 亿次判定**。Decision 2 是在这条已跑起来的赛道上做的一次能力升级：更强、更快、原生多模态。

## 技术架构拆解

### 核心设计决策

- **判定≠生成**：模型不产出自由文本，只产出「每个选项一个概率」。这让输出 token 成本归零（$0/输出 token），并让延迟压到 120–170ms。
- **共享输入只计费一次**：同一份 input 上问多少个问题都只按输入 token 计一次费，所以「一次输入，几十个合规检查」在经济上是合理的。
- **并行多题**：一次请求可以混搭 noul（yes/no）、choice（多选）、score（rubric 打分）三种题型，不必拆成几十次 API 调用。
- **原生多模态**：文本、图像、音频、视频、PDF 都在同一套判定语义下，官方举的例子包括「不看转录直接给客服录音分类」「直接对视频帧打分」。
- **校准概率**：文档提到迁移时需看 calibration-migration 指南——说明输出是**校准过的概率**而非硬分类，调用方需要按阈值自行决策（阈值如何选是集成时的关键，官方未在 blog 里给出默认建议，见 TODO）。

### 与前版 / 竞品的关键差异

| 维度 | Gemini Decision 1（前版） | Gemini Decision 2（本版） |
|------|------------------------|--------------------------|
| Artificial Analysis Decision Index | 官方称较本版低 13 分 | **79 分，并列第一** |
| 端到端 API 延迟 | 未在本文给出 | **120–170 ms** |
| 多模态支持 | 未在本文说明 | 原生文本/图像/音频/视频/PDF |
| 长上下文 | 未在本文说明 | 支持到 **256K tokens** |
| 价格 | $0.10 / 1M 输入 | **$0.10 / 1M 输入，$0 输出（不变）** |
| 提升最明显的五块 | — | 多步推理、256K 长上下文评测、rubric 打分、多语言理解、原生多模态 |
| 可用入口 | AI Studio | AI Studio + Gemini for business（public preview）+ OpenRouter/LangChain/Vercel/LiteLLM/Pydantic AI/Pipecat/LiveKit/OpenCode 等 |

### 架构 / 信息流图

```
  共享输入 (text / image / audio / video / PDF, ≤256K tokens)
        │
        ▼
  ┌──────────────────────────────────────────┐
  │          Gemini Decision 2 (一步判定)      │
  │  questions: [noul?, choice?, score?, ...] │  ← 一次请求可并行上百题
  └──────────────────────────────────────────┘
        │
        ▼
  每个问题的概率 / 选项 / 分数 + confidence
        │
   ├─→ 阈值分流：高置信度自动通过 / 低置信度转人工
   ├─→ Agent 路由：该调哪个工具 / 该上调哪个模型
   ├─→ RAG 重排：候选文档一次性打分排序
   └─→ 合规 rubric：合同、长对话、音视频质检
```

## 实用评估

### 什么场景值得用

- **Agent 路由与工具选择**：官方明确列出这是核心应用——「让 agent 判断何时调工具、把 query 路由到更快的 Gemini 模型、或升级到更深推理」。判定层负责「该不该做/走哪条路」，生成层才负责「怎么做」。
- **RAG 重排**：一次性给候选文档/商品打分，替代逐条 LLM 重排的 N 次调用。
- **合规与 rubric 打分**：官方举例——**100 份 PDF 合同在不到 1 秒内扫完，标出 97 份已签、3 份未签**，并高亮缺失的供应商签名。这类「规则多、每题都要答」的任务正是并行判定的甜区。
- **音视频与屏幕核验**：官方场景包括「agent 点击前核验屏幕状态」「直接对视频帧打分」；还举了一个 **10 个并行 yes/no 检查、9.7 秒打 2,330 次判定**的视频例子。
- **长对话 / 长文档多题体检**：一份 256K 以内的对话历史，可同时丢几十个合规与 rubric 检查。

### 什么场景不值得用

- **要产出文本的任务**：Decision 2 不生成内容，写邮件、写总结、写代码都不归它管。
- **需要生成链路才能完成的复杂推理**：它不是思维链模型，是「给定问题打分」。需要「先想再说」的开放性任务别指望它。
- **单一问题、低并发的场景**：Decision 2 的 ROI 来自「一份输入、许多问题、并行」。只问一个是非题，直接让生成模型顺手答可能更简单（虽然更慢更贵，但省一次集成）。
- **超过 256K 上下文**：官方标称支持到 256K，超长输入需要先切分。
- **对置信度阈值敏感且缺乏标注数据的团队**：输出是校准概率，阈值需要自己标定；迁移文档提示要看 calibration-migration，说明这一步有坑。
- **平台依赖**：目前 AI Studio / Gemini for business public preview / 第三方框架集成；billing 与配额依赖 Google 账号体系。

### 迁移成本

- **从 Decision 1 升级**：官方说只需把 model code 改成 `gemini-decision-2`，然后按 migration guide 处理**校准（calibration）**——概率分布可能变化，阈值需要重标定。工作量主要是「重跑一次标定集」。
- **从自研分类器 / 生成式判定迁移**：把原来的 prompt 拆成「共享 input + 一组 questions」，改用 `client.decisions.create(...)`。核心工作量是把「问答」改写成「结构化问题集」，不算大，但要重新定义阈值和 fallback 逻辑。

## 对你的意义

你手上有一条 AI App 监控 + 精選策展的流水线——每天要在几十条候选里做「这份值不值得深挖」「该进哪个目录」「这条该不该入 backlog」这类**非此即彼 + 打分**的判断。这正是 Decision 2 的用途。

具体建议：**观望→尽快小范围试**。先挑一段现有 pipeline 里「用生成模型做分类/筛选」的步骤（比如 deep dive 候选的入库 gate、日报条目的优先级打分），把它的 prompt 拆成一份 input + 若干 yes/no 和 rubric 问题，量一下两件事：一是判定准确率对不对得上现在的 LLM 分类，二是 120–170ms 的延迟和 $0.10/1M 输入的价格能不能把你那一步的成本和耗时打下来。如果这两个数字成立，再把它扩到 RAG 重排和「高置信度自动过、低置信度转人工」的分流——也就是你真的能省下人工复核。

值得注意的一点：这套东西的价值不在「又一个模型」，而在**给 agent 加了一层廉价、快速、可并行的决策面**。agent 的瓶颈常常不是「会不会写」，而是「该不该做、先做哪个」——判定模型的定位就在那个缝里。

## 关键代码 / 配置片段

官方给出的示例：一次请求对同一段视频并行做 yes/no、多选、rubric 打分三种题。

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
 model="gemini-decision-2",
 input=[
  {
   "type": "video",
   "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
   "mime_type": "video/mp4",
   "resolution": "low",
  },
 ],
 questions={
  "has_fire": {
   "type": "noul",
   "instructions": "Does the video show fire or flames?",
  },
  "format": {
   "type": "choice",
   "instructions": "Classify the video format.",
   "criteria": {
    "advertisement": "Product ad or commercial.",
    "tutorial": "How-to guide or walkthrough.",
    "news": "News report or interview.",
   },
  },
  "action_intensity": {
   "type": "score",
   "instructions": "Rate the visual action intensity of the clip.",
   "criteria": [
    "Calm scene with minimal motion.",
    "Moderate movement or cuts.",
    "Fast-paced action with dramatic effects.",
   ],
  },
 },
)

print("has_fire:", round(result.answers["has_fire"].noul, 2))
print("format:", result.answers["format"].choice)
intensity = result.answers["action_intensity"]
print(f"intensity={intensity.score:.2f} confidence={intensity.confidence:.2f}")
```

> TODO: 输出概率的校准方法、默认阈值建议、以及 `gemini-decision-2` 在第三方框架（LangChain / Vercel AI SDK / LiteLLM）里的具体调用方式，本文未从官方 docs 核实（docs 页面正文未渲染成功），需以 https://aistudio.google.com/docs/decisions-api 为准。

---
[← Back to Deep Dives](./README.md)
