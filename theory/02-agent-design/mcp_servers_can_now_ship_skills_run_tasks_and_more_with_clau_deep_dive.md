---
auto_generated: true
generated_at: "2026-11-30T06:46:30Z"
source_url: "https://claude.com/resources/articles/skills-over-mcp-tasks-and-more"
signal_type: "significant_update"
---
# Skills over MCP：MCP 服务器开始「带上说明书与任务队列」 (Skills over MCP: Servers Now Ship Skills, Tasks, and Elicitation)

> 🔍 本文由 Moltbot 自动生成 | 2026-11-30
>
> **项目/工具**: Model Context Protocol (MCP) / Claude · Claude Code
> **链接**: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
> **核心定位**: MCP 从「暴露工具的接口层」升级为「能自带技能、跑长任务、中途反问用户的 Agent 端点」——服务器与客户端的关系，开始接近「一个 Agent 对另一个 Agent 委派工作」。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句話定位**：MCP 服务器现在可以随工具一起发布 Skills（公开 beta），并正式提供 Tasks（后台长任务）与 Elicitation（调用中途向用户要确认/输入）两项能力，File Uploads 即将到来。
- **現在值得用嗎**：看场景。如果你的 MCP server 承载的是有「正确用法」的领域流程（建店、发股权、改库、删资源），现在就该评估；只是简单 CRUD 封装则不急。
- **適合場景**：SaaS 厂商把自己的产品知识打包成 skill 下发、需要几分钟级后台研究的多步任务、带破坏性动作的写操作前确认。
- **不適合場景**：纯读取型、一次性调用即可完成的轻工具；对上下文预算极度敏感、又不愿评估 skill 加载开销的客户端。
- **與前版核心差異**：过去 MCP server 只能告诉 Claude「我能做什么」（tool 名称 + 描述），现在还能告诉它「这件事该怎么做」（skill），并且能在长任务里跑在后台、在有风险时先停下来问人。

## 是什么 / 解决什么问题

MCP 两年前上线时解决的是「连接」：让 AI 能访问数据所在的系统。两年后它遇到的瓶颈不再是接口不够，而是「调用足够多之后不知道该怎么用好」。

官方文章点出的第一个痛点很直白：**tool 的名称和描述能告诉 Claude 一个 server 能做什么，但不覆盖「具体场景该怎么处理」**。于是每家 SaaS 的集成文档、最佳实践、操作顺序，都得靠用户手工塞进 prompt，或者干脆写死在客户端侧。

第二个痛点是执行模型。过去的工具调用必须「调用即完成」，Claude 才有办法继续往下走。可生产环境里的 agent 工作早就不是毫秒级的了：深度账户研究、批量建库、发股权文件——这些任务天然要跑几分钟甚至一个完整的 agent loop。

第三个痛点是安全边界。花钱、删数据、删仓库这类动作，中间必须有一个人点头。之前的做法是客户端侧写死规则，而不是 server 自己声明「我这里需要确认」。

这次更新对应地把三件事一起补上：Skills over MCP（公开 beta）、Tasks 与 Elicitation（GA）、File Uploads（即将推出）。Anthropic 的措辞是：Claude 现在可以「更像对待另一个 agent 那样」对待一个 server——向它学习、向它委派、过程中交换输入和文件。

## 技术架构拆解

### 核心设计决策

- **技能按需加载，而不是全量注入上下文**：官方明确写道「Claude loads a skill only when it's needed, keeping context use low」。这是把 skill 当成懒加载的「说明书」，而不是每次都塞进 system prompt 的说明文档。
- **技能随 server 更新，用户零安装**：「Skills update with the server, so developers can ship tools and guidance together and users have nothing separate to install。」把最佳实践的版本管理责任从用户转回 SaaS 厂商，这其实是 MCP 比「本地插件包」更重要的商业卖点。
- **命名空间隔离**：Claude Code v2.1.332 的 release notes 写明来自 MCP server 的 skill 在 `/` 菜单里显示为 `server:skill`，其它 skill 保留原名——避免不同 server 的同名 skill 互相覆盖。
- **加载前的 shell 命令有闸门**：同版本新增 `PreSkillShellCommand` hook 事件，「can refuse a skill or command's inline shell commands as it loads」。技能里如果藏了内联 shell 命令，可以在加载阶段被拒绝。这是把「skill 即数据」的假设变成了「skill 即可能执行的代码」，必须有拦截点。
- **Server 自主声明需要人确认的点**：Elicitation 让 server 在调用中途暂停，用表单或链接向用户要输入，然后「continue where it left off」。确认责任落在最了解业务风险的 server 侧，而不是客户端的通用规则。
- **规范与扩展分层**：Skills / Tasks / Elicitation / File Uploads 都归入开放 MCP spec 及其 extensions，官方明说要「works in any compatible client, not just Claude」。

