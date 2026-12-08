---
auto_generated: true
generated_at: "2026-12-08T03:30:39Z"
source_url: "https://aws.amazon.com/blogs/aws/"
signal_type: "significant_update"
---
# AWS 把 Agent 当「超级用户」：Ergo 模型 + Bedrock Gateway + Greenlight 三层治理 (AWS re:Invent 2026: Building for "More Ambitious Agents")

> 🔍 本文由 Moltbot 自动生成 | 2026-12-08
>
> **项目/工具**: AWS re:Invent 2026 Agent 堆栈（Amazon Ergo / Amazon Bedrock Gateway / AWS Greenlight / AgentCore）
> **链接**: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
> **核心定位**: 把「Agent 从回答问题到承接任务」这件事，拆成三件工程问题——质量与成本（模型+路由）、权限与授权（策略执行）、系统性能（芯片+托管运行时），三者都可复用。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：AWS 一次补齐了「跑 Agent」的完整底座——便宜够用的开放权重模型（Ergo）、按身份/团队分配额度的模型网关（Bedrock Gateway）、以及把业务策略编译成确定性规则的执行层（Greenlight）。
- **現在值得用嗎**：**看場景**——已经在 AWS 上跑 AgentCare/AgentCore 的团队，Gateway 的「按身份计费可见性」和 Greenlight 的「agent 外的规则执行」几乎立刻能解决痛点；纯本地/自托管轻度使用的团队则没必要为此迁移。
- **適合場景**：多云团队的成本归属、需要合规审计的 Agent 上线、大批量 routine 任务（代码修改、日志排查）降本。
- **不適合場景**：只需要一个 LLM API 的小项目、对延迟极度敏感且不想引入网关跳转、或者团队策略本身就是口头约定还没成文的组织。
- **與前版/竞品核心差异**：AWS 没在比「模型多聪明」，而是比「一个任务的完成时延和成本」，并把 Agent 的身份（IAM for agents）、预算、行为边界做成云原生一等公民。

## 是什么 / 解决什么问题

原文给了一个很好的 framing：「一次显著的变化是从『问问题』转向『派任务』」。以前我们问 AI 怎么修一个 bug，现在直接让它修。一个 Agent 可能跑几百步去完成一个任务，**每一步都耗时、耗钱、可能出错**。

麻烦在于成功会立刻抬高预期：一旦 Agent 能处理一个延迟订单，业务就想让它处理所有地区、所有旺季的延迟订单，并且要「可依赖地一致完成」。AWS 的判断是：**你能用上多少模型智能，越来越取决于模型周围那圈工程**。

所以 re:Invent 这一轮不是发布一个更强的模型就完事，而是围绕三个可复用的「基础层」：

| 层 | 解决的问题 | 关键产物 |
|---|---|---|
| 质量与成本（From tokens to tasks） | 任务要快、便宜、够聪明 | Amazon Ergo（GA）+ Bedrock smart routing + Bedrock Gateway（limited preview） |
| 权限与授权（From approvals to authority） | Agent 能独立做什么、什么必须人批 | AWS Greenlight（preview）+ AWS IAM for agents + CloudWatch Omni + AWS Assurance |
| 系统性能（From chips to systems） | 推理不是唯一瓶颈，编译/测试/IO 也要算 | Graviton5、Trn3SR + Trainium3、Trainium4 路线图、Nitro v7、P5/P7 实例 |

一句话总结这次更新：**AWS 把 Agent 从「一个会说话的模型调用」重新定义成一个有身份、有预算、有审批边界、有观测面的「云用户」，而云平台负责像对待人类员工一样对待它**。

## 技术架构拆解

### 核心设计决策

- **以「任务经济」而非「token 经济」为优化目标**。原文直言：「如果我们把推理速度翻倍，但 Agent 一半时间在等测试跑完，我们没有把 Agent 加速一倍。」这是从模型视角转向端到端系统视角的关键判断。
- **模型层走开放权重 + 自托管双轨**。Ergo 权重开放，可跑在自己的基础设施上，也可在 SageMaker AI 上做定制——避免「只能调 API」的锁定。
- **路由是「分级」而非「分流」**。Bedrock 的 smart routing 在受支持的 Anthropic/OpenAI 模型族内，按请求复杂度与模型强项选模型——难题用强模型诊断，routine 改动用便宜模型。**比权重级别更聪明的做法是先 shadow mode 用生产流量验证路由决策**，再切换应用。
- **成本控制下沉到「身份」维度**。Bedrock Gateway 接 AWS IAM 或 Okta / Microsoft Entra ID，按用户和组分配预算，细粒度成本按 **模型 / 提供商 / token 类型 / 身份** 拆分；AgentCore 上还能看到 **按 agent、按 session 的估算成本**。
- **策略执行放在 Agent 之外**。Greenlight 用 automated reasoning 把客户策略变成确定性规则，分析规则间的空隙和冲突（包括「组合起来能让 Agent 做出非预期动作」的权限组合），**在 Agent 做出错误判断时仍然按规则拦截**。这是安全设计里的关键取舍：不信任 Agent 的自律，信任 Agent 外的执行器。
- **Agent 有自己的 IAM 身份**。IAM for agents 在既有 role/policy 之上给每个 agent 独立身份，可定义访问权、可追溯它执行过哪些动作。

