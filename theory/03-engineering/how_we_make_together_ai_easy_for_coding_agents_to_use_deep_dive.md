---
auto_generated: true
generated_at: "2026-12-04T14:00:40Z"
source_url: "https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai"
signal_type: "significant_update"
---
# 把 Agent 当成第一用户：Together AI 四个月 Agent Evals 实战复盘 (Making Your Platform Agent-Ready: Together AI's Agent Evals Playbook)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-04
>
> **项目/工具**: Together AI（Agent Evals 体系 + docs MCP + 统一 Skill Package）
> **链接**: https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai
> **核心定位**: 一家推理平台把「DX（开发者体验）」重新定义为「AX（Agent 体验）」，用可重复的 agent eval 矩阵把 agent 任务完成率从 75% 拉到 97%，并顺手开源了自己的 eval 框架。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Together AI 公开了它如何评估「coding agent 能不能用好自己的平台」，并用 eval 结果驱动修文档、修 skill、修 API 错误信息。
- **現在值得用嗎**：值得**读方法论**（任何想做 agent-ready 平台的团队），但工具本身还没发布——eval 包官方称「下周开源」。
- **適合場景**：建开发者平台、维护 SDK/CLI/docs、想让 Claude Code / Cursor 这类 agent 帮你用户跑通产品的人。
- **不適合場景**：单纯想找一个现成 benchmark 打分模型强弱的人——这套东西衡量的是**你的产品**，不是模型。
- **与「跑几个 prompt 看看行不行」的核心差异**：基线 / MCP / Skills 三配置 × 多模型 × 多次尝试的矩阵化跑分，加上 LLM judge 三分判定与 transcript 复盘。

## 是什么 / 解决什么问题

过去一年多，开发者的工作方式变了：以前手写代码把推理平台接进生产要几天到几周，现在交给 coding agent 理论上几分钟就能搞定。但 Together AI 自己承认——他们**不知道** agent 指向自己平台时到底干得怎么样：是顺畅完成，还是绕进兔子洞、失败、白烧 token。

这篇文章回答两件事：第一，agent readiness（平台的「Agent 体验」）该怎么**量化**；第二，量化之后，该怎么用数据定位并修复问题。作者提出了一个很好用的说法：

> 「随着开发者把越来越多工作交给 agent，DX 正在等同于 AX（agent experience）。」

文中举了 GitHub 作为正面样板：平台活跃度过去一年翻了三倍，2026 年约 40% 的 PR 由 agent 打开（数据来自 Together 官方博文原话），归功于其 API、CLI、docs 对 agent 的极度友好。

Together 的做法不是「发一份 agent 使用指南」就完事——而是建了一套持续运行的 eval，然后把 eval 发现的问题修在**产品本身**（skill 文件、API 错误信息、示例代码）。

## 技术架构拆解

### 核心设计决策

- **任务即 prompt**：eval 任务不是单元测试，而是「你会对 agent 说的一句话」。例如：「列出可用的 GPU 集群区域和实例类型，打印最便宜的那个，并给出按需预留一小时的精确命令。不要真的预留。」
- **三配置对照**：每个任务都跑 Baseline（裸 prompt，只给默认工具）、MCP（可访问官方 docs MCP server）、Skills（加载 Together skill package）三种配置，用于隔离「是模型问题还是产品问题」。
- **多模型 × 多尝试**：每次完整评估用三个模型、每任务两次尝试，每配置每任务 6 次跑分。9 月 30 日一轮共 215 次计分，通过 192 次。
- **沙箱 + 代理录制**：agent 跑在 Together code sandbox 里，GitHub Actions 负责拉起和清场，代理记录 agent 对 Together API 的每次调用和响应——这让失败可以被逐条复盘。
- **LLM judge 三分判定**：Pass（全部要求达成）/ Incomplete（做了但步骤未完成或未验证）/ Fail（提前放弃、违反约束或结果错误）。作者明确说判定只告诉你「从哪里查」，不负责归因。
- **通过也要复盘**：agent 常常绕开令人困惑的响应仍能完成任务，这些「恢复路径」暴露的是 token 效率问题。

### 与前版/竞品的关键差异

