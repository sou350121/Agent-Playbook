---
auto_generated: true
generated_at: "2026-12-22T08:00:45Z"
source_url: "https://vercel.com/changelog/workflow-sdk-now-supports-unlimited-events-per-run"
signal_type: "significant_update"
---
# Vercel Workflow SDK 取消 25,000 事件上限：QuickJS 运行时快照取代全量重放 (Vercel Workflow SDK: Unlimited Events Per Run via QuickJS Snapshots)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-22
>
> **项目/工具**: Vercel Workflow SDK (workflow package 5.2.3+ / 5.9.0+)
> **链接**: https://vercel.com/changelog/workflow-sdk-now-supports-unlimited-events-per-run
> **核心定位**: 把 durable execution 的恢复成本从"随事件日志线性/二次增长"变成"近似恒定"，从而让 agent 长会话、聊天会话、轮询循环这类没有自然终点的 run 不再撞上 25,000 事件天花板。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Workflow SDK 新增可选 QuickJS 运行时，在 run 挂起时对 VM 内存做快照，恢复时只重放快照之后的增量事件，而不是从头重放整份事件日志。
- **現在值得用嗎**：是——前提是你的 run 会长期累积事件（agent 会话、轮询循环），并且跑在 Vercel World 或 Local World 上。
- **適合場景**：多轮 agent 会话、长跑轮询工作流、跨天运行的 workflow。
- **不適合場景**：短生命周期 run（低于 1000 事件阈值，额外快照成本不划算）；workflow 函数里依赖 `Intl.*` / `crypto.subtle.*` / `WebAssembly` / `Atomics` 的代码。
- **與前版核心差異**：默认 `node:vm` 每次 resume 都从顶上重放全量事件日志，累计工作量按事件数二次增长；QuickJS 每次恢复只重放快照之后的增量。

## 是什么 / 解决什么问题

Durable execution 引擎的核心机制是「事件日志 + 重放」：每次 workflow 恢复，引擎会从函数顶部重新执行，并重放事件日志来回到挂起前的位置。对大多数 run 来说这只花几毫秒——但当对象是 agent、聊天会话、或跑好几天的轮询循环时，日志会持续增长，于是每次 resume 越来越慢，最终触发 `MAX_EVENTS_EXCEEDED` 或 `REPLAY_TIMEOUT`。

这正是 durable execution 引擎长期以来给单次 run 的事件数设上限的根本原因：**默认 `node:vm` 运行时下，每次 resume 都要重放完整事件日志，对于「每个事件后都要 resume 一次」的 run，重放历史的累计工作量随事件数二次增长**（来源：Vercel changelog 原文）。

这次更新的解法是引入 QuickJS 运行时：workflow 函数跑在一个编译为 WebAssembly 的 QuickJS VM 里（via `quickjs-wasi`），当 run 处理到 1,000 个事件后，在挂起时保存 VM 内存快照，下次 resume 直接还原快照，只重放快照之后记录的事件。结果是**恢复成本与 run 总长度基本解耦**，并且在启用快照的情况下，Vercel 默认的 25,000 事件/run 上限不再适用（Local World 与 Vercel World 均适用）。

## 技术架构拆解

### 核心设计决策

- **快照而非重放**：QuickJS 运行时在 run 挂起时快照 VM 内存，恢复时还原快照 + 只重放增量事件，而不是从函数顶部重跑全量日志。文档给出的量级对比是：restore 成本与日志长度基本无关（解压 + 还原堆约几十毫秒，加上取快照的 IO），而全量重放随日志增长（几百事件时几十毫秒，几千事件时到秒级）。
- **opt-in 而非默认**：官方明确说明 QuickJS 是可选开启——原因是 workflow 函数里少部分全局对象不可用，且短 run 在 QuickJS 上可能比 `node:vm` 更慢。
- **引擎与快照策略按 run 固化**：引擎和快照策略会被 stamp 进 run 的 `executionContext`，run 一旦开始就锁定，不会因为部署的 `WORKFLOW_VM` 变化而改变；已在进行的 run 不受影响，已失败的 run 不会复活。
- **快照是优化不是真相源**：事件日志仍然是权威来源。快照缺失、损坏、超限（未压缩超过 32 MB 不保存）或不兼容时，自动回退到全量重放。
- **按 run 选引擎**：`runtime: 'quickjs'` 可以传给 `start()`，优先级高于进程级 `WORKFLOW_VM`；child workflow 不继承父 run 的引擎，每次 `start()` 自己选——适合「父 run 收集大量事件需要快照、子 run 很短跑 node:vm 就够」的大扇出场景。
- **进程内快照缓存**：函数实例会把挂起 run 的 VM 堆留在内存（默认每进程上限 64 MB），下次同实例命中时直接从内存还原，连快照存储都不用读；少于 8 个事件的 run 不缓存；每次使用前都会和事件日志比对，不匹配就回退。
- **启动快照（baseline snapshot）**：默认开启，每个函数实例只评估一次 workflow bundle，对结果 VM 快照，之后每次调用直接还原。官方给的数字是 1.3 MB 的 bundle，从约 77 ms 降到约 3 ms 到首次挂起。若 module scope 里用了随机数或读时钟，则自动回退为逐次评估。

