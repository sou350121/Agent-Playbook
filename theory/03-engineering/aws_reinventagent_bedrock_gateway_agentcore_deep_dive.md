---
auto_generated: true
generated_at: "2026-12-31T03:31:33Z"
source_url: "https://aws.amazon.com/blogs/aws/"
signal_type: "significant_update"
---
# AWS 把「控制面」搬进 agent 调用链：Bedrock Gateway + smart routing + AgentCore 成本可见性 (AWS Bedrock Gateway: Dollar Budgets, Model Allowlists and Smart Routing for Agent Fleets)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-31
>
> **项目/工具**: Amazon Bedrock Gateway / Bedrock smart routing / AgentCore 成本可见性 / Strands Stash
> **链接**: https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/
> **核心定位**: 把「谁可以调哪个模型、花到多少钱就停、这个 agent 最近花了多少」从各团队代码里的约定，变成 AWS 平台层的强制执行点。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: Bedrock Gateway 在请求抵达模型**之前**做四件事——识别发起人、做授权、查美元预算、留审计记录；预算触顶直接拦截请求，而不是事后发账单告警。
- **現在值得用嗎**: 看场景。已在 AWS 上、且有 ≥3 个团队/账号各自在跑 agent、月推理账单说不清花在哪的组织，值得去排队申请 gated preview；单团队小项目不值得为它引入一层网关。
- **適合場景**: 多账号共享模型额度的平台团队；需要给 agent 上生产做合规审批、能一键隔离出问题 agent 的企业；想在不换模型的前提下先压 40-50% 推理成本的团队。
- **不適合場景**: 非 AWS 技术栈；只需要一个 LLM API 的小项目；需要网关同时路由 Bedrock 之外的自建模型（预览期 smart routing 只覆盖 Anthropic 与 OpenAI 模型族）；想直接拿到 GA 承诺的团队——Gateway 与 smart routing 都还在 gated preview。
- **與前版/竞品核心差異**: 以前成本控制是「事后看 Cost Explorer + 各团队自己写权限逻辑」；现在是按身份挂美元预算 + 模型白名单，请求在到达模型前就被拦住，且 agent 成本可下钻到单次 session、单个 tool call。

## 是什么 / 解决什么问题

这一轮发布的背景，AWS 自己的说法很具体：re:Invent 2026 上 AWS CEO Matt Garman 把 agent 称为 AWS 的「新超级用户」，而真正卡住 agent 从 pilot 走到生产的不是模型能力，是**成本、信任、安全**三件事。

成本这边的问题在于 agent 的账单结构变了。传统应用的调用量可以预估，但 agent 在运行时自己决定用哪个模型、调哪些工具、走多少步，所以「一次会话花多少钱」每次都不一样，而且分散在不同团队、不同账号里。多数团队因为「把每个请求匹配到合适模型太难」，干脆全部走自家最强模型。AWS 引用的数据是： McKinsey 报告 **93% 的组织超出了 AI 预算**；KPMG 的调查显示**只有 1/4 的大公司知道自己的 AI 实际花了多少钱**。

治理这边的问题同样直白：agent 现在由公司里各种团队搭出来（很多人从没上线过软件），平台管理员答不上来「我们有哪些 agent / 哪个能上生产 / 出问题怎么一键停」，而安全团队原有的控制工具根本触达不到 agent 这一层。

AWS 的应对方式是把控制点全部收进平台层：**Bedrock Gateway** 管「谁能调什么、花多少」；**smart routing** 管「这个请求该走哪个模型」；**AgentCore observability / AWS Agent Registry** 管「每个 agent、每次 session 花了多少」；**Strands Stash** 管「别把整个工作状态每次都重新塞进上下文」。

## 技术架构拆解

### 核心设计决策

