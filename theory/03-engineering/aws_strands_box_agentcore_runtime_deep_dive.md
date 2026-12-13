---
auto_generated: true
generated_at: "2026-12-13T03:30:44Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/"
signal_type: "significant_update"
---
# AWS Strands Box 登陆 AgentCore runtime：三层隔离 + 凭据外置的 Agent 安全范式 (Layered, Policy-Governed Agent Isolation: Strands Box on AgentCore runtime)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-13
>
> **项目/工具**: Strands Box + Dogwood policy engine + Amazon Bedrock AgentCore runtime
> **链接**: https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/
> **核心定位**: 把"能干的 Agent"关进三层嵌套的铁笼——OS 级沙箱、AgentCore 网关、私有 VPC——同时让 Agent 从头到尾摸不到工具凭据

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：在 re:Invent 2026 上，AWS 用 AgentCore CLI 把开源的 Strands Box（Linux namespace + seccomp + Dogwood 策略）一键装到 AgentCore runtime 上，做到 defense in depth。
- **現在值得用嗎**：看场景。如果你在生产环境跑会执行 shell、调 API、写文件的 Agent，且能接受 AWS 绑定——值。纯本地玩具项目，没必要。
- **適合場景**：多租户 Agent 平台、需要调用第三方 API（GitHub/Slack 等）的生产 Agent、有合规审计要求的企业部署。
- **不適合場景**：单人本地实验、非 AWS 栈、ARM64 以外的架构（Box 目前只跑 macOS Apple silicon 和 Linux ARM64）。
- **與前版的差異**：十月开发者预览时还得自己打包 Box + 手工创建 AWS 资源；现在一条 `agentcore create --containment private-vpc` 全搞定，且凭据默认不进 microVM。

## 是什么 / 解决什么问题

AI Agent 最有用的地方和最难信任的地方是同一件事：**它能动手**。能跑 shell、能写代码、能调 API、能改它所在的系统。这意味着一台出错的或被注入的 Agent 可以读它不该读的文件、往它不该连的主机发数据、顺手把凭据捞走。

过去大家做 Agent 隔离，要么靠 Docker 容器（网络出口管不住），要么靠 prompt 层的"请你不要做 X"（Agent 真被劫持时毫无约束力）。AWS 的思路是：**没有任何单一隔离技术能看全所有攻击面，所以叠三层，每层管别人看不见的东西。**

整个时间线很清晰：

| 时间 | 事件 |
|------|------|
| 2026-10 | Strands Box 开发者预览上线（OS containment + Dogwood 细粒度策略） |
| 2026-11 初 | Strands Box 登陆 Linux，可跑在 AgentCore runtime / EKS 上，但需手工打包部署 |
| re:Invent 2026 | AgentCore CLI 直接生成 Box 项目，一键部署，凭据外置 |

这次更新的核心价值不是"又一个沙箱"，而是**把安全边界从"你实现得对不对"变成了"默认就对你错不了"**。

## 技术架构拆解

### 核心设计决策

- **每 session 一个 Firecracker microVM**：硬件级边界，小可信计算基。会话之间互不可见，这是最底层。但 microVM 出口流量是加密的，网络控制层分辨不出"合法 API 调用"和"数据外泄"。
- **Box 往上抬一层，用内核管**：Linux namespaces + seccomp 限制 Agent 能碰的文件路径、命令、HTTP 请求（host/method/path）、MCP 工具调用。它能看 Agent **已经做了什么**——所以可以写"Agent 读完客户数据后，禁止外发邮件"这类有状态的规则。
- **凭据外置到 Gateway**：工具 token 存在 AgentCore identity 和 gateway 里，Agent 手里只有一个 placeholder。请求离开 Box → 被 egress proxy 拦截 → 策略引擎裁决 → 允许的请求重路由到 gateway 的 passthrough target → gateway 补上真凭据转发。**Agent 代码零改动**。
- **私有 VPC 兜底**：`private-vpc` containment 级别下，runtime 所在 VPC 没有互联网路由，只能走 VPC endpoint 到 gateway。就算 Agent 逃出 Box，网络层也没路出去。
- **本地与生产同策略**：一份 `.box/agent/local/profile.toml`，本地 `agentcore dev` 和生产部署用同一套策略，只改路径和出站路由。

### 与前版/竞品的关键差异

| 维度 | 手工打包 Box（11月） | 现在（AgentCore CLI） |
|------|---------------------|----------------------|
| 部署方式 | 自己打包、手工建 AWS 资源 | `agentcore deploy` 一条命令，CodeBuild 构建镜像 |
| 凭据位置 | 需自行设计 | 默认存 AgentCore identity，不进 microVM |
| 隔离层级 | Box 单层 | microVM + Box + Gateway + 可选私有 VPC |
| 本地开发 | 需手动复刻策略 | `agentcore dev` 跑同一 profile |
| 生产就绪 | 需自行加固 | `private-vpc` 级别开箱含 DNS 防火墙 |
| 平台支持 | macOS Apple silicon / Linux ARM64 | 相同（仍未支持 x86/Windows） |

### 架构/信息流图

