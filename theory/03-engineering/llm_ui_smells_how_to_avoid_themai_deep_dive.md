---
auto_generated: true
generated_at: "2026-12-13T08:00:35Z"
source_url: "https://simonwillison.net/2026/Dec/7/llm-ui-smells/"
signal_type: "significant_update"
---
# LLM UI Smells：把「AI 生成界面味」变成可粘贴的审计清单 (LLM UI Smells & How to Avoid Them)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-13
>
> **项目/工具**: LLM UI Smells（Simon Willison 转介 Taylor Finley 的 Gist）
> **链接**: https://simonwillison.net/2026/Dec/7/llm-ui-smells/
> **核心定位**: 给「AI 生成的界面长什么样」列出可识别、可审计的视觉/文案模式，并把这份清单设计成「直接粘贴给 agent 做 audit pass」的工作产物。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一份「LLM 生成 UI 的破綻清單」(UI smells)，专门治那种一眼就能看出「这是 AI 做的界面」的味道，并且做成可以喂给 agent 做自动审计的格式。
- **現在值得用嗎**：看场景——如果你在用 AI 直接生成面向终端用户的界面，值得立刻纳入 review checklist；如果你只做内部工具，优先级低。
- **適合場景**：AI 辅助前端生成、agent builder / visual workflow 产物落地前的验收、设计评审的自动化前置过滤。
- **不適合場景**：纯后端/数据管线；团队已有成熟、严格的设计系统与 lint 规则（重叠度高）。
- **與「通用 code review」核心差異**：传统 review 管正确性和结构；UI smells 管的是「看起来像不像 AI 生成的」——一个审美与可信度的维度，几乎没人做成可执行清单。

## 是什么 / 解决什么问题

我们早就熟悉 LLM 生成**文字**的破绽：Simon Willison 举例的 "worth naming"、"No X, no Y"、"that's why X mattered"。这些是写作者的「方言」。

现在的问题是，同一件事正在 **UI 层面**重演。当你越来越多地用 Claude 之类的工具直接产出界面，你开始看到同样的「方言」——只是从句子变成了布局、卡片、小标题和按钮文案。Simon 在原文里说得很直接：*"The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well."*

Taylor Finley 把这批破绽收集成一份 Gist，Simon 在 blog 里转介并补上自己实战中遇到的几条。这件事真正的价值不在「吐槽 AI 审美」，而在于：**它第一次把「AI 味」从主观感受，变成了可以列举、可以检查、可以交给 agent 执行的结构化清单**。

这和 VLA 领域里「把模糊的感知判断拆成确定性检测项」的思路是同一件事——模糊的东西一旦能被命名和列举，就能进入工程流水线。

## 技术架构拆解

### 核心设计决策

- **以「smell」为单位，而不是以「规则」为单位**：这是软件工程里 *code smell* 概念的迁移。不规定「必须长这样」，而是列出「这类模式出现时大概率有问题」，保留人类判断空间。
- **清单式而非工具式**：不提供 npm 包、不提供 CLI、不做 AST 分析。只提供一份**可粘贴的 prompt 素材**——Gist 的设计目标就是 *"pasted into an agent to have it run an audit pass"*。
- **可组合**：清单能塞进任何有代码/页面上下文的 agent（Claude Code、Cursor 之类），不需要新基础设施。
- **零依赖**：没有版本锁定、没有 API key、没有运行时成本，只有 prompt token 成本。

### 与前版/竞品的关键差异

| 维度 | 传统 code review / lint | 传统设计评审 | LLM UI Smells 清单 |
|------|------------|------------|------------|
| 检查对象 | 正确性、结构、风格 | 视觉一致性、品牌 | 「是否像 AI 生成」+ 可信度 |
| 执行者 | 人或 CI 工具 | 设计师 | 人或 agent（可粘贴执行） |
| 形式 | 规则 / AST / 截图 | 主观评论 | 命名的模式清单 |
| 自动化难度 | 低 | 高 | 中（交给 agent） |
| 覆盖盲区 | 审美/文案 | 代码细节 | 两边都不覆盖的「识别感」 |

