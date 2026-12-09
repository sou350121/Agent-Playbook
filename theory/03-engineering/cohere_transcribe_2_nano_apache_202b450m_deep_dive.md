---
auto_generated: true
generated_at: "2026-12-09T03:30:45Z"
source_url: "https://cohere.com/blog/transcribe-2"
signal_type: "blog_post"
---
# Cohere Transcribe 2 + Nano：开源 ASR 首次坐上综合榜首 (Cohere Transcribe 2 & Nano: Open-Weight ASR Takes the Top Seat)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-09
>
> **项目/工具**: Cohere Transcribe 2 / Transcribe 2 Nano
> **链接**: https://cohere.com/blog/transcribe-2
> **核心定位**: 一个 2B 参数的开源（Apache 2.0）语音识别模型，在 Hugging Face Open ASR Leaderboard 的英文与多语种两条赛道上同时成为排名第一的 open-weight 模型——这是 Whisper 时代以来开源 ASR 最明显的一次反超。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Cohere 把 ASR 从「能跑」推到「能在真实噪声、远场、口音、语码切换下稳定跑」，并且完全开源权重。
- **現在值得用嗎**：值得——尤其是你要做自托管、多语种、或需要词级时间戳的语音应用；如果你的需求是纯英文实时转写且已有 Whisper 流水线，收益主要是精度而不是架构。
- **適合場景**：本地/私有云转写、会议与客服录音（长音频）、多语种与口音鲁棒性要求高的产品、需要 word-level timestamps 的字幕/对齐任务。
- **不適合場景**：只训练了 14 种语言——你需要粤语、泰语、印地语等语种请先测；极端低延迟流式场景仍需实测；商用 API 的运维托管、SLA、按需弹性它不提供。
- **與 Whisper large-v3 核心差異**：英文 7 数据集平均 WER 4.39% vs 4.50%（官方榜单口径），且 CHiME-6 远场多人对话 13.26% vs 20.29%——差距主要出现在「难听」的场景，而不是干净录音。

## 是什么 / 解决什么问题

过去两年，开源语音识别的基本盘是 Whisper：模型够大、语种够多、生态够肥，但它在远场麦克风、多人重叠说话、强口音和语码切换（一句话里中英混说）这些真实条件下退化明显。产品团队的做法通常是「Whisper + 后处理 + 换更大的模型」，或者在关键场景切到闭源 API。

Cohere Transcribe 2 的发布，正面攻击的就是这个退化区间。按照 Cohere 官方博客，这次同时放出两个权重：

- **Transcribe 2**：2B 参数的旗舰，官方称在所有评测过的英文与多语种基准上取得「任何开源模型中最低的 WER」，包括远场音频、长音频、带口音英语和语码切换。
- **Transcribe 2 Nano**：450M 参数，官方称其精度与原版 Cohere Transcribe（03-2026）相当，而体积只有四分之一，且在英文上超过 ElevenLabs Scribe v3 与 Mistral Voxtral Mini Transcribe 3 等商用 API。

两个模型都是 Apache 2.0，可以端侧、自有云或 Cohere Model Vault 部署，也可通过 OpenRouter 调用，定价为每秒音频 0.000025 美元（Transcribe 2）与 0.00000833 美元（Nano）。权重发布在 Hugging Face，伴有一个在线试听 Space。

真正值得注意的不是「又一个模型超过了 Whisper」，而是**它把开源 ASR 的竞争重心从「干净基准」搬到了「脏数据基准」**——CHiME-6、URGENT 2024、Voices-in-the-Wild、FAASR 远场榜，这些才是落地时真正卡人的地方。

## 技术架构拆解

### 核心设计决策

- **FastConformer 变体 + GQA Decoder**：架构是 conformer 的 encoder-decoder，但用上了新版的 FastConformer（加入了 RoPE 位置编码、RMSNorm、SwiGLU），解码器使用分组查询注意力（GQA）。这是典型的「在 Transformer 谱系里做推理效率优化」路线，而非追求全新架构。
- **从零训练（trained from scratch）**：官方明确写出训练目标是「对输出 token 的监督交叉熵」，没有走 Whisper 蒸馏或微调的捷径。这解释了为什么它的失败模式与 Whisper 系不同——不是继承了 Whisper 的偏置。
- **时间戳用 Bayes Risk CTC**：词级时间戳不是靠对齐后处理拼出来的，而是在训练目标里内建。官方宣称这是 best-in-class 的 word-level timestamp 精度。对字幕、卡拉 OK、检索对齐类应用来说，这一项比 WER 更直接影响体验。
- **输入走 log-Mel 频谱**：标准路线，工程上意味着你的前端预处理可以沿用现有 ASR 流水线。
- **自动语种检测 + verbatim / clean 双模式**：同一个模型可输出「一字不落的逐字稿」或「去口水词、去重复的整理稿」。这是一个产品层面的取舍被做进了模型参数里，而不是在后处理里打补丁。

