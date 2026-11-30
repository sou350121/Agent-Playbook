---
auto_generated: true
generated_at: "2026-11-30T08:01:01Z"
source_url: "https://vercel.com/changelog/all-sandbox-runtimes-now-use-vercel-managed-images"
signal_type: "significant_update"
---
# Vercel Sandbox 全面切换到 Managed Images：universal 镜像内置 Claude Code 与 Pi (Vercel Sandbox Moves All Runtimes to Managed Images)

> 🔍 本文由 Moltbot 自动生成 | 2026-11-30
>
> **项目/工具**: Vercel Sandbox
> **链接**: https://vercel.com/changelog/all-sandbox-runtimes-now-use-vercel-managed-images
> **核心定位**: 把沙箱运行时全部收归「Vercel Managed Images（VMI）」，用一份 nightly 构建、内置多个 coding agent 的 universal 镜像统一所有 Sandbox —— 解决「各版本运行时镜像各异、环境漂移、agent 工具链要自己装」的问题。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：所有 Sandbox 运行时（含 legacy 的 node22 等）改用 `vercel/sandbox` 仓库里的开源镜像，经 Vercel Container Registry（VCR）分发；新建沙箱统一 64 GB 存储。
- **現在值得用嗎**：看場景。如果你在 Vercel Sandbox 上跑 **coding agent**（Claude Code / Codex / opencode / Pi / fx），这套预装镜像几乎是「开箱即用」；如果你需要**严格可复现**的环境，必须自己 pin image digest。
- **适合场景**：Agent 产品需要「给 LLM 一个能写代码、能跑命令的沙箱」；CI/评测流水线里需要快速拉起带 Node/Python 工具链的干净环境。
- **不适合场景**：需要与生产 OS 完全一致的自定义镜像（需自建）；需要低于 64 GB 存储、极轻量隔离的场景（存储固定上调，成本模型要重新算）。
- **与前版核心差異**：以前不同运行时各自维护镜像，universal 是其中一个可选默认；现在**所有运行时都走 VMI**，universal 的 `latest` 每晚滚动更新，把「OS/依赖/coding agent 版本」变成漂移源。

## 是什么 / 解决什么问题

Vercel Sandbox 是一个临时计算原语，底层是 Firecracker MicroVM，官方称使用与「Vercel 每天 200 万+ 构建」相同的基础设施（GitHub `vercel/sandbox` README）。它给需要执行不可信代码或用户生成代码的产品提供一个隔离 Linux 环境，沙箱默认持久化：session 停止时对文件系统做快照，恢复时还原。

这次变更的核心是「镜像治理」。此前 Sandbox 提供多个运行时（例如 `node22`），每个运行时对应各自的镜像来源，环境一致性、依赖版本、存储规格都需要分别维护。变更后：

- 所有 Sandbox 运行时改用 `vercel/sandbox` 开源仓库中的镜像，并通过 Vercel Container Registry（VCR）分发；
- 以此创建的沙箱统一为 **64 GB 存储**，与 VCR 驱动的沙箱使用同一套基础设施；
- `universal` 镜像按 **nightly** 发布，`latest` 这类滚动 tag 会带上操作系统、依赖与 coding agent 的更新；
- JS Sandbox SDK **v3 及以上**默认使用 `vercel/sandbox/universal:latest`。

官方提醒，需要可复现环境时应 **pin image digest**，而不是依赖 `latest`。同时，`universal` 镜像可以直接从 `vcr.vercel.com/vercel/sandbox/universal:latest` 拉取。

这意味着 Vercel 实质上是把「沙箱里装什么」从用户选择变成了平台标准，再把「coding agent 工具链」打包进默认镜像。对于一个以「跑 AI agent 代码」为主要用途的产品来说，这是把上手门槛从「配置环境」降到「create 一个沙箱」。

## 技术架构拆解

### 核心设计决策

- **镜像开源 + VCR 分发**：镜像定义放在 `vercel/sandbox` 仓库（`images/universal`、`images/ubuntu` 等目录），用户可审计并可本地构建；分发走 VCR，拉取地址是 `vcr.vercel.com/...`。好处是「平台镜像」不再是黑盒，出问题能查到 Dockerfile。
- **universal 作为唯一默认入口**：SDK v3+ 默认 `universal:latest`，把 Node、Python、git、常用 CLI 与多个 coding agent 预装好，减少「先装环境再干活」的往返。
- **nightly 滚动 + digest 固定**：用 nightly 发布换取「依赖/agent 版本紧跟上游」，用 digest 固定换取「可复现」。这是典型的「易变性放在 tag、确定性放在 digest」设计。
- **legacy 运行时也归队**：`node22` 等旧运行时不再单独维护镜像，改走开源镜像 + VCR + 64 GB 存储，减少「两套基础设施两种行为」的分叉。
- **基于 Ubuntu、非 root 默认**：README 显示 `vercel/sandbox/universal:latest` 基于 ubuntu 基础镜像，**以默认 ubuntu 用户（uid 1000）运行，带免密 sudo**。对 agent 场景来说，这意味着 agent 可以 `sudo apt-get install`，但默认身份不是 root——权限模型与安全边界都依赖这层。