```
Client invoke
     │
     ▼
┌─────────────────────────── Firecracker microVM (per session) ───────────────────────────┐
│                                                                                          │
│  ┌────────── Strands Box (namespaces + seccomp) ──────────┐                              │
│  │                                                        │                              │
│  │   Agent ── 请求 ──▶  egress proxy ──▶ Dogwood 策略引擎  │                              │
│  │   (持 placeholder token)         │ permit / deny      │                              │
│  │                                  ▼                     │                              │
│  └──────────────────────────────────┼─────────────────────┘                              │
│                                     │ 允许 → 重路由到 gateway target                      │
└─────────────────────────────────────┼────────────────────────────────────────────────────┘
                                      ▼
                        ┌────── AgentCore Gateway ───────┐
                        │ 注入真实凭据 (API key / OAuth)  │
                        │ 或用自己的 IAM role 签 AWS 请求 │
                        └──────────────┬─────────────────┘
                                       ▼
                  外部 API (GitHub...)  /  Amazon Bedrock
                  (私有 VPC 下：VPC endpoint 是唯一出口)

决策日志 ──▶ CloudWatch Logs (strands.box.policy.verdict)
```

## 实用评估

### 什么场景值得用

- **生产级多租户 Agent 平台**：每会话一个 microVM，租户之间硬隔离，这是 SaaS 化 Agent 的前提。
- **调用第三方 API 的 Agent**：GitHub token、OAuth 凭据全程不落地在 Agent 进程里，被工具链漏洞波及也不泄密。
- **需要审计追溯的合规部署**：每次 permit/deny 决策写 CloudWatch，带 action / resource / verdict / rule 四元组，可当合规证据。
- **有状态安全策略需求**：例如"读过客户数据后禁止外发邮件"这类 Dogwood 规则，超出普通容器能做到的范围。

### 什么场景不值得用

- **本地单人实验**：三层隔离的复杂度和成本对玩具项目是负担。
- **非 AWS 栈**：虽然 Box 本身开源、能跑 EKS 和其他 Linux 主机，但一键部署和 Gateway 凭据注入是 AWS 专属。
- **x86 / Windows 环境**：Box 目前只支持 macOS Apple silicon 和 Linux ARM64，x86 服务器暂时用不了。
- **成本敏感场景**：文中给出参考——私有 VPC 容器模板约 **$88/月**（code zip agent 约 $58/月），还没算 runtime、gateway、Bedrock 调用的钱。

### 迁移成本

- 从裸 Docker / EKS 迁移：主要是重写安全策略为 Dogwood 语法，Agent 业务代码基本不用动（网关透传）。
- 从手工打包 Box（11月方案）迁移：`agentcore create` 接管项目骨架，profles 几乎照搬。
- 工作量估算：小型 agent 半天内跑通 walkthrough，生产化加固（least-privilege role、DNS 防火墙、日志接入）建议预留 1-2 天。

## 对你的意义

如果你在给团队搭 Agent 执行层，**这套架构值得直接作为参考蓝本，哪怕你不用 AWS**。三层隔离的分工逻辑——"内核管行为、网关管凭据、网络管出口"——是平台无关的设计原则，可以直接移植到自建的 Kubernetes + egress proxy + secrets manager 栈。

有几点是本文最诚实也最值钱的部分，抄笔记：

1. **Box 挡不住的：它和同 microVM 的其他进程共享内核。** Agent 可能通过"你策略写太宽"、"你批准的工具本身有漏洞"、"内核未打补丁"三种路径逃出 Box。所以外面那几层不是装饰，是真正的最后防线。
2. **Dogwood 规则只有 Box 强制。Gateway 不执行它。** Agent 一旦逃出 Box 就不受策略约束了——这正是为什么需要私有 VPC 和 least-privilege role 兜底。
3. **DNS 也是带外信道。** 即使 VPC 无互联网路由，公网域名解析仍可被用来往外带数据（`<data>.attacker.example`）。文中给出的解法是 Route 53 Resolver DNS Firewall 白名单 + 查询日志，CLI 建的私有 VPC 默认带这个。

**建议**：立即读，不一定立即部署。如果你现在有任何一个"能执行代码"的生产 Agent，至少先把"凭据外置到网关"这条单独落地——这是三层里最独立、收益最直接的一层。

## 关键代码/配置片段

创建带私有 VPC 的项目（`private-vpc` 会额外把 runtime 放进无互联网路由的 VPC）：

```bash
agentcore create --name cliDemo \
  --template agent-python-strands-box-container \
  --containment private-vpc
```

在 Box profile 里声明出站白名单和凭据引用位置（token 本身不在 Agent 里）：

```toml
[egress.github]
destinations = ["api.github.com"]
secret.ref = "env://GITHUB_TOKEN"
```

Agent 代码里只拿 placeholder，Box 在请求出站时挂上真 token：

```python
@tool
def github_get(path: str) -> str:
    """Call the GitHub REST API with a GET request."""
    headers = {"Accept": "application/vnd.github+json"}
    placeholder = os.environ.get("GITHUB_TOKEN")
    if placeholder:
        headers["Authorization"] = f"Bearer {placeholder}"
    response = httpx.get("https://api.github.com" + path, headers=headers, timeout=20)
    return f"HTTP {response.status_code}\n{response.text[:6000]}"
```

查看策略裁决日志（每条记录含 action / resource / verdict / rule）：

```bash
agentcore logs runtime --name agent --since 15m \
  --query '"strands.box.policy.verdict" "severityNumber"'
```

资源清理（VPC 子网等因 runtime 网卡可能被持有最长 8 小时，需延后删）：

```bash
agentcore remove all --yes
agentcore deploy --yes
```

---
[← Back to Deep Dives](./README.md)