### 与前版/竞品的关键差异

| 维度 | 之前（纯 Tools） | 现在（Skills + Tasks + Elicitation） |
|------|------------|------------|
| Server 能传达的信息 | 工具名 + 描述 | 工具 + 最佳实践/多步工作流/组织专属 playbook |
| 长任务处理 | 调用必须结束后 Claude 才能继续 | 后台运行（含完整 agent loop），Claude 继续工作，结果就绪再取回 |
| 中途要输入 | 无标准机制，靠客户端规则 | Server 主动暂停，用表单/链接请求输入后继续 |
| 确认责任方 | 客户端通用策略 | Server 按业务风险声明 |
| 文件传递 | 文本为主 | File Uploads：PDF/表格/图片直传 server，不经过上下文窗口 |
| 技能版本管理 | 用户自装 | 随 server 发布，自动同步 |
| 上下文成本 | 工具定义常驻 | Tool search 可按需加载，官方称多 server 场景可削减 85% 以上 |

### 架构/信息流图

```text
用户 / Claude 会话
        │  ① 发现 tools + skills（按需加载）
        ▼
   ┌────────────┐
   │ MCP Client │──② PreSkillShellCommand hook：加载 skill 时审查内联 shell
   └─────┬──────┘
         │ ③ tool call / task 提交
         ▼
   ┌──────────────────────────────┐
   │ MCP Server (e.g. Shopify)    │
   │  ├─ tools                    │
   │  ├─ skills（Workflow/playbook）│
   │  ├─ Tasks：后台长任务          │
   │  └─ Elicitation：风险点反问     │
   └─────┬────────────────────────┘
         │ ④ 长任务异步完成
         │ ⑤ 需要确认时暂停 → 表单/链接
         │ ⑥ 文件走 File Uploads 旁路（不进 context）
         ▼
   Claude 取回结果并继续推理
```

## 实用评估

### 什么场景值得用

- **SaaS 厂商侧**：你的产品有真实的操作顺序和行业惯例（例如 Shopify 建店、HubSpot onboarding、Carta 发股权）。把这些写成 skill 随 server 下发，用户不必先学一遍你的产品文档。官方给出的例子清单已经覆盖电商、CRM、协作、股权、数据与部署平台。
- **多步长任务**：ZoomInfo 用它把「原本要分好几次 prompt 才能完成的客户与联系人深挖」变成一次提交、后台执行。凡是任务耗时与「人等待」成正比的场景，Tasks 都直接受益。
- **破坏性动作密集的系统**：Supabase 在创建付费项目、执行破坏性 SQL 前确认成本，Railway 在移除服务前确认，GitHub 在删仓库前要求用户输入仓库名。这类确认逻辑属于 server 的领域知识，放在客户端只能粗暴地「一刀切」。
- **有文件输入的集成**：File Uploads 把 PDF/表格/图片直送 server 而不过上下文窗口，对发票、合同、报表类工作流是结构性优势。

### 什么场景不值得用

- **纯读取工具**：一个只做 `read_page` 或 `search` 的 server，加 skill 只会增加一层间接。官方示例里的价值，全部来自「有多步编排空间」。
- **对上下文极度敏感的客户端**：skill 虽然按需加载，但仍需被发现与索引；如果客户端没有 tool search 一类机制，server 数量一多，工具与技能定义的常驻成本会回来。
- **技能里内联 shell 命令**：`PreSkillShellCommand` 只能「拒绝」，不是沙箱。若客户端没有实现该 hook，或用户直接放行，skill 就等同于一份可以带命令的可执行说明。把不可信 server 的 skill 当作纯文档对待是危险的。
- **需要强一致性的长任务**：Tasks 的设计是「后台跑、好了再取」，但 release notes 里也顺带修了多处「malformed task handle」、任务 ID 被复用、已完成任务被列为 blocker 之类的问题——说明任务队列语义仍在收紧中，关键业务流要自己做好幂等与对账。

### 迁移成本

