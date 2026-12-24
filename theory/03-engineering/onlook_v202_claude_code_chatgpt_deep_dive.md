---
auto_generated: true
generated_at: "2026-12-24T03:32:09Z"
source_url: "https://github.com/onlook-dev/onlook/releases"
signal_type: "significant_update"
---
# Onlook 桌面版 2.0：本地 MCP 服务器让外部编码 Agent 直接操作画布 (Onlook 2.0 Desktop: A Local MCP Server Lets Claude Code / Codex Drive the Canvas)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-24
>
> **项目/工具**: Onlook（`onlook-dev/onlook`，Apache-2.0，Y Combinator 背书）
> **链接**: https://github.com/onlook-dev/onlook/releases/tag/v2.0.2
> **核心定位**: 一个"给设计师用的开发者工具"——本地优先的 Electron 桌面应用，把你已有的 Claude Code / ChatGPT(Codex) 订阅直接接进无限画布，一边在真实 Git 仓库上改代码，一边让 agent 通过**本地 MCP 服务器**读写画布上的 Frame。这次 2.0 桌面版（v2.0.2，2026-11-19 发布）真正值得聊的不是 UI，而是它把「自己」变成了一个 MCP server。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: Onlook 2.0 是装在 Mac/Windows 上的本地 Electron 编辑器，打开你本机的真实仓库、跑你自己的 dev server，把运行中的应用渲染到画布上；自带一个本地 MCP 服务器（`127.0.0.1:47820`），外部 Claude Code / Codex 可以列表/新建/打开 Project、读写项目文件、增删移动和截图 Frame。
- **現在值得用嗎**: 看场景。如果你的痛点是「AI 生成的 UI 不在我的真仓库里，设计师改的只是 mockup」，值得立刻试；如果只是要一个 chat-to-UI 生成器，或者项目不是能本地 `dev` 起来的 Web 前端，不必折腾。
- **適合場景**: 设计师在真实代码库上做视觉迭代；同一页面多 Frame 并排比方案；已有 Claude Code / Codex 订阅、不想再买一个 AI 工具；需要把 HTML/PNG/PDF 导出给非工程同事。
- **不適合場景**: 需要 Figma 级多人实时协作；纯后端/非 Web 项目；Linux 桌面（官方尚无 Linux 构建，只有 waitlist）；不想把源码/消费级订阅交给第三方桌面应用。
- **與 v1 核心差異**: v1 是浏览器里的 Next.js + Tailwind 在线编辑器；2.0 是本地 Electron 应用 + 无限画布 + 「运行 agent 的那一层」，源码构建不需要 Onlook 账号、云密钥或 `.env`。

## 是什么 / 解决什么问题

「AI 生成 UI」这条赛道长期存在一个连续被抱怨的缝隙：**AI 吐出来的东西是另起一份的**——它不在你真实的仓库里，你的字体、资产、组件、路由结构全丢了，最后还是要工程师把它搬回产品里。Onlook 的定位就卡这条缝：README 的原话是「what you design is your actual product, not a mockup that someone has to rebuild later」。

v2.0.2 的 release notes 把这次发布概括得极其直白——它发布的是三件东西的组合：

1. **Electron 桌面应用**——不再是浏览器标签；
2. **画布（Canvas）**——实时应用、多设备 Frame 并排、无限延展；
3. **运行 agent 的那一层**——「the layer that runs Claude Code or ChatGPT on your Mac」。

README 把态度写得很清楚：「We don't ship our own model. Connect the Claude Code or ChatGPT/Codex account you already have.」这是与多数 AI 设计工具相反的方向选择——别人把模型当护城河，Onlook 把模型当可替换的外部依赖，自己做**上下文与操作面**。

但 2.0.2 之后这一年里，仓库里真正成长的增量在别处：**Onlook 变成了一个 MCP 服务器**（`apps/studio/src/main/mcp/`）。这才是我今天想拆的部分。

## 技术架构拆解

### 核心设计决策

**1. Onlook 不自带模型，只做 Harness 适配层。**
仓库里定义了两个 Harness（GLOSSARY.md 原文）：「Claude, through the Agent SDK, or Codex, through Codex's app-server」。`apps/studio/package.json` 里唯一的运行时依赖就是 `@anthropic-ai/claude-agent-sdk`、`@modelcontextprotocol/sdk`、`node-pty`、`electron-updater`——连模型 SDK 都是薄的。用户自己的订阅承担算力成本，Onlook 只做编排。

**2. 外部 Agent 通道 = 本地 MCP server，回环 + token。**
`mcp/README.md` 用的词是「While Onlook is open, it runs an MCP server that a coding agent on the same Mac can use to work on Onlook's canvas」。能力清单写得很细：

- 列出 Onlook 的 Projects，打开一个、或打开 agent 自己所在的那份文件夹（in-place，不改动原文件夹）
- 从第一页新建一个 Project，重命名
- 读写任何 Project 的文件（`.git` 除外；`node_modules` 默认不递归）
- 增删移动 Frame、读 Frame 内容、对 Frame 截图（`capture_frame` / `read_frame`）
- 本地 agent 还能 `save_project_setup` / `run_project_setup` / `server_running`——和 Onlook Agent 自己的工具同一套

