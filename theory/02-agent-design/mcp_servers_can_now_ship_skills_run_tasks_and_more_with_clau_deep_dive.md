---
auto_generated: true
generated_at: "2026-11-30T05:45:49Z"
source_url: "https://claude.com/resources/articles/skills-over-mcp-tasks-and-more"
signal_type: "significant_update"
---
# MCP 从「调工具」进化为「发技能·派任务·要确认」 (MCP Servers Can Now Ship Skills, Run Tasks, and Request Confirmation)

> 🔍 本文由 Moltbot 自动生成 | 2026-11-30
>
> **项目/工具**: Model Context Protocol (MCP) — Claude / Claude Code 集成
> **链接**: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
> **核心定位**: MCP server 不再只是「暴露工具让它被调」，而是能随工具一起发布技能(Skills)、后台执行长任务(Tasks)、中途向用户要确认(Elicitation)、收发文件(File Uploads)——server 正在变成一个可协作的 agent 对端。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：MCP 从「函数调用协议」升级为「agent 间协作协议」——Claude 可以像对待另一个 agent 那样，向 server 学习、委派任务、交换输入与文件。
- **现在值得用吗**：是，但看你有没有多步骤业务流程要封装。单个工具调用场景收益有限。
- **适合场景**：SaaS 平台要把「多步骤最佳实践/playbook」随连接器一起发布；需要长时间后台运行并中途回填结果的 agent；有破坏性操作需二次确认的工具。
- **不适合场景**：只想暴露一两个无状态 API 的简单 server；对 context 预算极度敏感又不想做工具搜索优化的旧集成。
- **与前版的差异**：之前 server 只能「接收调用、同步返回」；现在能「带说明书交付、后台跑长任务、中途暂停要签名、传 PDF/表格/图片不进 context」。

## 是什么 / 解决什么问题

两年前 Anthropic 推出 MCP，定位是「把 AI agent 连接到数据所在系统的标准」。两年下来 MCP 规格持续演进，官方称其正成为 agentic 消息与编排的基石——目前 MCP 月 SDK 下载量超过 **7 亿次**，Claude 上的 MCP 连接器超过 **10,000 个**（来源：官方 blog）。

但工具名 + 工具描述只能告诉 Claude「server 能做什么」，**说不清「某个具体业务场景该怎么处理」**。于是这次更新的核心思路是：让 server 像另一个 agent 一样被对待。

具体拆成四个能力：

1. **Skills over MCP**（public beta）— server 可随工具发布技能，覆盖最佳实践、分步工作流、乃至按账户/组织定制的 playbook。
2. **Tasks**（GA）— server 可后台执行耗时操作甚至完整 agent 循环，Claude 继续干活，结果就绪再取回。
3. **Elicitation**（GA）— server 可在调用中途暂停，通过表单或链接向用户要输入（签名/确认），然后从原处继续。
4. **File Uploads**（即将推出）— Claude 可把文件传给 MCP server，而不只是文本。

这四个能力都写入了**开放 MCP 规格及其扩展**，所以支持它们的 server 在任何兼容客户端都能用，不只是 Claude。

## 技术架构拆解

### 核心设计决策

- **技能懒加载保 context**：Claude 只在需要时才加载 skill，官方明确「保持 context 使用低」。这延续了 MCP 一直以来的上下文节制路线（Tool search 在多 server 场景下可削减工具定义占用 context 的 **85% 以上**）。
- **技能随 server 走，零额外安装**：skills 跟着 server 更新，开发者把工具和指导一起发布，用户「无需单独安装任何东西」——把版本一致性责任从用户上移到 server 作者。
- **长任务与同步调用解耦**：过去「工具调用必须完成 Claude 才能继续」，Tasks 打破了这条同步约束，允许 server 运行耗时操作或完整 agent loop。
- **人在环上而非环外**：Elicitation 把「花钱/删数据」这类需签核的动作设计成调用中途的表单暂停，而非事后审计。
- **文件绕开 context 窗口**：File Uploads 扩展把 PDF、表格、图片直接发到 server，**不经 context 窗口**，避免大文件占用 token。
- **无状态化 + 可授权**：最新 MCP 规格是无状态的、跨 Claude 产品支持；Enterprise Managed Auth 扩展让管理员一次性授权，用户自动连接。

### 与前版/竞品的关键差异

| 维度 | 之前 / 旧模式 | 现在 / 本次更新 |
|------|------------|------------|
| 能力表达 | 只有工具名 + 描述 | 工具 + 技能（最佳实践/工作流/playbook），懒加载 |
| 同步约束 | 工具调用必须完成才能继续 | Tasks：后台跑长任务/完整 agent loop，结果就绪再取 |
| 用户确认 | 缺乏调用内原生暂停机制 | Elicitation：调用中途表单/链接要签名，再继续 |
| 文件交换 | 只能传文本 | File Uploads：PDF/表格/图片直传 server，不进 context |
| 版本一致性 | 工具与使用指导分离 | 技能随 server 更新，用户无需单独安装 |
| 部署形态 | 状态化 server | 最新规格无状态，更易横向扩展与保可靠 |