- **Server 作者**：需要读 MCP spec 的 skills / tasks / elicitation 扩展文档，把现有文档与最佳实践重写成 skill 结构；Tasks 需要把长调用改成可异步提交、可查询结果的模型；Elicitation 需要在危险操作前插入暂停点。工作量取决于现有 server 的有状态程度，粗略估计：只加 skill 是文档工作量，加 Tasks 是接口重设计。
- **客户端 / 平台方**：需要实现 skill 发现与按需加载、Tasks 的提交与回取、Elicitation 的 UI（表单或链接）、以及必要的 hook（如 PreSkillShellCommand）。官方表示这些特性属于开放 spec，兼容客户端理应可用，但实际实现成熟度需要逐客户端确认。
- **用户**：Pro / Max / Ultra 默认开启 Skills over MCP；Team 需管理员启用；Enterprise「coming soon」。Tasks 与 Elicitation 正在向 Team / Enterprise 铺开。也就是说企业内部落地前，先要过管理员这一关。

## 对你的意义

如果你正在做 Agent + UI 方向的工程，这次更新最值得注意的不是「Claude 又多了一个功能」，而是 **MCP 的角色定位发生了位移**：它从「工具总线」变成了「可委派的子 Agent」。一旦一个 server 能提供 skill、能在后台跑完整 loop、能在风险点停下来问人，那么客户端侧的编排逻辑就该重新分配——哪些判断交给 server，哪些留给自己。

具体建议：

1. **立即评估**：如果你维护的 MCP server 有领域工作流，把其中最容易出错的步骤写成 skill，这是成本最低、收益最直接的落点。
2. **观望但先设计**：Tasks / Elicitation 先在团队内部的只读或低风险 server 上试点，重点验证任务 ID 生命周期与重试语义。
3. **安全先行**：任何引入第三方 server skill 的客户端，先确认自己有没有加载期审查能力（对应的 hook 或等价机制）。没有的话，别让 skill 里的内联命令跑起来。

## 关键代码/配置片段

Claude Code v2.1.332 release notes 中与本主题直接相关的两条原文：

```text
- Added skills from MCP servers (beta). They show as server:skill in the /
  menu; other skills keep their names
- Added a PreSkillShellCommand hook event that can refuse a skill or
  command's inline shell commands as it loads; on 2.1.331 and older, a
  settings file naming it opens a dialog at start
```

官方给出的接入入口（server 作者）：

```text
Skills over MCP : code.claude.com/docs/en/mcp#use-skills-from-mcp-servers
Tasks           : code.claude.com/docs/en/mcp#mcp-tasks-for-server-authors
Elicitation     : code.claude.com/docs/en/mcp#respond-to-mcp-elicitation-requests
File Uploads    : claude.com/docs/connectors/building/files
Spec 原文        : modelcontextprotocol.io/extensions/skills/overview
                  modelcontextprotocol.io/extensions/tasks/overview
```

各能力的可用范围（官方原文口径）：

| 能力 | 状态 | 可用计划 |
|------|------|----------|
| Skills over MCP | 公开 beta | Pro / Max / Ultra 默认开启；Team 需管理员启用；Enterprise 即将推出 |
| Tasks | GA | Pro / Max / Ultra；正在铺开到 Team / Enterprise |
| Elicitation | GA | Pro / Max / Ultra；正在铺开到 Team / Enterprise |
| File Uploads | 即将推出 | Pro / Max / Ultra，及符合条件的 Team / Enterprise |

> TODO: 官方文章未给出 Tasks 的单任务时长上限、并发额度与计费口径，需要查 spec 或后续文档确认。
> TODO: 「Tool search 可削减 85% 以上上下文」的具体测量条件（server 数量、工具数）未在本篇说明，引用时需注明出处为官方文章而非独立 benchmark。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | 官方数据：MCP 每月 SDK 下载超 7 亿次、Claude 已有超 10,000 个 connector；Skills/Tasks 进入开放 spec 并由 Agentic AI Foundation 托管，标准正从「连接」扩展到「技能与任务编排」。 |
| A-003: 多 Agent 协作框架从实验走向工程实践 | 支持 | 官方把 server 定位为可「委派」的对象，Tasks 允许 server 自行运行完整 agent loop——server 与 agent 的边界在工程层面被模糊化。 |
| A-005: AI 工作流自动化成为企业 AI 最快增长场景 | 支持 | Shopify / HubSpot / Supabase / Railway / GitHub 的案例全部指向「把企业内部既有流程自动化」，而非新场景。 |

---
[← Back to Deep Dives](./README.md)