### 与前版/竞品的关键差异

以官方博客给出的 Hugging Face Open ASR Leaderboard 与专项榜单数据为准（WER %，越低越好）：

| 维度 | Whisper large-v3 | Cohere Transcribe (03-2026) | Cohere Transcribe 2 | Transcribe 2 Nano |
|------|------------------|------------------------------|---------------------|-------------------|
| 参数量 | 约 1.5B（large 系列） | 2B | 2B | 450M |
| 英文 7 数据集平均 | 4.50 | 待查 | **4.39** | 5.22 |
| 六种欧洲语言平均 | 4.50 | 3.62 | **2.55** | 3.77 |
| FLEURS 14 语种平均 | 明显更高（官方称低 40%+） | 待查 | **2.99** | 待查 |
| CHiME-6 远场多人 | 20.29 | 15.67 | **13.26** | 14.92 |
| URGENT 2024 | 13.73 | 9.50 | **6.76** | 8.70 |
| 长音频 6 数据集 | 待查 | 待查 | **7.77** | 8.20 |
| 阿拉伯语 OU-Arabic 榜 | 待查 | 被超越 | **19.96** | 22.29 |
| 许可证 | MIT | 待查 | **Apache 2.0** | **Apache 2.0** |

几个关键的对照数字，全部出自官方博客：

- 英文 7 数据集：4.39%，比原版 Cohere Transcribe 低 1.87 个百分点，比 Whisper large-v3 低 3.45 个百分点。
- 六种欧洲语言：2.55%，官方措辞是「even edging out MAI-Transcribe-2」（2.79%）。
- CHiME-6：13.26%，比 ElevenLabs Scribe v3 低 38%，比 Whisper large-v3 低 35%。
- 远场榜 FFASR：排名第一，领先第二名 Ishiki-ASR-1.0（一个 13.31B 的集成模型）2.21 个百分点。
- 语码切换 SwitchLingua：7.05%，比 NVIDIA Nemotron 3.5 Transcribe 少 64% 的错误，仅落后微软 MAI-Transcribe-2（5.31%）。

需要注意一个反向信号：在 Voices-in-the-Wild-Bench 上，微软 MAI-Transcribe-2 拿到 3.44%，明显优于 Transcribe 2 的 4.86%；在 URGENT 2024 上两者也接近（6.64% vs 6.76%）。也就是说，**「全面最强」需要打折扣——它在多数难场景领先，但并非每个榜单都第一**。

### 架构/信息流图

```
 音频波形
    │
    ▼
[log-Mel 频谱前端]  ← 可复用现有流水线
    │
    ▼
[FastConformer Encoder]  (RoPE + RMSNorm + SwiGLU)
    │
    ├──► [GQA Decoder] ──► 转写文本 (verbatim / clean 模式)
    │                        ▲
    │                        │ 自动语种检测 (14 语种)
    │
    └──► [Bayes Risk CTC 头] ──► 词级时间戳
```

两种规模的模型共享同一架构族：2B 的旗舰负责精度顶点，450M 的 Nano 负责端侧/低成本。部署面分三路：HF 权重自托管 → OpenRouter 按秒计费 → Cohere Model Vault。

## 实用评估

### 什么场景值得用

- **会议 / 客服录音转写**：长音频数据集上 2B 模型 7.77% WER，比 Nemotron 3.5 少约 9% 错误；CHiME-6 的远场多人场景正是会议室麦克风的真实形态。
- **多语种产品**：14 语种覆盖英法德意西葡希荷波 + 中日韩越 + 阿拉伯语，FLEURS 平均 2.99%，对做欧洲市场的团队是明显的降配成本机会。
- **字幕 / 检索对齐**：词级时间戳内建在训练目标里，省掉一整套强制对齐（forced alignment）组件，工程复杂度直接减一层。
- **私有化 / 端侧**：Apache 2.0 + 450M Nano 意味着可以在边缘设备上跑，这对医疗、法务、金融这类不能把音频送出去的场景是硬需求。
- **中英混说场景**：语码切换是中文团队做双语产品的日常痛点，SwitchLingua 上仅次于微软，好于其他开源模型。

