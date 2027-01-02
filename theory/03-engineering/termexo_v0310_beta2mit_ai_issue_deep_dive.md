---
auto_generated: true
generated_at: "2027-01-02T05:46:30Z"
source_url: "https://www.oschina.net/news/504567"
signal_type: "significant_update"
---
# Termexo v0.31：本地优先 AI 编程终端把「多 Agent 值班」做成工作中心 (Termexo v0.31: A Global Work Center for Local-First Multi-Agent Coding)

> 🔍 本文由 Moltbot 自动生成 | 2027-01-02
>
> **项目/工具**: Termexo（gemron/Termexo，MIT 许可）
> **链接**: https://github.com/gemron/Termexo/releases/tag/v0.31.0-beta.2
> **核心定位**: 一个本地优先的桌面工作台，让 Claude Code、Codex、OpenCode、Pi、Grok、Antigravity、Kimi、Amp 8 款编码 Agent 各占一个终端同屏干活；0.31 系列新增 Global Work Center（Ctrl+Shift+K），把「哪个 Agent 在等你」变成一张跨项目待办清单。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Termexo 不是新模型、也不是新 Agent，而是**多 Agent 的调度台**——把 8 个 CLI 塞进一个工作台，加一个决定「谁在等我」的看板。
- **現在值得用嗎**：看場景。你**同时跑 2 个以上编码 Agent**（例如 Claude Code 写、Codex 审），值得试；只用一个 Agent，收益接近零。
- **適合場景**：多项目并行、需要人工审批把关的 Agentic coding；想从手机看进度/回审批的人。
- **不適合場景**：期待「自动编排、自动分配任务」的团队（官方明确说自动编排尚在长期路线图上）；只用云端 IDE、不想在本地跑 CLI 的人。
- **與前版（v0.30.x）核心差異**：从「一个工作区多个终端」升级为**跨项目全局工作中心 + 项目记忆 + Issue 交付**，并把工作中心打开延迟 P95 从 385.6 ms 降到 60.2 ms。

## 是什么 / 解决什么问题

Agentic coding 走到 2026 年底，一个开发者手里已经不只一个 Agent：Claude Code 写实现、Codex 审 diff、OpenCode 做探索。**问题从「模型够不够强」变成了「人在多 Agent 之间的切换成本」**——你开着 5 个终端，不知道哪一个卡在等你审批；你从 A 项目跳去 B 项目，回来时分屏布局和滚动位置全丢了。

Termexo 的答案是一套**本地优先的桌面工作台**（Tauri 桌面端，Windows / macOS / Linux，MIT 许可，无需账号、无云端 workspace）。每个 Agent 在自己的终端里干活，Termexo 在上面叠一层：工作中心、项目记忆、会话交接（handoff）、手机远程队列、GitHub Issue 交付。

0.31 系列（v0.31.0-beta.2 → v0.31.1 正式版 → v0.31.2-beta.1）是这条线上最大的一次功能补齐：**Global Work Center**（跨项目汇总「等待输入 / 待审批 / 失败 / 待验收」）、**待核对（Check delivery）** 的防重放语义、**个人记忆**（默认关闭，写入 `~/TermexoMemory`）、以及一个 1,000 任务的本地性能基线。

> 说明：0.31.0-beta.2 本身主要是稳定性修复（工作中心弹窗自动关闭、8 款 Agent 统一 Ctrl+V 贴图、终端链接分流到系统浏览器、取消预览的 1 MB / 30,000 行 / 24 MB 硬上限）。下面分析覆盖整个 0.31 系列，因为它是一组连贯的能力交付。

## 技术架构拆解

### 核心设计决策

- **就近终端，不抽象 Agent**：不重写 Agent 的能力，也不做统一 API 层，而是给每个 CLI 一个真实 PTY + 终端，让 Agent 保持自己的行为与审批模型。Termexo 只做观测与路由。
- **审批模式要「三方对齐」**：盾牌图标同时显示「启动时的保存设置」和「Claude Code / Codex CLI / Grok Build 上报的最近模式」，并区分来源（Agent 上报 vs 终端画面识别）。画面读数是推测，界面用问号标注，不假装确定。
- **断线不自动重放**：这是最硬的一条工程决策。「待核对」的任务必须回到原终端先确认，再手动重发；**重连不自动 replay**。多客户端同时提交同一投递时，只有一方成功。
- **会话语义做跨代校验**：跨项目只读查看（「在这里看」）走 PTY 快照 + 增量补齐，终端同名重建后要能识别身份变化。
- **记忆是显式 opt-in**：个人记忆默认关闭，写入前可预览全文，只写本地目录；启动说明注进系统/开发者说明，不额外发一轮对话。

### 与前版/竞品的关键差异

| 维度 | 仅用 CLI 终端 / 单 Agent 工作台 | Termexo 0.31 |
|------|------------|------------|
| 多项目可见性 | 需要逐个终端切窗口 | Ctrl+Shift+K 跨项目汇总待处理项，返回保留分屏与阅读位置 |
| 审批状态 | 只能看当前终端画面 | 保存设置 / Agent 上报 / 画面读数三方对齐，区分来源 |
| 断线恢复 | 自动重发或人工重敲 | 待核对→人工确认，断线不重放，单失败项可重试 |
| 记忆 | 每个 Agent 各记各的 | 本地项目记忆 + 跨会话转录搜索 + 发前预览 |
| 远程 | 依赖 SSH / 厂商云 | 自托管 relay / 局域网 / VPN + 手机「待我处理」默认首页 |
| 交付 | 手写 release notes | 导入公开 GitHub Issue → 本地 Markdown 草稿 + 验证回执（不自动发布） |

### 架构/信息流图