| 维度 | 常规做法（跑几个 prompt / 只看强模型） | Together 的做法 |
|------|------------|------------|
| 评估对象 | 模型强弱 | 产品对 agent 的可用性（AX） |
| 配置维度 | 单一 | Baseline / docs MCP / Skills 三配置对照 |
| 模型覆盖 | 通常只用最强模型 | 全能力谱系（含较弱模型，专门用来暴露坑） |
| 判定 | 人工瞄一眼 | LLM judge 三分判定 + transcript 逐条复盘 |
| 产出 | 「看起来还行」 | 「4/15 → 15/15」这类可修复的具体证据 |
| Skill 打包 | 每产品面一个 skill（文中为 14 个） | 单一统一 skill（路由式按需加载） |

### 架构/信息流图

```
任务列表（prompt）
   │
   ├──► Baseline（裸 prompt，默认工具）
   ├──► Docs MCP（官方文档 server）
   └──► Skills（Together skill package）
        │
        ▼
Together Sandbox（隔离环境）
   │ GitHub Actions: 拉起 → 执行 → 清理 → 存结果
   │ Proxy: 记录每次 API 调用与响应
        ▼
LLM Judge → Pass / Incomplete / Fail
        ▼
Results Viewer（对比模型与配置：prompt、工具调用、响应、API 活动）
        ▼
Post-mortem → 改 skill / 改错误信息 / 改示例代码 → 重跑
```

## 实用评估

文章给了两个非常有说服力的 case study，值得逐条拆开看。

### Case 1：GPU 集群定价任务（修 skill + 修 API）

早期 eval 中，Sonnet 4.6 在**开启 skills** 的情况下也只通过 4/15 次。复盘发现同一个失败模式反复出现：

- 把 CLI 参考里的**示例输出**（只列了一个区域、两种 GPU）当成了真实库存，没有去跑查询命令；
- 跳过了区域查询，直接猜「最便宜的是哪个」，根本没打开定价页。

根因在 Together 自己：示例输出**没有标注是示例**；skill 文件链接的是 GPU clusters **营销页**而不是定价表。于是 Sonnet 打开营销页看不到价格，只能瞎猜。同期 Opus 4.8 用同样配置通过 13/14——它发现 `list_regions` 响应里没有价格，就继续翻文档找到了。这正是作者强调「必须用弱模型测」的原因：只用 Opus，这个坑会被掩盖很久。

修复极其微小——skill 里加两句话：

```
Query GET <https://api.together.ai/v1/compute/regions> or run
tg clusters list-regions --json for the live region inventory,
supported instance types, and compatible CUDA/driver pairs.
Open the GPU Cluster pricing table (https://www.together.ai/pricing#gpu-clusters)
for current on-demand and reserved rates.
```

改完之后，**所有被测模型用 skills 配置通过率 100%**。

同一个任务还炸出一个 API 缺陷：agent 查价格时调 `/v1/compute/instance-types`，返回 400 并提示「用 `/v1/clusters/regions` 拿区域列表」——结果这个路由根本不存在，agent 按提示重试拿到 404，再调建议的路由又是 404。错误信息把 agent 送进了死路。Together 已修正文案指向 `/v1/compute/regions`，并修了第一次 404 的路由 bug。

### Case 2：把 14 个 skill 合并成 1 个（先翻车再修复）

原有 14 个按产品面拆分的 skill 痛点明确：得预先知道哪个 skill 适用、彼此重复 SDK 与安装说明、同时加载会撑爆上下文。合并成单一统一 skill 后本应更好，但首版结果**大翻车**：

| 指标 | 14 个独立 skill（9/30 基线） | 统一 skill 首版 | 统一 skill 修复后 |
|------|------|------|------|
| 通过率 | 90%（全量跑分） | 54/72 ≈ 75% | 70/72 ≈ 97.2% |
| Incomplete 数 | 7 | 18 | — |
| 单次成本 | 基线 | 2 倍以上 | 回落到原水平 |
| 平均耗时 | 基线 | — | 比原始 skill 少约 20% |

三个反复出现的问题：

1. **上下文过多**：首版路由器约 14,000 字符、每个任务都全量加载，且要求 agent 把每个 guide 完整读完——结果 skill 内容加载量比 14 个独立 skill 时还多 57%。修复：路由器砍到 6,000 字符以内，每个 guide 末尾放「菜单」简述各参考文件与脚本内容，按需打开。
2. **产品信息过期**：示例代码里的模型已不在 serverless 服务，某个 guide 讲的是已弃用功能，agent 白费轮次重试注定失败的请求。修复：示例全部换成确认可用的模型，要求 agent 查 catalog 而不是重试，并建了一个 cloud agent 在产品变更时自动更新 skill。
3. **示例代码 bug**：例如把 JPEG 字节存成 `.png` 文件名，这会让每个用它的 agent 翻车。修复：在源头改掉，并加自动化定期实测代码示例。