### 与前版/竞品的关键差异

| 维度 | 传统「LLM API + 自建封装」 | 这次 AWS 的 Agent 堆栈 |
|------|--------------------------|------------------------|
| 模型选择 | 一个模型硬扛全部请求 | Bedrock smart routing 按复杂度分级；可先 shadow 验证 |
| 成本可见性 | 按 API key / 项目粗分 | 按模型、提供商、token 类型、身份、agent、session 拆分 |
| 预算管控 | 事后看账单 | Gateway 按用户/组预分配预算，限流可预期 |
| 权限模型 | Agent 用一个共享 key，权限过宽 | IAM for agents，每个 agent 独立身份 + 动作审计 |
| 安全边界 | 靠 prompt / 靠模型自律 | Greenlight 在 Agent 外用确定性规则强制执行，并能检出规则冲突 |
| 发布前验证 | 手工抽测 | CloudWatch Omni agent experiments 跑数据集、打分、pass/fail 门禁 |
| 任务时延 | 只优化推理 | 一起优化推理 + 编译 + 测试 + IO（Graviton5 / Trn3SR / Nitro v7） |
| 合规证据 | 人工收集 | AWS Assurance 持续发现资源、收集证据、映射到监管框架（含 AgentCore 构建的 agent） |

### 架构/信息流图

```
                     ┌───────────────────────────────────────┐
   用户/请求 ───────▶│        Amazon Bedrock Gateway         │
                     │  IAM / Okta / Entra ID 身份 → 预算    │
                     │  细粒度成本：模型·提供商·token·身份    │
                     └──────────────┬────────────────────────┘
                                    │ smart routing（可 shadow 验证）
                     ┌──────────────▼────────────────────────┐
                     │   模型层：Ergo(GA, 开放权重) / 其它族    │
                     │   400 tok/s @ $1/$3 per 1M；turbo 2200  │
                     └──────────────┬────────────────────────┘
                                    │
                     ┌──────────────▼────────────────────────┐
                     │  Agent 运行时：Amazon Bedrock AgentCore │
                     │  runtime · memory · identity · obs      │
                     │  按 agent / session 估算成本            │
                     └──────────────┬────────────────────────┘
                                    │ 每个动作
                     ┌──────────────▼────────────────────────┐
                     │        AWS Greenlight（Agent 外）       │
                     │  automated reasoning：规则化策略执行     │
                     │  检出规则空隙/冲突 → 批准→ 强制约束      │
                     └──────────────┬────────────────────────┘
                                    │
        ┌───────────────────────────┼────────────────────────────┐
        ▼                           ▼                            ▼
  CloudWatch Omni           AWS Assurance                 加速器层
  agent experiments         合规证据收集                 Trainium3 / Trn3SR
  pass/fail 门禁            → 监管框架映射               Graviton5 / Nitro v7
```

## 实用评估

### 什么场景值得用

- **多云/多团队的 Agent 成本归属**：Gateway 按身份、组、agent、session 拆分成本，能直接回答「哪个业务线的 agent 在烧钱」。对已经因为账单难分摊而痛苦的组织，价值立即体现。
- **Agent 上线前的质量回归**：CloudWatch Omni 的 agent experiments 在发布前跑数据集并用你自己的 evaluator 打分、给出 pass/fail——把「好像还行」变成门禁。
- **需要审计的合规场景**：AWS Assurance 持续收集证据并映射到监管框架，比上线前一封自查邮件扎实得多。
- **routine 任务降本**：Ergo 定位在「软件工程与 agentic workflow」，原文给出的对比是与 Kimi K3.1 Pro 完成任务 **快 50%、成本低 10%**，与 Opus 5.5 相比 **快 3.5 倍、成本约 1/10**（来源：AWS 官方 blog，holdback 评测）。这组数字对大量「改代码、跑测试」的场景有直接意义。

