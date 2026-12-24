---
auto_generated: true
generated_at: "2026-12-24T05:46:09Z"
source_url: "https://cdn.openai.com/pdf/c233b87f-8936-438a-b7c9-62cabb0e02f5/openai-public-benefit-corporation-impact-report.pdf"
signal_type: "significant_update"
---
# OpenAI 首份 PBC 影响报告：周活 12 亿背后的 RSI 曲线与「扣发」的 GPT-6.1 Astra (OpenAI's First PBC Impact Report: 1.2B WAUs, the RSI Curve, and the Withheld GPT-6.1 Astra)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-24
>
> **项目/工具**: OpenAI Group PBC — 2026 Annual Public Benefit Report
> **链接**: https://cdn.openai.com/pdf/c233b87f-8936-438a-b7c9-62cabb0e02f5/openai-public-benefit-corporation-impact-report.pdf
> **核心定位**: OpenAI 在 2025 年 10 月转成 public benefit corporation（PBC）后的**第一份**年度公益影响报告 —— 第一次把「AI 自我加速研发」的指标、以及两次暂停训练 / 扣发旗舰模型的决策，公开写进受法定约束的文件里。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：不是产品发布，而是一份**治理文件**——它同时披露了 OpenAI 迄今最尖锐的一个数字（agent 无人干预完成研发任务的比例 6 个月内从 23% 翻到 46%）和一次明确的能力扣留（GPT-6.1 Astra）。
- **現在值得用嗎**：值得读（不是「要用」）。如果你在做 AI 实验室能力评估、安全策略、或需要引用 RSI 指标的论文/决策文档，这是 2026 年最关键的一手来源。
- **適合場景**：Agent 能力路线图参照；AI 安全/治理研究；对「能力增长斜率」建模的量化研究
- **不適合場景**：想拿 benchmark 排名做选型的人——这份报告的图表是自定义指标（AutomationBench 等），不是第三方可比 leaderboard；想找 GPT-6.1 Astra 发布细节的人，它**没发布**
- **與前版核心差異**：OpenAI 在 2025 年前从未以一份法定年度文件形式量化 RSI。这次明确写了「我们主张 AI 实验室**应当被要求**追踪并公开 RSI 指标」。


## 是什么 / 解决什么问题

2025 年 10 月，OpenAI 把原来的营利实体改成 public benefit corporation，命名为 OpenAI Group PBC，由非营利的 OpenAI Foundation 继续控制。2026 年 12 月，它交出了这一结构下的**第一份**年度影响报告（PDF，元数据里的创建日期是 2026-12-17，标题 "2026 PBC Impact Report"）。

这类文件的价值不在营销页。它有一组明确的四项目标框架（Advance the AI frontier / Broadly distribute AI's benefits / Protect people and preserve human control / Grow responsibly），每一项都要给出 2026 年的量化进展。**为了把进展填满，它不得不披露了平时不会公开的东西**：

1. **RSI（recursive self-improvement，递归自我改进）的第一次内部测量**。报告第 15 页写：内部测量中，coding agent 完成估计需 2–4 小时人类工时的研究任务，**成功率从 2026 年 3 月的 23% 升到 2026 年 10 月的 46%**。这是「翻倍」，而且是 7 个月。
2. **能力扣留的具体证据**。开篇第 3 页：「我们今年**两次暂停**前沿模型训练，**扣发（held back）了 GPT‑6.1 Astra**，并提高了最先进模型在训练期间和进入内部使用/公开前必须满足的安全与对齐标准。」
3. **一组自报规模的数字**：周活 12 亿（截至 2026 年 10 月）；180 个国家/地区；近 150 种语言；90%+ 用户免费使用；每周 3 亿+ 用户问健康问题。

对开发者来说，第 2 篇的实用价值是 **第 1 篇**。你不需要它，除非你要判断「模型能力曲线是不是真的在变陡」。

## 技术架构拆解

### 核心设计决策

