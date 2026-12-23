---
auto_generated: true
generated_at: "2026-12-23T03:31:29Z"
source_url: "https://github.com/anthropics/claude-code/releases"
signal_type: "significant_update"
---
# MCP 技能转正 + PreSkillShellCommand 闸门：Claude Code 把技能变成一条供应链 (Skills over MCP Goes GA: Claude Code Turns Skills into a Supply Chain)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-23
>
> **项目/工具**: Claude Code（Anthropic 官方 CLI / IDE Agent）
> **链接**: https://github.com/anthropics/claude-code/releases/tag/v2.1.353
> **核心定位**: MCP 服务器现在可以正式地向会话「供应技能」——技能交付路径从「改文件」变成「调接口」；同一条线上还补了围绕这项能力的一整套治理面（审核、扫描、权限规则、区域开关）

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：`v2.1.353`（2026-12-18）把 `v2.1.332`（2026-11-25 上线 beta）的「Skills from MCP servers」宣布为一般可用（generally available）；配套的行为规范已写进官方文档，技能名以 `server:skill` 形式出现在 `/` 菜单与 `/skills` 里。
- **现在值得用吗**：看場景。如果你的团队已经用 MCP 集中分发内部能力库（工具 + 流程说明），这是第一个「服务端发布、客户端下次连上就生效」的官方路径；单人本地开发、只装几个插件的人，收益远小于风险。
- **適合場景**：平台团队集中分发技能、需要审计「技能里夹带 shell 命令」的安全场景、企业和云上（Bedrock/Vertex/Foundry）受管环境。
- **不適合場景**：把 `claude -p` / GitHub Actions / Agent SDK 当主力的流水线（MCP 技能在这些会话里**明确不支持**）；零数据保留（ZDR）或客户自管密钥（CMEK）的组织；追求零风险的 beta 体验者。
- **與 v2.1.332 核心差異**：能力本身没变，变的是「默认打开的开关多了一个、受管环境的闸门补上了、文档把边界写死了」——以及 2027-01-21 起 Team/Enterprise 默认开启，这是一次**默认值变更**。

## 是什么 / 解决什么问题

Claude Code 的「技能（skills）」原先是一个本地概念：写在项目目录、用户设置或插件市场里。单人使用时这很顺；到了团队就变成「用文件系统做包管理」——技能靠 git 同步、靠人肉分发、靠口头约定版本。与此同时，MCP 已经成了 Claude Code 事实上的能力接入层，但它只给「工具」，不给「带流程说明的多步编排」。

`v2.1.332` 的 beta 把两层接在一起：MCP 服务器可以注册技能，在 `/` 菜单里显示为 `server:skill`（其他来源的技能保持原名）。技能可以先由服务端随版本发布，客户端下次连上就拿到新版本。

`v2.1.353` 只是把它宣布为 GA。但真正的变化发生在**围绕能力的治理面**：一个远程服务器现在可以往你的会话里塞「会执行代码的说明」，那它就必须能被审计、扫描、拦截、按组织开关。文档把这套规则写得相当细：Anthropic 会扫描部分 connector 的技能（未扫描的**不保证安全**，官方原话是「只加你信任的 server」），并且给了 `Skill(mcp__docs__*)` 这一族权限规则。

## 技术架构拆解

### 核心设计决策

