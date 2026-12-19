---
auto_generated: true
generated_at: "2026-12-19T08:01:18Z"
source_url: "https://openai.com/index/bringing-dots-to-more-people-in-chatgpt"
signal_type: "significant_update"
---
# OpenAI dots 全球开放：从被动对话到常驻后台的主动 Agent (Bringing dots to more people in ChatGPT)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-19
>
> **项目/工具**: OpenAI dots（ChatGPT 内的主动式个人助理）
> **链接**: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
> **核心定位**: 把 ChatGPT 从「你问它答」变成「它在后台替你盯着、想起来才汇报、必要时先动手再等你批准」——这是 OpenAI 第一次把主动 agent 设为 Plus/Pro/Business/Enterprise 的默认形态。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: 一个常驻后台、有自己云电脑和个人邮箱（即将）、能接 Slack/邮件/日历、可在你批准下替你登录网站并用 ChatGPT Wallet 结账的主动代理——本篇文章说明 dots 从 9 月的限量上线扩展到全球 Plus 及全部 Business 席位，并在 Enterprise 默认开启。
- **現在值得用嗎**: 看场景——Plus/Pro 个人用户已自动能用（含临时额外额度），可以拿来试真实的长尾事务；企业用户要到 2027-01-13 前免费试用期结束前决定是否付费接入。
- **適合場景**: 需要跨渠道「盯事情」（比价、找房→找线索、盯邮箱/日历）的个人；用 dots 做 bug 分诊 / 月度预算核对 / 发布决策追踪的团队。
- **不適合場景**: 需要严格数据不出域、不能接受 agent 持有会话凭证的安全敏感团队；不在 ChatGPT 主力生态内的开发者（想直接调用 dots 的 API 目前并未在本篇公布）；担心「默认开启」带来治理成本的企业 IT。
- **與前版核心差異**: 9 月只有「介绍 dots」：这次补上 1Password/ChatGPT 密码管理器登录、ChatGPT Wallet 结账、iMessage/RCS/CarPlay 多渠道入口、将到来的独立邮箱、隐私中心与新的系统卡，以及 Enterprise 默认开启。

## 是什么 / 解决什么问题