这份报告的架构设计本身就是一次「公司治理的产品化」，值得拆：

| 设计决策 | 报告中的理由 / 表现 |
|---|---|
| 四项目标写成可验收形式 | 每项目标都配「we define success as」+「2026 progress at a glance」，是可审计的承诺结构 |
| 把安全外部性写进主文 | 不放进附录，而是在第 3 页开场就写两次暂停训练与扣发模型 |
| 自报 RSI 指标并主张行业强制披露 | 「We believe that AI labs should be required to track and publicly report indicators of RSI」——自我监管转立场的信号 |
| 给出效率指标而非总量 | 「每查询」的能耗/水耗降幅（-27% / -49%），避免给绝对总量 |
| 承认度量的局限 | 明说「因为我们还在摸索如何测量与沟通影响，方法可能变——但我们会公开说明」 |

### 与前版/竞品的关键差异

| 维度 | 2025 年前（非营利/营利混合结构） | 本报告（2026，PBC 结构首份） |
|---|---|---|
| 披露载体 | 博客/policy 论文，无年度约束 | 法定年度公开文件，承诺每年发布 |
| RSI 测量 | 无内部统计公开 | 自报：agent 无人干预完成率 23% → 46%（3月→10月） |
| 前沿能力管理 | 主要讲 Preparedness Framework | 加上「两次暂停训练」「扣发 GPT‑6.1 Astra」「Control Room 可停训」 |
| 环境数据 | 零星披露 | 单查询能耗 -27%、水耗 -49%（3–7 月实测/估算） |
| 分发数据 | 周活口头提及 | 1.2B WAU，90%+ 免费，90% 用户在美国之外 |

### 架构/信息流图

```
           ┌─────────────────────────────────────────────┐
           │   OpenAI Foundation (非营利, 控制方)          │
           │    Safety & Security Committee (SSC)        │
           └───────────────────┬─────────────────────────┘
                               │ 使命对齐 / 安全监督
                               ▼
           ┌─────────────────────────────────────────────┐
           │   OpenAI Group PBC (营利实体)                │
           │   —— 本报告的主体 ——                          │
           └───┬───────────────┬──────────────┬───────────┘
               │               │              │
     ┌─────────▼──────┐ ┌──────▼───────┐ ┌───▼──────────────┐
     │ 能力前沿         │ │ 分发与可达性   │ │ 控制与安全        │
     │ • Research       │ │ • 1.2B WAU    │ │ • 2 次暂停训练    │
     │   acceleration   │ │ • 90% 免费     │ │ • 扣发 GPT-6.1    │
     │   report: 46%    │ │ • 150 语言     │ │   Astra           │
     │ • 10k agents 证  │ │ • 180 国家     │ │ • Control Room    │
     │   Navier–Stokes  │ │               │ │ • 4 层防护架构     │
     └─────────┬───────┘ └──────┬───────┘ └───┬──────────────┘
               │               │              │
               └───────────────┴──────────────┘
                             ▼
               ┌──────────────────────────────┐
               │  下一阶段门槛：                 │
               │  "crossing successive         │
               │   capability thresholds       │
               │   requires demonstrating      │
               │   sufficient safeguards"     │
               │  —— 用 perplexity 等指标      │
               │     配合其他评估来定义上限      │
               └──────────────────────────────┘
```

## 实用评估

### 什么场景值得用

- **Agent 能力路线图的对标基线**：46% 是一个可引用的公开数字。如果你在做 agent 系统的 capability benchmark 设计，这条曲线（7 个月翻倍）是很好的参照点。
- **AI 安全治理研究**：第一份以 PBC 法律形式承诺的年度披露，且有明确的「应当被要求披露 RSI」的政策主张——这是监管叙事的关键一手材料。
- **给「agent 能不能替代研究员」的问题定量答案**：报告没说「能替代人」，反而明确「humans remain central to the research process」，同时承认「performance still varies by task」。
- **评估「一次完整 agent run 的成本-产出」**：报告里 GPT-6 Luna「比前代在跨 app 业务工作流测试中提升 5.4 个百分点，且每任务成本低 58%」——可用于成本结构参照（注意：AutomationBench 是自报指标）。

