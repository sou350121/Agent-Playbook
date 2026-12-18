---
auto_generated: true
generated_at: "2026-12-18T12:40:35Z"
source_url: "https://github.com/modelcontextprotocol/ext-apps/releases"
signal_type: "significant_update"
---
# MCP Apps SDK 2.1 → 2.2：双向桥接 WebMCP，沙箱从「双 iframe」走向「安全标准」 (MCP Apps SDK: Bidirectional WebMCP Bridge & Generalized Sandboxing)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-18
>
> **项目/工具**: MCP Apps SDK (`modelcontextprotocol/ext-apps`)
> **链接**: https://github.com/modelcontextprotocol/ext-apps/releases/tag/v2.1.0
> **核心定位**: MCP 官方用于「工具调用 + 内嵌 UI（View）」的 SDK；v2.1.0 把 MCP 工具与浏览器 WebMCP 双向互通，并放宽草案规范中强制双 iframe 沙箱的要求；v2.2.0（12-16）补上 View 状态持久化、工具入口声明与显示模式元数据。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：给 MCP Server 挂一个可交互前端（View）的官方 SDK —— 现在同一份前端工具代码可以同时在 MCP Host（Claude/ChatGPT 等）和浏览器 WebMCP 页面跑。
- **現在值得用嗎**：看场景。你在写带 UI 的 MCP App、或想把浏览器里的 WebMCP 工具直接暴露给 Agent Host，就值得；纯文本工具服务器不需要。
- **適合場景**：MCP Apps 前端开发、WebMCP 混合部署、需要「全局入口 + 对话内入口」的 Host 实现、需要 View 状态保持的仪表盘/编辑器类界面。
- **不適合場景**：只写 headless `tools/list` 的后端、对 iframe 嵌套有硬约束的轻量 Host、无前端团队的纯 API 集成。
- **與 2.0.4 核心差異**：工具不再二选一（`App.registerTool` vs `document.modelContext`）而是自动双向镜像；沙箱要求从「必须双 iframe」改为「满足通用安全准则即可」。


## 是什么 / 解决什么问题

MCP Apps 是 MCP 协议里负责「Agent 调用工具后返回一个可交互 UI」的子集。一个 App 由两部分构成：Server 端的 MCP 工具（`tools/list` / `tools/call`），以及一个跑在 Host 沙箱里的 View（HTML/JS，通过 `App` / `AppBridge` 与 Host 双向通信）。之前的痛点有三层：

1. **前端工具只能在 MCP 通道里用。** 浏览器侧同时在推 WebMCP（`document.modelContext`），开发者被迫在两个注册点之间二选一，代码或协议桥自己写。
2. **沙箱架构被草案写死在「双 iframe」。** 想做更精简或不基于 iframe 的隔离方案（如 Worker、same-origin 策略组合）不被规范接受。
3. **View 是无状态的一次性渲染。** Host 每次重新展示 View，状态就丢，交互型界面（编辑器、图表筛选、向导）几乎没法做。

v2.1.0（2026-11-10 发布）解决前两个；v2.2.0（2026-12-16 发布）解决第三个，并补上 Host 侧发现 View 能力的元数据。

## 技术架构拆解

### 核心设计决策（据 GitHub release notes）

- **WebMCP 双向桥接而非并列**：`App.registerTool()` 注册的工具在文档存在 `document.modelContext` 时被**镜像**进去；反过来页面通过 `document.modelContext` 注册的工具，会被 SDK 代理到 Apps 的 `tools/list` / `tools/call` 通道。SDK 代 View 声明 `tools` capability，并把 `toolchange` 中继为 `notifications/tools/list_changed`。**没有新增 wire message，Host 侧 API 零变更**。
- **桥接可逐 App 关闭**：`webMcpBridge: false`，默认 `true`，`useApp` 也可配置。也就是说老行为完全保留，迁移非强制。
- **规范层放宽沙箱**：草案 PR #717 把「双沙箱 iframe」从强制改成「允许任何满足一组通用安全准则的 framing 架构」，并附非规范性的 sandboxing 策略指引。这是「从实现处方 → 性质约束」的规范化转向。
- **元数据下沉到资源**：`availableDisplayModes` / `preferredDisplayMode` 从 `appCapabilities` 移到 UI 资源的 `_meta.ui`，Host 在**渲染之前**就知道该用什么显示模式；Host 提供 `getViewDisplayModes()` / `getPreferredDisplayMode()`。旧字段被弃用，Host 保留 fallback。
- **入口声明**：工具可在 `_meta.ui.entrypoints` 声明用户是否能**直接打开 View** —— `global`（Host 自身 UI 的入口）或 `thread`（对话内）—— Host 侧新增 `getToolEntrypoints()`。
- **View 状态持久化**：`ui/set-view-state` 让 View 把状态交给 Host 保存，再次展示时取回；API 为 `App.setViewState`、`AppBridge.onsetviewstate`、React hook `useViewState`。

