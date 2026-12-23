---
auto_generated: true
generated_at: "2026-12-23T09:01:05Z"
source_url: "https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents"
signal_type: "significant_update"
---
# Agent Plugins 1.1：把 hooks 带入跨客户端插件规范 (Agent Plugins 1.1 Brings Portable Hooks to Agents)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-23
>
> **项目/工具**: Agent Plugins（Vercel 发起，现由多方组成的 Technical Steering Committee 维护）
> **链接**: https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents
> **核心定位**: 在已有的"skills + MCP server 配置"打包格式上加入可移植的 hook（生命周期钩子）与"可移植工具 profile"，让团队规则、检查与权限决策能一次编写、跨 ChatGPT/Codex、GitHub Copilot、Google Antigravity、Grok Build、Kiro 等客户端复用。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: Agent Plugins 1.1 是一个开放的插件包格式规范；这一版的关键增量是 **hooks.json** —— 让插件能在 session 开始、用户提交 prompt、工具调用前后、agent 准备交还控制权等节点执行自定义处理器，并以统一格式返回上下文或允许/拒绝决策。
- **現在值得用嗎**: 看场景。如果你要为多个 agent 客户端分发同一套团队规范（编码约定、linter 检查、提交前校验），值得试点；如果团队只用单一客户端，其原生 hook 机制已足够。
- **適合場景**: 跨客户端共享团队规范与自动化检查；需要在 agent 工具调用层面强制门禁（如拒绝危险操作）；想用统一 schema 避免为每个 harness 写一套 hook。
- **不適合場景**: 依赖执行顺序或多个 hook 间共享进程内状态的编排；把 hook 当强安全边界（规范明确 context 不保证被模型采纳，失败处理由各客户端自定）；只有一个客户端且其原生 hooks 已满足需求。
- **與 [前版/竞品] 核心差異**: 1.0 只有 skills + MCP 配置；1.1 补齐了"可控执行"层（hooks）并用 portable tool profiles 抹平各客户端编辑工具输入差异。

## 是什么 / 解决什么问题

Agent Plugins 是 2026 年 8 月由 Vercel 发起的开源插件格式，目标是把"告诉 agent 怎么做（skills）"和"给它工具（MCP server 配置）"封装成一个可在多个 agent 客户端间通用的包。发布至今，兼容客户端从最初的 5 个增长到 14 个（官方 changelog 数据）。

痛点在于：skills 和 MCP 配置解决的是"知识和能力"的复用，但团队规范里最刚性的部分——**执行时的检查与门禁**——此前只能靠各客户端自己原生的 hook/扩展机制实现，换一个 harness 就得重写一遍。Vercel 举的例子很具体：团队想分发一份插件，里面既包含编码约定，又带上"agent 调用文件编辑工具后自动跑 linter，并把发现反馈给 agent"的检查。没有 portable hooks 之前，这个"检查逻辑"在每个客户端都要重新实现。

1.1 版本把 hooks 正式纳入规范，并同步把 Google DeepMind 拉入技术指导委员会（由 Tamara Mitrovska 代表，Antigravity 客户端在发布时即支持 hooks）。委员会目前包括 Amazon、Google DeepMind、Microsoft、OpenAI、SpaceXSI、Vercel 六家维护者。

## 技术架构拆解

### 核心设计决策

- **hooks.json 放在插件根目录，与 plugin.json 版本对齐**: 必须在 ``schema` 中声明相同的 Agent Plugins 版本（如 `1.1.0/hooks.schema.json`）；根配置只允许 ``schema` 和 `hooks` 两个字段，handler 不在 plugin.json 中声明。
- **Handler 不是 shell 字符串**: `command` 必须是单个可执行 token（裸命令名或 `./` 开头的插件相对路径），参数放 `args` 数组；``{PLUGIN_ROOT}` 与 ``{PLUGIN_DATA}` 只在 args 中展开，单次、非递归、纯文本替换。这消除了通过 shell 拼接注入的参数攻击面。
- **每次调用都是全新进程**: 环境变量只保证 `PLUGIN_ROOT`（文件系统解析后的绝对路径）与 `PLUGIN_DATA`（本插件实例专属的可写持久目录，跨更新保留、卸载时可能被清理）。进程内状态不跨调用存活。
- **stdio JSON 协议**: 客户端把单个 UTF-8 JSON 事件写入 stdin 后关闭；handler 在退出码 0 时要么写"无意见"（什么都不输出或仅空白），要么输出该事件允许的 JSON 对象，禁止多余字段（`{}` 也不是 no-op）。诊断信息须写 stderr。
- **失败语义保守**: 非零退出、非法输出、无法启动都算 invocation failure，不产生可移植结果——它不是"deny"，也不能覆盖一个已成功的 deny。客户端可以因 handler 失败而阻止请求/调用，但规范不保证。
- **可移植工具 profile 抹平差异**: 各客户端编辑文件的工具输入格式不同（文本替换 vs patch）。1.1 定义 `tool_profile`（例如 `file.modify`），在原生 `tool_name`/`tool_input`/`tool_result` 之外附带一个统一视图；profile 覆盖 MCP 调用、shell 命令、文件读改、web fetch、web search。
- **并发不保证顺序**: 同一事件的所有启用插件 handler 会收到相同输入，可能并发执行，不同事件也可能重叠；规范明确要求不要依赖 handler 执行顺序、context 贡献顺序或其他 handler 的副作用。