- **预算在请求前拦，不在账单后告警**。Bedrock Gateway 给每个用户/组选可用模型并挂一个**美元预算**，预算触顶后「requests stop before they reach a model」。每次改动记录进 AWS CloudTrail。
- **身份就是计费维度**。Gateway 接企业已有的登录系统（Okta、Microsoft Entra ID）或 AWS IAM，每个请求都能归属到发起它的用户或应用——财务和平台团队因此第一次能看出钱是从哪来的。一个 gateway 可服务多个 AWS 账号，容量、扩缩、可用性由 AWS 托管，「no new infrastructure to run」。
- **路由先影子跑再切**。smart routing 支持在线上真实流量上以 **shadow mode** 运行，先看它的选择与预估节省，再决定是否切换。预览期覆盖 Anthropic 与 OpenAI 两家的模型。
- **成本可见性做到 session 级**。AgentCore observability 给每次 session、每个 agent 一个估算美元成本，可下钻到造成尖峰的具体模型调用或 tool 调用，也能把成本发布成 CloudWatch 指标并按美元阈值告警——「在 agent 还在跑的时候就发现它失控」。
- **把「有哪些 agent」做成台账**。AWS Agent Registry 的 Fleet view 自动维护组织内所有 agent 的清单（覆盖 AgentCore runtime、Amazon Quick、Amazon EKS、AWS Ops Agent），还能把运行在 EKS 上、从未注册过的 **shadow agent** 也揪出来；管理员可基于风险数据批准上生产、或**一键隔离**。
- **策略在 agent 代码之外执行**。第三方 guardrails（Check Point、Netskope、Rubrik、SentinelOne、Zscaler，CrowdStrike 即将加入）接进 AgentCore policy，安全检查由平台做最终允许/拒绝决定，「enforcement runs outside the agent's code」——agent 绕不过自己的护栏。
- **省 token 靠裁剪上下文而不是换模型**。Strands Stash 把大的 tool 结果存进 workspace，模型只看到一段短预览加一个路径；同时保存 agent 学到的东西，下次会话接着用。
- **评估便宜到可以全量跑**。AgentCore evaluations 把内置 evaluator 降价 **10x**、自定义 evaluator 降价 **3x**，官方给出的判断是「评每一个 session 现在可行」。

### 与前版/竞品的关键差异

| 维度 | 之前的做法 | 这次 AWS 的 Agent 控制面 |
|------|-----------|--------------------------|
| 成本控制时机 | 月底看账单，事后追认 | 请求到模型之前按美元预算拦截，改动入 CloudTrail |
| 成本归因粒度 | 账号 / 项目标签 | 用户或应用身份 + 单次 session + 单个 tool call |
| 模型选择 | 全部走最强模型（因为手工匹配不可扩展） | smart routing 按复杂度分级，先 shadow mode 验证 |
| agent 清单 | 靠人问、靠表格 | Agent Registry Fleet view 自动发现，含未注册的 shadow agent |
| 护栏执行位置 | 各团队在自己的 agent 代码里写 | 平台在 agent 代码外执行，可接第三方安全厂商 |
| 上下文成本 | 每步把整个工作状态送进模型 | Strands Stash 只给预览 + 路径 |

### 架构/信息流图

```
              ┌────────────────────────────────────────────────┐
  Okta/Entra  │            Amazon Bedrock Gateway              │
  / IAM ─────▶│  1. identify  (谁发的这个请求)                  │
              │  2. authorize (这个组能用哪些模型 = 白名单)      │
              │  3. budget    (美元预算查表；触顶 → 拦截)        │
              │  4. record    (每一次变更 → AWS CloudTrail)     │
              └───────────────────────┬────────────────────────┘
                                      │ 通过
                                      ▼
              ┌────────────────────────────────────────────────┐
              │        Bedrock smart routing (shadow→live)     │
              │  复杂任务 → frontier model                      │
              │  简单任务 → 更省钱的 model                      │
              │  预览期：Anthropic / OpenAI 模型族              │
              └───────────────────────┬────────────────────────┘
                                      ▼
                        模型调用（AgentCore 托管）
                                      │
      ┌───────────────────────────────┼────────────────────────────────┐
      ▼                               ▼                                ▼
 AgentCore observability       AWS Agent Registry (Fleet view)   AgentCore policy
 每 session / 每 agent         谁在跑、谁owner、审批状态       第三方 guardrails
 估算美元成本 + CloudWatch     一键隔离 misbehaving agent       在 agent 代码外做 allow/deny
 美元阈值告警
```

## 实用评估

### 什么场景值得用

- **多账号、多团队共享模型额度**：Gateway 能把分散在账号里的花费归到具体用户/组，并给每组挂预算。官方说法是「一个 gateway 可服务多个 AWS 账号」，这对已经把 agent 铺到多个业务线、但账单分不清的组织是最直接的收益。
- **想把 inference 成本先压下来**：smart routing 的早期结果是「与始终使用家族里最强模型相比，质量相当而推理成本低 **40-50%**」；Monday.com 在其内部 benchmark 上匹配了最强模型的质量、平均成本低 **57%**。这两条数字来自 AWS 官方博客，**不是**第三方独立复现。
- **要给 agent 上生产做合规审批**：Agent Registry 的 Fleet view + 审批状态 + owner 字段 + 一键隔离，正好对应「谁批准的 / 出了问题找谁 / 怎么立刻停」这三个审批会上必问的问题。
- **安全团队已有既定厂商**：AgentCore policy 接 Check Point、Netskope、Rubrik、SentinelOne、Zscaler 的检测器，并且最终决定权在平台而不是 agent 代码里。

