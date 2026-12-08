---
auto_generated: true
generated_at: "2026-12-08T06:45:43Z"
source_url: "https://openeurollm.eu/blog/prelude-announcement"
signal_type: "significant_update"
---
# Prelude 9B：欧洲公共算力上的第一个全开放权重基础模型 (Prelude 9B: OpenEuroLLM's First Fully-Open Base Model)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-08
>
> **项目/工具**: Prelude 9B（OpenEuroLLM 联合体）
> **链接**: https://openeurollm.eu/blog/prelude-announcement
> **核心定位**: 一个在 Leonardo 超算上训练的 9B 稠密纯文本**基座模型**，把权重、数据、训练配置、代码、W&B 日志、评测分数全部以 Apache 2.0 释放——解决的是"欧洲主权 AI 缺一条可复现、可审计的开源基础模型线"这个问题。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：欧洲公共 AI 计划交出的第一份"全链路可复现"作业，模型本身是基座（base），不是助手。
- **現在值得用嗎**：看场景——如果你要做**多语种（尤其德/挪/芬）下游微调**或研究"数据配方→能力"的因果链，值得立刻拉下来；如果你想找一个能聊天的 9B 模型，现在还不是时候（instruct 版本仍在 WIP）。
- **適合場景**：多语种基座微调、数据混合比例实验、WSD 训练流程复现、欧洲合规/主权部署的前期研究。
- **不適合場景**：直接当 chatbot 上线、高风险决策、需要 tool use / 实时知识、纯中文为主的场景（训练配比仅 20% 分给非英语）。
- **與 Qwen 3-9B 系核心差異**：架构几乎照搬 Qwen 3（36 层稠密、untied embedding、RoPE、WSD），差别不在结构而在**开放程度**——数据配方、中间 checkpoint、训练日志全公开，这在同等规模的开放权重模型里很少见。

## 是什么 / 解决什么问题

过去两年，"开放权重"这个词被稀释得很厉害：放出权重、关掉数据、藏起训练细节，模型能跑但学不到东西。OpenEuroLLM 这次发布的 Prelude 9B 选择了相反的路——它把"开源"定义成了"端到端可复现"：基座模型、pre-anneal / post-anneal checkpoint、中间 checkpoint、训练数据、训练配置与代码、W&B 训练日志、评测结果，全部按 Apache 2.0 放出。

这个选择背后有政治与工程的双重动机。政治层面，欧盟 Digital Europe Programme（grant No 101195233）合资助，目标是给欧洲一条不依赖美中闭源 API 的主权模型供给线；工程层面，他们的赌注是：**真正值钱的不是那 9B 参数，而是 10T token 怎么配、怎么洗、怎么 anneal 的那套配方**——把配方公开，等于让整个欧洲的下游团队站在同一条基准线上。

需要把预期摆正：官方明确写了 Prelude **没有做过指令微调、对齐和安全过滤**，它只做 next-token prediction，没有拒答行为也没有对话能力，官方原话是不应在没有进一步微调和安全措施的前提下当 chatbot 部署。所以这篇分析的对象是"一个基座 + 一套流程"，不是一个产品。

## 技术架构拆解

### 核心设计决策

- **架构跟随而非创新**：官方明确"closely follows the Qwen 3 architecture"——36 层、dense decoder-only、untied embeddings、RoPE、WSD（Warmup-Stable-Decay）学习率调度。这是务实选择：Qwen 3 生态的工具链（transformers / vLLM / SGLang）开箱即用，省掉适配成本，把精力留给数据。
- **自训欧洲分词器**：没有沿用现成分词器，而是自训了 **256k SentencePiece BPE**（另有 128k 变体）针对欧洲语言优化。多语种模型里，分词效率直接决定同样 token 预算下能塞进多少非英语文本——这是"多语种成绩好"的结构性原因之一。
- **算力与数据规模**：在 CINECA 的 **Leonardo** 超算上用 **1,024 张 GPU** 训练，约 **10 万亿（10T）token**。
- **上下文扩展路径**：以 **4K** 上下文训练，再扩展到 **256k**。这是先便宜训、后做长上下文的经典省钱打法。
- **数据配比显式公开**：数据来自 DCLM、Nemotron-CC、FinePDFs、HPLT 3.0、MultiSynt/MT、Starcoder、Olmo-mix、MegaMath、FineMath，覆盖 **35 种语言**；顶层配比是 **80% 英语 + 数学 + 代码**，剩余 **20% 摊给其他语言**。
- **明确的能力边界声明**：知识截止 **2025 年底**，无实时访问、无工具调用，高分语种表现最强，并直言"流利不等于准确"。