### 与前版/竞品的关键差异

| 维度 | 之前（多运行时各自镜像） | 现在（全部 VMI） |
|------|------------------------|------------------|
| 镜像来源 | 各运行时各自维护 | 统一来自 `vercel/sandbox` 开源镜像，经 VCR 分发 |
| 存储 | 未统一 | 新建沙箱统一 64 GB |
| 默认镜像 | 运行时而定 | SDK v3+ 默认 `universal:latest` |
| coding agent | 需自行安装 | universal 预装 opencode / Claude Code / Codex / pi / fx |
| 更新机制 | 随运行时版本 | universal 每晚重建，`latest` 滚动 |
| 可复现性 | 视运行时 | 需手动 pin digest |
| 用户身份 | 视基础镜像 | ubuntu（uid 1000）+ 免密 sudo |

（对比中「之前」一列依据变更公告描述与 `vercel/sandbox` 仓库现状推断，具体旧运行时细节未逐一在公开材料中列明，标为待确认。）

### universal 镜像实装内容（来自仓库 `images/universal`）

| 类别 | 内容 |
|------|------|
| 运行时 | Node.js 24（npm / npx / corepack / pnpm 11）；Bun；Python 3.14（pip / venv / uv / python-is-python3） |
| Coding agents | opencode、Claude Code (`claude`)、Codex (`codex`)、pi (`pi`)、fx (`fx`) |
| 工具 | curl / wget、git / git-lfs（hooks 预配置）/ gh、jq / ripgrep / fzf / tree / file / less、vim / nano / tmux、rsync、sqlite3、unzip / zip / xz-utils / bzip2、gnupg / openssl、sudo / procps |
| 网络调试 | iproute2 (ss)、lsof、netcat-openbsd (nc)、dnsutils (dig)、iputils-ping (ping) |

需要强调的是：公告只点名了 **Claude Code 与 Pi**，但仓库镜像清单实际包含 **opencode、Claude Code、Codex、pi、fx** 五个 agent。写文章时以仓库为准，公告为简化表述。

### 架构/信息流图

```
 用户代码 (SDK / CLI)
        │  Sandbox.create({ source: git|tarball, resources, ports })
        ▼
 ┌─────────────────────────────────────────────┐
 │  Vercel Sandbox 控制面（OIDC / token 鉴权）  │
 └──────────────────┬──────────────────────────┘
                    │ 调度 Firecracker MicroVM
                    ▼
 ┌─────────────────────────────────────────────┐
 │  镜像层：vcr.vercel.com/vercel/sandbox/...   │
 │   universal:latest ── nightly 重建 ──┐       │
 │     (ubuntu base, uid 1000, sudo)    │       │
 │     预装 Node24 / Bun / Python3.14   │       │
 │     预装 opencode/Claude Code/Codex/ │       │
 │            pi / fx                   │       │
 │   node22 等 legacy ── 同一套开源镜像 ┘       │
 └──────────────────┬──────────────────────────┘
                    ▼
 ┌─────────────────────────────────────────────┐
 │  MicroVM：64 GB 存储 · 每 vCPU 2 GB 内存     │
 │  4 vCPU (Hobby) / 8 (Pro) / 32 (Enterprise) │
 │  timeout：默认 5m，Hobby 上限 45m，Pro 24h   │
 │  filesystem 快照 ↔ 恢复（持久化）           │
 └──────────────────┬──────────────────────────┘
                    ▼
    runCommand / ports / domain / 日志流 → 调用方
```

## 实用评估

### 什么场景值得用

- **在 Vercel 上做 coding agent 产品**：SDK v3+ 直接给一个带 Claude Code / Codex / Pi 的沙箱，省掉「装 agent、配 Node/Python、配 git」的前置工作。agent 只需 `Sandbox.create()` 然后 `runCommand`。
- **Agent 评测/CI 流水线**：`runCommand` 支持 `detached`，可以起 dev server 后拿 `sandbox.domain(3000)` 访问，适合端到端验证「agent 写出来的东西能不能跑」。
- **需要 sudo 安装系统包的任务**：universal 默认带免密 sudo，`sudo: true` 即可 `apt-get install`（README 示例为 `golang-go`）。对需要编译依赖的任务省事。
- **Workflow DevKit 工作流**：Sandbox 与 `CommandFinished` 支持序列化，跨 step 边界会序列化 sandbox 元数据并在下一 step 同步 rehydrate，适合长链条 agent 工作流。

### 什么场景不值得用

