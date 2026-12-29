---
auto_generated: true
generated_at: "2026-12-29T05:45:47Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/"
signal_type: "blog_post"
---
# WEX × AWS：企业级「身份感知」MCP Gateway 的生产落地样本 (WEX's Identity-Aware MCP Gateway on Amazon Bedrock AgentCore)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-29
>
> **项目/工具**: Amazon Bedrock AgentCore gateway + AgentCore identity（WEX 生产实现）
> **链接**: https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/
> **核心定位**: 用一个共享 MCP 网关，让约 6,500 名员工和一堆自建 Agent 走同一套 Okta 身份进企业系统——每次工具调用都能追溯到「谁」而不是「哪个共享账号」。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：把「人和 Agent 都要调 Jira/GitHub/Splunk」这件事收敛成一个受治理的共享 MCP 控制点。
- **現在值得用嗎**：看場景——如果你在企业里要上 MCP、又必须过安全审计，这篇是目前最完整的参考架构；如果是个人单机 Agent，用不上。
- **適合場景**：受监管行业（金融/医疗）的 Agent 落地、多团队各自造集成导致重复建设、需要「以用户身份行事」的 Agent。
- **不適合場景**：单机/个人 Agent、没有中央 IdP（Okta/Entra）的组织、只读工具为主的极简场景。
- **與「每个 Agent 自己配 MCP server + PAT」核心差異**：不再是 N 份凭据散落在笔记本上，而是 1 个网关统一验证、授权、发下游凭据、记账。

## 是什么 / 解决什么问题

WEX 是一家全球支付解决方案公司（mobility、corporate payments、benefits）。它早期就在用 Amazon Bedrock，内部有两个助手 ChatGTS（技术运维）和 Finn（员工生产力）。当这些助手和业务团队从「回答问题」转向「在企业系统里执行动作」时，三个问题同时冒头：

| 问题 | 表现 |
|------|------|
| 重复集成 | 各团队各自连 Jira、GitHub、Google Workspace，认证方式不一，笔记本上散着个人访问令牌（PAT） |
| 调用方多元 | IDE 里的开发者、Web 应用里的人类、以及 Agent（有的代用户行事，有的以自己的身份按计划/事件运行） |
| 不可集中控制 | 团队在自己平台上造 Agent，治理只能放在共享控制点，不能塞进每个 Agent 内部 |

对一家受监管的金融科技公司来说，「共享服务账号」不是可接受的合规答案——安全团队必须知道**这次调用是以谁的身份发出的、怎么被证明的**。WEX 的解法是把所有调用收敛到一个共享的 MCP 网关，认证、授权、取下游凭据、留痕全部在这一点完成。

## 技术架构拆解

### 核心设计决策

- **一个服务域一个网关**：Atlassian、GitHub、Google Workspace、Splunk 等各一个专用网关，隔离故障、隔离策略变更、工具列表保持聚焦、可独立部署。
- **入站身份与下游凭据分离**：网关接受的 token 不是 Jira/GitHub 收的凭据。Okta 证明「谁在调」，AgentCore identity 提供「下游要的那个凭据」。这一条让同一套模式同时服务开发者、Web 应用和 Agent。
- **凭据模型匹配系统性质**：需要归因到个人的系统（Atlassian/GitHub/Google Workspace/Workday/Snowflake/Splunk）走每个用户一次授权的用户权限；只读的观测类服务用 Secrets Manager 里受 scope 限制的解决方案凭据，但调用者的 Okta 身份仍会被验证和记录。
- **一切即代码**：网关、凭据提供者、target、拦截器、Cedar 策略都是同一个仓库里的 Terraform 模块。策略和目标挨着放，新工具和新策略在同一个 PR 里上线。

### 与前版/竞品的关键差异

| 维度 | 传统做法（每团队自建集成） | WEX 的 MCP Gateway |
|------|--------------------------|--------------------|
| 集成工作 | 每团队重复写、认证方式不一 | 共享模块，Terraform 模板化 |
| 凭据 | 笔记本上的 PAT | 按用户的 OAuth 2.0 凭据 + 短期 JWT |
| 治理位置 | Agent 代码里 | 网关层，Cedar 策略在 Agent 代码之外求值 |
| 可追溯性 | 共享服务账号，查不到人 | 每次调用归因到具名个人，记录进 CloudWatch |
| 上线节奏 | 各自为政 | 系统 owner 签核 scope 后，新服务数小时上线 |
| 可观测 | 各异 | 每个 gateway/target/tool 自带 CloudWatch 指标 |

### 架构/信息流图

官方描述的单次受治理工具调用链路：