### 事件与允许输出

| 事件 | 触发时机 | 允许输出 |
|------|---------|---------|
| SessionStart | 新的根 agent 会话首次模型请求前（不跑 subagent、不跑同 session_id 恢复） | 仅 `additional_context` |
| UserPromptSubmit | 收到新的外部请求（含跟进与程序化提交） | `additional_context` 或 `decision: deny + reason` |
| PreToolUse | 根 agent / subagent 工具调用执行前（含客户端的 discretionary permission 判定前） | `decision: allow` 或 `decision: deny + reason` |
| PostToolUse | 客户端中介且控制结果投递的已完成调用（含失败结果；不含被拒调用） | 仅 `additional_context` |
| Stop | 根 agent 正常完成响应、即将交还控制权 | `decision: continue + reason` |

PreToolUse 的组合规则：任一 deny 即阻止调用，至少一个 deny 原因会提供给请求的 agent；否则任一 allow 可满足 discretionary permission，但不能绕过组织策略、其他 deny 或工具内在的交互要求。

### 与前版/竞品的关键差异

| 维度 | Agent Plugins 1.0 | Agent Plugins 1.1 |
|------|-------------------|-------------------|
| 可打包内容 | skills + MCP server 配置 | + hooks（生命周期处理器） |
| 跨客户端行为统一 | 依赖各客户端对 skill 文本的解释 | `tool_profile` 提供统一操作视图（如 `file.modify`） |
| 权限决策 | 无（仅客户端原生 hook） | 可移植的 allow/deny/continue 决策 |
| 品牌与合规 | — | 插件显示名/图标、共享 extensions、发布者隐私政策与 ToS 链接 |
| 委员会 | Vercel 发起 | Amazon、Google DeepMind、Microsoft、OpenAI、SpaceXSI、Vercel |
| 兼容客户端 | 5（发布时） | 14（官方 changelog） |

### 架构/信息流图