### 什么场景不值得用

- **模型选型 / 性能排名**：图表是 OpenAI 自家定义的 AutomationBench（分数轴 0–50%），**没有**与第三方（LMArena、SWE-bench、GAIA 等）可比的口径，也没有 GPT‑6.2 Astra / GPT-6.1 Astra 的完整分数。
- **查 GPT-6.1 Astra 为什么被扣发**：报告只说了「held back」，具体原因（是否是 cyber 能力到 Critical、是否是 CBRN 门槛）没有点名对应。报告**另一处**提到「GPT-6.2 Astra reached Critical cyber capabilities」——注意这两个是不同型号，不能混为一谈。
- **想要可验证的绝对环境 footprint**：报告自己写了「our models ran in data centers operated by cloud partners, and we're still working to understand their overall environmental footprint」——总量尚未掌握。
- **需要等 GPT-6.1 Astra 发布计划**：无时间表披露。

### 迁移成本

- 不涉及代码迁移。**注意**：如果之前引用过「RSI 23%」或之前的周活 800M 数字，建议更新到本报告的数据（1.2B 为 2026 年 10 月）。
- 如需在本报告的自定义指标与第三方 benchmark 间做映射：**待验证** / TODO。本报告未提供换算或外部验证。

## 对你的意义

一句话结论：**这是一份「能力斜率已经超过治理速度」的官方自证**，不是给开发者用的产品文档。

具体建议：**观望，先读第 15 页和第 3 页**。

- 如果你在做 **agent 系统**：46% 这个数字比任何 benchmark 排行榜更值得看——它度量的不是「答对一道题」，而是「无人干预地完成一个 2–4 小时的研发任务」。值得把你的内部评估口径往这个形状靠（长任务 + 无人工介入 + 成功率）。
- 如果你关心 **AI 治理/安全**：报告中「AI labs should be required to track and publicly report indicators of RSI」是一句罕见的具体政策主张，且它自己先交出了数字。可以作为「行业自我监管能否起作用」的实证材料。
- 如果你在研究 **VLA / RL 后训练**：这条曲线是你训练 reward 的敌人也是朋友——能力斜率变陡意味着「用模型生成训练数据」的边际收益在上升，同时「如何验证」的问题在同一个象限里。（注：报告未涉及 VLA，此为推论。）

**不建议**把报告里的 AutomationBench 数值当成跨模型可比结果引用——那是自报口径。

## 关键代码/配置片段

报告全文未含代码。以下是从 PDF 正文中引用的原话（第 15 页和第 3 页），可直接引用：

```text
“Our November report found that agents now complete nearly half of research
tasks estimated to take a person two to four hours, without human intervention.
The estimated share they completed successfully doubled from 23% in March to
46% in October 2026, though performance still varies by task and humans
remain central to the research process.”

“We believe that AI labs should be required to track and publicly report
indicators of RSI.”
```

```text
“That's why we paused frontier model training twice this year, held back the
release of GPT‑6.1 Astra, and raised the safety and alignment standards that
our most capable models must meet during training and before moving into
internal use and public release.”   （第 3 页）

“GPT-6.2 Astra reached Critical cyber capabilities, requiring safeguard
assessments both during development and before deployment.”   （第 24 页）

“From March to July 2026, we estimate that electricity use per ChatGPT and
Codex query fell 27% and data center water use per query fell 49%, even as
the average query used more tokens.”   （第 28 页）
```

> TODO: 报告提及的「research acceleration reports」系列（含 2026 年 11 月报告）为独立文件，本次未抓取；RSI 23%→46% 的**样本量、任务类型分布、失败原因分类**在本报告中未给出，需查原始报告验证。

---
[← Back to Deep Dives](./README.md)