```
人员 ── OIDC + PKCE ──→ Okta（签发短期 JWT）
Agent（代用户）── OAuth 2.0 token exchange ──→ 换取 MCP audience 的 JWT
Agent（自主）  ──→ 用自身 Okta 身份拿 JWT
        │
        ▼
MCP client ── tools/call + JWT ──→ CloudFront（AWS WAF 防护）
        │                              │（Lambda@Edge 提供 OAuth metadata 发现）
        ▼
AgentCore gateway（按服务域）
  ├─ 校验 JWT 签名 / issuer / audience / client
  ├─ REQUEST 拦截器（可选）：把 Okta subject 映射为可信 header，丢弃客户端伪造的身份头
  ├─ Cedar 策略求值（当前 log-only，逐域开启 enforcement）
  └─ AgentCore identity：首次使用返回一次同意链接（RESPONSE 拦截器呈现），
     之后凭据存 vault 并自动刷新
        │
        ▼
target（FastMCP on AgentCore runtime / 厂商托管 MCP / OpenAPI / VPC Lattice 私有资源）
        │
        ▼
Jira · GitHub · Google Workspace · Splunk · 内部系统（以用户身份执行）
        │
        ▼
CloudWatch 指标 → Grafana Cloud 看板与告警
```

## 实用评估

### 什么场景值得用

- **受监管行业的 Agent 落地**：需要「每次调用归因到人」的合规要求时，这套「入站身份 ≠ 下游凭据」的分离是可直接抄的骨架。
- **已有中央 IdP（Okta/Entra）的企业**：Okta 作为单一入站信任锚点，客户端配置收敛为「每服务一个 URL + 一次登录」。
- **多团队各自造集成**：WEX 的经验是，把认证、凭据、可观测抽成共享服务后，之前的自定义集成变成模板化部署。
- **需要同时服务人和 Agent**：同一网关同时接 IDE 里的开发者、Web 应用里的人类和自主 Agent。

### 什么场景不值得用

- **单机/个人 Agent**：引入 CloudFront、WAF、Cedar、多网关的复杂度远超收益，直接本地配 MCP 更快。
- **只读工具为主、无身份归因要求**：若根本不需要「以谁的权限行事」，用户级 OAuth 同意流程是纯负担。
- **组织没有统一 IdP**：整套设计以 Okta 为唯一入站信任锚点，没有中央身份体系就失去地基。
- **想零运维**：虽然 AgentCore 是托管能力，但网关、策略、target 的 Terraform 仍需人持续维护。

### 迁移成本

- 从「每团队自建集成」迁到共享网关：按 WEX 的说法，系统 owner 签核 access 和 scope 后，**新服务可在数小时内上线生产**；但真正的成本在前期——「选访问路径、定 scope、定 tool、定策略、谈谁维护」这一整套与系统 owner 的对齐工作。
- 建议动作：先用一个只读场景验证（WEX 也是先用告警自动处置和 Agent 辅助建代码两个模式压测），策略先 log-only 再逐域 enforcement。

## 对你的意义

如果你的 Agent 项目还在「每个 tool 塞一份 API Key」的阶段，这篇的生产数字值得当参照系：近 **6,500 名员工 + 团队自建 Agent** 共用这套网关，**生产网关自 2026 年 5 月上线**，截至 2026-12-01 的近 90 天处理约 **1,420 万次 MCP 请求**，其中约 **99.4 万次工具调用**（最近 30 天约 69.1 万次），**该期间网关侧零系统错误**，客户端类错误（token 过期、输入非法）约占请求的 **2.6%**。生产网关超过 **20 个**，覆盖 Atlassian、GitHub、Google Workspace、Splunk、Grafana、Workday、Snowflake、LaunchDarkly 及内部服务——最高频的工具是目录查询、Google Chat、Jira 搜索、Gmail，说明网关服务的是日常工作而不只是开发工具链。

建议：**观望为主，架构照抄**。个人项目不需要真的上 AgentCore，但「入站身份与下游凭据分离」「按服务域切网关」「策略先 log-only」这三条可以直接用在你的设计中；等你要给团队上 MCP 时再回头看这篇。

## 关键代码/配置片段

原文未给出可直接复制的代码，核心以配置与设计约束表达。原文明确的设计纪律：

```
入站身份（Okta 验证） ≠ 下游凭据（AgentCore identity 提供）
→ 永不要假定网关接受的 token 在下游也是有效的

One gateway per service domain
→ Atlassian / GitHub / Google Workspace / Splunk / Grafana / Workday / Snowflake / LaunchDarkly

Cedar 策略：先 log-only，逐服务域开启 enforcement

"everything as code"：网关、credential provider、target、interceptor、Cedar 策略
= 同一仓库的 Terraform 模块，策略与目标同 PR 上线

consent 一次性：首次 OAuth 同意提前完成，之后共享该 Okta 身份的所有客户端免提示
```

WEX 还把「新增服务」的检查清单打包成了一个给 coding agent 用的 skill——工程师可以从 prompt 生成一致的网关脚手架（原文未附具体内容）。

> TODO: 原文引用的架构图（Figure 1、Figure 2）为外链图片，未在文中复现；具体 Terraform 模块与 Cedar 策略示例原文未公开。

---
[← Back to Deep Dives](./README.md)

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | 一家受监管金融科技公司把 20+ 生产网关、6,500 人的系统访问统一收敛到 MCP 协议层，是 MCP 从「开发者玩具」走向「企业标准入口」的强证据。 |