### 什么场景不值得用

- **单团队、小规模**：治理层的价值随 agent 数量增长，一个 agent 一个团队时，引入 Gateway + Registry 的成本大于收益。
- **非 AWS 栈**：整套能力绑在 Bedrock / AgentCore 上，preview 期 smart routing 也只覆盖 Anthropic 与 OpenAI 两家的模型族。
- **要求 GA 级承诺**：Gateway、smart routing 是 **gated preview**，AgentCore observability 成本可见性与 Fleet cost 是 **preview**。要按长期 SLA 做采购决定的团队现在只能先试。
- **成本估算的精度要求极高**：session 级成本是「estimated dollar cost」，官方措辞就是估算值，不适合拿来做对外结算。
- **以为它可以替代自己的能力评测**：evaluations 降价 3-10x 也不代表「全量打分」等价于「测出你的业务是否做对了」。

### 迁移成本

迁移主要集中在三处，整体复杂度中低（前提是已在 AWS 上）：

1. **身份接入**：把 Okta / Microsoft Entra ID 或 IAM 接到 Gateway，确认用户/组的模型白名单与美元预算怎么划。这是组织决策，不是工程问题。
2. **调用路径改道**：把直连模型调用的入口改成走 Gateway。官方强调 gateway 由 AWS 托管、无需自建基础设施，所以主要是配置层面。
3. **Observability 接入**：要在 AgentCore observability 看到 session 级成本，agent 需要跑在 AgentCore 的观测面上；跨框架（如 LangGraph 等）的适配工作量** TODO: 需查阅官方 AgentCore observability 接入文档确认支持范围**。

## 对你的意义

对 Agent-Playbook 关注的方向，这次发布有三条可迁移的判断：

1. **「agent 调用的控制面」正在被平台化**。身份、预算、白名单、审计、隔离放在调用的必经路径上，而不是各团队各自实现——这与前面一批条目（自托管 Claude Managed Agents、AI-IAM 的可审计 MCP Gateway、AgentPool 强制 A2A bearer token）指向同一个方向：默认假设 agent 会越权，控制要在它之外。
2. **路由属于同一层**。smart routing 的 shadow mode 值得学：先用真实流量看路由会怎么选、能省多少，再切换。任何引入成本优化中间层的团队都可以照这个节奏走。
3. **上下文裁剪是降本第一手段，不是换小模型**。Strands Stash 的做法（大 tool 结果落盘、模型只读预览 + 路径、跨 session 保存学到的内容）对自建 agent 是零成本可直接借鉴的模式。

**建议**: 观望 + 小范围试。如果你的 agent 已经铺到多个业务线，去申请 Gateway/smart routing 的 gated preview，用 shadow mode 跑两周，拿到的节省数据比任何 blog 数字都有说服力；如果只是单一项目，先抄上面第 3 条的上下文裁剪模式就够。

## 关键代码/配置片段

官方博客没有给出 Bedrock Gateway 的配置示例（gated preview 阶段以控制台与文档为准），下面是文章中明确描述的策略逻辑，用伪代码表达，**不是官方代码**：

```text
# Bedrock Gateway 的判断顺序（依据官方描述整理）
on_request(model_call):
    identity = identify(issuer="Okta | Entra ID | IAM")   # 请求归属到人或应用
    require identity in gateway.principals

    allowed_models = gateway.allowlist[identity.group]
    if model_call.model not in allowed_models: deny(403)

    if spent(identity, period="month") >= gateway.budget_usd[identity.group]:
        deny(429)                       # 预算触顶：在到达模型前停止

    audit_log.append(identity, model_call.model, ts)   # 写入 CloudTrail
    return route(model_call)            # smart routing: 按复杂度/成本/质量目标选模型

# smart routing 的可验证做法
router.enable_shadow_mode(traffic="live")   # 先看选择与预估节省，再切换
```

> TODO: 官方博客称 smart routing 预览期仅支持 Anthropic 与 OpenAI 模型族，需查 Bedrock smart routing 文档确认具体模型清单与 GA 时间。
> TODO: `spent()` 的统计周期与预算重置规则（月度/手动追加）官方只说了「teams can raise or add to a budget as needed」，细则待查文档。

---

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-005: AI 工作流自动化成为企业 AI 最快增长场景 | 支持 | 增长更快的是「失控的成本」——AWS 用美元预算、模型白名单和 session 级成本可见性把 agent 放进企业采购可接受的范围，正是规模化落地的前置条件。 |

---
[← Back to Deep Dives](./README.md)
