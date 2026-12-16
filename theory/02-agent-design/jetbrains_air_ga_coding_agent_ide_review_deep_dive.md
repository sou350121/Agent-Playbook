---
auto_generated: true
generated_at: "2026-12-16T09:01:59Z"
source_url: "https://blog.jetbrains.com/ai/2026/11/air-in-jetbrains-ides-ga/"
signal_type: "significant_update"
---
# JetBrains Air 进 IDE（2026.3 GA）：coding agent 的瓶颈从"写"移到"审"，IDE 变成 agent 控制台 (Air in JetBrains IDEs GA: When Agents Write the Code, the IDE Becomes a Review Console)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-16
>
> **项目/工具**: JetBrains Air（JetBrains IDE 2026.3 内置）
> **链接**: https://blog.jetbrains.com/ai/2026/11/air-in-jetbrains-ides-ga/
> **核心定位**: 把 Codex / Claude Agent / Junie / Copilot 等外部 coding agent 收进 JetBrains IDE 的统一工作区，一个面板里跟踪并行会话、审阅改动、发回反馈；并让 agent 通过 IDE 自带的 MCP server 使用检查器、构建配置、数据库和重构工具。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Air 不是又一个聊天框，而是 IDE 里的「agent 会话管理器 + review 面板」——并行跑多个 agent、各自在 git worktree 里干活，你用 IDE 的导航、检查、测试、调试器去验收它们的结果。
- **現在值得用嗎**：**看場景**。你已经在 JetBrains IDE 里同时用 Claude Code / Codex / Copilot 且为「来回切终端、逐个看 diff」头疼，值得升级到 2026.3 试；只用一个 agent、一个窗口的轻度用户，增量有限。
- **適合場景**：并行跑 2-3 个 coding agent 的中大型仓库；需要 IDE 级 review（检查器、测试、调试器）的团队；已有 Claude Pro/Max 或 Codex/Copilot 订阅、不想再买 JetBrains AI 的人。
- **不適合場景**：VS Code 阵营（Air 只活在 JetBrains IDE 里）；依赖自助创建的 worktree 自动被 Air 跟踪的并行流程（官方明说还没做）；需要订阅级成本/配额统一视图的 Codex/Claude/Copilot 用户（官方说"正在做"）。
- **與前版（AI Assistant）/ 競品核心差異**：AI Assistant 是「IDE 里有一个 AI 聊天」；Air 是「IDE 里有一群别人的 agent，加上一套验收它们的工具」——用 ACP 协议接第三方 agent，且不强制 JetBrains AI 付费订阅。

## 是什么 / 解决什么问题

JetBrains 在文中给出的立论很直接：**agent 写得越多，瓶颈越往 review 移**。官方引用 Atlassian《State of Developer Experience Report 2026》的数据——**49% 的开发者现在每周花 4 小时以上**在审阅 AI 输出和修正 prompt 上。换句话说，问题已经不是"能不能生成代码"，而是"你能不能看懂改了什么、判断它该不该进代码库、以及这轮会话结束后还维护得动吗"。

**Air 在 JetBrains IDE 2026.3（2026 年 11 月发布）正式可用**（GA）。它解决的是过去一年编码 agent 工具的碎片化：Claude Code 在终端标签页里、Codex 在另一个窗口、Copilot 在编辑器里、Junie 在另一个面板，各自有自己的会话状态、各自的 diff 视图、各自有的能碰数据库有的不能。Air 的做法是给这些 agent 一个**统一的工作区**：所有会话在一个列表里看进度、看谁在等你输入、看哪条有未读结果；点开某个会话就能用 IDE 自己的工具去审阅它的改动。

第二个层面，Air 把**IDE 的代码智能反向接给了 agent**：通过 IDE 的 MCP server 和内置 skills，支持的 agent 可以跑 IDE 的 inspections、执行构建与运行配置、查询数据库、调用 IDE 的 refactorings，在 IntelliJ IDEA 和 CLion 里还能驱动调试器。开发者保留完全相同的工具去验证它们的产出。

## 技术架构拆解

### 核心设计决策

