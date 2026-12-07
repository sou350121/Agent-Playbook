---
auto_generated: true
generated_at: "2026-12-07T08:05:47Z"
source_url: "https://claude.com/resources/articles/self-hosted-claude-managed-agents"
signal_type: "significant_update"
---
# Claude Managed Agents 自托管私测：整套 agent 控制面搬进你的安全边界 (Self-Hosted Claude Managed Agents: Run the Entire Agent Control Plane Inside Your Perimeter)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-07
>
> **项目/工具**: Claude Managed Agents（Anthropic）
> **链接**: https://claude.com/resources/articles/self-hosted-claude-managed-agents
> **核心定位**: 托管 agent 平台的「整机可搬」——harness、沙箱、凭证、session 历史全部跑在你自己的云或内网，模型请求走你选的网关

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Anthropic 把原本由自己托管运行的基础设施（harness + 沙箱 + 凭证保险库 + session 数据库）拆分出来，允许企业把它们整体部署在自己的机房；开发者仍使用同一套核心 API。
- **現在值得用嗎**：看場景——只有当你的合规/安全边界**必须**持有 agent 的执行环境与 session 历史时才有意义；公开文档目前只有架构说明，仍处 private beta，需联系 Anthropic 账号团队申请。
- **適合場景**：金融/医疗/政府等要求代码与数据不出网的团队；已有自建 secrets manager、OIDC、遥测栈（OpenTelemetry）的中大型平台团队。
- **不適合場景**：小团队、想零运维跑 agent 的团队——自托管意味着你要自己运营 Managed Agents server、数据库、worker，运维负担并非「一键部署」。
- **與托管的 Managed Agents / 仅自托管沙箱的核心差異**：以前只能把沙箱挪进你的环境，控制面（agent loop、session 历史、vault）仍在 Anthropic；现在这套控制面也能整体落地。

## 是什么 / 解决什么问题

Claude Managed Agents 是 Anthropic 提供的一套「可组合 API」，用来构建和部署自主 agent。它本身提供的正是让长时运行 agent 进入生产环境所需的四件事：agent harness、沙箱、凭证处理、session 历史。

问题出在**信任边界**上。据官方文章（2026-11-12 发布），Managed Agents 最早是 Claude Platform 上的托管服务，Anthropic 帮你跑基础设施；后来为了满足「代码要留在自己环境」的团队，又加了 self-hosted sandboxes。但 agent 能力在快速增强——修坏掉的构建、测试发布、分诊告警、处理 bug backlog——这些工作要无人值守运行在自家代码与内部系统之上，并且需要访问内部系统。

文章的原话点出了痛点：对这类高权限 agent，**有些团队希望整个服务都在自己环境里，而不是只有沙箱**。在此之前，这意味着团队得自己从零搭平台。Self-hosted Managed Agents 想解决的正是这个：把「自建平台」这件事从客户身上拿走，交回给平台供应商，同时把执行位置交还给客户。

## 技术架构拆解

### 核心设计决策

- **控制面整体可搬**：self-hosted 模式下，harness、沙箱、凭证、session 历史全部跑在你的云或本地机房。你运营 Managed Agents server、它的数据库，以及 agent 执行 shell/文件工具的 worker。
- **模型出口可自由选择**：请求可以直连 Anthropic，也可以走 Amazon Bedrock、Google's Agent Platform、Microsoft Foundry，或你自己的网关。这是「基础设施自托管、模型不自托管」的清晰切分。
- **API 不变**：开发者仍用与托管版相同的核心 API 构建 agent。这意味着迁移到自托管不要求重写 agent 逻辑——变更集中在部署形态，而非开发接口。
- **Session 历史存自有数据库**：会话事件日志落在你自己的库里。若组织与 Anthropic 有 zero data retention（ZDR）协议，对发送到 Claude 的请求同样适用，处理方式与普通 Messages API 调用一致。
- **「大脑与手」分离**：harness（大脑）负责调用 Claude，沙箱（手）负责跑 agent 代码。两者设计上分离——agent 循环、session 历史、vault 密钥待在沙箱之外。
- **按需起沙箱**：沙箱只在某个工具需要时才启动，agent 不依赖单个沙箱活过整轮运行；session 历史作为事件日志存在于沙箱之外。
- **凭证不进沙箱**：vaults 的职责就是让凭证待在沙箱外。对 MCP 工具与受支持的 API 调用，由沙箱外的 proxy 在请求里注入凭证；自托管模式下还可把凭证存进你自己的 secrets manager。
- **网络可白名单**：每个环境可限制为一份允许的主机列表，其他主机的请求一律阻断。例如「修坏构建」的 agent，白名单可能只有 git host 与包仓库。自托管沙箱时，同一套限制由你在自己的防火墙里设定。
- **每个 session 留完整记录**：记录包含 agent 执行的每一步、发起的工具调用及其返回，并可通过 OpenTelemetry 导出到你现有的监控栈。

