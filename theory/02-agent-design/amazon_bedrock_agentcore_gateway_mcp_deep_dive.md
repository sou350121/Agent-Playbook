---
auto_generated: true
generated_at: "2026-12-08T05:45:47Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/"
signal_type: "blog_post"
---
# Amazon Bedrock AgentCore Gateway：用一个 MCP 端点统一多后端鉴权 (One MCP Endpoint, Three Auth Models: AgentCore Gateway)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-08
>
> **项目/工具**: Amazon Bedrock AgentCore Gateway（含 AgentCore Identity）
> **链接**: https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/
> **核心定位**: 把 3LO 用户 OAuth、2LO 机器 OAuth、IAM SigV4 签名三种出站鉴权收敛到同一个 MCP 端点，Agent 不再自己持有或刷新任何凭证。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一个 AgentCore Gateway 同时代理 GitHub（代表用户）、CI/CD（机器身份）、内部 MCP Server（IAM 角色）三类后端，凭证全部由 AgentCore Identity 托管。
- **現在值得用嗎**：看場景——你已经在 AWS 上跑 Agent、且后端 ≥3 个的时候才值得；单后端项目用它是过度设计。
- **適合場景**：多后端 Agent 工具链、需要 per-user 身份归因的操作（PR / commit / 工单）、企业内网 MCP Server 接入。
- **不適合場景**：单服务小 Agent；对 100 个 target 配额以外的海量工具路由有需求的（需申请配额）；非 AWS 技术栈团队。
- **與 LangChain/MCP 客户端自带 auth 核心差異**：Gateway 把"认证决策"从 Agent 运行时剥离到托管边界，并附带 CloudTrail 级审计与集中撤销能力——客户端方案里这是你自己写的代码。

## 是什么 / 解决什么问题

如果你写过"能同时操作 GitHub 和 CI 系统"的 Agent，你大概踩过同一个坑：每个后端一套凭证，每套凭证一个过期时间。GitHub 要 GitHub App 的 OAuth 2.0 scoped token，CI 系统要 client credentials，内网服务要访问密钥。最难受的不是配一次，而是**token 在任务中途过期**——你停在半路调试认证，而不是调试业务逻辑。AWS 官方 blog 开篇就是这么描述的：每多一个后端，就多一个需要追踪的凭证。

AgentCore Gateway 的思路不是"帮你更方便地管凭证"，而是**让 Agent 永远不接触凭证**。Agent 只面对一个 MCP 端点；网关在收到工具调用后，判断目标是哪个后端、从 AgentCore Identity 取出对应凭证、签名/附加并转发请求。对于 3LO，凭证过期时用 refresh token 自动续；refresh token 也没了就返回一个新的授权 URL 让你重新同意。对于 2LO，网关在过期前重跑 client credentials grant。

这个模式值得注意的地方在于它做的事**不是新能力，而是新位置**：OAuth、SigV4、Cognito 都是老东西；把它们的编排从"每个 Agent 项目自己写 glue code"搬到平台托管的边界上，才是这次的重点。同一篇 blog 里 AWS 还老实承认了一个重要的安全缺口（见下文"风险"一节），这在厂商材料中算比较难得的坦诚。

## 技术架构拆解

### 核心设计决策

- **单一 MCP 端点为入口**：Agent 侧的 MCP 配置（`mcp.json`）只记录一个 Gateway 地址 + 一个 Bearer token，后端增减与 Agent 无关。官方给出的默认配额是**单网关 100 个 target（可申请上调）**，扩后端只需在网关侧注册。
- **入站与出站鉴权彻底分离**：入站统一用 JWT authorizer（绑定 Cognito user pool），Agent 拿 Cognito 的 access token 当 Bearer 用；网关先验入站 token，通过后才去解析出站凭证。两层关注点不混在一起。
- **凭证集中在 AgentCore Identity**：2LO 的 client ID / secret 存在 credential provider 里，不进 config 文件、不进环境变量，因此不会随 Agent 镜像或部署包扩散。要撤销，改一个地方。
- **策略与凭证分层**：网关只管"附上凭证"，**不负责执行 scope**。细粒度的工具级授权交给 Cedar 策略（默认拒绝，需显式 permit）或 request interceptor（Lambda 在同一边界检查调用方 token）。
- **协议版本是硬门槛**：3LO 依赖 MCP 协议版本 **2025-11-25** 引入的 URL-mode elicitation，用它把授权链接抛回客户端。低于这个版本，同意流程走不完，用户拿不到授权链接。