```
┌─────────────── 客户端 (ChatGPT/Codex, Copilot, Antigravity, Grok Build, Kiro) ───────────────┐
│                                                                                             │
│  SessionStart ──┐                                                                           │
│  UserPrompt ────┤──► 收集所有启用插件的 hooks.json 中对应事件 handler                          │
│  PreToolUse ────┤        │ 并发启动新进程（cwd=PLUGIN_ROOT, 环境变量 PLUGIN_ROOT/PLUGIN_DATA）  │
│  PostToolUse ───┤        │ stdin = UTF-8 JSON 事件                                         │
│  Stop ──────────┘        ▼                                                                  │
│                   handler (command + args)                                                  │
│                          │ exit 0 → stdout: {} | {additional_context} | {decision...}       │
│                          ▼                                                                  │
│              客户端组合结果：                                              │
│              PreToolUse: deny 覆盖一切；allow 仅满足 discretionary permission                │
│              other: additional_context → 注入 agent 上下文                                 │
│                                                                                             │
│  事件 JSON 同时携带 原生 tool_name/tool_input/tool_result + tool_profile（统一视图）        │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

## 实用评估

### 什么场景值得用

- **跨客户端团队规范分发**: 队友分别用 Copilot、Codex、Kiro 等不同客户端，仍能通过同一个插件拿到相同的编码约定和 lint 检查。官方例子即为"PostToolUse 跑 linter 并把问题写回 additional_context"。
- **工具调用门禁**: 用 PreToolUse 的 `decision: deny` 拦截特定操作（如禁止对生产路径的写操作）；用 `UserPromptSubmit` 的 deny 要求"发布请求必须带目标版本号"。
- **完成前校验**: 用 Stop 的 `decision: continue` 配合 `continuation_active` 字段，实现"没跑测试就不许停"的一次性提醒或循环检查。
- **轻量且可本地测试**: handler 是任意可执行程序，规范还给了不启动 agent 客户端的测试命令，可用 shell heredoc 直接喂事件 JSON 验证输出。

### 什么场景不值得用

- **单客户端团队**: 如果只用 Codex 或 Copilot 之一，直接用它的原生 hooks 即可，引入规范层只增加适配成本。
- **依赖顺序的编排逻辑**: 规范明确不保证执行顺序、context 顺序或跨 handler 副作用，进程内状态也不跨调用存活——需要这种语义的工作流应放在插件外的编排层。
- **把 hook 当强安全边界**: `additional_context` 只是贡献给上下文，"supplying context does not guarantee that the agent follows it"（规范原文）；而 handler 失败时客户端可能阻止也可能不阻止，规范不承诺。PreToolUse 的 allow 也不能绕过组织策略。
- **未实现该扩展的客户端**: 只支持旧版规范的客户端会忽略 hooks.json；hooks 能力依赖客户端实现 all-of 语义。
- **复杂性能敏感路径**: 每个事件、每个启用插件都起一个全新进程；高频工具调用下有明显的进程启动开销（`node` 之类的裸命令还要求客户端平台已安装对应运行时）。

### 迁移成本

- 若已有原生 hook（如各客户端的 JSON 配置），需将命令改写成 `command + args` 形式，并把读取原生工具输入的逻辑改为优先读取 `tool_profile`（按 profile 名判断），处理 `PLUGIN_ROOT`/`PLUGIN_DATA` 环境变量与 stdin/stdout JSON 协议。
- 若已有 Agent Plugins 1.0 插件：在根目录新增 `hooks.json`，确保 `$schema` 与 `plugin.json` 同为 `1.1.0`；原 skills 与 MCP 配置不变。
- 工作量估计：简单 lint 检查类 handler 约 1-2 小时；涉及多种工具输入格式的适配以 portable profile 是否被各客户端提供为前提（待验证：各客户端的 profile 覆盖率未在 changelog 中逐项列出）。

## 对你的意义

Agent-Playbook 的核心主张之一是"信号与资产分离"。Agent Plugins 1.1 恰好是这一主张在工具层的对应物：**团队规范（skills）→ 工具能力（MCP）→ 执行约束（hooks）** 被打包成一份可审计、可版本化的资产，而不是散落在各客户端配置里。这直接印证了一个判断：agent 的"知识"正在标准化为可移植的插件包，而不是某一家 harness 的私有配置。

对 Ken 的具体建议：**观望并做小试验**。选一个实际痛点（例如在 Codex 和 Copilot 上共享同一份 lint-after-edit 检查），用一个半天验证 portable hooks 的跨客户端一致性。注意三点：不要把它当安全边界；不要在 handler 里假设调用顺序；裸命令依赖运行时，跨平台分发优先用 `./` 相对路径加 `args` 传递 `${PLUGIN_ROOT}`。另外，Agent Plugins 的委员会已覆盖 OpenAI、Microsoft、Google DeepMind、Amazon，这是一个值得长期跟踪的"跨客户端规范"赛道——若后续版本加入版本化扩展点，可能成为 agent 生态的类似 LSP 的协议层。

## 关键代码/配置片段

hooks.json（来自官方 changelog 示例）：

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json",
  "hooks": {
    "PostToolUse": [
      {
        "command": "./hooks/check-edited-files"
      }
    ]
  }
}
```

PostToolUse 事件输入（含原生字段与 `tool_profile`）：

```json
{
  "hook_event_name": "PostToolUse",
  "session_id": "session-123",
  "cwd": "/workspace",
  "tool_use_id": "tool-456",
  "tool_name": "ReplaceText",
  "tool_input": {
    "path": "/workspace/src/app.ts",
    "old_text": "await fetch('/api/status');",
    "new_text": "const response = await fetch('/api/status');"
  },
  "tool_result": "File updated successfully.",
  "tool_profile": {
    "name": "file.modify",
    "input": {
      "operations": [
        { "kind": "edit", "path": "/workspace/src/app.ts" }
      ]
    },
    "result": {}
  }
}
```

handler 返回 lint 发现：

```json
{
  "additional_context": "src/app.ts failed lint: 'response' is assigned a value but never used. Use it or remove it."
}
```

UserPromptSubmit 处理器示例（来自官方 hooks 指南）：

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json",
  "hooks": {
    "UserPromptSubmit": [
      {
        "command": "node",
        "args": ["${PLUGIN_ROOT}/release-context.mjs"]
      }
    ]
  }
}
```

```js
import { readFileSync } from 'node:fs';

const { prompt } = JSON.parse(readFileSync(0, 'utf8'));

if (/\brelease\b/i.test(prompt)) {
  process.stdout.write(JSON.stringify({
    additional_context: "Before publishing a release, run the project's documented checks.",
  }));
}
```

不启动客户端时的本地测试：

```bash
node release-context.mjs <<'JSON'
{
  "hook_event_name": "UserPromptSubmit",
  "session_id": "session-123",
  "cwd": "/workspace/app",
  "prompt": "Prepare the next release."
}
JSON
```

> 延伸阅读：Agent Plugins compatible clients 列表（agent-plugins.org/compatible-clients）未逐项标注 hooks 支持状态，各客户端 profile 覆盖情况为待验证。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | Agent Plugins 把 MCP server 配置作为插件包的标准组件交付，跨 14 个客户端复用，进一步固化 MCP 作为工具集成层 |
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | portable hooks 让"编辑后跑 lint/检查"机械化并可跨 harness 强制，减少初级编码任务的错误残留（效果依赖客户端采纳，待验证） |

---
[← Back to Deep Dives](./README.md)