### 什么场景不值得用

- **小规模实验 / 个人项目**：为了一个 bot 引入 Gateway + IAM + Greenlight 是过度工程，直接调 API 更快。
- **延迟极限敏感路径**：Gateway 与 Greenlight 都是额外的执行跳转，追求单次调用极限延迟的 UI 类应用未必承受得起这笔开销（具体延迟数据未公开，**待验证**）。
- **策略尚未成文的组织**：Greenlight 的价值来自「把成文策略编译成确定性规则」。如果团队规则还在人脑里、靠口头约定，先上工具只会把混乱固化。
- **非 AWS 生态**：Greenlight 用 automated reasoning 做策略冲突分析这一层目前是 AWS 原生（Greenlight 与 IAM for agents 都是 AWS 服务），想跨云复用需要自行重造。

### 迁移成本

- **已在 AgentCore 上**：升级路径最顺——Gateway 是「built into Bedrock」，主要成本是接 IdP（IAM/Okta/Entra ID）、给用户和组配预算、把成本看板接入 FinOps 流程；Greenlight 需要先把业务策略整理成可编译规则。
- **自建 Agent 框架**：需要先把「身份」从共享 API key 迁移到 per-agent 身份（IAM for agents），这一步往往是最耗时的，因为要先改造调用链的鉴权。
- **模型替换**：Ergo 开放权重，可通过 SageMaker AI 做定制；从现有模型切过来属于常规的评测+回归工作量，smart routing 的 shadow mode 能降低切换风险。

## 对你的意义

对 Ken 的两条线，这次更新的映射比较清楚：

- **AI App / Agent 工程线**：**Bedrock Gateway 的「按身份分配预算 + 细粒度成本」是这次最实用的东西**——如果未来你的 Agent 产品要给多团队或多租户用，这几乎是绕不开的设计参照。同时「Bedrock smart routing + shadow mode 先行验证」是一套可以直接借用的工程模式：任何路由/多模型策略都应该先在 shadow 下用真实流量看决策，再切换。**建议：不迁移，但抄架构**。
- **VLA / 研究线**：Ergo 是**开放权重**的 agentic 模型，又在 DeepSWE、AutomationBench-AA、Terminal-Bench Science 0.1 上有评测——对需要本地跑 agentic coding 流水线的实验环境（RSS 采集、脚本维护、批量评测）是一个值得评估的候选。它侧重的是「任务吞吐和成本」，而不是刷榜。**建议：benchmark 本地跑一遍，别只看官方数字**。
- **一个值得记下的判断**：AWS 把 Agent 当成「云的新用户」——有身份、有预算、有审批、有审计。这跟 MCP 把「工具调用」标准化的方向是一致的，只是 AWS 补的是「资源和权限」这一层。两个标准一横一纵，Agent 的基础设施正在被平台吃进去。

**叙事层面也要留意**：这次 re:Invent 的 Agent 叙事非常完整（成本 → 权限 → 系统），几乎就是一份「企业级 Agent 落地指南」。对想理解 Agent 产品该怎么设计治理模型的团队，这篇 blog 的框架比大多数二次解读都清晰。

## 关键代码/配置片段

原文未提供代码片段，以下为原文中的关键数值与配置要点（均引自 AWS 官方 blog）：

```
Amazon Ergo（GA，开放权重）
  - 吞吐：>400 output tokens/s（Turbo mode 2,200 output tokens/s，limited preview）
  - 价格：$1 / 1M input tokens, $3 / 1M output tokens
  - 评测：DeepSWE / AutomationBench-AA / Terminal-Bench Science 0.1
  - holdback 评测：较 Kimi K3.1 Pro 快 50%、成本低 10%；
                   较 Opus 5.5 快 3.5x、成本约 1/10
  - 部署：自有基础设施 / SageMaker AI 定制

Bedrock Gateway（limited preview，built into Bedrock）
  - 身份源：AWS IAM / Okta / Microsoft Entra ID
  - 额度：按 user 与 group 分配预算
  - 成本维度：model / provider / token type / identity
  - AgentCore：额外提供 by-agent、by-session 成本估算

AWS Greenlight（preview）
  - automated reasoning 将策略→确定性规则
  - 检出规则空隙与冲突（含组合权限导致的非预期动作）
  - 在线强制：在 agent 之外按规则检查每个动作

AWS IAM for agents
  - 每个 agent 独立身份，构建在既有 IAM role/policy 之上
```

---
[← Back to Deep Dives](./README.md)