### 与前版/竞品的关键差异

| 维度 | 典型做法（每后端一套客户端 auth / 自建 glue code） | AgentCore Gateway |
|------|------------|------------|
| 凭证存放 | 环境变量、secrets manager、各 SDK 各自缓存 | AgentCore Identity 集中托管 |
| Token 刷新 | 应用自己实现，出问题自己调试 | 网关自动刷新（3LO 用 refresh token，2LO 重跑 client credentials） |
| 后端扩展 | 每个后端加一份 auth 代码 | 注册 target，Agent 侧零改动 |
| 身份归因 | 取决于实现，常退化为单一服务账号 | 3LO 明确按用户身份归因，CloudTrail 可追 |
| 工具级授权 | 应用层手写 if-else | Cedar 策略 / Lambda interceptor |
| 审计 | 自己埋点 | CloudTrail（含 Token_POST 发放记录） |
| 锁定风险 | 低（纯开源栈） | 高（AgentCore 强绑定 AWS） |

### 架构/信息流图

```
┌────────────┐
│  AI Agent  │  mcp.json: { gateway_url, bearer: <Cognito access token> }
└─────┬──────┘
      │ MCP 调用（无凭证，只有一个 Bearer）
      ▼
╔═════════════════════════════════════════════════════╗
║        AgentCore Gateway（单一 MCP 端点）            ║
║  1) JWT authorizer 验入站 token（Cognito）           ║
║  2) 解析目标 target                                  ║
║  3) Cedar 策略判定：该 action 是否 permit            ║
║  4) 从 AgentCore Identity 取出站凭证（必要时先刷新） ║
║  5) 附加/签名后转发                                  ║
╚══╤═══════════════╤═══════════════╤═════════════════╝
   │ 3LO           │ 2LO           │ IAM (SigV4)
   ▼               ▼               ▼
GitHub          CI/CD API       internal MCP server
（代表用户）    （机器客户端）   （网关 service role）
```

一个实用细节：工具名在 Agent 侧是 `target-name___tool-name` 的形式（例如 `cicd-2lo-target___trigger_build`），所以 Agent 看到的是一个扁平工具空间，路由由网关负责。Cedar 策略引用的就是这个全限定 action 名，和 OAuth scope（如 `cicd-api/build`）是不同层次的两个标识符，不能混用。

## 实用评估

### 什么场景值得用

- **一个 Agent 要操作 3 个以上异构后端**：凭证编排的收益才刚刚覆盖学习成本。文中用例（GitHub + CI/CD + 内部 MCP）就是典型。
- **需要"这个操作是谁做的"**：让 Agent 以用户身份开 PR，而不是以某个"AI 服务账号"开 PR，审计和权限边界都更清晰。
- **企业内网 MCP Server**：网关用自己的 IAM service role 以 SigV4 访问，不需要给内部服务暴露公网 OAuth。
- **需要能一键断电**：blog 里演示了在 Agent 连接期间撤销 GitHub token，下一次 `get_me` 立刻报授权错误，Agent 与网关配置都不动。

### 什么场景不值得用

- **单后端 / 单 Agent 原型**：一个 GitHub MCP server 直接配 OAuth 就够了，多引入一层网关只是多一个故障点。
- **工具级权限必须严格隔离的高风险场景**（转账、删除、发布）——**除非**你同时上了 Cedar 策略和按 action 划分的 scope。原因见下面这条硬伤。
- **非 AWS 架构**：Gateway 强绑定 Bedrock AgentCore、Cognito、IAM。你的 Agent 跑在 GCP / 自建 K8s 上时，收益会被集成摩擦吃掉。
- **需要极致低延迟**：多一跳网关 + 一次凭证查询，属于可以接受但不可忽略的固定开销（本文未给出延迟数据，> TODO: 需实测 P50/P99 增量）。

### 迁移成本

