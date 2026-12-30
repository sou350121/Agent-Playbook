---
auto_generated: true
generated_at: "2026-12-30T09:01:01Z"
source_url: "https://openai.com/index/enterprise-ai-in-2027"
signal_type: "significant_update"
---
# Agentic 已占企业输出 token 的 76%：前沿企业与普通企业的差距正在拉大到 8.1× (Enterprise AI in 2027: Agentic Tokens Hit 76%, Frontier Gap Widens to 8.1×)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-30
>
> **项目/工具**: OpenAI Enterprise Signals / "AI use is accelerating. So is the gap between companies."
> **链接**: https://openai.com/index/enterprise-ai-in-2027
> **核心定位**: 这不是一个产品发布，而是一份带结构化数据的年度信号报告 —— 用「企业输出 token 构成」这个代理指标，量化了 2026 年 Agentic 工作负载如何从边缘（3%）变成主流（76%），以及采用深度如何成为新的企业分化轴。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句话定位**：OpenAI 用自家 enterprise 客户的 token 数据，证明「Agent 不再是一个功能，而是企业 AI 的主要工作负载形态」，并首次公开了前沿企业与普通企业之间的采用深度差距。
- **现在值得用吗**：看场景 —— 如果你在做企业级 Agent 架构选型或路线规划，这份数据是目前最容易拿到的一手基准；如果你只关心单点工具的 API 变更说明，这份报告不含可执行的技术变更。
- **适合场景**：企业 AI 战略规划、Agent 平台选型论证、给管理层讲「为什么我们要从聊天框升级到 Agent 运行时」时的数据弹药。
- **不适合场景**：寻找具体 API / SDK / 架构实现细节；想比较不同厂商（OpenAI 之外）的采用度；需要严格因果推断的研究（这是描述性数据，非实验）。
- **与「前版」核心差异**：同类企业 AI 采用报告的常见口径是「多少员工用了 AI」，这份报告换成「token 构成 + 人均 token 倍差」，把度量单位从「人」推进到「工作量的性质」。

## 是什么 / 解决什么问题

企业 AI 采用度报告通常停在「多少比例的公司用上了 AI」。这个口径在 2026 年已经不够用了 —— 因为几乎所有公司都在用，差别不在「有没有用」，而在「用到了什么程度」。

OpenAI 这份报告的切入点是指标改造：不问「是否在用」，问「输出 token 由什么构成」。它把产品类型当作使用方式的代理指标：

| 度量口径 | 包含产品 | 含义 |
|----------|---------|------|
| Using agents（用 Agent） | Codex、ChatGPT Work、Dots | 派任务，而不是问问题 |
| Asking / chatting（问 / 聊） | ChatGPT | 对话式问答 |
| 排除项 | 其他产品 | 2026 年 11 月占被测输出 token 的 3.5% |

在这个口径下，2026 年的曲线非常陡：**agentic 产品的 token 占比从一年前的 3%（当时全部来自 Codex），到半年前的 38%，再到 2026 年 11 月底的 76%**。官方原文的表述是：占企业输出 token 的比例「翻倍」，达到 76%。

配套的第二个指标是「前沿企业 vs 普通企业」的差距。这里的定义很具体：

- **Frontier firms**：按「每活跃用户输出 token」排名取**前 10%**
- **Typical firms**：取**中间 10%**（中位数附近）
- **基准 1×**：2026 年 11 月普通企业的平均每活跃用户日均输出 token

在这个定义下，差距从 **2026 年 5 月的 4.9× 扩大到 11 月的 8.1×** —— 半年内扩大了接近三分之二。原文明确指出这个趋势「跨行业、跨地域、跨公司规模都成立」。

## 技术架构拆解

### 核心设计决策

这份报告的方法论选择本身就是信号：

- **用 token 而非「用户数 / 席位」当单位**：席位数说明谁付了钱，token 构成说明钱花在了什么工作形态上。前者是采购指标，后者是行为指标。
- **用产品类型做行为的代理变量**：官方原文承认这是 proxy ——「We use product type as a proxy for how people use AI」。这是一个有意识的简化，代价是它无法区分同一个人在同一产品里做的是 chat 还是 agent 调度。
- **双向看分子与分母**：不只报绝对量增长（普通企业一年翻倍），同时报相对量差距（4.9× → 8.1×）。这两个数字同时为真，且不矛盾：所有人都在涨，但涨速不同。
- **方法论公开修订**：原文明确写了一行 ——「Since the last release, we have revised how we calculate the frontier gap with more reliable data.」指标定义改过，意味着跨期比较要谨慎，尤其是别拿不同版本的 4.9× / 8.1× 直接画趋势线。
- **给出可自助对照的入口**：企业客户可以「Sign in with ChatGPT」查看自己组织在若干 benchmark 上相对 frontier firms 的位置。这把一份报告变成了一个留存工具。

### 与前版/竞品的关键差异

