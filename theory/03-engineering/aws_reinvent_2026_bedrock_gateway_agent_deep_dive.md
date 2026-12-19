---
auto_generated: true
generated_at: "2026-12-19T03:30:44Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/"
signal_type: "significant_update"
---
# AWS re:Invent 2026 复盘：Bedrock Gateway 统一管住 agent 舰队的成本与权限 (Control AI Costs and Govern Agent Fleets with Amazon Bedrock Gateway, AgentCore and Strands)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-19
>
> **项目/工具**: Amazon Bedrock Gateway + Bedrock AgentCore + Strands Agents
> **链接**: https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/
> **核心定位**: 用平台层（而非各团队代码）统一治理 AI 推理成本与 agent 权限——按用户/组挂美元预算，到顶即拦；按复杂度智能路由降本；把"公司里到底跑了哪些 agent"变成一份可审批、可隔离的台账。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: AWS 把 AI 成本控制从"看账单"前移到"请求到模型之前就拦"，并把 agent 的发现、授权、隔离、成本追踪全部收进 Bedrock/AgentCore 平台层。
- **現在值得用嗎**: 看场景——已经是 AWS 用户、且有 ≥3 个团队各自在建 agent 的公司值得申请 gated preview；单团队小规模没必要上这套治理。
- **適合場景**: 多账号/多团队共享模型额度的大企业；需要给 agent 上生产做合规审批的平台团队；月推理账单持续超预算的团队。
- **不適合場景**: 非 AWS 技术栈；单团队小项目（治理成本 > 收益）；需要智能路由跨 Bedrock 之外模型（当前仅 Anthropic + OpenAI，且是 gated preview）。
- **與前版核心差異**: 之前只能事后看账单 + 各团队自写权限逻辑；现在按身份挂美元预算、请求触顶直接阻断，且 agent 成本可下钻到单次 session / 单个 tool call 级别。

## 是什么 / 解决什么问题

re:Invent 2026 的主线是 agent。AWS CEO Matt Garman 在 keynote 中把 agent 称为 AWS 的"新超级用户"，而讨论集中在一个现实问题：**agent 为什么卡在 pilot 阶段上不了生产**——答案被归纳为成本、信任、安全三件事。

成本痛点的来源很具体：agent 在运行时自己决定用哪个模型、哪些工具、走几步，所以单次会话的成本每次都不一样，团队和账号之间的花费分散且看不清。博客引用的数据是：McKinsey 报告 93% 的组织超出了 AI 预算；KPMG 的调查显示只有 1/4 的大公司真正知道自己的 AI 花了多少钱。

治理痛点是另一个维度：agent 现在由公司里各种团队（很多人从没发布过软件）搭出来，平台管理员回答不了"有哪些 agent 存在 / 哪个能上生产 / 出问题怎么一键停"，安全团队原有的工具又触达不到 agent。

这次发布的组合拳就是分别对这两件事：**Bedrock Gateway + smart routing + AgentCore 成本可视化**管钱；**Agent Registry + AgentCore policy + Strands Box + Guardrails** 管权。

## 技术架构拆解

### 核心设计决策

- **治理放在平台层，不放各团队代码里**: 原文明确说这些控制"apply the same way to every agent instead of being rebuilt in each team's code"。策略在 agent 代码之外执行（enforcement runs outside the agent's code），agent 绕不过，开发者也不用每个 app 重写一遍。
- **预算在请求到达模型之前拦**: Bedrock Gateway 给每个用户/组选可用模型 + 美元预算，预算触顶后请求在到达模型前就停止（requests stop before they reach a model），而不是事后告警。每次改动记录到 AWS CloudTrail。
- **身份绑定请求**: Gateway 接现有登录系统（Okta、Microsoft Entra ID）或 IAM，让每个请求都归属到发起的用户或应用，财务与平台团队由此看清花费来源。一个 gateway 可服务多个 AWS 账号，容量/扩缩/可用性由 AWS 托管。
- **路由先影子跑**: smart routing 可按 shadow mode 跑在线上真实流量上，先看它的选择和预估节省，再决定切换。
- **上下文裁剪降 token 成本**: Strands Stash 把大的 tool 结果存进 workspace，只给模型一个短预览 + 路径；并保存 agent 学到的东西供下次会话续用，避免每一步都把整个工作状态重新送进模型。
- **每会话一个 microVM 隔离**: Strands Box on AgentCore Runtime 给每个会话独立 microVM，对每条文件路径、命令、HTTP 请求和 MCP tool call 按策略检查；工具凭证由 AgentCore gateway 在 agent 外部注入，agent 自己拿不到凭证。
- **跨轮对话的守卫**: Bedrock Guardrails 的 stateful guardrails（gated preview）把 system prompt + 相关会话历史一起评估，减少对正常指令的误报，更好地抓跨轮次或藏在 tool 结果里的攻击。

### 与前版/竞品的关键差异

| 维度 | 之前 / 传统做法 | 现在 / 本工具 |
|------|------------|------------|
| 成本控制时机 | 事后看账单、超了才发现 | 请求到模型前，预算触顶直接拦 |
| 成本归属 | 分散在各账号，看不清来源 | 请求绑定到用户/应用（Okta/Entra/IAM） |
| 模型选择 | 大多全走最强模型 | smart routing 按复杂度分流（早期结果：同质量、比全用最强模型低 40–50% 推理成本） |
| agent 成本粒度 | 只能看账号总额 | AgentCore observability 给出每 session/每 agent 的估算美元成本，可下钻到具体 model/tool call |
| agent 治理 | 各团队自建、事后无人说得清 | Agent Registry fleet view 自动列出全组织 agent，含 shadow agents，可一键 quarantine |
| 安全策略执行 | 在 agent 代码里、可能被绕过 | AgentCore policy 外部执行，可接 Check Point/Netskope/Rubrik/SentinelOne/Zscaler 等 |
| 工具凭证 | 可能放在 agent 进程内 | 由 AgentCore gateway 外部注入 |