- **命名空间用前缀而非新类型**：技能名是 `<server>:<skill>`（如 `docs:pdf`）；connector 和 plugin 服务器再加前缀，如 `claude_ai_Docs:pdf`、`plugin_my-plugin_docs:pdf`。`<server>` 里的空格与除 `-` 之外的标点会被替换成 `_`。好处是一眼看出归属，代价是脚本/快捷键里要处理冒号。
- **拦截点选在「加载时」**：`PreSkillShellCommand` 是 hook event，在技能**加载**时就能拒绝其内联 shell 命令。技能的注入命令在文件里写作 `` !`<command>` `` 或 ```` ```! ```` 块；`PreToolUse` 对它们**不触发**，这正是不加这道闸就会漏掉的路径。
- **闸门只给「拒绝」不改写**：官方明确 hook「can block a command, but you can't approve or change one」；`permissionDecision: "ask"` / `"defer"` / `updatedInput` 会被**当作 deny** 处理（因为这里没有可用的交互回路）。想彻底停下整个技能只能用 `continue: false`。
- **组织级默认值可预置**：`disableDirectMcpSkills` 是 managed settings 里的开关（v2.1.347 起在 Bedrock/Vertex/Foundry 上可开，但 `claude -p` 里不支持）。2027-01-21 起 Team/Enterprise 用 `/login` 登录的成员默认开启，受管组织需在这之前显式「Keep disabled」。
- **扫描有明确上限**：单技能 16 MiB / 512 个文件；带 `.zip` 或 `.DS_Store` 之类系统文件的技能直接不加载；编译过的代码、压缩过的代码、扫不开的归档可能让技能过不了扫描。

### 与前版（v2.1.332 beta → v2.1.353 GA）的关键差异

| 维度 | v2.1.332（2026-11-25，beta） | v2.1.353（2026-12-18，GA） |
|------|------------|------------|
| 能力状态 | 标注 beta | 一般可用（GA） |
| 技能命名 | `server:skill`，其他来源保持原名 | 同左，规范写入文档 |
| 组织治理 | 无专门开关 | `disableDirectMcpSkills` / 组织「Skills over MCP」开关 |
| 权限规则 | 已有 `Skill(...)` 族（需 v2.1.331+） | 文档把 deny/ask/allow 三档写死 |
| 安全扫描 | 文档未展开 | 明确扫描范围、跳过类型、失败即阻断 |
| 默认行为 | 云上默认关 | 2027-01-21 起 Team/Enterprise 默认开 |

### 架构 / 信息流图

```
MCP server (remote / connector / plugin)
   │  ① list skills (Skills extension, 上限 100/服务)
   ▼
Claude Code  ──► / 菜单、/skills 显示为  server:skill
   │
   │  ② 技能加载：读 SKILL.md → 遇到 !`cmd` 注入命令
   ▼
PreSkillShellCommand hook  ──► exit 2 / permissionDecision: deny
   │                                 │
   │  放行                            ▼
   ▼                        技能照常加载，cmd 换成
Bash / PowerShell            [not run: blocked by hook: <reason>]
   │
   ▼
PreToolUse（之后 Claude 若把命令当工具调用再跑一次，走这里）

权限规则面：deny Skill(mcp__docs__*) | ask Skill(...) | allow Skill(...)
组织面：disableDirectMcpSkills = true/false（managed settings）
```

## 实用评估

### 什么场景值得用

- **平台团队集中分发**：把内部流程（发布检查、PR 摘要、迁移脚本约定）做成 MCP 技能，服务端改版客户端即生效，省掉「每台机器更新 git 仓库」这一步。
- **有审计需求的组织**：需要回答「谁在会话里跑了什么 shell 命令」。`PreSkillShellCommand` 的 input 带 `command_name`（哪个技能）、`command_source`（userSettings/projectSettings/policySettings/plugin/builtin）、`invoked_by`（"user"/"claude"/"other"）、`tool_input.command`（真实命令行）——这是**目前最细的技能级审计粒度**。
- **企业受管环境**：用 managed settings 里的 `disableDirectMcpSkills` 统一开关；CI 之外的生产会话跑在云上时，管理员还能单独决定。

### 什么场景不值得用

- **以 `claude -p` / GitHub Actions / Agent SDK 为主的自动化**：官方文档明确列出这些「不支持 MCP 技能」，包括 `claude --cloud` 启动的会话、slack 触发的会话、scheduled tasks、claude.ai project threads、self-hosted 环境。你要是按 day-one GA 的心态接进 CI，会直接落空。
- **ZDR / HIPAA / CMEK 组织**：这些合规设定会关掉或限制 connector 技能的加载（官方说「connector skills 在 Desktop 与 cloud 会话中不支持」的情况存在，具体取决于设置）。这不是 bug，是合规边界。
- **对「供应链安全」有硬要求又不做预审的团队**：Anthropic 只扫描**部分** connector 技能，其余一律「不扫描」，而且官方提醒技能可以让 Claude 执行代码、服务端随时可改。没有自己的审核清单就不要开。
- **服务端命名里带空格或特殊字符**：会被强制折成 `_`，如果你的脚本按原名匹配会静默失配。

### 迁移成本

- 从插件/本地技能迁到 MCP 技能：**几乎零改动**——技能文件结构不变（`SKILL.md` 一样），只需要在 server 侧实现 Skills extension。
- 把关闸门接起来：改 `.claude/settings.json`（见下节），一个小脚本（读 stdin JSON、算 deny、exit 2），**半小时以内**。
- 风险：`PreSkillShellCommand` 需要 **v2.1.332 或更新**。在 v2.1.331 及更早版本上，设置文件里写这个事件名会在每个交互式会话启动时弹窗 `Unknown hook event "PreSkillShellCommand" was ignored`。要强制最低版本可用 `requiredMinimumVersion`。

## 关键代码/配置片段

**1) 加载期拦截的 hook 配置（官方文档示例，macOS/Linux）**

```json
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