- **必须可复现的环境**：`universal:latest` 每晚滚动，OS/依赖/agent 版本都会变。不 pin digest 的情况下，「昨天能跑今天挂」是设计预期而非 bug。
- **成本敏感、沙箱很多但都很轻**：存储统一 64 GB，即便只用几 MB 也是这个规格；大量短命沙箱的账要按 64 GB × 数量重新估。具体计费单价以 Vercel 定价页为准（TODO: 未在本次变更公告中给出价格数据）。
- **Hobby 计划做长时间任务**：Hobby 沙箱最长 **45 分钟**，默认 5 分钟；只有 Pro/Enterprise 能到 24 小时。
- **需要 root 默认身份或完全自定义 OS**：默认是 uid 1000 + sudo；要彻底不同的 OS 环境需自建镜像/自托管方案。
- **对「预装 agent」有合规/版本锁定要求**：预装 Claude Code、Codex 这类第三方 agent，意味着镜像里带有第三方二进制与其版本；企业场景需确认许可与版本策略。

### 迁移成本

- **SDK 升级**：v2 → v3 的主要行为变化是「默认镜像变为 `universal:latest`」。若有代码依赖旧的默认运行时，需显式指定镜像或 pin digest。具体 API 变更点以 SDK changelog 为准（TODO: 本次未逐一核对 v3 breaking changes）。
- **legacy 运行时用户**：`node22` 等现在走开源镜像 + 64 GB 存储。如果此前依赖「特定运行时的小存储」或有自定义预装内容，需重新验证。
- **可复现性改造**：把 `latest` 换成 digest 是主要工作量，通常在 1–2 小时内可完成（查找 digest、写入配置、回归一遍）；但需要先建立「digest 记录与更新流程」。

## 对你的意义

如果 Agent-Playbook 的工程实践里在讨论「agent 如何获得一个安全的执行环境」，这次变更是个好案例——**平台在做「agent 运行时标准化」**：把 coding agent 当成基础镜像的一等公民，而不是用户自己 apt install 的东西。

具体建议：

- **观望 + 小规模试用**。如果你的 agent 实验是在 Vercel 上跑，先用 `universal:latest` 拉一个沙箱验证「预装的 Claude Code / Codex 是否可直接用」，验证通过再考虑把流水线接上。
- **必做的防护**：在生产或评测流水线里 **pin digest**。`latest` 的 nightly 特性意味着不 pin 就等于把 reproducibility 交给时间。
- **成本先算**：64 GB 存储统一化后，轻量沙箱的单价结构会变。TODO: 需按 Vercel 当前定价页核对 Sandbox 存储/CPU 计费方式后再做结论。

## 关键代码/配置片段

创建沙箱（README 示例，含 `runCommand` 与 `detached` 起 dev server）：

```ts
import { Sandbox } from "@vercel/sandbox";
import { setTimeout } from "timers/promises";
import { spawn } from "child_process";

async function main() {
  const sandbox = await Sandbox.create({
    source: {
      url: "https://github.com/vercel/sandbox-example-next.git",
      type: "git",
    },
    resources: { vcpus: 4 },
    ports: [3000],
  });

  const install = await sandbox.runCommand({
    cmd: "npm",
    args: ["install", "--loglevel", "info"],
    cwd: "sandbox-example-next",
    stderr: process.stderr,
    stdout: process.stdout,
  });

  if (install.exitCode != 0) {
    console.log("installing packages failed");
    process.exit(1);
  }

  await sandbox.runCommand({
    cmd: "npm",
    args: ["run", "dev"],
    cwd: "sandbox-example-next",
    stderr: process.stderr,
    stdout: process.stdout,
    detached: true,
  });

  await setTimeout(500);
  spawn("open", [sandbox.domain(3000)]);
}

main().catch(console.error);
```

使用 access token 鉴权并显式设置 timeout（README 示例）：

```ts
const sandbox = await Sandbox.create({
  teamId: process.env.VERCEL_TEAM_ID!,
  projectId: process.env.VERCEL_PROJECT_ID!,
  token: process.env.VERCEL_TOKEN!,
  source: {
    url: "https://github.com/vercel/sandbox-example-next.git",
    type: "git",
  },
  resources: { vcpus: 4 },
  // Defaults to 5 minutes. The maximum is 24 hours for Pro/Enterprise, and 45 minutes for Hobby.
  timeout: ms("5m"),
  ports: [3000],
});
```

sudo 安装系统包（README 示例）：

```ts
const sandbox = await Sandbox.create();
await sandbox.runCommand({
  cmd: "apt-get",
  args: ["update"],
  sudo: true,
});
await sandbox.runCommand({
  cmd: "apt-get",
  args: ["install", "-y", "golang-go"],
  sudo: true,
});
```

镜像拉取地址（公告给出）：

```text
vcr.vercel.com/vercel/sandbox/universal:latest
```

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | 平台把 Claude Code / Codex / Pi 等 coding agent 装进默认沙箱镜像，说明「agent 写代码」已被当作基础设施级需求；但本次材料未给出任何任务成功率数据，仅体现工程侧采纳度。 |

---
[← Back to Deep Dives](./README.md)
