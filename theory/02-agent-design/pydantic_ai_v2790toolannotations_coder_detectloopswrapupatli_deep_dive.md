---
auto_generated: true
generated_at: "2026-12-05T05:45:29Z"
source_url: "https://github.com/pydantic/pydantic-ai/releases/tag/v2.79.0"
signal_type: "blog_post"
---
# pydantic-ai v2.79.0：给工具加上「行为事实」，给 Coder 加上默认刹车 (pydantic-ai v2.79.0: ToolAnnotations Behavior Facts + Default Loop Detection in Coder)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-05
>
> **项目/工具**: pydantic-ai（pydantic/pydantic-ai）
> **链接**: https://github.com/pydantic/pydantic-ai/releases/tag/v2.79.0
> **核心定位**: 一个 Python agent 框架的大版本发版——工具被赋予「只读/破坏性/幂等/开放世界/长时运行」五类行为事实，Coder 类 agent 默认开启循环检测与预算收尾，durable run 拒绝不兼容能力。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：它不是新框架，而是给已有 agent 框架补上「工具语义」和「长任务护栏」两块工程缺口。
- **現在值得用嗎**：看场景——如果你在 Python 里跑长时间、可恢复、会调危险工具的 agent，值得；只是做一次简单问答，升级收益有限。
- **適合場景**：长时间 coding agent、带人审的写操作工具、Temporal/DBOS/Prefect 等 durable 执行、需要跨 provider 统一工具语义的团队。
- **不適合場景**：纯只读检索类 agent、不碰写操作的小脚本、锁定在旧 API 且无升级窗口的线上系统。
- **與前版核心差異**：工具定义从「只有名字和参数」升级为「带行为事实的对象」，并让框架据此做调度、审批、后台化与 durable 兼容性校验。

## 是什么 / 解决什么问题

pydantic-ai 是 Pydantic 团队维护的 Python agent 框架，核心是「用类型系统描述 agent 的输入输出、依赖与工具」。从 v2.79.0 的 changelog 看，这次发版的体量很大（功能 entry 数十条、修复更多），但真正有架构意义的是三条主线：

1. **ToolAnnotations 行为事实进入 ToolDefinition**（PR #6344）：给每个工具标注 `read_only`、`destructive`、`idempotent`、`open_world`、`long_running` 五个布尔或枚举事实。
2. **Coder 默认开启 DetectLoops 与 WrapUpAtLimits**（PR #15601），同时保留关闭开关。
3. **durable run 的能力边界收紧**：`AbstractCapability.durable_unsupported_reason` + 在能力进入 durable run 的各入口处拒绝不支持者（PR #15976）。

背后要解决的痛点是老问题：LLM 决定调哪个工具，但框架本身对「这个工具做了什么」一无所知。于是框架既不能替你做安全审批（不知道它会不会删数据），也不能做调度优化（不知道它是不是长任务、能不能后台跑），更不能在 durable 重放时判断某个能力是否兼容。v2.79.0 把这些「事实」从人类的脑子里搬进了类型定义里。

## 技术架构拆解

### 核心设计决策

- **行为事实挂在 ToolDefinition 而非 prompt 里**：`read_only` / `destructive` / `idempotent` / `open_world` / `long_running` 是结构化字段，框架可读、可断言，不依赖模型理解自然语言描述。
- **事实驱动具体行为，而不是只做元数据**：changelog 明说 `long_running=True` 的工具会被 BackgroundTools 默认放到后台运行（PR #15408）；`sequential=True` 被用于标记会改变页面的 Playwright / BrowserUse 工具（PR #16013）。也就是标注会真实改变执行路径。
- **默认开刹车，但留逃生舱**：DetectLoops（模型卡在重复动作时 push 一下，PR #15043）和 WrapUpAtLimits（预算/步数到顶时收尾）在 Coder 里默认开启，同时提供关闭开关；两个 WrapUpAtLimits 会自动合并为一个带默认 id 的实例（PR #15501）。
- **durable 兼容性显式化**：能力自己声明 `durable_unsupported_reason`，框架在入口处拒绝，而不是等运行到一半才炸；同时对已废弃的 TemporalAgent / DBOSAgent / PrefectAgent 也做同样的拒绝（PR #15736）。
- **可恢复性细化到「等待」**：HandleDeferredToolCalls 的 token handler 与 AskUser 可以在 pgtask / Absurd 任务里「durably 等待」（PR #15531 / #15486），把「等人回复」这种最难的暂停点纳入可恢复范围。
- **运行内飞行任务登记表**：`RunContext.in_flight`（PR #13217），run 结束前必须等飞行中的工作完成，避免后台任务被静默截断。

### 与前版/竞品的关键差异

| 维度 | 之前（v2.78 及更早）/ 典型框架 | 现在（v2.79.0） |
|------|------------|------------|
| 工具定义 | 名字 + 参数 schema + docstring | 增加 read_only / destructive / idempotent / open_world / long_running 行为事实 |
| 危险操作治理 | 靠应用层自己写审批逻辑 | 框架可读的事实，可用于审批与调度分层（需应用接入） |
| 长任务执行 | 默认前台阻塞 | `long_running=True` 默认后台化，run 等 `in_flight` 清空后才结束 |
| 循环失控 | 靠 max steps 硬截断 | Coder 默认 DetectLoops + WrapUpAtLimits（可关） |
| durable 兼容 | 运行时报错、重放到一半失败 | 能力自报 `durable_unsupported_reason`，入口处拒绝 |
| 人机等待 | 暂停点不可恢复 | AskUser / 延迟工具调用可在 durable 任务中真正等待 |

