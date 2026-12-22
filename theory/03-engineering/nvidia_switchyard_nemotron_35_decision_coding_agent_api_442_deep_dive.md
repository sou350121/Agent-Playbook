---
auto_generated: true
generated_at: "2026-12-22T06:45:51Z"
source_url: "https://huggingface.co/blog/nvidia/nemotron-decide-handoff"
signal_type: "significant_update"
---
# NVIDIA Switchyard + Nemotron 3.5 Decision：给 coding agent 做「模型交接点」判定，API 开销降 44.2% (NVIDIA Switchyard + Nemotron 3.5 Decision: Learning When to Hand Off a Coding Agent)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-22
>
> **项目/工具**: NVIDIA Switchyard + Nemotron 3.5 Decision
> **链接**: https://huggingface.co/blog/nvidia/nemotron-decide-handoff
> **核心定位**: 把「换模型」从人手调阈值升级为一个**学会判定的微型分类器**——让昂贵模型先探路，等它消除了主要不确定性，再把剩余执行交接给便宜模型。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：NVIDIA 在 Switchyard 路由框架里塞了一个 LoRA 微调过的 Nemotron 3.5 Decision，每个 tool turn 结束就判一次「READY / NOT_READY」，决定要不要把任务交接给高效模型。
- **現在值得用嗎**：**看場景** — 前提是你已经在用同一 provider 的「强模型 + 便宜模型」组合跑长尾 coding agent，且按成本而非延迟敏感。
- **適合場景**：Terminal-Bench 类多轮 tool-calling 编码任务、单次任务 20+ tool turn 的长程 SWE、API 账单是主要约束的流水线。
- **不適合場景**：需要 100% 同等 solve rate 的高准确率任务（DeepSWE 上掉了 2.95 个百分点）、短任务（决策模型调用次数本身是开销）、非同一 provider 的异构模型拼装。
- **與 [前版/竞品] 核心差異**：相比 plan-and-execute 路由（先规划再执行），Switchyard 是**逐步、单向、带历史**的交接——并且它把「何时交接」从启发式规则换成了**教师标注 + LoRA 蒸馏**的判定模型。

## 是什么 / 解决什么问题

Coding agent 的成本结构有一道天然断层：**任务前期的定位问题需要强模型的推理广度**（读 reflog、追 commit、建假设），而**后期的执行阶段往往是机械的**（改文件、跑测试、修 merge conflict）。一个任务全程用最强模型，等于拿旗舰芯片做格式化。

