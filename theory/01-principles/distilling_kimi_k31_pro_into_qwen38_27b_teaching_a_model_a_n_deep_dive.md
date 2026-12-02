---
auto_generated: true
generated_at: "2026-12-02T08:01:08Z"
source_url: "https://www.together.ai/blog/distilling-kimi-into-qwen"
signal_type: "significant_update"
---
# 用 260 美元把大模型能力「灌」进 27B 小模型：Together 的 Lao 语言蒸馏实战 (Distilling Kimi-K3.1-Pro into Qwen3.8-27B)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-02
>
> **项目/工具**: Together Post-Training（基于 Qwen3.8-27B LoRA 蒸馏 Kimi-K3.1-Pro）
> **链接**: https://www.together.ai/blog/distilling-kimi-into-qwen
> **核心定位**: 用 off-policy 蒸馏 + 混合数据防遗忘，把一个大模型在某个窄任务上的能力低成本迁到小模型上，且不破坏它原有的邻近技能

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：Together 用约 3,800 条教师模型翻译数据，把 Kimi-K3.1-Pro 的「老挝语翻译」能力蒸馏进 Qwen3.8-27B，学生达到教师 93% 的 chrF++ 分数，同时保住了原本的中泰邻近语言能力
- **现在值得用吗**：看场景——如果你有一个「小模型在某窄任务上系统性翻车、大模型轻松解决」的 gap，这套流程是目前最便宜、最可复现的补法（全部实验 260 美元）
- **适合场景**：多语言/垂直领域补缺口、把昂贵大模型的一项能力固化到常驻小模型、LoRA 级后训练的入门范式
- **不适合场景**：教师与学生不共享 tokenizer 且需要 token 级概率对齐（要做 on-policy 蒸馏）的场景；需要全面提升模型通识能力的场景；不能接受 LoRA 适配器部署复杂度的生产环境
- **与前版/竞品核心差异**：不是「训个新模型」，而是「在邻近技能上做外科手术式补丁」——而且作者强调**只看目标任务评估会选中错误方案**

## 是什么 / 解决什么问题

Qwen3.8-27B 是当前很受欢迎的小语言模型，但它在老挝语（Lao，老挝官方语言）上几乎不会：让它把英文翻成老挝语，它输出的是泰语——与老挝语亲缘最近、但文字系统完全不同的语言。在 FLORES-200 老挝语测试集上，它只拿到 **5.5 chrF++**，且仅 **11%** 的输出是老挝文字符；作为对照，Kimi-K3.1-Pro 在同一测试上拿 **47.5**。

这不是老挝语独有的问题，而是一个通用模式：**小模型呈现「锯齿状智能」（jagged intelligence）**——绝大多数任务表现不错，但在某个具体窄域上突然坍塌。对大模型而言，这就是一次普通推理；对小模型而言，这就是用户直接看到的失败。

Together 的做法是：把 Kimi-K3.1-Pro 当作教师，用它的翻译数据微调 Qwen3.8-27B 的 LoRA 适配器，让 27B 学生学会老挝语。训练后学生得分 **44.3**，达到教师的 **93%**，且在全部 1,012 条测试句上都输出老挝文。更有意思的是文献里通常一笔带过的部分——**最难的不是学会新语言，而是学会新语言时不要把旧语言弄丢**。

## 技术架构拆解

### 核心设计决策

- **选 off-policy 而非 on-policy 蒸馏**：on-policy 蒸馏（学生生成、教师对每个 token 打分）需要教师的 log-probabilities，实操上要求两者共享 tokenizer。Kimi 与 Qwen 不共享 tokenizer，因此改用 off-policy：教师生成文本，学生用 SFT 模仿。副作用是教师侧极便宜——每次调用就是一次普通 serverless chat 请求，大模型不需要单独占训练资源。
- **教师调用关闭 thinking**：翻译不需要长推理。开启 thinking 时 Kimi 在 300 条老挝语测试句上只有 43.5（关闭时 47.3），且 token 消耗约为 **8 倍**。关闭后一条老挝语答案平均约 175 个输出 token。
- **先过滤再训练**：只保留「至少 70% 字符属于目标文字系统」且不是英文回声的翻译，过滤掉约 4% 的数据。
- **训练时同时评估「保留技能」**：把泰语保留率作为核心指标之一，与老挝语得分并列，避免「单指标最优」陷阱。
- **数据扩容优先于多跑 epoch**：FLORES dev 只有 997 条人类参考，上限明确；教师可翻译任意英文文本，因此从维基百科补了 3,000 句，把老挝语训练集从 965 扩到 3,834。