### 架构/信息流图

```
              ┌─────────────────────────┐
              │  UI Smells 清单 (Gist)  │
              │  - Monospace Eyebrows   │
              │  - Context Leakage      │
              │  - Fingernail Cards     │
              │  - Performative Copy    │
              └───────────┬─────────────┘
                          │ paste
                          ▼
              ┌─────────────────────────┐
              │   Agent (Claude/…)      │
              │   读取页面/组件代码     │
              └───────────┬─────────────┘
                          │ audit pass
                          ▼
              ┌─────────────────────────┐
              │  命中列表 + 修改建议    │
              └─────────────────────────┘
```

## 实用评估

### 什么场景值得用

- **AI 生成前端落地前**：Simon 自己就试了，「tried it on one of my own projects and it spotted something I hadn't yet stamped out」——说明清单在真实项目上仍有未被人工捕获的命中项。
- **Agent builder / visual workflow 的输出验收**：Ken 关注的 Agent UI 方向，这类工具天生会产大量「看起来都差不多」的界面，清单正好当验收口径。
- **设计评审自动化前置**：把明显能自动判的（全大写小标题、卡片嵌套卡片）先过滤掉，人只看剩下的。

### 什么场景不值得用

- **已有强设计系统的团队**：设计系统本身就该把这些模式挡掉，重复投入收益低。
- **纯内部工具**：用户少、容忍度高，「AI 味」不构成实际问题。
- **把它当万能质检**：这是**启发式清单**，不是正确性检查。误报会有——比如「monospace 全大写小标题」在终端类产品里本就是对的。必须保留人类裁决环节。

### 迁移成本

- 极低：把 Gist 粘进 agent prompt，跑一遍 audit，人工过一遍命中项。
- 想长期用：把清单提炼成项目 `AGENTS.md` / `CLAUDE.md` 里的 **UI 验收段**，变成每次生成 UI 的默认约束，成本几乎为零。

## 对你的意义

对 Agent + UI 这条线，这份清单最有价值的地方不是「防丑」，而是**给你提供了一个可测量的质量维度**。

具体建议：**立即试用，但只做一件事**——把清单里能自动判的几条（Monospace Eyebrows、Card Inception、Context Leakage）写进你 agent builder 类项目的生成 prompt 里作为「禁止模式」，而把「Performative Marketing Copy」这类需要判断的留给人工 review。这样你在不增加复杂度的前提下，就拿到了一个可复用的 UI 质量闸门。

跨领域一句：这条思路和 VLA 里「把主观感知拆成确定性检测」是镜像——**先命名，后自动化**。这可能是你做工具链设计时最值得偷的一个套路。

> TODO: Taylor Finley 的原始 Gist 完整条目数、各条目的具体示例，本次未抓取原文（web_fetch 限额约束），建议后续补链核实。

## 关键代码/配置片段

清单本身不含可执行代码，但它的使用方式（作为可粘贴 prompt）可复用。下面是从原文语境提炼的**粘贴式用法结构**，非源材料逐字代码：

```
请对当前界面代码做一次 UI smell audit pass，逐条检查以下模式，
每命中一条给出：文件/位置 + 命中的 smell 名称 + 修改建议。
不要把「合理的同类用法」误判为 smell（附判断理由）：

1. Monospace "Eyebrows"：页面/区块顶部的小号全大写等宽副标题
2. Context Leakage：为了解释实现细节而写进界面文案的句子
   （例："All files processed locally in your browser"）
3. "Fingernail" Cards / Card Inception：顶部带彩色弧形边框的卡片、
   以及卡片里再套卡片
4. Performative Marketing Copy：每个屏都像在念 startup landing page
```

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-005: AI 工作流自动化成为企业 AI 最快增长场景 | 支持 | 把 UI 审计做成 agent 可粘贴执行的 prompt，是「质量环节」被工作流自动化的一个具体样本。 |

---
[← Back to Deep Dives](./README.md)