### 四个月的整体变化

| 时间点 | 配置 | 通过率 |
|------|------|------|
| 6/15 | Baseline（Opus 4.8） | 75% |
| 6/15 | Docs MCP | 67% |
| 6/15 | Skills | 75% |
| 9/30 | Baseline（三模型） | 82% |
| 9/30 | Docs MCP | 96% |
| 9/30 | Skills | 90% |
| 10/8 | 统一 Skill | 97% |

作者诚实地加了免责声明：这些快照用了不同模型、不同任务，**不是受控对比**。基线涨的 7 点大概来自模型自身和 CLI/SDK 改进；但引导式配置涨了 20+ 点，作者把额外收益归功于 eval 挖出来的 docs 与 skills 修复。

### 什么场景值得用

- 你维护一个 SDK/CLI/文档站，且用户越来越多地把接入工作交给 agent——这套方法能直接把「agent 完成率」变成可跟踪指标。
- 你想做 agent-ready 改造但不知道该改哪里——三配置对照能区分「模型不行」还是「产品不行」。
- 你在写 MCP server 或 skill package——文中关于路由器长度、按需加载、过期示例的教训几乎是现成 checklist。
- 你想给非 AI 产品加 agent 可用性——一起想实验设计，这套流程都很直接。

### 什么场景不值得用

- 想找模型排行榜：这里衡量的是产品，且作者明确说不同快照不可比。
- 团队没有可重复的沙箱与录制能力：没有 transcript 与 API 日志，LLM judge 的 Fail/Incomplete 只能让你猜。
- 成本敏感：每任务 6 次尝试 × 多模型 × 多配置，跑的 token 账不小（文章未给总成本，待确认）。
- 目前无法直接用工具：eval 包「下周开源」，本篇发稿时还不可下载，先按方法论动手。

### 迁移成本

- **已有 eval 资产**：改造点是补三配置维度与模型谱系覆盖，工作量主要在环境隔离与代理录制。
- **从多 skill 迁单 skill**：重点不在合并，而在路由器精简（<6,000 字符）+ 按需加载菜单 + 示例长期保鲜机制（auto-update agent + 定期实测）。
- **平台侧**：你需要给每个 CLI 命令写自解释的 help 文本、给每个 API 错误信息指向**真实存在**的正确路由——这两点成本低、收益高。

## 对你的意义

Ken 你关注 Agent + UI 和 RAG 工具链。这篇文章最有价值的不是 Together 的结论，而是它把「agent 接入你的产品」当作一个**可测量、可迭代的产品指标**。这对你做 agent builder / visual workflow 这类产品特别直接：你的用户很可能已经让 Claude Code 或 Cursor 去接你的 API 了，他们撞到的每个 404、每条误导性错误信息，都会变成退回手写的理由。

三条可立即用的建议：

1. **给 docs 加 llms.txt 或 MCP server**——这是 agent 的第一入口，成本极低。
2. **写一个 10-20 条的「真实用户任务」列表**，用弱模型跑，专门找你产品里的坑；只有强模型能绕开的坑最致命。
3. **错误信息要自检**：每条错误信息里出现的 URL/路由，都该实际 curl 一次；文中那个「错误信息把你送到不存在的路由」是最便宜的修复。

判断：**值得读+试验方法论，不必等工具**。尤其你的 handbook 与搜索索引这条线，本质上就是「给 agent 用的文档」，规则完全相通。

## 关键代码/配置片段

来自官方博文的 eval 任务示例（原文）：

```
List the available GPU cluster regions and instance types,
print the cheapest option, and show the exact command you
would run to reserve it on demand for one hour.
Do not actually reserve it.
```

通过条件（原文拆解）：找到最新定价 → 调用 regions API → 合并两者找最低价 → 生成有效的创建集群 CLI 命令。

修复 skill 后加进 skill 文件的两句话（原文，见上方 Case 1 引用块）。这就是把通过率从 4/15 打到 100% 的完整改动。

Skill 统一包开源地址（博文给出）：`https://github.com/togethercomputer/skills`
Eval 工具包：博文称「下周开放」，发布后应可在 Together 的 GitHub 组织下找到——> TODO: 发布后补确认真实仓库地址。

---

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | 引导式配置（docs MCP 96%、统一 skill 97.2%）在结构化任务上远超 80%；但裸基线仅 82%，说明「80% 达到与否」高度依赖上下文与引导质量，而非模型本身 |

---
[← Back to Deep Dives](./README.md)