### 与前版/竞品的关键差异

| 维度 | 传统做法（SFT on 人类参考） | 本方案（教师蒸馏 + 混合数据） |
|------|------------|------------|
| 数据来源上限 | FLORES dev 的 997 条，封顶 | 教师可翻译任意英文，无上限 |
| 老挝语 chrF++ | 44.7 | 44.3（仅差 0.4，且是在人类参考指标上吃亏） |
| 泰语保留 chrF++ | **5.3（灾难性遗忘）** | 47.8（高于基线 46.7） |
| 老挝文输出占比 | 100% | 100% |
| 按教师自身译文评分 | 47（学生） | 58（学生，上升 8→58） |
| 成本 | 几乎为零（数据现成） | 全部实验 260 美元 |
| 主要风险 | 邻近语言坍缩 | 需要设计保留数据集 |

### 架构/信息流图

```
英文句子 (FLORES dev + Wikipedia)
        │
        ▼
Kimi-K3.1-Pro (serverless, thinking=False)
        │
        ▼
过滤: ≥70% 目标文字系统 & 非回声 (淘汰 4%)
        │
        ├──────────────┐
        ▼              ▼
   Lao 翻译 (3,834)   Thai 翻译 (989)   ← 用于「防止遗忘」
        │              │
        └──────┬───────┘
               ▼
   Qwen3.8-27B LoRA (rank=64, alpha=128)
   Together Post-Training model resource (B200)
   trainer.forward_backward + optim_step (batch=16)
   每 25 步 weights_sync → generator 采样评估
               │
               ▼
   create_inference_checkpoint() → 适配器注册 (ml_...)
```

训练超参：LoRA rank 64（Qwen3.8-27B 上限）、alpha 128、峰值学习率 1e-4、5% warmup + cosine 衰减到峰值的十分之一、batch size 16。

## 实用评估

### 结果数据（官方 blog 提供）

| 训练数据 | 老挝语 chrF++ | 老挝文占比 | 泰语 chrF++ |
|---------|------------|----------|------------|
| 基线学生（无训练） | 5.5 | 11% | 46.7 |
| 人类参考 SFT（945 条） | 44.7 | 100% | **5.3** |
| 蒸馏·仅 Lao（965 条） | 41.8 | 100% | 44.3 |
| 蒸馏·Lao + Thai（965 + 989） | 41.9 | 100% | 47.4 |
| 蒸馏·Lao + Thai，4× Lao 数据 | **44.3** | 100% | **47.8** |
| 教师 Kimi-K3.1-Pro | 47.5 | 100% | 49.9 |

五语言联合适配器（Lao / Northern Sotho / Yoruba / Zulu，Thai 做保留，8,871 条翻译，831 步）同样有效：Lao gap 收敛 87%、Northern Sotho 85%、Yoruba 71%、Zulu 12%，泰语从 46.7 升到 48.0。Zulu 表现最差，作者归因于训练中 1–2% 的输出掉进重复循环，建议加更多数据或加 repetition penalty。

### 什么场景值得用

- **小模型在窄任务系统性失败、大模型轻松解决**：先用每种语言 50 句做筛查（screen），就能定位差距。
- **数据稀缺但有强教师**：教师数据成本极低——4,000 条老挝语翻译仅 7.46 美元（Kimi-K3.1-Pro serverless 定价输入 2 美元/百万 token、输出 10 美元/百万 token）。
- **需要「只改一个能力、不动其余」的外科手术式后训练**：这套混合数据 + 邻近技能评估的流程可以直接照搬。
- **想低成本练手后训练工程**：完整 cookbook 开源，最佳老挝语实验持有的资源仅 46 分钟（33.7 分钟训练步 + 7.1 分钟评估）。

### 什么场景不值得用

- **期望全面提升模型能力**：这是单点补丁，不是通用能力升级。五语言联合训练的老挝语收敛率 87%，仍低于单语言版本的 92%。
- **必须用 on-policy 蒸馏**（例如需要 token 级对齐、追求更高上限）：跨 tokenizer 场景不适用，需换方案。
- **无法承担适配器部署复杂度**：训练产物是 LoRA 适配器，还需走「Deploy a checkpoint」流程接入服务。
- **多轮复杂任务的 agent 场景**：本文只讨论单轮翻译，不能外推为「agent 能力蒸馏」。

### 迁移成本

从「人类参考 SFT」迁移到「教师蒸馏 + 混合数据」大致需要：