NVIDIA 的思路不是「猜个便宜的模型来干活」，而是**判一个交接点**。这条路线上游是 NVIDIA Research 的 [AgentBaton](https://research.nvidia.com/labs/lpr/agentbaton/) 论文——结论是：**只要时机好，一次从强模型到高效模型的交接就能保住大部分准确率**。本文是把它变成可部署的系统：在 [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) 路由框架里，用 Nemotron 3.5 Decision 做「ready 判定器」。

核心循环是：强模型起手 → 每次 tool 返回后，Switchyard 把**原始任务 + 到目前为止的所有 tool 调用与结果 + 之前的 NOT_READY 判定**喂给 Nemotron → 它给两个选项打分（NOT_READY / READY）→ 超过阈值就切给高效模型，**单向，不可回切**，但高效模型拿到完整对话历史与相同工具权限。

官方给出的量化结果：在 Terminal-Bench 2.1 上，指引后的 actor API 开销降 **44.2%**（$51.58 → $28.79 per pass），solve rate 约 70/89 vs 强模型单独的 69/89，官方「当作打平」；在 DeepSWE 1.1 上开销降 **39.0%**，solve rate 低 **2.95 个百分点**（66.08% vs 69.03%）。

## 技术架构拆解

### 核心设计决策

- **用「判定分类」而不是「选模型路由」**：不做 5 选 1 的多模型路由，只做二元判定（READY / NOT_READY），把复杂度压到最低。注意力全放在**时机**上。
- **教师标注 + 逐步独热**：收集 **1,727 条轨迹 / 1,338 个 SWE-rebench 任务**（含成功与失败、多模型多 harness），一个更强的 LLM 作为 teacher 看完整个轨迹，标出**最早可交接的 turn**——比如 teacher 选了 turn 9，那就标 turns 1–8 = NOT_READY，之后全 READY；若无合格 turn 则全程 NOT_READY。

| 设计点 | 做法 | 理由 |
|--------|------|------|
| 训练样本构造 | 每个 turn 单独成样本，只给「当时可得的历史」，早前判定一律填 NOT_READY | 让模型学会**即使错过第一次机会**也能识别交接点 |
| 数据规模 | 98,000+ 条标注决策按任务切分、按上下文长度过滤 → 训练集 **52,260 条**（READY/NOT_READY 各半） | 类别平衡，避免「永远 NOT_READY」退化策略 |
| 模型形态 | Nemotron 3.5 Decision 双向往意编码器，**accuracy mode**（一次判一个问题），单次前向给两个选项打分，支持 **128K token** 输入 | 判定是当前状态判别，不需要生成式解码 |
| 微调方式 | LoRA 只加在 attention + FFN 层，rank **16**，alpha **32**，dropout 0，lr **1e-5**，global batch **32**；预训练权重与 decision head 冻结 | 轻量适配，不押上基座 |
| 阈值语义 | **READY score 是可调的阈值，不是校准后的正确率概率** | 防止把 0.5 当成 50% 胜率来读 |

判定模型本身在 13,367 条验证集决策上的提升：

| 指标 | Base | Fine-tuned |
|------|------|------------|
| Accuracy | 76.00% | **86.95%** |
| Macro F1 | 0.748 | **0.859** |
| READY precision | 86.57% | **91.98%** |
| READY recall | 74.90% | **87.67%** |

一个关键的副作用：**微调把交接推后了**。同阈值 0.5 下，base Nemotron 的交接中位数是 **第 6 个 tool turn**，微调后是 **第 10/11 turn**——强模型多拿了调查时间，这是 solve rate 从 74.16% 抬到 78.65% 的直接来源。

### 与前版/竞品的关键差异

| 维度 | 强模型单独跑 | Plan-and-execute 路由 | Switchyard + Nemotron 3.5 Decision |
|------|------------|---------------------|------------------------------------|
| 决策时机 | 无决策 | 任务开始前一次性规划 | **每次 tool 返回后**重新判定 |
| 是否可回切 | — | 不可 | 不可（单向，但带完整历史） |
| Terminal-Bench 2.1 solve rate | ~69/89（两 pass） | 未给（官方称在 DeepSWE 上比高效模型单独还差） | 70/89（fine-tuned 版），base 版 74.16% |
| Actor API spend | $51.58/pass | — | **$28.79/pass（-44.2%）** |
| DeepSWE 1.1 solve rate | 69.03% | 低于高效模型单独 | 66.08%（threshold 0.8/0.9 区间） |
| DeepSWE 1.1 成本 | 基准 | — | **-39.0%** |
| 高效模型承担比例 | 0% | — | 72.9% 请求 / 仅 15.4% 成本（threshold 0.9） |

### 架构/信息流图

```
              ┌──────────── 任务 (Task) ────────────┐
              │                                     │
              ▼                                     │
      ┌───────────────┐   tool call / result        │
      │  Capable 模型  │◄──────────┬─────────────────┘
      │  (贵，起手)    │           │
      └───────┬───────┘           │
              │ 每轮后传: task + 全部历史 + 之前判定
              ▼
      ┌───────────────────────────┐
      │  Nemotron 3.5 Decision    │  ← 双编码器, 128K, 单前向打分
      │  NOT_READY │ READY        │
      └───────────┬───────────────┘
                  │ READY score ≥ threshold ?
          ┌───────┴────────┐
         否│                │是
          ▼                ▼   (单向，不回切)
   回到 Capable       ┌──────────────┐
   继续调查            │ Efficient 模型 │ ← 拿到完整对话历史 + 相同工具
                      │ (便宜，收尾)  │
                      └──────────────┘
```

## 实用评估

### 什么场景值得用

- **长程 SWE / 多轮 tool-calling**：官方示例里 `fix-git` 任务（分支切换后找不到改动，强模型用 `git reflog` 定位 commit，交接后便宜模型解决 merge conflict 并恢复改动）——单次从 **$0.22 降到 $0.08，-65%**，两边都解题成功。
- **成本是主约束而非准确率**：44.2% / 39.0% 的开销下降是硬数字，对一个每天跑几百条轨迹的 CI 化 agent 是量级差异。
- **同一 provider 内的强弱组合**：官方明说「每个 benchmark 选不同的 capable/efficient 组合，同一组合在两套路由策略间保持不变」——换 provider 的异构配对未经验证。

### 什么场景不值得用

- **准确率必须持平**：DeepSWE 1.1 上 solve rate 确实掉了 2.95pt；官方用「两次 pass 差 1 题算打平」的口径，这在生产上要自己算账。
- **决策模型本身的账没算完**：阈值 0.9 时平均每 run 调 **22.3 次**决策模型，每次重读增长中的历史，单 run 平均输入 token **从 261K 涨到 733K**（0.5 → 0.9）。这部分开销不在「actor API spend」里。
- **低阈值可能白花钱**：threshold 0.6 时高效模型接手 83.7% 的请求，但整体 solve rate 只等于高效模型单独跑，**API 成本却是它的两倍多**——切的太早等于双付。
- **短任务**：决策调用本身就是固定成本，任务 tool turn 少时占比会很难看。

### 迁移成本

系统侧不重：引入 Switchyard 框架、配好「capable / efficient」模型对，然后**在你自己的工作负载上扫阈值**——官方建议很直白：*test several thresholds and choose the lowest-cost option that meets your target solve rate*。

真正的成本在**判定模型适配**：公开 LoRA 是用内部版 Nemotron 3.5 Decision 基座训的（官方注明「base weights differ from those in the public release」），要复现得走 [NeMo AutoModel 微调 recipe](https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision) 自备 teacher 标注流程——这是一条**自建数据 → 蒸馏 → 扫阈值**的完整流水线，不是装个包就完事。

## 对你的意义

**观望，但把「交接点判定」这个模式抄下来。**

对 Ken 的 Agent 工程视角，这文章的价值不在 NVIDIA 的模型，而在**它把「成本控制」从 prompt 工程变成了可训练的分类问题**。三个可以立刻借的点：

1. **教师标注的做法可直接复用**：让一个强模型看完整个轨迹、标出「最早可交接 turn」，然后逐步独热——这个数据构造流程跟领域无关，任何「什么时候该降级」的场景（RAG 检索终止、tool 调用停止、sub-agent 升级）都能套。
2. **「微调把交接推后」**是个反直觉发现：我们的直觉是便宜模型越早接手越省，但数据显示**给强模型多点调查时间，solve rate 和总成本同时改善**——因为早交接的失败重跑更贵。
3. **阈值不是概率**，且应该按工作负载扫，不是拿论文的 0.5 当默认值。

如果哪天我们的 AI 日报 + Deep Dive 流水线出现「贵模型写文章、便宜模型改格式」这类同质化任务串，值得拿这套判定器跑个离线对照。

## 关键代码/配置片段

官方给出的训练超参（LoRA 配置，来自官方博客）：

```text
LoRA on attention + feed-forward layers
  rank        = 16
  alpha       = 32
  dropout     = 0
  lr          = 1e-5
  global batch = 32
  pretrained weights + decision head: frozen
```

判定任务的输入框架：

```text
State:    original task + tool calls and results so far + earlier NOT_READY decisions
Question: Has the agent resolved enough uncertainty for the smaller model to take over?
Options:  READY | NOT_READY
Target:   teacher's label for the current turn (used to compute loss)
Mode:     accuracy mode — bidirectional encoder, single forward pass, up to 128K tokens
```

阈值语义（官方原文要点，勿误读）：

```text
"The READY score is a threshold to tune on your own workload,
 not a calibrated probability of correctness."
```

---
[← Back to Deep Dives](./README.md)

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | 强模型 + 判定式交接在 Terminal-Bench 2.1 上约 70/89（≈78.7%）解题，且成本 -44.2%，说明 agentic coding 在标准化任务上已接近可靠，瓶颈正向成本与多模型协作转移 |