- **会话是中心对象，不是聊天窗口**：会话按项目分组，状态包括「在干活 / 需要你输入 / 有未读结果」，配通知。这是把 agent 当作异步 worker 来管理，而不是对话轮次。
- **并行靠 git worktree 隔离**：官方支持给每个 agent 分配一个独立的本地 git worktree，并行会话不会撞车，审阅方式与普通会话一致。**官方承认的缺口**：agent 自己创建的 worktree 目前还不会被 Air 跟踪，原文写「we're working to make this a reality」。
- **开放 agent 接入（ACP）**：Air 原生兼容 Junie、Codex、Claude Agent、GitHub Copilot，并通过 [Agent Client Protocol](https://agentclientprotocol.com/)（ACP）接入其他兼容 agent——FAQ 里点名的还有 Gemini、DeepSeek、OpenCode、Cursor、Pi、Grok、Kimi、Kilo 等。可以用本机已装的 agent，也能从 registry 添加。
- **不捆绑订阅**：本地 agent 工作流**不需要**付费 JetBrains AI 订阅；用你自己选的服务商订阅、API key，或用 JetBrains 账号免费用 Junie Lite。Claude Pro/Max 订阅也能用——但要走 Air 的**终端面板**（全屏 IDE 标签页）跑 Claude Code；想在 Air 的 chat 视图里用 Claude Agent 则需要 JetBrains AI 订阅或 Anthropic API key。这是同一个"Claude"在 Air 里的两条路径，值得留意。
- **Review 工具链 = IDE 原生能力**：会话结束后打开 review 面板看改动，用 IDE 的导航、inspections、测试、调试器检查；在具体行上留 **Code Notes**（改需求/提问），连同代码上下文一起发回会话。Code Notes 对 Air 的终端 agent 同样有效，所以纯终端 workflow 也能在 IDE 里 review 并推进下一轮。
- **Preset**：把「agent + 模型 + 指令」存成任务类型预设，下次直接从 preset 开会话。
- **可关闭**：Settings | Plugins 里可以彻底禁用 Air，重启 IDE 生效。

### 与前版/竞品的关键差异

| 维度 | AI Assistant（前版） | Air（2026.3） | 典型竞品（Cursor / VS Code agent mode） |
|------|---------------------|---------------|---------------------------------------|
| 定位 | IDE 内置 AI 聊天 + 补全 | agent 会话工作区 + review 控制台 | 编辑器内置 agent |
| agent 来源 | JetBrains 自家 | Junie / Codex / Claude / Copilot + ACP 第三方 | 以自家 agent 为主 |
| 并行会话 | 单会话为主 | 多会话并行 + 每 agent 独立 git worktree | 视产品而定，多为单工作区 |
| 能否用 IDE 工具 | 部分 | 通过 IDE MCP server：inspections、build configs、数据库、refactoring、调试器（IDEA/CLion） | 多数只能用编辑器内能力 |
| 订阅要求 | JetBrains AI | 本地工作流不强制 JetBrains AI | 各家订阅 |
| 配额/成本可见性 | JetBrains AI 配额 | JetBrains AI 的配额+重置日+本次会话 token/费用；Codex/Claude/Copilot 的「正在做」 | 各家自有 |
| 审阅交互 | chat | review 面板 + 行级 Code Notes + 回传上下文 | inline diff / chat |
| 存续 | 另装插件，**支持到 2027 年初** | 内置 | — |

> 上表中竞品一列为行业通行做法概括，具体以各家文档为准。

### 架构/信息流图

```
                 JetBrains IDE (2026.3)
┌───────────────────────────────────────────────────────────┐
│  Air 工作区                                                │
│  ├─ 会话列表（按项目分组；运行中 / 待输入 / 未读结果）          │
│  ├─ Presets: {agent, model, instructions}                 │
│  └─ Review 面板                                           │
│       ├─ 改动视图 → 导航 / inspections / tests / 调试器     │
│       └─ Code Notes（行级评论，带上下文回传）                │
│              │                                            │
│      ┌───────┴────────────┐                               │
│      │ 各 agent（ACP）     │                               │
│      │ Junie/Codex/Claude │───► 各自 git worktree          │
│      │ Copilot/+registry  │        （并行不撞车）           │
│      └───────┬────────────┘                               │
│              │ 通过 IDE MCP server / built-in skills       │
│              ▼                                            │
│  IDE 代码智能：inspections · build/run configs ·           │
│                数据库 · refactorings · 调试器(IDEA/CLion)   │
└───────────────────────────────────────────────────────────┘
        ▲                                       ▼
  开发者用同一套工具验收                  模型调用走用户自选
  (导航/测试/调试)                      订阅 / API key / JetBrains AI
```

## 实用评估

### 什么场景值得用

- **多 agent 并行开发的大仓库**：一个 agent 修 bug、一个写测试、一个做重构——各自 worktree，Air 一个列表看状态需要你的会话。这是 Air 最核心的价值。
- **已经在 JetBrains IDE 里吃 IDE 工具红利的团队**：agent 能用 IDE 的 inspections 和重构，意味着它的改动更可能一次过；你用同一套工具验收，审阅链路更短。
- **不想被单一 agent 绑定的组织**：ACP 接入 + 自带订阅/API key，可以按任务换 agent（Codex 做实现、Claude 做审阅等），而不是押注一家。
- **远程开发**：官方 FAQ 确认，连远程后端时 Air 和 agent 一起在 backend 上跑，和代码同处。

### 什么场景不值得用

- **VS Code / Cursor 用户**：Air 只存在于 JetBrains IDE（2026.3+），没有跨编辑器版本。
- **指望 Air 自动接管 agent 自建 worktree 的流程**：官方明确说尚未跟踪 agent 自己创建的 worktree——如果你的 agent 习惯自建 worktree 并行，得手动管理或等更新。
- **需要统一成本视图的用户**：目前只有 JetBrains AI 的配额可见；**Codex、Claude、Copilot 订阅的成本/配额视图官方还在做**。用多家 agent 又在意成本治理的团队，现阶段要自己算账。
- **不想装重 IDE 的轻量用户**：Air 的 review 面板和 MCP 能力建立在 IDE 的代码智能之上，单纯「帮我写个脚本」的场景，终端里的 agent 足够。

### 迁移成本

- **从 AI Assistant 过来**：旧的 AI Chat 对话会自动转成 Junie 会话；布局可切回熟悉的右侧 tool window（设置里 hover Show Chat → In Toolwindow）；AI Assistant 插件仍单独支持到 **2027 年初**，可并行过渡。
- **订阅路径**：本地 agent 工作流不需要 JetBrains AI；Claude Pro/Max 在 Air 里要走**终端面板**的 Claude Code；在 chat 视图用 Claude Agent 需 JetBrains AI 或 Anthropic API key。这是迁移时最容易踩的一条。
- **团队评估**：升级 IDE 到 2026.3 → 在 Manage Agents 里接入已有 agent → 配 preset → 用 review 面板 + Code Notes 跑一轮，基本零改造成本（不改代码、不改 CI）。`> TODO: 官方未给出 Air 的企业策略管控 / 团队统一配置细节，需查 JetBrains Console 文档`

## 对你的意义

对 Ken 这种「Agent + UI」方向的开发者，这次发布值得当作一个**产品设计样本**而不是立刻换工具：

1. **Agent UI 的主战场正在从「输入框」转向「验收界面」**。Air 的核心创新不在聊天，而在会话列表状态机（运行/待输入/未读）、行级 Code Notes 带上下文回传、review 面板直通调试器。这三样是你做 agent builder / chat UI 时可以直接借鉴的交互原语——尤其是「把人工反馈作为结构化事件回灌会话」这条。
2. **IDE 通过 MCP 把能力「反向暴露」给 agent** 是一个信号：inspections、build config、数据库、refactoring 这些过去只给人用的能力，正在成为 agent 可调用的标准工具面。这和你追踪的 MCP 生态（假设 A-001）是同一趋势在 IDE 层的落地。
3. **行动建议：观望为主，低成本试一次**。如果你的日常是 JetBrains IDE，升级 2026.3 用 Junie Lite 或自家 Claude/Codex 订阅跑一轮并行会话 + Code Notes，感受一下 review 流程；如果你不在 JetBrains 生态，**跳过，但把「review 面板 + 行级批注回传」记进你的 agent UI 设计清单**。

## 关键代码/配置片段

本文无代码变更（Air 是 IDE 内置功能），以下是官方文中给出的操作要点：

```
# 开启/关闭
Settings | Plugins → 禁用 Air → 重启 IDE

# 布局：右侧工具窗口（类似 AI Assistant）
Air 左下角 Settings → hover "Show Chat" → 选 "In Toolwindow"

# 恢复 AI Assistant（如需并行用旧版）
Shift 两次 → 搜索 "Open AI Assistant"

# 使用 Claude Pro/Max 订阅
agent menu → Manage Agents → Claude → 选 Terminal（而非 Chat）
→ 开新会话 → 全屏编辑器标签页里跑 Claude Code 并登录
```

支持的 agent（官方 FAQ）：Codex、Claude Agent（chat）、Claude Code（terminal）、Gemini、GitHub Copilot、DeepSeek、OpenCode、Cursor、Pi、Grok、Kimi、Kilo，以及通过 ACP 接入的其他 agent。

---

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持（间接） | JetBrains 引用 49% 开发者每周花 4h+ 审阅/修正 AI 输出，说明生成端已足够能产，瓶颈转为人审——把 agent 当异步 worker + 强化 review 工具面，是行业对成功的"承认" |

---
[← Back to Deep Dives](./README.md)