### 与前版/竞品的关键差异

| 维度 | 典型"开放权重"9B（如 Qwen 3 系） | Prelude 9B |
|------|------------|------------|
| 权重许可 | 多为 Apache 2.0 或自定义许可 | Apache 2.0 |
| 训练数据 | 通常不公开 | 公开数据目录 + 采集/打包脚本（anneal 阶段数据仍在打包中） |
| 中间 checkpoint | 一般不提供 | 提供 pre-anneal、post-anneal 及中间 checkpoint |
| 训练配置/代码 | 不公开 | oellm-autoexp 代码 + W&B 训练日志公开 |
| 评测透明度 | 报告分数 | 分数 + dashboard + oellm-eval 框架 + JudgeArena |
| 多语种重心 | 中英为主 | 35 语种，德语/挪威语/芬兰语有专项评测 |
| 可用形态 | 通常含 instruct 版本 | 现阶段**仅 base**，instruct WIP |

### 架构/信息流图

```
数据层：DCLM / Nemotron-CC / FinePDFs / HPLT 3.0 / MultiSynt / Starcoder
        / Olmo-mix / MegaMath / FineMath  (35 语种, 80% EN+math+code / 20% 其他)
                 │
                 ▼
分词层：自训 256k SentencePiece BPE（128k 变体可选）
                 │
                 ▼
训练层：Leonardo 超算 · 1,024 GPU · ~10T tokens
        Qwen3 架构：36 层 dense decoder-only · untied embeddings
                    · RoPE · WSD 调度
        4K 上下文 ──扩展──> 256k
                 │
        ┌────────┼─────────────┐
        ▼        ▼             ▼
  pre-anneal  中间ckpt    post-anneal
        └────────┴─────────────┘
                 │
                 ▼
输出：prelude-base (Apache 2.0) ──下游微调──> prelude-instruct（即将发布）
评测：Belebele / Global MMLU / INCLUDE / MultiBLiMP / xHellaSwag
      + 德/挪/芬专项 + 去污染英文基准
```

## 实用评估

### 什么场景值得用

- **多语种下游微调**：官方在 Belebele、Global MMLU、INCLUDE、MultiBLiMP、xHellaSwag 等多语种基准上称 Prelude "consistently among the strongest of the open models evaluated"；社区域/欧洲语言能力是该模型的强项。如果你的业务重心是德语、北欧语言或低资源欧洲语种，这是一个值得做 baseline 的起点。
- **数据配方研究**：80/20 的配比、256k 分词器、anneal 阶段划分——这些都是可测量的设计变量。你可以拿公开的 pre/post-anneal checkpoint 做消融，验证"annealing 阶段到底贡献了多少"。
- **合规/主权场景的前期验证**：Apache 2.0 + 全数据可审计，对需要在本地或欧洲境内部署、且要回答"这个模型训练数据从哪来"的团队是硬性优势。
- **训练流程复现教学**：oellm-autoexp + W&B 日志 + 数据打包脚本，是目前少见的"能真正重跑一遍"的公开材料。

### 什么场景不值得用