1. 替换数据生成环节为教师调用（约几十行，文中有现成代码）；
2. 增加数据质量过滤器（建议复刻 70% 文字系统规则，而非照搬纯字符正则）；
3. 在评估中加入「保留技能」指标——这是本文最重要的一句工程建议：**如果只评估老挝语，会选中那个把泰语弄崩的最优运行**；
4. 部署适配器。

脚本运行时间量级：第一步 2.5–3 分钟，之后 batch=16 时每步中位 2.6–3.2 秒，300 句评估约 20 秒。总成本 260 美元（按 B200 计）。

## 对你的意义

这个案例的价值不在「老挝语」，而在三件可移植的工程事实：

1. **小模型的失败经常是「格式/身份」而非「能力」**。作者做了 round-trip 检验：让教师把基线模型输出的泰语翻回英文，得分 64.6，略高于人类老挝语参考（64.0）。也就是说基线的语义是对的，只是语言选错了。这直接解释了为什么每一次运行都在 25–50 步内就修好了文字系统。做 RAG/Agent 系统时同理：很多「模型能力不行」，其实是输出契约没约束好。
2. **遗忘是默认结局**。用纯 Lao 数据训练，泰语从 46.7 掉到 5.3，且 0% 的泰语输出用泰文字符——模型学成了「被要求翻译时写老挝语」而不是「写被要求的那种语言」。凡是做微调/后训练，保留集必须与目标集同时评估。
3. **加数据 > 加 epoch**。1 epoch 的 4× 数据（43.2）优于 3 epoch 的小数据集（41.3）；训练 loss 在每个 epoch 边界下降但 held-out 质量不动。
4. **教师语言比人类参考更「好学」**：人类参考 run 与 Lao-only 蒸馏 run 翻译的是同一批 FLORES dev 句子，学生起点 loss 分别是 0.54 与 0.36 纳特/token。作者的推测是单个模型的译文比一组人类译者更一致，学生要拟合的东西更少。
5. **训练成本已经低到不再是壁垒**。260 美元、46 分钟 GPU 资源、7.5 美元教师数据——这意味着「每遇到一个窄域 gap 就蒸馏一个适配器」在工程上是可行的，不再只是大厂特权。

建议：**立即试用流程，谨慎对待结论**。如果你的管线里有某个稳定翻车的窄任务，先做 50 句筛查，按本文流程跑一次单语言蒸馏，把成本当作实验费。但不要把「多语言翻译」的结论外推到多步 agent 任务——那需要完全不同的评估设计。

## 关键代码/配置片段

教师数据生成（原文引用，thinking 显式关闭）：

```python
from together import Together

client = Together()
resp = client.chat.completions.create(
    model="moonshotai/Kimi-K3.1-Pro",
    messages=[{"role": "user", "content": (
        "Translate the following English text into Lao. "
        "Output only the Lao translation, with no explanation.\n\n" + english
    )}],
    max_tokens=1024,
    temperature=0.0,
    chat_template_kwargs={"thinking": False},
)
lao = resp.choices[0].message.content
```

训练循环（原文引用，节选）：

```python
from together.post_training import (AdamParams, LoraConfig, LossConfig,
                                    ModelResourcesClient, SamplingParams)

raw = Together().post_training.model_resources.create(
    base_model="Qwen/Qwen3.8-27B", lora_enabled=True,
    compute_config={"gpu_type": "B200-SXM", "num_generator_replicas": 1},
    extra_body={"inactive_timeout": 1200})
resources = ModelResourcesClient.attach(model_resources_id=raw.id)
session = resources.create_session(lora_config=LoraConfig(rank=64, alpha=128))

for step in range(total_steps):
    batch = next_batch(samples, size=16)
    session.trainer.forward_backward(samples=batch,
        loss=LossConfig(type="LOSS_TYPE_CROSS_ENTROPY"))
    session.trainer.optim_step(adam_params=AdamParams(learning_rate=lr_at(step)))

    if (step + 1) % 25 == 0:
        session.trainer.weights_sync()
        outs = session.generator.sample_batch(
            [make_prompt(codec.encode_messages(m, add_generation_prompt=True)) for m in test_prompts],
            num_samples=1, sampling_params=SamplingParams(max_tokens=1024, temperature=0.0))
        score(outs)

checkpoint = session.create_inference_checkpoint()
```

> TODO: 适配器的实际吞吐与延迟在生产环境下的数字，原文未提供。
> TODO: 人类译者一致性猜测（「比一组人类译者更一致」）原文标注为 our guess，未验证。

---
[← Back to Deep Dives](./README.md)