**3. 安全边界做得很「较真」。**

| 机制 | 仓库原文/代码里的做法 |
|------|----------------------|
| 监听地址 | `127.0.0.1:47820`（打包版）；带 `Origin` 头的请求一律 403 |
| 鉴权 | 本机 OAuth + PKCE，仅回环 redirect；token 存 `mcp-sign-ins.json`，**只存 sha256**，access token 1h / refresh 30d |
| 授权粒度 | 每个 app 单独一次 Approve/Deny 弹窗，系统按可执行文件名认进程（`claude` / `codex` / `antigravity`…） |
| 项目限制 | `MAX_PROJECT_TABS = 9`，到上限时不报错、让 agent 去问用户关哪个 tab |
| 文件范围 | 拒绝读 Project 之外的任何文件；拒绝 `.git`、拒绝符号链接逃逸；`create_image` 只读 Project 内文件 |
| Hosted Agent | 走 cloud-mcp flag 的 relay，能力被削到只有「blank Project」，且拿不到 run 工具 |

**4. 所有「危险动作」都要人点头，但有一种例外被明确写进文档。**
`mcp/README.md` 说：本机外部 agent 保存/启动/重启 Project setup **没有 Onlook 弹窗**，理由是「person started that agent on their own Mac, where it can run the same commands itself. This is the owner's decision; revisit it if a concrete risk appears」。——这是整个仓库最诚实的一句话：它承认这是人质而非技术边界。

### 与前版/竞品的关键差异

| 维度 | v1（浏览器版） | v2.0.2 桌面版 |
|------|--------------|--------------|
| 运行形态 | 浏览器标签页，在线编辑 | Electron 43 桌面应用，本地优先 |
| 项目范围 | Next.js + Tailwind | 任何本地 dev server 能跑的 Web 框架 |
| 模型来源 | Onlook 云端 | 用户自带的 Claude Code / Codex 订阅 |
| 外部 agent 接入 | 无 | 本地 MCP server + OAuth PKCE |
| 账号/凭据 | 需要 | 源码构建「no account, no cloud keys, no `.env`」 |
| 构建与打包 | 网页 | `bun run build:dmg`（Mac，双架构）/ `build:windows` |
| 数据归属 | 云 | `~/Library/Application Support/Onlook Studio`，退出即本地 |

### 架构/信息流图

```
  ┌──────────────┐    OAuth+PKCE(token=sha256)   ┌───────────────────────────┐
  │ Claude Code  │ ⇄ 127.0.0.1:47820/mcp (HTTP)  │   Onlook (Electron main)  │
  │  / Codex CLI │                                │  ┌──────────────────────┐ │
  └──────────────┘                                │  │  mcp/tools.ts        │ │
                                                  │  │  open_project        │ │
  ┌──────────────┐    Project Chat (in-app)      │  │  create_frame        │ │
  │  Project Chat│ ⇄ Harness (Claude SDK /       │  │  read_frame/capture  │ │
  │   (Onlook    │    Codex app-server)          │  │  write_project_file  │ │
  │   Agent)     │                                │  └──────────┬───────────┘ │
  └──────────────┘                                └─────────────┼─────────────┘
                                                                ▼
                                                       ┌──────────────────┐
                                                       │  Canvas (browser  │
                                                       │  node = Frame,    │
                                                       │  webview)         │
                                                       └────────┬─────────┘
                                                                ▼
                                                你的 dev server（localhost，自己的端口）
                                                                ▼
                                                你的真实 Git 仓库（worktree 副本）
```

**Frame = `webview`，不是 iframe**——这点 GLOSSARY.md 专门标了，因为 iframe 拿不到真实渲染与真实网络。Frame 显示的是**真正在跑的 dev server**，所以「所见」= 改完 dev server 热重载之后的「所得」。

## 实用评估

### 什么场景值得用

- **设计师在真实仓库上改视觉**：不是给一个空白项目，而是打开你现有的产品仓库、跑你自己的 `npm run dev`，画布上看到的就是线上路由。
- **同一页面并排比方案**：无限画布上放 Mobile/Tablet/Desktop 三个 Frame，agent 可以「帮你把画布摆好（variations, states, flows）」——README 原话。
- **已经在付 Claude Code / Codex 的月费**：不需要为「AI 设计工具」再买一份。这是它最硬的商业理由。
- **想用外部 agent 来批量操作画布**：比如「把这个页面的三个变体都截图，按流程排到画布右侧」——这就是 MCP server 的 `create_frame` / `capture_frame` / `move_frame` 组合。

### 什么场景不值得用（以及踩坑点）