### 与前版/竞品的关键差异

| 维度 | 默认 node:vm（之前） | QuickJS 运行时（现在） |
|------|---------------------|----------------------|
| resume 机制 | 从函数顶部重放全量事件日志 | 还原 VM 快照 + 只重放增量事件 |
| resume 成本随日志增长 | 累计工作量二次增长 | 近似恒定 |
| 单 run 事件上限 | 25,000（Vercel 默认） | 启用快照后豁免 |
| 启动开销 | 每次调用重新评估 bundle | 启动快照后约 77ms → 3ms（1.3 MB bundle） |
| 全局对象可用性 | 完整 Node 上下文 | 少部分缺失（见下表） |
| 短 run 表现 | 基准 | 可能更慢 |
| 平台要求 | 需要 `node:vm` | 可在未实现 `node:vm` 的平台运行 |

对比维度信息均来自 Vercel changelog 与 workflow-sdk.dev 的 QuickJS Runtime 文档。

### 架构/信息流图

```
Run 启动 (start())
   │
   ├─ 决定 engine: runtime 参数 > WORKFLOW_VM 环境变量 > 默认 node:vm
   │  （engine + 快照策略 stamp 进 executionContext，run 生命周期内锁死）
   │
   ▼
Workflow 函数执行（QuickJS VM / WebAssembly）
   │
   ├─ 事件数 < 1,000 → 正常执行，挂起时不留快照
   │
   ├─ 事件数 ≥ WORKFLOW_SNAPSHOT_THRESHOLD (默认 1000)
   │      └─ 挂起时：快照 VM 内存（压缩 + 用 run 密钥加密）
   │                存到 World，与事件日志放在一起
   │
   ▼
下次 resume
   │
   ├─ 命中进程内 parked cache（<64MB 预算，≥8 事件）→ 内存还原，零存储读
   ├─ 否则从 World 取快照 → 还原 VM 堆
   │      └─ 快照缺失/损坏/超 32MB/不兼容 → 回退全量重放
   │
   └─ 只重放「快照之后」记录的事件 → 回到上次位置继续执行
```

## 实用评估

### 什么场景值得用

- **多轮 agent 会话**：每个消息触发一次 resume，事件日志只增不减——这正是官方点名的适用对象（"agents and chat sessions that process one message at a time"）。
- **轮询循环 / 长期跨天 workflow**：同样没有自然终点，日志持续累积，全量重放会一路涨到 `REPLAY_TIMEOUT` 或 `MAX_EVENTS_EXCEEDED`。
- **大扇出结构**：父 run 用 QuickJS 快照收藏事件，子 run 用 `runtime: 'node'` 保持 node:vm 的兼容性和速度。
- **需要摆脱 25,000 事件上限**：run 在 QuickJS + 启用快照时，Vercel World 与 Local World 都豁免该上限。开启需要 workflow 5.2.3+；按 run 选引擎需要 5.9.0+。

### 什么场景不值得用

- **短 run**：官方明确说短 run 在 QuickJS 上可能比 node:vm 慢，低于 1,000 事件阈值的 run 本来就不会「付费」用快照，开 QuickJS 只换来兼容性代价。
- **workflow 函数依赖 `Intl.*` / locale 方法**：QuickJS 无 ICU，`Intl.*` 构造函数抛错，`toLocaleString()` 家族在显式传 locale 时抛错（`localeCompare` 同样）。要么移到 step 里，要么别用。
- **依赖 `crypto.subtle.*`**：包括 `digest` 在内的所有 `crypto.subtle` 方法都会抛错并提示移到 step 函数。`crypto.getRandomValues()` / `crypto.randomUUID()` 仍可用且保持确定性。
- **用到 `WebAssembly` 或 `Atomics`**：需放进 step 函数。
- **Local / Postgres World 未做加密 opt-in**：这两个 World 不提供 run 加密密钥，默认不存快照（否则是明文）。需要设置 `WORKFLOW_SNAPSHOT_ALLOW_UNENCRYPTED=1`，且文档特别提醒**快照里包含 handler 的环境变量**，要把快照存储当部署密钥来保护。
- **快照体积过大**：未压缩超过 32 MB 的快照不保存——状态携带大量数据的长 run 依旧会退化成全量重放。