### 架构/信息流图

```
用户/应用 ──► Bedrock Gateway
   │  身份: Okta / Entra ID / IAM
   │  1) 授权: 谁能用哪些模型
   │  2) 预算: 美元额度，触顶阻断
   │  3) 记录: CloudTrail
   ▼
smart routing（按复杂度/质量/成本目标分流；可先 shadow mode）
   ├─ 复杂任务 ──► frontier 模型 (Anthropic / OpenAI)
   └─ 简单任务 ──► 更省钱模型
   ▼
Bedrock / AgentCore Runtime
   ├─ 每会话 microVM + Strands Box（逐条检查 path/cmd/HTTP/MCP）
   ├─ tool 凭证由 AgentCore gateway 外部注入
   ├─ 成本 → AgentCore observability (每 session/agent、CloudWatch 指标+告警)
   └─ 对话守卫 → Bedrock Guardrails stateful (含会话历史)
   ▼
AWS Agent Registry: fleet view 自动列全组织 agent（owner / 审批状态 / 成本 / 风险数据）
   └─ 一键 approve / quarantine（可发现未注册 shadow agents，preview）
```

## 实用评估

### 什么场景值得用

- **多账号、多团队共享模型额度的平台团队**：Gateway 支持一个实例服务多个 AWS 账号、接入现有 IdP，并把请求绑定到用户/应用，正好解决"钱去哪了"的问题。
- **已有 agent 上生产或即将上生产的企业**：Agent Registry fleet view + AgentCore policy 外部执行 + Strands Box microVM 隔离，把"谁能跑什么、跑出了事怎么停"变成平台统一的控制面。
- **推理账单超预算、但不想靠手动换模型的团队**：smart routing 在 shadow mode 下可以先看预估节省再切；官方早期结果是"同等质量下比总是用家族里最强模型低 40–50% 推理成本"，Monday.com 在内测中匹配其最强模型质量的同时平均成本低 57%。这些是官方/厂商自述数据，非独立第三方 benchmark。
- **被评估成本压住的团队**：AgentCore evaluations 内置 evaluator 降价 10x、自定义 evaluator 降价 3x（官方说法），让"评每一个 session"在成本上变得可行。

### 什么场景不值得用

- **非 AWS 技术栈**：整套治理绑定在 Bedrock/AgentCore 上，退出成本高。
- **单团队、小规模项目**：这套控制面带来的接入成本（IdP 对接、策略配置、Registry 审批流）超过收益，直接用模型供应商自带预算/限流更省事。
- **需要跨多个云或直连多家模型 API 做路由**：gated preview 期间 smart routing 只支持 Anthropic 和 OpenAI 的模型，且路由结果与节省数据依赖官方说法待独立验证。
- **对成熟度要求高的生产场景**：Gateway、smart routing、stateful guardrails 仍是 gated preview，fleet cost、shadow agent 发现、stateful guardrails 等多项是 preview；上线前需确认区域、SLA 与是否有替代方案。
- **不熟悉 AWS IAM/CloudTrail 的团队**：权限与审计模型复杂，配置错误风险不低（原文中的 "AWS IAM for agents" 也仍为 preview）。

### 迁移成本

- **接入 Gateway**：对接现有 IdP（Okta/Entra ID）或 IAM、为每个用户/组配置模型白名单与预算，并把请求入口指向 Gateway。原文称由一个 gateway 服务多账号、无需新运维基础设施（AWS 托管），具体工作量取决于现有调用路径是否集中在少数入口。
- **启用 smart routing**：可先 shadow mode 在线上流量跑，观察选择与预估节省后再切换，切换风险相对可控。
- **接入治理层**：AgentCore runtime 上的 agent 可受益于 Agent Registry fleet view；使用 Strands Box 的 agent 需要按策略测试（可在本地用与生产相同的策略测试），再"几条命令"部署到 AgentCore Runtime。
- **对不在 AgentCore 上的 agent（如 EKS、Amazon Quick、AWS Ops Agent）**：fleet view 已覆盖，但深度隔离/策略执行能力可能有限，需确认。
- 整体迁移成本属中等偏高，具体工作量原始博客未量化 -> TODO: 待官方 docs 给出迁移步骤与配额说明。

## 对你的意义

若你的 agent 系统已在 AWS 上，最值得单独关注的是 **Bedrock Gateway 的"美元预算 + 请求前阻断"** 和 **AgentCore observability 的每 session/agent 成本下钻**——这两点把成本从"事后账单"变成了"运行时控制"。如果当前不在 AWS，建议先观望：gated preview 能力多、成熟度待观察，可以把"预算硬上限 + 请求级成本归属"当作自建 agent 平台的设计参考（在网关层做身份绑定 + 预算检查 + 记录，而不是等出账再告警）。

- **立即试用**：已在 AWS、多团队共享模型额度的平台团队，可申请 gated preview 用 shadow mode 验证 smart routing 的节省声称。
- **观望**：单团队小项目、非 AWS 栈；等 GA 和独立 benchmark 再评估。

## 关键代码/配置片段

原始博客未给出可直接引用的代码或配置片段，主要是发布说明与架构描述。

> TODO: 待 Bedrock Gateway/AgentCore policy 的官方文档发布后，补充策略配置与 Gateway 接入的最小示例。

---

[← Back to Deep Dives](./README.md)
