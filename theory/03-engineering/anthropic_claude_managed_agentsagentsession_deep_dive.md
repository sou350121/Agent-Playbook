---
auto_generated: true
generated_at: "2026-12-18T14:01:12Z"
source_url: "https://platform.claude.com/docs/en/release-notes/overview"
signal_type: "significant_update"
---
# 自托管 Claude Managed Agents：把「控制平面」搬进你自己的机房 (Self-Hosted Claude Managed Agents: Your Control Plane, Your Data Center)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-18
>
> **项目/工具**: Claude Managed Agents — 自托管版（Anthropic，private beta）
> **链接**: https://claude.com/resources/articles/self-hosted-claude-managed-agents
> **核心定位**: 把托管 agent 服务的**全部零件**（编排层、沙箱、凭据、会话历史）搬回你自己的云或机房——不再是「只托管沙箱，大脑在 Anthropic」。合规红线行业的准入门槛因此真正打通。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Claude Managed Agents 的整机可搬版本。编排层（脑）、沙箱（手）、凭据库、会话历史全部跑在你自己的云/机房；模型请求随你路由——直连 Anthropic、走 Amazon Bedrock、Google Agent Platform、Microsoft Foundry，或走你自己的网关。
- **现在值得用吗**：**看场景**。如果你的 agent 要碰「修构建、跑测试、清告警、动内网系统」这类高权限活，且合规要求数据不出内网——值得立刻申请 private beta。如果只是调 API 写个 Chatbot，完全没有必要。
- **适合场景**：金融/医疗/政府等数据不出域的团队；需要 agent 访问内网 git、包镜像、内部 API 的平台团队；要求 agent 活动全量审计并能接自己 OpenTelemetry 管线的安全团队。
- **不适合场景**：想「零运维」的小团队（自托管意味着你要自己跑 server + 数据库 + worker 节点）；只需要沙箱隔离、编排层可以接受官方云的团队（直接用已有的自托管沙箱即可）；还在用 2026-11-13 之前的旧版 API 且不打算升级的（自托管复用的是同一套主 API，但仍是 beta）。
- **与「仅自托管沙箱」的差异**：上次只是把「手」搬走，这次连「脑」一起搬——编排层、会话历史、凭据库都在你的边界内。

## 是什么 / 解决什么问题

Claude Managed Agents 一开始是 Claude Platform 上的**托管服务**：Anthropic 帮你跑编排层、起沙箱、管凭据、存会话历史。对大多数团队这很省事——把 agent 建起来，托管层负责生命周期。

但 agent 的权限在变重。Anthropic 在文章里点出的场景很具体：agent 现在在做「修复失败的构建、测试发布版本、给告警分拣、处理你的错误 backlog」。这类活要求 agent **在你自己的代码和内部系统里自主运行**，需要拿到内网 git、内部 API、包仓库的访问权。对权限到这个级别的 agent，一部分团队的要求是：**整个服务都得在我自己的环境里，不只是沙箱**。

在这之前，唯一的路是「自己造一个平台」。自托管 Claude Managed Agents 就是把这条路改成「你运维，Anthropic 提供同款软件」：编排层、沙箱、凭据、会话历史全在你自己的云或机房；你运行 Managed Agents 服务器、它的数据库、以及 agent 执行 shell/文件工具的 worker 节点。

关键的设计约束是：**开发者仍然用与托管版完全相同的主 API 建 agent**。这意味着从托管版迁到自托管不是重写，而是换一个部署目标。

## 技术架构拆解

### 核心设计决策

Anthropic 把 Managed Agents 的架构钉在四条原则上，自托管版一条不改：