- **直接当产品/聊天机器人**：无 instruct 微调、无拒答、无对话能力，官方明文不建议这样部署。等 instruct 版本。
- **中文为主的应用**：训练配比只有 20% 给非英语、且集中在欧洲语言，中文表现并非宣传重点，也没有中文专项评测。
- **需要 tool calling / 实时信息**：知识截止 2025 年底，无实时访问、无工具调用——这对 Agent 类应用是硬伤。
- **每 token 成本敏感的大规模推理**：9B 稠密模型虽然便宜，但相比同价位的 instruct 小模型，你还需要自己补上 SFT + 对齐的工程成本。
- **高风险决策（医疗/法律/金融）**：官方直接排除。

### 迁移成本

- **从 Qwen 3-9B 迁移**：架构几乎一致（36 层、untied embeddings、RoPE、WSD），转换为 transformers / vLLM / SGLang 的路径预期平顺，主要成本在**重新验证分词器行为**（256k vs Qwen 的词表不同，token 预算估算和 prompt 长度都要重算）。
- **从闭源 API 迁移**：属于"新建"而非"迁移"——你需要自建推理栈、自备 SFT 数据、自建安全层，工作量按项目计，不是几天的事。
- **待确认**：官方未给出 Prelude 与具体竞品在相同 benchmark 上的逐项数值对比（分数需查 HF datasets 与 dashboard），因此本文不引用任何"高出 X%"数字。

## 对你的意义

对 Ken 的两条线，这个模型的意义不同：

- **AI 应用线（Agent + UI）**：短期内**跳过**。没有 instruct、没有 tool calling，无法直接进入 Agent 工作流。唯一值得留意的是它未来 instruct 版本若在**非英语多语种 + 低推理成本**上打出差异，可以成为欧洲客户场景的本地化选项。
- **VLA / 研究线**：真正有借鉴价值的是**流程透明化范式**——"数据配比 + 中间 checkpoint + 训练日志全公开"这套做法，恰好是 VLA 领域目前缺失的。你在追踪的触觉 VLA 工作大多只放权重和论文，如果某个团队愿意照这个模板公开数据配方，你的复现成本会断崖式下降。这可以作为一个观察指标：**下一个 VLA 基座模型是否开始公开 annealing 配方**。
- **跨领域信号**：开源模型正在进行"从权重开放 → 流程开放"的第二次分层。Qwen 3 定义了架构基准，Prelude 定义了透明度基准；下一个阶段大概率是"评测开放"（JudgeArena 这类工具的出现已经指向这里）。

具体建议：**观望 + 小规模试拉**。现在花两小时把 prelude-base 拉下来，用 vLLM 跑一遍你手上的德语/北欧文本，感受分词效率与多语种质量；等 instruct 版本落地再评估是否进入生产候选。

## 关键代码/配置片段

官方给出三点开箱兼容的推理路径（原文）：

```
Prelude works out of the box with transformers, vLLM and SGLang.
```

模型与 checkpoint 的公开入口（原文链接）：

```
Models:
  prelude-base        https://huggingface.co/openeurollm/prelude-base
  prelude-pre-anneal  https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal
  prelude-post-anneal https://huggingface.co/openeurollm/prelude-base/tree/post-anneal
  prelude-instruct    (WIP, coming soon)

Code & logs:
  https://github.com/OpenEuroLLM/oellm-autoexp/
  https://wandb.ai/openeurollm-project/baby_9b_dense

Data:
  https://github.com/OpenEuroLLM/training-data-catalogue/
  https://github.com/OpenEuroLLM/training-data-collection/tree/main/baby
  https://github.com/OpenEuroLLM/training-data-packer/

Evaluation:
  https://huggingface.co/datasets/openeurollm/prelude-base-eval-scores
  https://github.com/OpenEuroLLM/oellm-eval/
  https://github.com/OpenEuroLLM/JudgeArena
```

> TODO: 官方 blog 未给出逐项 benchmark 分数数值，具体 Belebele / Global MMLU / INCLUDE 得分需从 `prelude-base-eval-scores` 数据集与 dashboard 读取后补充；annealing 阶段训练数据仍在打包中，完整数据复现尚不可行。

---
[← Back to Deep Dives](./README.md)