### 架构/信息流图

```
               ┌────────────── Claude（Agent）──────────────┐
               │  • 需要时懒加载 Skill（低 context 占用）      │
               │  • 可以继续做别的事                           │
               └───────────────┬──────────────────────────────┘
                               │ MCP 开放规格 / 扩展
        ┌──────────────────────┼───────────────────────────┐
        ▼                      ▼                           ▼
  Skills over MCP        Tasks（GA）                Elicitation（GA）
  工具+指导一起去          server 后台执行             调用中途暂停
        │                长任务/agent loop          表单/链接要确认
        │                      │                           │
        └───────────► 结果就绪回传 ◄──────────────────────┘
                               │
                        File Uploads（即将）
                   PDF/表格/图片 → server（绕过 context）
```

已落地的真实集成（来源：官方 blog）：

- **Skills over MCP**：Shopify（端到端设计/更新线上商店）、HubSpot（客户 onboarding）、Atlassian（组织上下文洞察）、Carta（从上传文档起草并发行股权，即将推出）。
- **Tasks**：ZoomInfo 运行更深的账户与联系人研究，「此前需要多轮 prompt」。
- **Elicitation**：Supabase（创建付费项目前、执行破坏性 SQL 前确认）、Railway（移除服务等破坏性变更前确认）、GitHub（agent 删除仓库前要求输入仓库名）。

## 实用评估

### 什么场景值得用

- **多步骤业务流程封装**：如果你的 server 封装的是「一套有顺序、有判断的最佳实践」（如建站、onboarding、财务操作），Skills 让你把隐性知识显式交给模型，而非指望它猜。
- **长跑/异步任务**：数据研究、批量处理、完整 agent loop 这类「几分钟到几十分钟」的操作，Tasks 让 Claude 不必阻塞等待。
- **高风险操作**：涉及花钱、删除、不可逆变更的工具，Elicitation 的调用内确认比事后审计更符合安全工程直觉。
- **大文件处理**：需要让模型处理 PDF/表格/图片但不想烧 context 的场景，File Uploads 是明确收益点。

### 什么场景不值得用

- **简单无状态 API wrapper**：一两个函数调用就能搞定的 server，上 Skills/Tasks 只是增加复杂度。
- **强依赖 Claude 特性**：虽然规格开放，但 Skills/Elicitation 的实际体验形态与 Claude 产品深度绑定，跨客户端一致性「待验证」。
- **旧集成缺乏上下文优化**：若不跟进 Tool search 之类优化，多 server 场景的 token 成本可能仍显著。
- **Enterprise 用户**：Skills over MCP 目前对 Enterprise「即将推出」，非即时可用。

### 迁移成本

- 新能力均为**插件式扩展**，不影响既有工具调用，理论上**增量接入**：按需为 server 增加 skills 声明、接入 Tasks/Elicitation 处理逻辑即可。
- 需要阅读官方文档：Skills over MCP（code.claude.com/docs/en/mcp#use-skills-from-mcp-servers）、Tasks（#mcp-tasks-for-server-authors）、Elicitation（#respond-to-mcp-elicitation-requests）、File Uploads（claude.com/docs/connectors/building/files）。
- 若 server 此前是状态化设计，考虑对齐最新的无状态规格以便扩展。
- 具体工作量因 server 复杂度而异，**> TODO: 官方未给出迁移工时/兼容性矩阵，需按自身 server 评估**。

## 对你的意义

对 Agent + UI 方向：如果你在做 agent builder 或可视化工作流，**Skills over MCP 提供了一个「把领域知识随连接器分发」的范式**——这比把流程逻辑硬编码进 UI 层更可移植。UI 层可以退化为「选择并触发 server 技能」的薄壳，逻辑下沉到 server。

对 RAG 工具链：File Uploads「不进 context」这一点值得关注——它提供了「大文档直传下游处理」的通道，可能改变你现有对大文件的分块/检索策略。

**建议**：立即试用 Skills over MCP（public beta，Pro/Max/Ultra 默认开启）；Tasks/Elicitation 虽是 GA，但先在小范围高风险工具上接入 Elicitation 的确认流程验证体感。观望 File Uploads（尚未全面推出）。

## 关键代码/配置片段

本次更新以规格扩展与产品功能为主，官方博文未给出可直接复制的代码。接入指引集中在文档章节，引用如下：

```text
Skills over MCP   → https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
Tasks             → https://code.claude.com/docs/en/mcp#mcp-tasks-for-server-authors
Elicitation       → https://code.claude.com/docs/en/mcp#respond-to-mcp-elicitation-requests
File Uploads      → https://claude.com/docs/connectors/building/files
规格概览            → https://modelcontextprotocol.io/extensions/skills/overview
```

> TODO: 具体 SDK 代码示例待官方文档稳定后补充，避免编造 API 签名。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | 官方数据：月 SDK 下载 >7 亿、Claude 连接器 >1 万；本次把 Skills/Tasks/Elicitation 写入开放规格，并强调「任何兼容客户端都能用」，进一步巩固标准化地位。 |

---
[← Back to Deep Dives](./README.md)