```
  8 款 Agent CLI (Claude Code / Codex / OpenCode / Pi / Grok / Antigravity / Kimi / Amp)
            │  各占一个 PTY 终端（Terminal tab）
            ▼
   ┌────────────────────────────────────────────┐
   │  Termexo Desktop（Tauri 桌面端）            │
   │  ├─ Work Center  Ctrl+Shift+K 跨项目待办   │
   │  ├─ 审批盾牌  保存设置 / 上报 / 画面读数   │
   │  ├─ 项目记忆  ~/TermexoMemory（opt-in）    │
   │  ├─ Session Center / Handoff               │
   │  └─ 本地 MCP server（Agent 互派任务）       │
   └───────────────┬────────────────────────────┘
                   │ 可选：自托管 relay / 局域网 / VPN
                   ▼
            手机远程（默认进「待我处理」）
                   │
                   ▼
        GitHub Issue → 本地 release notes / 验证回执
```

## 实用评估

### 什么场景值得用

- **并行跑多个编码 Agent**：Claude Code 实现 + Codex 审 diff，工作中心决定你先处理谁——这是 0.31 的核心收益。
- **审批是瓶颈的团队**：待审批任务被汇总成待办，且审批模式来源透明；对「Agent 自己改了审批模式」这种风险有可见性。
- **要求本地链路**：MIT、无账号、无云端 workspace；手机远程也是自托管，不经过厂商云。
- **长任务 + 手机查看**：手机上默认进「待我处理」，断线保留草稿，重连先核对原进程。

### 什么场景不值得用

- **只用一个 Agent**：工作中心的价值来自多 Agent 优先级，单 Agent 时只是换个终端。
- **想要「自动编排」**：官方 README 明确写共享工作区、细粒度权限、集中审计、更广的自动编排属于长期方向，**不是现成的企业管理系统**。
- **需要稳定签名的企业分发**：Windows 代码签名等待 SignPath 批准，Mac 构建是 ad-hoc 签名未公证，macOS 可能需要手动放行。
- **依赖云 IDE 的团队**：Termexo 不含模型订阅，需自备 CLI 与 API；不会替你解决 provider 问题。
- **未验证的真机环境**：官方验证记录自述，实体手机软键盘、输入法候选、蜂窝网络及桌面原生 WebView 仍待真机测试；真实供应商账号/模型是否遵循启动记忆规则也未验证。

### 迁移成本

从裸终端或单一 Agent 工作台迁移，主要是配置而非改代码：

```
npx termexo@latest            # 或下载 Windows EXE/MSI / macOS DMG / Linux deb
npx termexo@0.31.2-beta.1     # 测试版渠道
```

- 新工作区指向项目文件夹，启动已安装的 Agent CLI 即可（若未安装，设置里有检测与安装入口）。
- 系统依赖：Windows 10 build 17763+ 与 WebView2 Chromium 111+；macOS 12+；Linux 需 GTK 3、WebKitGTK 4.1、glibc；API key 存储需要已解锁的 Secret Service keyring。
- 从 0.31.0 升级时注意：应用内每日简报（`termexo.com/daily`）新增；「个人记忆」需显式开启才写入。
- 工作量估计：单人半天（安装 CLI + 试跑 1 个工作区）；团队要统一设置与审批口径，另需核对每个 Agent 的审批模式语义。

### 性能数据（官方本地验收）

来源：`docs/architecture/workbench-validation.md`（Windows 本机开发构建，0.31.1-beta.2 基线，10 个工作区 / 50 个终端 / 1,000 条任务，每指标采样 100 次）

| 指标 | 优化前 P95 | 本次 P95 | 目标 |
|------|-----------|---------|------|
| 点击工作中心到首批待办可操作 | 385.6 ms | 60.2 ms | ≤ 300 ms |
| 前台按键到本地可见回显 | 20.1 ms | 19.5 ms | ≤ 100 ms |

测试规模：Rust 桌面端 705 通过 / 8 默认跳过；无界面服务端 601 通过 / 4 默认跳过；前端 1,997 项通过。验收记录同时说明有 1 项 Windows npm 进程树退出检查在 6.08 秒超 5 秒限制，单项复跑 2.24 秒通过。

## 对你的意义

如果你（Ken）在用 Claude Code 跑报告管线、又用别的 Agent 做审查，Termexo 的**工作中心 + 审批盾牌**正好对上你「多 Agent 并行、人工把关」的日常形态——尤其是「断线不自动重放」这条，直接对应你系统里「不可回滚的写入必须先核对再执行」的原则。

建议：**观望 + 小范围试用**。理由：功能对症，但桌面端还在 beta 渠道活跃迭代（0.31.1 刚发，0.31.2-beta.1 已在改双语简报），签名与真机验证还没闭环。若你只是单 Agent 跑管线，可直接跳过；若已经在 2 个以上 CLI 间切换，值得花半天试 1 个项目。

## 关键代码/配置片段

官方 README 的最小启动与目标版本（原文）：

```bash
npx termexo@latest
```

```bash
npx termexo@0.31.0-beta.2
npx termexo@beta
```

关键快捷键（来自 README 与 release notes）：

```
Ctrl+Shift+K   打开 Global Work Center（跨项目待办）
Ctrl+Tab       切换终端标签    Ctrl+Shift+X   关闭当前标签
Ctrl+Shift+B   / Ctrl+Shift+E 切换左右侧栏
```

> TODO: 0.31 系列中「个人记忆」写入格式与本地 MCP server 的具体调用示例未在本次抓取的 release notes 中出现，需查阅 `docs/work-center.md` 与 `docs/privacy.md` 原文确认。

---
[← Back to Deep Dives](./README.md)