- **脑与手分离（The brain and hands are separated）**：编排层（脑）调 Claude；沙箱（手）跑 agent 的代码。两者按设计分开——agent 代码在沙箱里跑，而 agent loop、会话历史、vault 里的密钥**留在沙箱之外**。副作用是：agent 不依赖某个沙箱在整次执行中存活；沙箱只在某个工具需要时才拉起；会话历史以事件日志的形式存在沙箱之外。
- **凭据不进沙箱（Credentials stay out of the sandbox）**：vault 的设计目标就是让凭据不进沙箱。对 MCP 工具和受支持的 API 调用，由沙箱外的代理把凭据加进请求。自托管版里，你可以把凭据放进**你自己的**密钥管理器。
- **网络可收紧（Network access can be limited）**：每个环境可以只允许一份白名单服务器，其他请求一律拦掉。比如一个「修构建」的 agent，白名单可以只有你的 git 托管和包仓库。自托管时，同样的边界设在**你自己的防火墙**上。
- **每次会话留完整记录（Every session leaves a full log）**：所有步骤、工具调用与结果都记录在案，通过 OpenTelemetry 导出——可以直接灌进你现有的监控栈，和别的系统活动放一起看。

### 与本版/竞品的关键差异

| 维度 | 托管版 Managed Agents | 仅自托管沙箱 | 自托管 Managed Agents（本次） |
| --- | --- | --- | --- |
| 编排层在哪 | Anthropic 云 | Anthropic 云 | **你的云/机房** |
| 沙箱在哪 | Anthropic 云 | 你的环境 | 你的环境 |
| 凭据在哪 | Anthropic vault | 你的环境 | 你的密钥管理器 |
| 会话历史在哪 | Anthropic | Anthropic | **你的数据库** |
| 模型请求去往 | Anthropic | Anthropic | 由你选：Anthropic / Bedrock / Google Agent Platform / Foundry / 自建网关 |
| 开发者 API | 主 API | 主 API | **同一套主 API** |
| 发布状态 | GA 线 | 已上线 | **private beta** |

### 架构/信息流图

```
[ 你的环境（自托管边界） ]
┌───────────────────────────────────────────────┐
│  开发者 ──(同一套主 API)──► Managed Agents 服务 │
│                              │                │
│                     编排层（脑）───────────────┤──► 模型请求 → 你选的目标
│                              │                │      (Anthropic / Bedrock /
│                              │                      Google / Foundry / 网关)
│                              ▼                │
│                         worker 节点            │
│                              │                │
│                              ▼                │
│                        沙箱（手）  ← 白名单网络 │
│                              │                │
│                       会话历史 ──► 你的数据库   │
│                              │                │
│                       事件日志 ──► OpenTelemetry│
└───────────────────────────────────────────────┘
   凭据在 vault，由沙箱外的代理注入请求
```

## 实用评估

### 什么场景值得用

- **合规禁止数据出域的团队**：金融、医疗、政府。会话历史存你自己的库，模型请求可以走自己的网关或不带外网的云区。这一条过去是最硬的否决项——现在有官方路径了。
- **agent 要碰内网系统的平台团队**：修构建、清告警、处理 bug backlog——这些任务天然需要内网 git、包镜像、内部 API 的访问权。沙箱白名单 + 自建防火墙，让「给 agent 多大权限」成为可配置的工程问题。
- **安全团队要统一审计**：会话全量日志经 OpenTelemetry 导出，`anthropic.model_request`、`anthropic.compaction` 等 span 能把 agent 行为和你别的系统活动放同一个 trace 里看。Release notes 12-16 显示 compaction 的模型与 token 用量也已落到 request span 上。
- **多云端要求**：模型请求可路由到 Bedrock、Google Agent Platform、Foundry 或自建网关，供应商锁定被削掉一层。

### 什么场景不值得用

- **小团队、无合规约束**：自托管要多运维 server + 数据库 + worker，这是实打实的成本。托管版已经给你省掉这些。
- **只想隔离沙箱、编排层可以接受官方云**：已有的「自托管沙箱」就够，不必整机搬。
- **需要 ZDR 但组织不符合资格**：ZDR 的适用范围有资格条件，文章只说「如果你的组织与 Anthropic 建立了 ZDR，那么它对发往 Claude 的请求与非自托管的 Messages API 调用适用方式相同」——不是所有组织都能拿到。
- **现在就要 GA**：**private beta**，要通过 Anthropic 账户团队申请访问。生产落地得先确认拿得到名额。