- **需要 Figma 级多人协作**：GLOSSARY 里明确「Onlook has no URLs, so it has no routes」——没有协作 URL，没有评论、版本分支的概念。
- **Windows 之外的 Linux 桌面**：README 写「No Linux artifact is published and we're still gauging demand」，只有 waitlist。CI 里有 Windows 的 native job，Linux 没有。
- **不想把订阅和源码交给桌面应用**：MCP server 绑定在 `127.0.0.1`，但 OAuth 授权是「一次授权、长期可用」，任何能读到客户端配置的本机进程都可能用掉 token。仓库自己提醒：「a client's config may not be [mode 600]，so set it to mode 600」。
- **用量成本**：Onlook 不自带模型，但 Agent 的每一轮都要走用户的 Claude/ChatGPT 额度；再加上它给 agent 的上下文包括项目文件与 Frame 截图，**token 消耗会明显高于纯聊天场景**——据仓库 2026-12-23 最后一条 commit（ONL-3796）就是在测「main's event-loop cost during agent turns」，侧面说明 agent 会话本身就是重负载。
- **安全边缘**：本机外部 agent 保存/启动/重启 setup 是**无弹窗**的，文档原话把它定义为 owner's decision。这是「你以信任换便利」，别在共享机器上用。

### 迁移成本

- 从 v1（浏览器版）迁移：v1 在 [`v1` branch](https://github.com/onlook-dev/onlook/tree/v1)，桌面版是**另一个产品**，没有项目迁移路径；v1 的项目需要重新在桌面版「打开你的仓库」。
- 从 Figma/v0 迁移：需要你有一个可以本地 `dev` 起来的仓库。若你只有设计稿，等于没有起点。
- 源码构建的最小队列（SOURCE_BUILD.md）：`xcode-select --install` → `git clone` → `bun install --frozen-lockfile --cpu='*'` → `bun run build` → `bun dev`。**需要 Node 24 与 Bun 1.4.2**，`release/` 预留约 **2.3 GB**。Electron 首次安装 + 原生依赖重建「several minutes」。

## 对你的意义

Ken 这边，两条线里最相关的是**线 2（AI 应用 + Agent UI）**，其次它给「Agent 作为 IDE 插件」这个范式提供了一个可抄的边界设计样本。

具体建议：**观望 + 抄架构，不急于装。**

1. **立刻可抄的一招**：把「本机能读我项目文件的 agent」当成一个显式的**权限主体**，而不是把它混在「我的工具」里。Onlook 用 OAuth+PKCE 把 `claude`/`codex` 认成一个个独立客户端、按 app 授予 token、token 只存哈希——这套设计比「本机 = 可信」的安全模型高一个档。
2. **如果你的 RAG/Deep Dive 管线要做「对 agent 暴露的状态」，可以学它的「state 名 加 路径名 加 视图名」三元组**：`open_folder/open_project/list_projects` 的回答都带 `where`（哪个 Project 的文件在哪个路径）——让 agent 永不猜路径。
3. **「无弹窗例外」的写法值得存进笔记**：当你的 Agent 要有一项「很危险但为了体验必须省掉确认」的操作时，学它的写法——**在文档里白纸黑字写下「这是 owner's decision，出现具体风险时再回来」**。这比偷偷做掉诚实得多。

不建议跳过：这是今年看到「Agent + 设计工具」融合里分工最清晰的一个（模型可换、上下文自持、画布是真实的 dev server 而不是 iframe）。

## 关键代码/配置片段

接入本地 MCP server 的最小两条（来自 `apps/studio/src/main/mcp/README.md` 原文）：

```sh
claude mcp add --transport http --scope user onlook http://127.0.0.1:47820/mcp
codex mcp add onlook --url http://127.0.0.1:47820/mcp
```

给不支持 OAuth 的客户端（Claude Desktop）用的 stdio bridge：Onlook 会在数据目录写出 `mcp.json` 与 `mcp-bridge.mjs`，把 `stdio` 字段贴进 `claude_desktop_config.json`：

```sh
jq .stdio ~/Library/Application\ Support/Onlook\ Studio/mcp.json
```

源码构建（来自 SOURCE_BUILD.md）：

```sh
git clone https://github.com/onlook-dev/onlook.git
cd onlook
bun install --frozen-lockfile --cpu='*'
bun run build
bun dev
```

> 注：以上命令与路径均为仓库 README 原文（`mcp/README.md` / `SOURCE_BUILD.md`），未改写。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | Onlook 不自己造 agent 协议，而是把「编辑器/画布」本身封装成 MCP server，让外部 Claude Code / Codex 通过同一个 `claude mcp add` 命令接入——这是 MCP 在「工具侧」而非「模型侧」被采用的最新例证。 |
| A-003: 多 Agent 协作框架从实验走向工程实践 | 支持 | 一个 Project 里跑着 Onlook Agent（Project Chat）与外部 agent（Claude Code / Codex）两个主体，共享同一份 Canvas 状态与文件系统，并且文档里明确规定了两者对同一 Project 的调用「take turns」（串行化）。 |

---
[← Back to Deep Dives](./README.md)