### 版本间关键差异

| 维度 | v2.0.4 及以前 | v2.1.0 / v2.2.0 |
|------|-------------|-----------------|
| 工具注册 | `App.registerTool` 与 `document.modelContext` 二选一 | 双向自动镜像，可用 `webMcpBridge: false` 关闭 |
| 沙箱要求（草案） | 强制双 sandboxed iframe（PR #717） | 任一满足通用安全准则的 framing 架构 |
| View 状态 | 无状态，重渲染即丢 | `ui/set-view-state` + `useViewState` |
| View 入口 | Host 只能从对话中触发 | `_meta.ui.entrypoints`（`global` / `thread`） |
| 显示模式声明 | `appCapabilities.availableDisplayModes`（弃用） | UI 资源 `_meta.ui.availableDisplayModes` + `preferredDisplayMode` |
| Wire 消息 | — | 无新增（WebMCP 桥接透传既有通道） |
| MCP SDK 基线 | 2.0.0 | `*-with-deps` 与示例构建在 2.3.1，peer 范围仍 `^2.0.0` |
| 体积 | 含未用 Zod locales | 未用 Zod locales 被 tree-shake（#843） |

### 架构 / 信息流图

```
        浏览器页面 (WebMCP)                 MCP Host (Claude / ChatGPT / IDE)
   ┌──────────────────────────┐         ┌──────────────────────────────────┐
   │ document.modelContext    │         │  AppBridge (Host 侧)             │
   │   page tools  ◄──────────┼────────►│   tools/list , tools/call        │
   │   ▲              │       │  SDK桥  │   ui/set-view-state  │           │
   │   │ mirrored     │ relay │         │        ▲             ▼           │
   │ App.registerTool │ tool  │         │   View (iframe/其他隔离)          │
   │   ▲              ▼ change│         │        可用 getToolEntrypoints   │
   │   │        notifications │         │        可用 getViewDisplayModes  │
   │ App (View 侧)            │         │        + availableDisplayModes  │
   └──────────────────────────┘         └──────────────────────────────────┘
```

（图为示意，基于 release notes 中描述的双向通道关系绘制；具体传输实现见仓库 PR #829。）

## 实用评估

### 什么场景值得用

- **已有 WebMCP 页面的团队**：SDK 自动把页面工具暴露给 Host，无需写适配层，Host 侧 API 不用动 —— 集成成本几乎为零。
- **做 MCP App 前端**：`useViewState` 让「用户改了一半的配置」在 Host 重新打开 View 后不丢，适合筛选器、表单、可视化编辑器。
- **要「常驻入口」的产品**：`_meta.ui.entrypoints: ["global","thread"]` 可以在 Host 的主界面放一个可直达的 View，而非只能等 Agent 触发。
- **自建 Host / 客户端**：`getViewDisplayModes()` + `getPreferredDisplayMode()` 让你在渲染前就知道该开侧栏还是全屏，避免先渲染再 resize。

### 什么场景不值得用