### 迁移成本

- API 层：托管版 → 自托管，开发者用**同一套主 API**，主线路无需重写。
- 基础设施层：你要起并运维 Managed Agents server、数据库（会话历史）、worker 节点。这是最大的工作量，取决于团队现有容器/数据库运维能力。
- 模型路由：把原本直连 Anthropic 的请求，按需改成 Bedrock / Google / Foundry / 自建网关。
- 凭据：把 vault 内容迁到你自己的密钥管理器。
- 网络：新环境要重设白名单与防火墙规则。
- 状态：beta 期间 API 细节可能变动，需要预留回归验证时间。

## 对你的意义

对 Ken 的两条线，这次更新最有分量的不是「又多了个部署选项」，而是**「agent 平台的可信边界」终于变成了可设计的东西**。

- **VLA 研究线的关联**：具身 agent 的推理栈同样是「大脑-手」分离的结构（世界模型/规划 vs. 执行器）。Anthropic 的「脑与手分离、沙箱只在需要时拉起、历史存沙箱外」这套表述，几乎就是 VLA 系统里「规划器 vs. 执行器 vs. 状态缓存」的云原生版本——值得记进 Agent 设计模式的范式库。
- **AI 应用线的关联**：如果你未来要搭一个能碰内网的 agent（比如自动修构建、跑 VLA repo 的 pipeline），但客户/学校的内网不允许数据出域——这条路径是目前少数「不用自己造平台」的官方选项。
- **建议**：**观望 + 申请**。先申请 private beta 拿到资格，等 GA 且 API 稳定后再评估是否作为长期底座。短期没有必要为了自托管迁移现有 agent。
- **一个判断**：这次更新把「托管 agent 能不能进受监管行业」这个问题从「不能」改成了「能，但要自己运维」——从「合规否决」变成了「成本权衡」。这是 agent 平台商业化的一道门槛被跨过的信号。

## 关键代码/配置片段

> 说明：自托管版的 main API 与托管版**同一套**；以下是本周期 release notes 中与 Managed Agents 直接相关的官方配置项（来自 Claude Platform release notes 2026-12-09），不是全新自托管专属的语法——自托管部署本身需按 private beta 文档配置，此处不做编造。

**1. 在 Managed Agents 会话上启用 async tools（12-09 公告）**

```json
{"async_tools": {"type": "enabled"}}
```

在创建会话时设置此对象即可开启 async tools：agent 的工具调用仍在执行时，agent 可以继续工作并回答你的消息。

**2. 自托管版本的暂停一个 agent（12-09 公告）**

「暂停（pause）一个 agent in self-hosted Claude Managed Agents」——一次请求会中断该 agent 正在运行的会话，并在 unpause 前拒绝新任务；暂停期间部分工作可以继续。自托管场景下这是「紧急刹车」的官方入口。

**3. 自托管的 workload authorization grants（12-09 beta，12-08 也有一批 API 版本）**

self-hosted Claude Managed Agents 的 workload authorization grants（beta，作为 agent identity 的一部分）：你的服务器可以为每个 agent 换取 OAuth access token，而不是由你手动塞 token。这样 agent 才能以「它自己」的身份调用受授权服务器保护的 MCP server。

> TODO: 自托管部署的完整步骤（server / database / worker 的安装方式、端口、最小环境要求）在 private beta 文档中，公开页面当前只给概念与申请入口；未查到公开的安装命令，故不在此编造。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-005: AI 工作流自动化成为企业 AI 最快增长场景 | 支持 | 自托管 Managed Agents 把「修构建、清告警、跑测试」这类企业工作流 agent 的准入门槛从「合规否决」降到「成本权衡」，正是企业工作流落地需要的条件 |

---
[← Back to Deep Dives](./README.md)