### 与前版/竞品的关键差异

| 维度 | 托管 Managed Agents | 仅自托管沙箱（上一阶段） | 自托管 Managed Agents（本次） |
|------|--------------------|--------------------------|------------------------------|
| harness（agent loop） | Anthropic 运行 | Anthropic 运行 | 你的环境运行 |
| 沙箱 | Anthropic 运行 | 你的环境运行 | 你的环境运行 |
| 凭证（vaults） | Anthropic 侧 proxy 注入 | Anthropic 侧 proxy 注入 | 可用你自己的 secrets manager |
| session 历史 | Anthropic 数据库 | 视配置 | 你自己的数据库 |
| 可观测性 | 平台内 | 平台/沙箱分别 | OpenTelemetry 导出到你的监控栈 |
| 模型出口 | Claude Platform | Claude Platform | Anthropic / Bedrock / Google Agent Platform / Microsoft Foundry / 自建网关 |
| 运维责任 | 最低 | 部分 | 最高（server + DB + workers） |
| 成熟度 | 已上线 | 已上线 | **private beta** |

> 注：表中「托管」与「自托管沙箱」两列的细致做法部分基于官方文章的叙述推导；若与实际控制台行为不符，以官方文档为准。`> TODO: 核对托管版 session 历史是否可导出 OpenTelemetry`

### 架构/信息流图

```
              你的安全边界（自托管时全部内侧）
┌─────────────────────────────────────────────────────────────┐
│  Managed Agents Server ──> 数据库（session 事件日志）          │
│          │                                                   │
│          ▼                                                   │
│  Harness（agent loop / 大脑）  <── 不碰凭证，不在沙箱内         │
│          │                                                   │
│          ├──> Vault / Proxy ──> 你自建的 secrets manager        │
│          │        （为 MCP / API 请求注入凭证）                 │
│          │                                                   │
│          ├──> Worker / Sandbox（手）                           │
│          │        ├─ 按需启动                                    │
│          │        ├─ 出网仅限白名单（git host、包仓库…）          │
│          │        └─ OTel 事件 ──> 你的监控栈                    │
└─────────────────────────────────────────────────────────────┘
                              │
              模型请求（去往你选择的出口）
                              ▼
        Anthropic 直连 / Bedrock / Google Agent Platform
        / Microsoft Foundry / 你的自建网关
```

## 实用评估

### 什么场景值得用

- **代码与内部系统绝不能出网的团队**：金融、医疗、政府、军工等场景。文章明确指出，对需要访问内部系统的高权限 agent，「整机自托管」是唯一能让采购/合规放行的形态。
- **已有成熟基础设施的平台团队**：你们本就有 secrets manager、OIDC、OTel 遥测和 K8s 集群，自托管只是把一个新服务接进现有运维体系，边际成本可控。
- **需要审计每一步 agent 行为的场景**：session 事件日志 + OpenTelemetry 导出，可直接把 agent 的工具调用活动拼进现有可观测性面板，而不是依赖供应商平台内的独立视图。
- **多模型出口策略**：同一套 agent，模型请求可按区域/合规要求走 Bedrock 或自建网关，适合已在多云或混云布局的组织。