| 维度 | 常见企业 AI 采用报告 | 本报告 |
|------|------------------|--------|
| 度量单位 | 席位 / 员工使用率 / 是否已部署 | 输出 token 构成 + 每活跃用户 token 倍差 |
| 分层方式 | 按行业、公司规模 | 按「采用深度」分位（前 10% / 中间 10%） |
| 结论形态 | 「X% 的企业已采用」 | 「所有人的采用都在涨，但前沿 vs 普通的倍差在半年内从 4.9× 扩到 8.1×」 |
| 使用方式 | 引用一个数字做市场判断 | 可直接与企业自身数据对照（ChatGPT Enterprise 登录） |
| 数据来源性质 | 多为调研问卷 | 产品侧 token 计量（OpenAI 自有客户） |
| 统计边界 | 通常是全市场 | 仅 OpenAI 企业客户，且排除其他产品（占 3.5%） |

### 架构/信息流图

报告里的数据可以整理成一条「采用深度阶梯」——越往下，差距越大：

```
采用深度阶梯（2026 年，按企业分布）          前沿 vs 普通的差距倍数
─────────────────────────────────────────────────────────────
输出 token 构成：agentic 占 76%          （所有人，全行业）
  └─ 制造业最高 82% / 金融保险最低 62%     → 行业差距仅 20pt

行业间最分散的维度：职业内部结构
  └─ 各职业间 agentic 占比差 43 个百分点   → 职业差距 ≈ 2× 行业差距

能力使用深度
  browser / computer tools
    OpenAI 内部 >75%  ｜ 前沿 15%  ｜ 普通 2%      → 约 7.5×
  plugins（连接公司知识与工具）
    OpenAI 内部 ≈90%  ｜ 前沿 23%  ｜ 普通 2%……   → 前沿约 4× 普通
  skills（可复用指令）
    OpenAI 内部 几乎全部 ｜ 前沿 42% ｜ 普通 14%…… → 3×
  Dots（持久化 Agent）
    OpenAI 内部 多数在用 ｜ 报告未给数值     → TODO
─────────────────────────────────────────────────────────────
人均输出 token（总效率）
  前沿 20×（对 2025-09 普通基准） ｜ 普通 2.5×
  当前倍差：4.9×（5 月）→ 8.1×（11 月）
```

> 注：上述「≈ / ……」表示数字来自报告原文的约数和倍数表达，原文明示为 approximate。Dots 的普及率报告只做了定性描述（"most OpenAI employees"），未给具体百分比 —— 此处标 TODO，不做推算。

## 实用评估

### 什么场景值得用

- **给企业 Agent 平台立项做论证**。76% 这个数字配合「每个行业都超过一半」的分布（62%–82%），能直接说明「Agent 已经不是可选项」。
- **做内部能力差距自检**。报告给了五个可量化能力维度（computer use / plugins / skills / Dots / 人均 token），可以直接拿自己团队的数据去对照 frontier firms 的数值（15% / 23% / 42% / — / 8.1×）。
- **设计「采用深度」而非「采用率」的 KPI**。如果你的团队考核还是「多少人用了 AI」，这份报告提供了一个更好的框架：考 token 的性质（agentic 占比），考能力使用覆盖率。
- **判读 vendor 叙事**。OpenAI 自己把 2027 定性为 "the year of agentic enterprises" —— 知道这是厂商立场的年度叙事，比当成中性研究报告更安全。

### 什么场景不值得用

- **推断非 OpenAI 客户的现状**。数据全部来自 OpenAI 自家 enterprise 客户，且明确排除了其他产品（占被测 token 的 3.5%）。用它对整个企业 AI 市场做定量结论，会有系统性偏差。
- **做因果结论**。「前沿企业 token 多 → 所以他们更成功」是相关性，报告没有给出收入、产出或 ROI 的对照数据。
- **需要精确可比的时间序列**。官方明示修订过 frontier gap 的计算方式，所以跨期比较（尤其跨版本）不可靠。
- **小型团队照搬五步建议**。报告末尾的 "five steps"（redesign work around agents / deploy persistent agents / equip agents / help employees collaborate / governance & security）是写给企业规模决策者的，对 5 人团队极易变成空谈。
- **把它当成基准性能测试**。这里没有 benchmark 分数，只有 token 计数 —— 别拿它去论证模型质量。

### 迁移成本

这份报告没有代码可迁移。但如果决定把它当成「采用深度诊断框架」用，需要的投入是：

| 动作 | 需要做什么 | 大致工作量 |
|------|-----------|-----------|
| 定义自己的代理指标 | 确定用什么度量「agentic 占比」（token、请求数、任务数） | 半天讨论 |
| 埋点/计量 | 现有 LLM 网关或日志里区分 chat vs agent 调用 | 1–2 周（取决于是否已有网关） |
| 能力覆盖盘点 | 统计有多少人真正在定期用 computer use / plugins / skills | 1 天调研 |
| 基线对照 | 拿 2026-11 普通企业基准（1×，均值）对齐自家数据 | 1 天 |