OpenAI 在九月首次[介绍 dots](https://openai.com/index/introducing-dots/)，把它描述为「能够承担持续职责的、主动的个人助理」。本篇公告的核心是 **分发 + 信任**：dots 从今日起全球 Plus 可用、扩展到 EEA/英国/瑞士，Pro/Business Standard/Business Premium 全面落地，Enterprise 默认开启（免费试用至 2027-01-13，1 月 14 日起计费）。

这篇公告着重说明的是「怎么让用户敢把重要的事交给它」，能力增强只是其中一部分。原文说：自 9 月推出以来，OpenAI「扩展了支撑 dots 的模型系列」并让它更快更可靠，同时强调对「你已经授权过的动作少问一遍、对重要动作仍然要确认」的分寸感——这是 agent 体验里最难落地的部分：**授权粒度**。

第二类问题是「信任边界」。dots 要做的很多事——比价退款、买电视差价、找房、订餐、下单——都需要接触用户的钱和账号。因此本篇把两套机制放在显著位置：**登录凭证代填**（1Password / ChatGPT 密码管理器）与 **ChatGPT Wallet**（与 American Express、Chase、Mastercard、Visa 合作，每笔交易由用户审阅批准，且卡片信息对 dot 和商家都不可见）。

## 技术架构拆解

### 核心设计决策

- **主动（proactive）优先于被动**：dot 的定位是「发现你需要处理的事并帮你处理」，而不是等 prompt。它在后台持续「盯着」（keeping an eye on）用户交给它的事项，并在 ChatGPT 内提供查看页。
- **自己有「云电脑」**：dot 能在一台云电脑上登录网站并执行操作。对没有插件的网站，OpenAI 表示「正在与更多网站服务商合作」，让 dot 能通过云电脑使用它们。
- **授权网关在用户一侧**：登录用 1Password/密码管理器代填（需用户批准）；付款用 ChatGPT Wallet，每一笔都 **由用户 review 并 approve**，且 Wallet 对 dot 和商家都不暴露真实卡号。
- **多模态触达**：ChatGPT、Slack、Apple CarPlay 通话、iMessage/RCS（符合资格的 Pro 用户）；「不久后」dot 会拥有独立邮箱地址，可直接被转发邮件、被抄送。
- **上下文接入**：Google / Microsoft / iCloud 邮箱与日历，加 Google Drive；另外可经 ChatGPT 的 Health、Financial 类插件共享信息。
- **插件优先、10,000+ 插件目录**：dot 可直接调用 Figma、HubSpot、Atlassian、OpenTable、Instacart、DoorDash、Walmart、Best Buy、Shop、Microsoft SharePoint、Google Drive 等。
- **隐私与安全前瞻**：新增 dots Privacy Center，公开了系统卡（deploymentsafety.openai.com）；安全测试的经验被用来「加强 dot 遵循指令的安全检查」（例如起草邮件后等待批准再发送）。

### 与前版/竞品的关键差异

| 维度 | 之前（9 月首版 / 传统 ChatGPT） | 现在 / dots |
|------|------------|------------|
| 交互模式 | 人问、机器答，单次会话 | 常驻后台，主动发现并汇报进度 |
| 分发范围 | 限量用户 | 全球 Plus、Pro、Business 全部席位、Enterprise 默认开启 |
| 登录 & 付款 | 无 | 1Password/密码管理器代填 + ChatGPT Wallet（US Plus/Pro） |
| 触达渠道 | ChatGPT 内 | ChatGPT、Slack、CarPlay、iMessage/RCS（Pro 资格）、独立邮箱（即将） |
| 上下文 | 当前对话 | Gmail/Outlook/iCloud 邮件日历、Google Drive、Health/Financial 插件 |
| 权限粒度 | 每步都问 | 「已授权过的不再问，重要动作仍确认」 |
| 安全透明度 | — | 系统卡 + dots Privacy Center |

### 架构/信息流图

```
用户授权来源                   dot 的后台循环
┌──────────────┐         ┌──────────────────────────────────────┐
│ 邮件/日历(G/M/i) │  ───▶  │ 监控目标（"keeping an eye on"）      │
│ Google Drive   │         │   ├─ 变化检测（降价/冲突/新线索）    │
│ Health/Finance │         │   ├─ 需要时在 cloud computer 上操作   │
│ 10,000+ 插件  │         │   ├─ 登录代填 1Password / ChatGPT PM  │
└──────────────┘         │   └─ 付款 → 用户 approve → Wallet     │
   ▲                        └──────────────────────────────────────┘
   │                                    │
   │                                    ▼
   │                          触达渠道: ChatGPT / Slack / iMessage /
   └─── 用户审批与反馈 ───────  CarPlay / 未来邮箱
```

## 实用评估

### 什么场景值得用

- **个人长尾事项的代管**：原文列的例子都指向「跨多网站、需要持续盯、金额不大但耗时间」的任务——宽带涨价比价、电视促销价保退款、找房、志愿者排班冲突。这些场景里，agent 失败的成本低，成功省下的时间明显。
- **团队内的「事务性跟进」**：工程 bug bash 里的分诊 + 跑测试 + 更新 Linear 工单；财务月度汇总各部门预算的差异；发布负责人跟进决策变化。这些任务输入来自多个源，输出是清单或草稿，**有人把关**。
- **已经在 ChatGPT 生态的用户**：Plus 已经包含，且「暂时提供额外用量」（注意：dot 如需启动 Codex 或 ChatGPT 中管理任务，这部分仍会计入套餐额度）。

### 什么场景不值得用

- **把 dots 当成可编程 API 的开发者**：本篇没有提到 dots 对外暴露 API 或 SDK；对自己的 agent 框架而言，dots 是一个**自建方案的对照组**，不是一个可集成的组件。
- **数据合规要求严格的团队**：dots 需要接邮箱、日历、云盘，还要在云电脑上持有登录态。虽然 Privacy Center 已经上线，但「哪些数据进入上下文、留存多久」的细节还需要读一手文档确认（TODO: 隐私中心的具体数据保留政策未在本文核验）。
- **企业 IT 还没决定治理方案就默认开启的**：Enterprise 工作区默认启用、「所有 Business 席位类型均可使用」。这意味着**每个席位**都多了一个能动数据的 agent，权限/审计/成本都要事先想清楚——免费试用期到 2027-01-13，是**决策窗口**，不是「先开再说」。
- **Wallet 只在美国 Plus/Pro 可用**：其他地区的用户暂时无法用这一套结账能力；预期会带来地区能力差异。
- **高频、强实时的任务**：通过 iMessage/RCS 与 CarPlay 说明是「异步、人抬头时看一眼」的产品定位，不是低延迟自动化。

### 迁移成本

从「不用 agent 助理」到「让 dot 管几件事」：

| 步骤 | 说明 | 预估 |
|------|------|------|
| 接入上下文 | 连接邮箱/日历/云盘，授予插件权限 | 10-20 分钟 |
| 设定第一批任务 | 从低风险的小任务开始（比价、订阅涨价监控） | 依赖场景 |
| 检查授权边界 | 确认哪些动作要你批准（付款已强制） | 10 分钟 |
| 企业 rollout | 评估席位类型、钱包地区限制、试用后计费 | 到 2027-01-13 前完成 |

## 实战陷阱：部署 dots 前要想清楚的事

- **默认开启的代价**：Enterprise 工作区默认启用、「所有 Business 席位类型均可使用」——每个席位都多了一个能读取邮件、日历、Drive 并代为操作的 agent。没有事先定好「哪些数据源允许接入、哪些动作必须审批」的团队，等于把治理问题留给了用户。
- **地区能力不一致**：ChatGPT Wallet 目前仅美国 Plus/Pro 可用，登录代填依赖 1Password 或 ChatGPT 密码管理器。团队里跨地区的同事拿到的功能**并不一样**，在制度上要说清，而不是写成「我们有 dots」。
- **「主动」= 打扰**：dot 会在你没开口时提醒。个人可以先观察一周通知频率；对团队来说，这相当于多了一个会主动 @ 人的同事，不是零成本。
- **套餐额度会被吃**：公告写明 dot 若在 Codex 或 ChatGPT 中启停任务（例如分析你电脑上的文件），**仍照常计入套餐用量**。临时「额外用量」是限时的，不应当作长期预算。
- **权限模型无法自证**：公告用「少问一遍 / 重要动作仍确认」描述授权粒度，但没给出可配置的策略文档。想要「某类动作永不需要确认」或「某类数据源永不可读」的团队，**待确认**是否能通过设置表达。

## 对你的意义

对 Ken 的两条线，dots 这篇公告更值得看的是**产品形态的分界**，而不是某个新 benchmark：

**1. 它给出了「主动 agent」的默认形态样本。** 你一直在追的是 Agent + UI 这条线。dots 的做法是把 UI 从「一个输入框」变成「一个任务面板 + 后台盯梢列表」（ChatGPT App 里点 dot 头像看你交给它的事务和它盯着的事）。这对做 agent builder / visual workflow 的团队是明确信号：**任务的「状态视图」会和对话界面同等重要**。

**2. 授权粒度是可借鉴的工程范式。** 原文几乎每段都在强调「已经授权过的少问一遍」「重要动作要确认」。如果你的 workflow 引擎里有「人审」节点，可以照着这个口径来设计状态机：
- 低风险、重复性：批准一次，后续自动执行
- 高风险、不可逆：每次都要人工确认
- 金额/凭证类：走独立的审批面（Wallet 就是这样的隔离面）

**3. 隐私中心 + 系统卡是「信任产品」的新标配。** 想做企业 agent 的公司（尤其要卖进企业），把「系统卡 / 隐私中心」做成可链接的页面，比在 README 里写「我们重视安全」有效得多。

**建议**：**观望为主，轻试用**。你是 Plus 用户（假设），已经能用，可以拿 1-2 个**低风险**的盯梢类任务试一下——比如订阅涨价监控、比赛日程冲突提示，观察它「主动打扰」的频率是否是你的菜。不建议立刻做重依赖：钱包只支持美国，邮箱入口还是「coming soon」，企业治理细节要等隐私中心文档沉淀。**不要**把 dots 当作「工具调用框架」的替代品——它不具备这里需要的可编程性。

## 关键代码/配置片段

本篇**没有公布**任何代码或 API 配置。下面是公告原文中**可直接照做**的操作入口（引自公告，非推测）：

```text
# dots 的可用范围（全球，截至 2026-12-19 公告）
ChatGPT Plus       → 全球可用（临时提供额外用量）
ChatGPT Pro        → 全球可用
Business Standard  → 全球可用
Business Premium   → 全球可用
ChatGPT Enterprise → 工作区默认启用；免费试用至 2027-01-13（含当日），1 月 14 日起计费

# ChatGPT Wallet
可用地区：美国
可用套餐：ChatGPT Plus / Pro
合作方：American Express, Chase, Mastercard, Visa
规则：每笔购买由用户审阅并批准；卡信息对 dot 和商家都不可见

# 账号凭据代填（需用户批准）
1Password 个人密码库
ChatGPT 密码管理器

# 上下文连接（用户可选）
Google / Microsoft / iCloud 邮箱与日历
Google Drive
Health / Financial 等 ChatGPT 插件

# 可用渠道
ChatGPT、Slack、Apple CarPlay（通话）、iMessage 或 RCS（符合资格的 Pro 用户）
独立邮箱地址 —— 公告称"soon"，尚未上线
```

> 注：公告中提到的「系统卡」链接在中文版页面指向 deploymentsafety.openai.com 的一条链接，**待确认**其是否为 dots 专属版本；本文没有引用其具体分数或结论。

---
[← Back to Deep Dives](./README.md)