### 架构/信息流图

```
                   ┌───────────────────────────────┐
  你的工具函数 ───▶ │ ToolDefinition                │
                   │  name / params                │
                   │  annotations:                 │
                   │   read_only destructive       │
                   │   idempotent open_world       │
                   │   long_running                │
                   └───────────┬───────────────────┘
                               │ 行为事实被框架读取
        ┌──────────────────────┼─────────────────────────┐
        ▼                      ▼                         ▼
 BackgroundTools       Coder 护栏                  durable run
 long_running → 后台   DetectLoops                 capability.
                       WrapUpAtLimits               durable_unsupported_reason
                       (默认开)                      → 入口处拒绝不兼容能力

  Run 结束条件：in_flight 清空（RunContext.in_flight）
```

## 实用评估

### 什么场景值得用

- **长跑 coding / 自动化 agent**：默认刹车能显著减少「模型原地打转烧 token」的经典失败模式，且不用改业务代码。
- **包含写操作的工具集**：一旦标注了 `destructive` 与 `idempotent`，你可以基于事实做审批分级（读工具自动放行、破坏性工具转人工），比把规则写在 prompt 里可靠。
- **durable 编排（Temporal / DBOS / Prefect / pgtask / Absurd）**：这次的兼容性拒绝和「可持久等待」修复，直接减少生产里最难查的重放类 bug。
- **多 provider 混用**：SambaNova NativeOutput、OpenAIChatModel 的 response validation hook 公开化（PR #15518）、Bedrock 系列的取消/超时重试修复，说明适配层在系统性地收口。

### 什么场景不值得用

- **简单单轮问答 / 只读检索**：ToolAnnotations 的价值取决于是否真有破坏性工具和长任务，否则只是多写几个字段。
- **没有升级窗口的线上系统**：changelog 体量很大，包含大量 durable 行为修正（重放语义、事件缓冲投递、hook 返回值校验等），升级后行为差异需要回归验证。
- **重度自定义 harness 的团队**：Coder 默认开启 DetectLoops/WrapUpAtLimits 会改变现有 agent 的收敛行为，需要显式评估是否关掉。
- **对性能极度敏感的场景**：`Shell(persist_cwd=True)` 的 7 次 workspace 往返浪费这次被修掉了（PR #13844），说明框架抽象仍有可见开销，仍需实测。

### 迁移成本

- 纯升级：`pip install -U pydantic-ai`，API 大改不明显（changelog 以新增为主）。
- 可选增量：给工具补 annotations → 小改动，但需要逐个工具判断语义（哪些真的是幂等的？哪些会读到外部世界？）。
- 需要检查的点：durable 相关代码里是否有依赖旧「静默通过」行为的地方；Pax 侧有一条 `.clai/` → `.pax/`、`CLAI_*` → `PAX_*` 的路径迁移（PR #15761），若你用了 Pax 插件命名空间需同步改。
- 估算：小项目半天，durable + 自定义 harness 中型项目约 2-3 天回归。

## 对你的意义

对你的 Agent + UI 方向，这次发版最有价值的不是新功能，而是**「行为事实」这个模式本身**：你的 RAG 工具链和 agent builder 前端迟早需要一个统一的工具元数据层——哪些工具能自动跑、哪些必须在 UI 上弹确认、哪些要显示进度、哪些要放到后台并允许用户继续对话。pydantic-ai 把它做成了 `ToolDefinition` 字段，等于给了一个可参考的 schema。

第二个值得抄的是**「默认开刹车 + 显式逃生舱」**的产品决策：用户不会主动去配 DetectLoops，但失控循环是 agent 体验崩塌的头号原因。这条经验可以直接搬到你的前端——默认开启，配置里能关。

建议：**观望 + 小规模试用**。如果你短期内要做长任务 agent，可以先在沙箱里跑这个版本验证 DetectLoops 的实际收敛效果；如果没有长任务需求，不急。

## 关键代码/配置片段

以下字段与语义直接来自 v2.79.0 release notes（PR #6344）：

```text
ToolDefinition.annotations:
  read_only     # 不改外部状态
  destructive   # 可能造成不可逆影响
  idempotent    # 重复调用结果一致
  open_world    # 结果依赖外部世界，不封闭可枚举
  long_running  # 耗时长，适合后台运行
```

框架侧对这些事实的消费（release notes 原文摘要）：

```text
# long_running=True 的工具在 BackgroundTools 中默认后台运行（PR #15408）
# 会改变页面的浏览器工具被标记 sequential=True（PR #16013）
# 两个 WrapUpAtLimits 合并为带默认 id 的单个实例（PR #15501）
# Coder 默认开启 DetectLoops / WrapUpAtLimits，并提供关闭开关（PR #15601）
```

> TODO: 官方文档尚未展示 ToolAnnotations 的完整 Python 签名与默认值（例如 `open_world` 是 bool 还是三态），建议以 `pydantic_ai.tools.ToolDefinition` 的源码为准。

durable 兼容性声明（PR #15976）：

```text
AbstractCapability.durable_unsupported_reason  →  在能力进入 durable run 的入口处检查
                                                   拒绝时不进入执行，而非运行中途失败
```

---
[← Back to Deep Dives](./README.md)