## 对你的意义

三条可直接行动的点：

**1. 「难点已经从模型能力转移到采用深度」。** 报告里最有价值的一组数字不是 76%，而是能力覆盖率的阶梯：computer use，前沿企业 15%，普通企业 2%；skills，42% vs 14%。这说明同一批模型下，差距主要来自「用了多深的现有能力」，而不是「买了哪个模型」。对我们维护 Agent-Playbook 这件事的启示是：文档的重心应该放在「怎么把已有能力用到最深处」（skills 组织、插件边界、持久化 Agent 的设计），而不是追新模型发布。

**2. 「persistent agent 开始有人真的在跑」。** Dots 被列为 agentic 产品的三件套之一，定义是「持续承担责任的虚拟同事」，并使用 Amplitude 作为案例：agent 持续分析产品使用数据、识别改进机会并提出方案，把原本一个月的产品改进压缩到一到两天（官方表述为 "product improvements that previously took a month can now be delivered in just one or two days"）。这是「Agent 从一次性调用到常驻服务」的信号，值得作为架构模式单独追踪 —— 但注意这是单一案例，报告未给统计口径，**标记为待验证**。

**3. 效率提升的案例值得记，但要标清楚单位。** Asana 用最多 4 个并行 Codex agent 替换老测试系统，官方说原本以旧速度需约 5 年，实际约 2 周完成；BNY 法务团队每年处理 3000+ 供应商协议，法务审核时间减少 75%。这些都是**个例**而非均值，引用时务必带上「case study, not aggregate」的标注。

**建议：跳过 OpenClaw/内部工具迁移，观望但立刻做一件事 —— 用报告的五维能力清单给自己做一次覆盖度盘点。** 这个成本一天不到，但它可能直接指出目前最大的效率缺口在哪（大概率是 computer use 或 skills 覆盖率）。

## 关键数据与引用

以下是报告原文中的关键数字（直接引用，未做换算）：

```text
# agentic 产品占企业输出 token 份额
2025-11  :  3%   (全部来自 Codex)
2026-05  : 38%
2026-11  : 76%   (ChatGPT Work + Codex + Dots；翻倍)

# 行业分布（2026-11，agentic 占该行业输出 token 的比例区间）
最低 62%  —  金融与保险（finance and insurance）
最高 82%  —  制造业（manufacturing）
全行业均 > 50%

# 职业间分布差异
跨职业范围：43 个百分点（约为跨行业范围的两倍）
computing / mathematics / engineering 高度依赖 agentic 产品
business / administrative / legal：近一半输出 token 来自 ChatGPT

# frontier vs typical（前 10% vs 中间 10%，按每活跃用户输出 token 排名）
2026-05  : 4.9×
2026-11  : 8.1×（差距半年内扩大近三分之二，跨行业/地域/规模一致）
对 2025-09 普通企业基准：frontier 20× | typical 2.5×

# 能力使用覆盖率（regularly used）
computer use / browser tools : OpenAI 内部 >75% | frontier 15% | typical 2%
plugins                      : OpenAI 内部 ≈90% | frontier 23% | typical 2%(基准) → 前沿约 4× 普通
skills                       : OpenAI 内部 几乎全部 | frontier 42% | typical 14% → 约 3×
Dots（persistent agents）     : OpenAI 内部 "most" | 无具体数值 → TODO

# 企业案例
Asana : 最多 4 个并行 Codex agent；预估 5 年的测试系统迁移 → 约 2 周
BNY   : 每年 3000+ 供应商协议；法务审核时间 −75%
Amplitude : 产品改进 1 个月 → 1–2 天；常驻 agent 持续分析使用数据

# 方法论备注（原文）
"Since the last release, we have revised how we calculate the frontier gap
 with more reliable data."  → 跨期比较需注意修订
"We use product type as a proxy for how people use AI." → 代理变量，非直接观测
其他产品占被测输出 token 的 3.5%（2026-11，已排除）
```

> TODO: 报告未给出 Dots 的具体使用率、未给出 frontier gap 修订前后的差异幅度、未公开样本量与统计方法细节（指向 Enterprise Signals 页面）。

---

## 📌 待观察假设

本轮候选的 `assumption_matches` 为空，但这份数据与以下方向相关，仅作记录、暂不计入假设追踪表：

- **持久化 Agent（常驻 coworkers）成为主流形态**：Dots 被列入 agentic 三件套、Amplitude 案例常驻 Agent 落地 → 方向支持，但单案例、无统计口径，待 2027 数据验证。
- **企业采用深度（而非采用率）成为新分化轴**：4.9× → 8.1× 的倍差是最直接的量化证据 → 方向支持。

---

[← Back to Deep Dives](./README.md)