- **纯 API/无 UI 的 MCP Server**：这组能力完全不涉及 `tools/list` 的语义或后端逻辑。
- **依赖固定双 iframe 对齐的旧 Host**：规范放宽了，但这是**草案**层面的变化，成熟 Host 可能仍按旧结构实现；据 release 描述，旧元数据有 fallback，但新 `preferredDisplayMode` 行为的观察需在目标 Host 上实测（待验证）。
- **无法接受状态外泄给 Host 的应用**：`ui/set-view-state` 意味着 View 状态由 Host 保存，敏感数据（令牌、PII）不应进入该通道 —— release notes 未给出加密/隔离细节，Implement 前需确认（TODO: 检查 Host 状态保存的隔离范围）。
- **对包体积敏感的浏览器端**：虽然 tree-shake 了 Zod locale，但新增能力仍会增加代码量，实测大小未在 release 中给出（TODO: 记录 bundle size 基线）。

### 迁移成本

| 从 | 到 | 所需动作 | 估时 |
|----|----|---------|------|
| 2.0.4 | 2.1.0 | 升级依赖；如不想自动桥接，显式设 `webMcpBridge: false`；检查 `document.modelContext` 是否存在（无则无影响） | 小，约 0.5–1 天验证 |
| 2.0.4 | 2.2.0 | 上面 + 把 `appCapabilities.availableDisplayModes` 迁移到资源 `_meta.ui`（旧字段仍有回退，可延后）；启用 `useViewState` 需定义状态形状 | 中，1–2 天 |
| 自建 Host | 2.2.0 | 改用 `getViewDisplayModes()` / `getPreferredDisplayMode()` / `getToolEntrypoints()`；去掉对双 iframe 的硬假设 | 中，取决于 Host 复杂度 |

## 对你的意义

对 Agent + UI 方向（agent builder、visual workflow、chat UI）来说，这是一次**结构性的小步**：

1. **「一份前端，两处跑」从工程约定变成协议保证。** 如果 Ken 在做的 chat UI 需要同时服务 MCP Host 和普通浏览器，双向桥接省掉的不只是适配代码，还有两条通道的语义漂移风险。
2. **View 状态持久化是 UI 体验的门槛项。** 没有 `useViewState`，任何带编辑状态的 View 在 Host 里都只是「一次性预览」。加上之后，MCP App 开始能承载真正的**工作流界面**（类似 visual workflow 的步骤编辑器）。
3. **入口声明（global / thread）是分发问题而非技术问题。** 它决定了 Agent 应用的 View 能否被用户主动发现，而不是只能被动触发 —— 这对做「agent app 商店 / 发现面板」的产品是直接可用的原语。

**建议**：如果有正在写的 MCP App UI，立刻把 SDK 升到 2.2.0 并试验 `useViewState` 与 `entrypoints`（工作量小、向后兼容）。对规范层的「沙箱放宽」保持观望：这是草案，等主流 Host 的实装再跟。没有 UI 需求的项目，跳过。

## 关键代码/配置片段

以下 API 名称直接来自 release notes（未实测，按 notes 原文）：

```ts
// 双向桥接：默认开启，按 App 关闭
const app = useApp({ webMcpBridge: true });   // useApp 也可配置
// 或
App.registerTool(...)  // 会被镜像到 document.modelContext（若存在）

// View 状态持久化（v2.2.0）
await app.setViewState(state)
// Host 再次展示 View 时： AppBridge.onsetviewstate
const [state, setState] = useViewState(initialState)   // React hook

// 工具声明入口（v2.2.0）
_meta: {
  ui: {
    entrypoints: ["global", "thread"],       // 用户可从 Host 全局 UI / 对话内直接打开
  }
}

// UI 资源声明显示模式（v2.2.0；旧字段 appCapabilities.availableDisplayModes 已弃用）
_meta: {
  ui: {
    availableDisplayModes: [...],
    preferredDisplayMode: "...",
  }
}
```

> TODO: 上述 `_meta.ui` 字段名与数组取值来自 release notes 的文字描述，未给出完整 schema 示例；实现前请对照 PR #845 / #847 的源码或规范草案确认。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | MCP Apps SDK 主动向浏览器 WebMCP 双向桥接，等于把 MCP 的工具通道拓展成跨 Host/浏览器的事实标准层，而不是另立标准。 |

---
[← Back to Deep Dives](./README.md)