### 迁移成本

- 最小路径：在启动 run 的进程（调用 `start()` 的那个）设 `WORKFLOW_VM=quickjs` 并重新部署，或对单个 run 传 `runtime: 'quickjs'`。代码层面通常不需要改。
- 兼容性排查：搜索 workflow 函数体里的 `Intl.`、`toLocaleString(`、`localeCompare`、`crypto.subtle`、`WebAssembly`、`Atomics`，把命中的调用挪进 step 函数。
- 版本门槛：事件上限豁免要 workflow ≥ 5.2.3；按 run 选引擎要 ≥ 5.9.0。更老版本会在快照方式上一致，但只有同时设了 `WORKFLOW_SNAPSHOT_THRESHOLD` 才记录快照策略。
- 阈值调优（可选）：`WORKFLOW_SNAPSHOT_THRESHOLD` 默认 1000、0 关闭；文档建议几百到上千——「几百事件时快照开始回本」。太低只会给本来重放就很快的 run 增加保存开销。
- 估算：代码修改量取决于 workflow 函数里有多少地方依赖缺失的全局对象；配置改动是一次性的。总体是「配置级迁移」，而非重构。

### 关键限制一览（引用原文事实）

| 限制 | 具体表现 |
|------|---------|
| 快照体积上限 | 未压缩 > 32 MB 不保存 |
| 进程内缓存上限 | 默认 64 MB/进程（`WORKFLOW_QUICKJS_PARKED_CACHE_MAX_BYTES`） |
| 加密默认值 | 无加密密钥的 World 默认不快照 |
| run-ahead 交互 | 在 step 结果未确认时读时钟（如每步都读 `Date.now()`）会放弃 run-ahead |
| 快照即执行状态 | 对快照存储的写权限等价于在 workflow VM 里跑代码 |

## 对你的意义

- **对 Agent 长会话系统的直接参照**：如果你的 multi-turn agent 用 durable execution，事件日志这个「隐形天花板」几乎必然会在某天撞上。两条路：压缩事件（少事件 = 少重放），或者像这里一样做「状态快照 + 增量重放」。后者更彻底，也更能解释为什么 agent 编排框架的运行时部分迟早要做 VM 级的状态归档。
- **设计模式值得抄走**：「快照是优化、事件日志是真相源」——这个分层让系统可以在快照失效时安全回退，而不牺牲 durability 的正确性。这个思路对任何自研 workflow / agent 运行时都适用。
- **建议**：如果你的项目在用 Vercel Workflow 且 run 会长期累积事件，**立即试用**，成本几乎只有一条环境变量；如果只是短任务，**跳过**，等默认引擎变化再说。不确定的话先设 `WORKFLOW_SNAPSHOT_THRESHOLD` 调到一个点（比如 500）观察一次。
- **待验证**：`> TODO: 官方 changelog 未给出 QuickJS 运行时下的吞吐对比数字（仅有 startup 77ms→3ms 和 resume 成本定性描述），真实负载下的性能收益需自测。`

## 关键代码/配置片段

**1）部署级开启（Vercel 项目环境变量 + 重新部署）**

```
WORKFLOW_VM=quickjs
```

**2）按 run 选择引擎（workflow ≥ 5.9.0）**

```ts
import { start } from 'workflow/api';
import { campaignWorkflow } from '@/workflows/campaign';

const run = await start(campaignWorkflow, [campaignId], {
  runtime: 'quickjs',
});
```

**3）调优环境变量（摘自 workflow-sdk.dev 运行时分档）**

```
WORKFLOW_SNAPSHOT_THRESHOLD=1000        # 默认 1000，0 关闭快照
WORKFLOW_SNAPSHOT_ALLOW_UNENCRYPTED=1   # Local/Postgres World 明文快照 opt-in
WORKFLOW_QUICKJS_PARKED_CACHE_MAX_BYTES # 默认 64MB，0 关闭内存缓存
WORKFLOW_QUICKJS_BASELINE_SNAPSHOT      # 启动快照开关
```

**4）需要在 workflow 函数里避开的全局对象（官方表格）**

| 不可用于 workflow 函数 | 处理办法 |
|------|---------|
| `Intl.*`、显式 locale 的 `toLocaleString()` / `localeCompare` | 放进 step |
| `crypto.subtle.*`（含 `digest`） | 放进 step |
| `WebAssembly`、`Atomics` | 放进 step |

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-005: AI 工作流自动化成为企业 AI 最快增长场景 | 支持 | 事件上限豁免直接解决长跑 agent/会话的工程瓶颈，是工作流自动化从「演示」走向「长期生产运行」的基础设施成熟信号。 |

---
[← Back to Deep Dives](./README.md)