官方给的三条硬性要求：matcher 用 `Bash|PowerShell`（两种执行注入命令的工具都要覆盖）、hook 类型用 `command`/`http`/`mcp_tool` 且**不能是 async**（异步 hook 无法阻断）、定义在 settings 文件或 plugin 里（技能自己 frontmatter 里的 hook 在「会话首次加载」和「subagent 内加载」时不生效）。想在最坏情况下仍然拦住，必须加 `"onFailure": "block"`。

**2) hook 拿到的输入字段（决定你的审计能问什么问题）**

| 字段 | 含义 |
|---|---|
| `tool_name` | 跑命令的工具，`Bash` 或 `PowerShell` |
| `tool_input.command` | 即将执行的 shell 命令原文 |
| `command_name` | 加载中的技能/命令名，如 `pr-summary`、`my-plugin:deploy` |
| `command_source` | 来源：`userSettings` / `projectSettings` / `policySettings` / `plugin` / `builtin` |
| `invoked_by` | `"user"`（你敲的）/ `"claude"`（Claude 或定时任务触发）/ `"other"`（如 subagent 预加载） |

**3) 按服务器收权（官方文档规则语法）**

```
deny  Skill(mcp__docs__*)     # 拦掉该服务器所有技能，含手敲命令
deny  Skill(docs:pdf)         # 只拦 pdf 这一个技能
allow Skill(mcp__docs__*)     # 放行所有版本（放 user/managed settings）
```

注意 `deny` 规则**不会**阻断该服务器的普通 resource 读取；要连读资源一起断，得另外 deny `ReadMcpResourceTool`。另外 `allow` 规则对 connector、`.mcp.json` 服务器、plugin 服务器**不生效**。

## 两个容易踩的坑

1. **闸门不等于安全**：`PreSkillShellCommand` 只在「技能加载时」拦注入命令。官方也说了，在 auto 模式下 Claude 可以在加载之后把同一条命令**当作普通工具调用**再跑一次，那时走的是 `PreToolUse`。所以「同一个脚本挂两个事件」不是保险，是必需。
2. **默认值翻转有日期**：2027-01-21。Team/Enterprise 里用 `/login` 的成员从此默认开启 MCP 技能；要维持关闭，必须在**同一天之前**同时做两件事——Organization settings > Connectors 里选 `Keep disabled`，以及在 managed settings 里设 `disableDirectMcpSkills: true`。只做一件不够。

## 对你的意义

给 Ken 的具体建议，按优先级：

1. **立刻做（10 分钟）**：在 Agent-Playbook / VLA-Handbook 的仓库级 `.claude/settings.json` 里加 `PreSkillShellCommand` + `onFailure: "block"`，配一个只看 `tool_input.command` 是否命中 destructive 模式的脚本。这两个仓库是你唯一有「不可逆破坏」风险的目录，闸门这一步不需要等新版本功能用起来。
2. **观望 MCP 技能本体**：除非你打算把 Handbook 的「章节模板 + 校验脚本」做成技能从 MCP 服务端下发——那是最自然的落地场景——否则 GA 这个事实本身不带来收益，beta 和 GA 之间的能力差别主要是治理面而非功能。
3. **跳过**：不要把它接进 `claude -p` 驱动的夜间流水线。文档明说那条路径不支持 MCP 技能，写进自动化脚本只会得到「看着配好了其实不生效」的错觉。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | MCP 从「工具/资源」层扩展到「技能」层，并获得了权限规则、安全扫描、组织开关这一整套治理面——这是标准成熟而非新增功能 |

---
[← Back to Deep Dives](./README.md)