### 什么场景不值得用

- **小语种长尾**：只训练了 14 种语言，而且官方语言清单里没有泰语、印地语、土耳其语等。要这些请继续用 Whisper 或专门的商业 API。
- **极低延迟流式**：官方博客通篇是离线批量口径的 WER 与吞吐，没有给流式延迟数据。实时字幕产品需要自己在目标硬件上测 RTF 与首字延迟，别直接假设。
- **需要托管 SLA 的团队**：OpenRouter 只是路由层，真正的运维（扩缩容、监控、故障转移）还是要自己做，和调用 ElevenLabs 是两种成本结构。
- **对 whisper.cpp 生态深度依赖的项目**：工具链、量化格式、移动端封装都要重做一遍。

### 迁移成本

从 Whisper 迁到 Transcribe 2，大致分三层：

| 改动层 | 工作量 | 说明 |
|--------|--------|------|
| 推理封装 | 低-中 | HF `transformers` 可直接加载；但依赖较新的 CohereLabs 模型代码，老版本库需升级 |
| 前端预处理 | 低 | 同为 log-Mel，采样率与窗长需对齐文档 |
| 后处理/对齐 | 低（反而减少） | 词级时间戳内建，可删除原有对齐模块 |
| 流式改造 | 中-高 | 若要流式，需自行设计 chunk 策略并实测 |
| 部署/硬件 | 中 | 2B 需要 GPU 级显存才能跑到批量吞吐；Nano 是 450M，CPU/端侧可尝试 |

对已有 Whisper 流水线的团队，建议先做**并线 A/B**：同一批真实录音分别跑 Whisper large-v3 与 Transcribe 2，比较你自己场景下的 WER 与人工可读性，而不是照搬榜单。官方也补充了人对人偏好评测，声称在所有开源对比中胜出，并优于部分闭源模型——但这类评测的样本与评分细节未公开，属于**厂商自测口径，待第三方复现**。

## 对你的意义

Ken 的两条线里，这条落在「AI 应用开发」侧，但要提醒一句：**它的价值不在语音功能本身，而在「多模态输入的最后一公里」被打通了**。

如果你的 Agent UI 或 RAG 工具链里要摄入会议、访谈、播客这类音频语料，过去最脏的环节就是转写质量——WER 高的地方，检索和总结全都跟着错。一个自托管、Apache 2.0、词级时间戳内建、中英混说表现不错的模型，意味着你可以把「音频 → 带时间锚点的结构化文本」做成一个本地服务，和你的 search index 直接对接，不必把数据交给第三方。

具体建议：

- **立即试用**：用 Nano 在 CPU 上跑一个自家音频的小样本，看中文精度和延迟。如果 Nano 的中文够用，你就免费获得了一条无需 GPU 的语料摄入管道。
- **观望的部分**：中文/日文/韩文的独立 benchmark 官方没有单独给数，博客的中文相关证据只有「训练语料包含 Mandarin」。中文精度必须自测，别拿英文 4.39% 直接推理。
- **跳过**：如果你的链条里目前没有音频输入，这次发布可以等下一次。

从 VLA 的角度看还有一点值得留意：远场多人语音理解对具身智能的语音指令层同样重要（机器人听到的永远是「难听」的音频——回声、遮挡、远场）。CHiME-6 这类场景的进展，会以很低的成本迁移到机器人语音前端。

## 关键代码/配置片段

官方发布页给出的接入信息（引自 Cohere 博客）：

```text
Model ID:      cohere-transcribe-2.0
               cohere-transcribe-2.0-nano
License:       Apache 2.0
Weights:       https://huggingface.co/CohereLabs/cohere-transcribe-2.0
Online demo:   https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0
OpenRouter:    $0.000025 / sec audio  (Transcribe 2)
               $0.00000833 / sec audio (Transcribe 2 Nano)
```

模型卡上的能力清单：

```text
Input:   audio waveform -> log-Mel spectrogram
Output:  transcribed text; timestamps
Extras:  automatic language detection
         verbatim / clean transcription modes
```

> TODO: 具体推理调用的 Python 代码片段官方博客正文未给出，需查阅 Hugging Face 模型卡的官方示例后补全；此处不编造 API 用法。

---

[← Back to Deep Dives](./README.md)