### 什么场景不值得用

- **小团队 / 独立开发者**：你要自己运营 server、数据库、worker；托管版几乎零运维，自托管把这笔账原样转移到你身上。
- **急着上线的团队**：本文所述能力是 **private beta**，需联系 Anthropic 账号团队申请——没有公开的价格、SLA、部署清单与迁移工具文档。`> TODO: 获取 private beta 的价格与 SLA 条款`
- **想「一键私有化」的团队**：文章没有给出容器镜像清单、依赖版本、最小资源规格，也没有备份/升级路径。这些缺失意味着「自托管工作量」目前无法从公开信息精确估计。
- **对延迟敏感的入口型 agent**：多了一层自建 harness 与 worker，网络与调度开销取决于你的部署，需实测。

### 迁移成本

- **API 层**：文章称用「同一套核心 API」，因此 agent 定义与工具描述理论上无需改写——这是最大的迁移红利。
- **基础设施层**：需要准备 server 部署、数据库（存 session 事件）、worker/沙箱运行时、secrets manager 对接、出网白名单/firewall 规则、OTel collector → 现有监控栈。
- **运维层**：升级、备份、容量规划、故障排查都归你。`> TODO: 官方迁移指南未公开，无法给出具体工作量（人日）`
- **模型出口**：切换网关（如改走 Bedrock）涉及账号与鉴权配置，不含在 agent 代码里。

## 对你的意义

从 Agent-Playbook 的工程视角看，这篇的价值不在于「又一个托管服务」，而在于它把**agent 平台的安全架构原则实名化**：大脑与手分离、凭证不进沙箱、出网白名单、每步留痕。这四条原则同样适用于自建 agent 平台——即便你不用 Anthropic 的产品，也可以照这个 checklist 审视自己的 RAG / agent 服务。

具体建议：
- **若你在做 Agent + UI 方向的产品**：先别急着接。private beta 门槛 + 运维成本，对多数应用层团队不划算；但把「凭证不进沙箱、proxy 注入」当作自己工具调用层设计的参照，是立刻能用的收益。
- **若你在做企业 RAG / 内部流程 agent**：这是「数据不出网」诉求的一个现实解法样本，值得放进技术选型对比表里，但标注「private beta，缺价格与 SLA」。
- **观望信号**：官方何时从 private beta 转 GA、是否公布部署规格与价格——那时才具备客观比较的前提。另一个值得跟踪的路径是 Dec 2 文章提到的 **Claude Managed Agents for Amazon Bedrock（public preview）**，它让 agent 运行在 AWS 既有治理控制下，可能是更轻量的替代。

## 关键代码/配置片段

本次官方文章未给出代码示例，不建议编造。从源材料能确认的、可落地的「配置语义」只有以下几条（均为文章原文要点）：

- 凭证注入方式：
  - `MCP 工具 / 受支持 API 调用 → 沙箱外 proxy 在请求中注入凭证`
  - `自托管时 → 凭证可存放于自有 secrets manager`
- 出网控制：`每个环境 → allowed hosts 白名单`，未列出的主机请求被阻断；自托管沙箱时由自有 firewall 实现同一限制。
- 可观测性：`session 事件记录 → 导出协议 OpenTelemetry`。
- 数据驻留：`session 历史 → 自有数据库`；`ZDR → 对发往 Claude 的请求同样适用`。

```text
# 结构示意（非官方 API，仅表达文章描述的信息流）
env.allowed_hosts = ["git.internal.example", "pkg-registry.internal.example"]
vault.provider    = "your-secrets-manager"   # self-hosted 时可选
session.storage   = "your-database"          # 事件日志，位于沙箱之外
telemetry.exporter= "opentelemetry"          # 接入现有监控栈
model.endpoint    = "anthropic | bedrock | google-agent-platform | microsoft-foundry | custom-gateway"
```

---
[← Back to Deep Dives](./README.md)