- 前置条件有五项：AWS 账号与 AgentCore 权限、Cognito user pool + app client、GitHub App、2LO 用的 Cognito M2M client 与 resource server、网关用的 IAM role。按官方 sample repo（`aws-samples/sample-agentcore-multi-service-auth-gateway`）走，配置是照抄级别的，但**概念上手**才是主要成本。
- 已有 Agent：只需替换 MCP 配置里的 server 地址和 Bearer 来源，工具调用代码基本不动（工具名会加 target 前缀，需要同步改 prompt 或工具白名单）。
- **最大的迁移陷阱**：协议版本。官方明确写了——如果网关创建后再改版本，**必须重建网关并重新注册所有 target**。所以先查 `get-gateway` 的 `supportedVersions`，再动手注册。

## 对你的意义

对一个做 Agent + UI、关注 RAG 工具链的团队，这个方案的现实价值不在"今天就用"，而在**它给出了一个可抄的架构范本**：入站 JWT / 出站凭证分离、凭证 vault、策略层与凭证层分开——这三条你自建 Agent 后端时可以直接借用，哪怕不用 AWS。

真正该盯的是它暴露出的那个反模式：

> **网关附加凭证，但不执行 scope。**

官方在测试中注册了一个带 `cicd-api/build` scope 的 2LO 凭证，然后调用 `get_build_status`——一个不同动作的工具——**没有被拒绝**。原因是：AgentCore 执行环境验证了 token，但没有按工具门控；工具代码拿不到 token；resource server 侧也没有任何组件检查 scope。换句话说，**"凭证有 scope" ≠ "工具受 scope 约束"**。官方自己也说了这个 walkthrough 里的单一 scope 覆盖两个工具"不是推荐的生产姿态"。

这不是 AWS 独有的问题，而是所有"共享凭证 + 多工具"设计的通病。如果你的 Agent 后端有共享的 API key 挂在多个工具后面，大概率有同一类洞。

**建议**：观望 + 借用模式。近期不必迁到 AgentCore；下次设计工具授权时，把"每个 action 一个 scope + 在 resource server 执行"和"Cedar / 策略层默认拒绝"当作两条硬要求写进设计文档。

## 关键代码/配置片段

检查网关协议版本（低于 2025-11-25 则 3LO 无法完成同意流程）：

```bash
aws bedrock-agentcore-control get-gateway \
  --gateway-id <your-gateway-id> --region <your-region>
```

返回中确认 `supportedVersions` 含 `2025-11-25`：

```json
"protocolConfiguration": {
  "mcp": {
    "supportedVersions": ["2025-11-25"],
    "streamingConfiguration": { "enableResponseStreaming": false }
  }
}
```

用 Cedar 把授权收敛到单个工具（Cedar 默认拒绝，未 permit 的一律拦下——这是修掉上面那个 scope 缺口的正解）：

```cedar
permit(
  principal,
  action == AgentCore::Action::"cicd-2lo-target___trigger_build",
  // Replace the ARN below with your own account ID, Region, and gateway ID
  resource == AgentCore::Gateway::"arn:aws:bedrock-agentcore:us-east-2:123456789012:gateway/multi-auth-gateway"
);
```

注意官方提醒：示例里用的是 open principal，**生产环境必须把 principal 限定到具体 IAM role 或 Cognito 已认证身份**。

三种鉴权模式的选型准则（原文归纳）：

| 模式 | 机制 | 用在什么时候 | 冲击面 |
|------|------|------------|--------|
| 3LO | OAuth 2.0 authorization code | 操作要归因到某个人 | 该用户自身权限 |
| 2LO | OAuth 2.0 client credentials | 机器自主执行，无人参与 | 机器客户端被授予的 scope |
| IAM | SigV4 + service role | 自家 AWS 账号内部服务 | 网关 role 策略（应限定到具体 target ARN） |

**一个容易被忽略的运维细节**：OAuth token 撤销只挡住后续调用，**已经进入 Agent 上下文窗口的响应仍然可达**——blog 里演示了撤销后 Agent 仍能凭缓存上下文回答同一问题。所以事故响应预案里，"撤销 token"和"处理上下文泄露"是两件事。IAM 侧则要注意策略变更存在传播延迟。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | 主流云厂商把 MCP 端点直接做成了托管基础设施的接入面，并用 MCP 协议版本（2025-11-25）作为功能门槛，而非自研协议；同时把 MCP 生态的安全责任显性化（Cedar / interceptor 层），说明它已进入"标准化后有治理需求"的成熟阶段。 |

---
[← Back to Deep Dives](./README.md)
