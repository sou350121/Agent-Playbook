---
auto_generated: true
generated_at: "2026-12-24T06:47:05Z"
source_url: "https://github.com/microsoft/agent-framework/releases/tag/python-1.29.0"
signal_type: "significant_update"
---
# AgentLoopMiddleware 的 AgentBudget 刹车：token / 成本 / 时间三把锁 (microsoft/agent-framework python-1.29.0 — AgentLoopMiddleware Budgets)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-24
>
> **项目/工具**: Microsoft Agent Framework（Python，agent-framework-core）
> **链接**: https://github.com/microsoft/agent-framework/releases/tag/python-1.29.0
> **核心定位**: 给自主循环中间件 AgentLoopMiddleware 装上可选的 token / 成本 / 墙钟时间预算（AgentBudget），并在循环退出时统一给出 stop reason。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: 在 `AgentLoopMiddleware` 上新增 `budget=AgentBudget(max_tokens=..., max_cost=..., max_duration=...)`，让「跑到满足条件为止」的自主循环有了确定性的刹车；同时用 loop signals（`: 信号`、`loop_exit_reason`）让调用方知道循环为什么停。
- **現在值得用嗎**: 看场景 —— 如果你用 Python 版 Agent Framework 跑无界（或高 `max_iterations`）的循环 agent，且对成本不可控有过焦虑，值得立刻加；只跑单步 agent 调用、不跑 loop 的项目可以跳过。
- **適合場景**: 长跑自治 agent（harness 模式）、judge 驱动的迭代写作/编码循环、多轮工具调用的「直到完成」式任务、需要把成本上限写进 SLA 的生产服务。
- **不適合場景**: 仅包装单次 `agent.run()` 的调用；需要按「每次模型请求」而非「每次循环迭代」精确计费（架构上明确不做）；需要对 judge 或子 agent 调用也计入父预算的团队。
- **與 [競品/前版] 核心差異**: 之前 `max_iterations` 是唯一的循环上限（默认 10），它不关心花了多少钱；现在有基于实际 `usage_details` 的 token/成本计量器，并区分「种子花费」与「本次新增花费」。

## 是什么 / 解决什么问题

`AgentLoopMiddleware` 本身就是 Agent Framework 里一个「把同一个 agent 反复跑直到满足条件」的中间件：它接收一个 `should_continue` 谓词（或通过 `with_judge` 用第二个 chat client 当裁判），每次迭代后决定是否再跑一次，并用 `next_message` 生成下一轮的输入。此前唯一的安全阀是 `max_iterations`（默认 10，可设为 `None` 即无界）。

痛点很直接：**10 次迭代不一定等于 10 次便宜的调用**。如果每一轮都是一次多工具 function-calling loop、模型在长上下文里反复读文件、或者 judge 每次都要回读全文，那么「10 次迭代」的成本可能是几百美元级别且不可预测。PR #10823 的标题写得很朴素 —— "add token, cost, and time budgets to AgentLoopMiddleware"，但它补的正是生产可用性里最缺的那一块：**在循环边界上计量，在超限前停下，并且如实告诉调用方为什么停**。

设计文档 `docs/decisions/0062-python-agent-loop-budgets.md` 明确记录了这个决定的边界：在循环中间件而不是 context provider 或普通 middleware 里做计量，因为只有循环中间件同时拥有「分发」「已定稿的迭代响应」和「最终退出原因」这三样东西。

## 技术架构拆解

### 核心设计决策

- **在迭代边界计量，而不是在每次模型请求时计量**。设计文档明确写道：「Check seeds before dispatch and meter finalized iterations before the iteration cap or judge.」这意味着一次迭代内部可能跑了多次模型调用，预算只在迭代结束时结算 —— **单次迭代可以超支**（官方原话：「a single iteration may overshoot」）。要按请求级精确控费，请自己在更细的边界做账。
- **不内建价格表，价格由应用提供**。`AgentBudget` 要么给 `costs_per_million`（按 input/output/cache_read/cache_write/reasoning 分键的百万 token 单价表，必须含 `"default"` 键），要么给 `cost_for_usage`（一个接收 `AgentResponse` 返回 float 的同步回调）。两样都不给，就不能设 `max_cost` —— 构造函数会直接抛 `ValueError`。
- **种子花费与新增花费分开记账**。`current_tokens` / `current_cost` 是调用方传入的「此前已花」，`run_tokens` / `run_cost` 是本次循环新增。设计文档要求「carry prior spend forward without confusing it with the current run's usage」，snapshot 里两者分层报告。
- **用量不可知时不当零处理**。如果某轮响应没报 usage，`run_tokens` 会变成 `None` 而不是 0；此时如果有 `max_tokens` 限制，会直接抛 `AgentInvalidResponseException`（"Cannot evaluate max_tokens: the agent loop iteration did not report total tokens or both input and output tokens."），而不是悄悄放行。快照里还会附带 `known_run_tokens` / `known_run_cost` 作为可确认的小计。
- **流式场景额外有死线**。非流式只在迭代之间检查时间；流式（streaming）模式下 `max_duration` 会包住 setup、挂起的读取（pending reads）和 finalization —— 超时在流中间就关闭，并抛出 `AgentLoopBudgetTimeoutError`（`loop_exit_reason` 为 `"time_budget_exceeded"`），而不是把半截流当成功响应返回。官方 PR 说明里特别提到「Final readback must not turn a failed budgeted stream into a successful response」。
- **审批请求优先级更高**。设计文档：「A completed approval request takes precedence over these stops.」—— 不能因为超预算就丢下一个等待中的审批请求。
- **可选的 status 注入**。`inject_status_message=True` 会把一行 `Loop budget: tokens X / Y; estimated cost ...; elapsed seconds ...` 作为 user 消息塞进下一轮输入。这只影响提示，不影响执法；用量不可知时 token 显示为 `unknown`，不显示为 0。

### 与前版/竞品的关键差异

| 维度 | 1.28 及之前（仅 `max_iterations`） | 1.29.0（`AgentBudget`） |
|------|-----------------------------------|-------------------------|
| 循环上限 | 迭代次数（默认 10，可设 None 无界） | 迭代次数 + token / 成本 / 墙钟时间（三者可任意组合） |
| 计量依据 | 无 | 每轮 `response.usage_details`（input/output/cache/reasoning/total） |
| 成本计价 | 无 | `costs_per_million` 单价表 或 `cost_for_usage` 回调（应用提供） |
| 超限通知 | 仅 `iteration_cap_reached` × `completed`（#10817 的 loop signals） | 新增 `token_budget_exceeded` / `cost_budget_exceeded` / `time_budget_exceeded` |
| 超限后行为 | 普通清理退出 | 非流式：迭代边界退出；流式：`AgentLoopBudgetTimeoutError`，不当作成功响应 |
| 用量报告 | 仅 `usage_details` | 额外 `additional_properties["loop_budget"]` 快照（种子/新增分层） |
| 成本可观测 | 无 | `inject_status_message` 把累计花费告知模型本身 |

### 架构/信息流图

```
Agent.run(input, middleware=[AgentLoopMiddleware(pred, budget=AgentBudget(...))])
   │
   ├─ 启动前：seeds 检查（current_tokens / current_cost / deadline）
   │     └─ 已耗尽 → 直接返回空 AgentResponse + loop_exit_reason，不 dispatch
   │
   ▼
  ┌───────────────────────── 每次迭代 ─────────────────────────┐
  │  1. call next()   → 被包裹 agent 跑一轮（可含多次模型调用） │
  │  2. record_iteration(response)                             │
  │       └─ 读 usage_details → LoopBudgetMeter 累加           │
  │       └─ 缺 usage + 有 max_tokens → AgentInvalidResponse  │
  │  3. _evaluate_stop() 顺序：                                │
  │       budget.stop_reason()  ← 时间 > token > 成本          │
  │       → max_iterations (iteration_cap_reached)             │
  │       → should_continue / judge                            │
  │  4. 继续 → next_message（可选注入 status + progress）       │
  └────────────────────────────────────────────────────────────┘
   │
   ▼
 附加到最终响应：additional_properties["loop_exit_reason"]
                additional_properties["loop_budget"] = {current_tokens, current_cost,
                    run_tokens, run_cost, elapsed_seconds, [known_run_*], [interrupted_tokens]}
 流式：deadline 命中 → raise AgentLoopBudgetTimeoutError(loop_budget=snapshot(interrupted=True))
```

## 实战陷阱

1. **单次迭代可以超支，不是硬上限**。文档原话：token 和 cost 只在分发前和"每轮完成后"检查，所以 "a single iteration may overshoot"。如果你的单轮成本本身就可能超过月度预算，这个刹车救不了你 —— 要配合 `max_iterations` 和更小的循环嵌套使用。
2. **预算不覆盖 judge 与子 agent**。类文档写明：`AgentBudget` 限制的是被包裹 agent 的观测花费，"excluding the judge and any agents called by tools"。官方 sample `agent_loop_middleware_budget.py` 就专门演示了要自己在外层记录子 agent 的花费（`child_costs.append(...)`）。把父 agent 预算当全局预算会严重低估。
3. **不报 usage 的模型/代理会直接触发异常**。设了 `max_tokens` 但某轮响应没有 `total_token_count` 也没有 input+output 两个计数 → 抛 `AgentInvalidResponseException`。走 LiteLLM、自建网关、或某些兼容层的调用链要特别验证 usage 字段是否完整（`costs_per_million` 路径还需要 input 与 output 都存在，才能对 cache/reasoning 子集做校验）。
4. **时间预算在非流式下不打断正在进行的调用**。设计文档：非流式只在迭代之间检查 duration，"do not cancel in-flight calls in that mode"。一个卡在 3 分钟的工具调用不会被 30 秒的 `max_duration` 中断。要强打断只能走流式路径。
5. **超时错误不会回滚已提交的工作**。`AgentLoopBudgetTimeoutError` 的 docstring 明确："work already committed is not rolled back"，被中断那一轮的 token 计数记在 `interrupted_tokens`，该轮成本未知（`cost` 字段不计入）。
6. **`costs_per_million` 只支持一张扁平费率表**。一个迭代里若混用了不同模型（比如主模型 + 便宜的走代理），费率表无法区分 —— 设计文档承认"cannot assign separate prices to several models or rate tiers within one iteration"，这种场景要改用 `cost_for_usage` 回调自己按 `response.model` 算。
7. **实验性 API**。源码里 `AgentLoopMiddleware` 与 `AgentBudget` 都标记了 `@experimental(feature_id=ExperimentalFeature.HARNESS)`，签名和语义在后续版本可能变化；设计文档状态还是 `proposed`。

## 实用评估

### 什么场景值得用
- **长跑自治 agent（harness/freehand 模式）**：官方 sample `loop_budget_harness.py` 就是给一个带 Docker shell 的 agent 套 `AgentBudget(max_tokens=32_000, max_cost=1.00, max_duration=120, costs_per_million=..., inject_status_message=True)` —— 跑沙箱任务又怕 agent 无限循环烧钱，这正是设计目标场景。
- **judge 驱动的迭代写作/编码循环**：`with_judge` 默认 `max_iterations` 只有 5，但每轮都可能很长；给个 token 上限等于给「迭代次数」之外再加一把便宜的锁。
- **需要成本 SLA 的线上服务**：`loop_exit_reason` 是机器可读的枚举，可以直接接告警/降级；`loop_budget` 快照可以直接落日志做成本归因。
- **希望模型自己知道快没预算了**：`inject_status_message=True` 让模型在下一轮收到 "Loop budget: tokens 12000 / 32000; estimated cost 0.13 / 1; elapsed seconds 42.5 / 120."，模型可以据此收敛行为（这是提示，不是保证）。

### 什么场景不值得用
- **单步 agent 调用**：`AgentLoopMiddleware` 本身只在多次迭代时有意义，budget 更无从谈起。
- **需要「每次模型请求」精确控费**：架构上明确不在这个边界做（PR 里也提到 request-level middleware 需要共享账本和单独终止协议，不在本方案范围）。
- **跨 agent 的全局预算**：父预算不含 judge 和工具内子 agent；需要自己搭外层账本（sample 演示了做法，但 SDK 不提供）。
- **非流式的强实时超时**：`max_duration` 在非流式下只在迭代间生效，打断不了 in-flight 调用。
- **依赖 usage 不完整的老模型或代理**：会直接 `AgentInvalidResponseException`，要么换模型要么改成 `cost_for_usage`+ 自行处理缺失。

### 迁移成本
- 从 `max_iterations`-only 迁移：**很低**。给 `AgentLoopMiddleware(...)` 增加 `budget=AgentBudget(...)` 参数即可（关键：至少要设一个限额 + 有 `costs_per_million` 或 `cost_for_usage` 才能设 `max_cost`），现有 `should_continue` / `next_message` 不用改。
- 需要自己补的东西：
  1. 定价数据（百万 token 单价表，五类 usage key + `"default"`）；
  2. 外层账本（如果要把 `current_tokens` / `current_cost` 跨调用累计，官方说「The caller owns any ledger across invocations」）；
  3. 处理新异常 `AgentLoopBudgetTimeoutError`（流式路径）；
  4. 消费 `additional_properties["loop_exit_reason"]` 与 `["loop_budget"]` 做告警/降级。
- 若在同一批调用里混用模型计费，选 `cost_for_usage` 回调并自行按 `response.model` 分派；工作量大约是一个 10 行的函数。

## 对你的意义

结合你在做的 VLA / AI App 双线：

- **对 AI App 线的直接意义**：你手上若有用 Python Agent Framework 搭的迭代式 agent（尤其是 judge 驱动、或"跑到完成"式的 loop），`AgentBudget` 是 1.29.0 里唯一一个"低成本、立刻能用"的改动。建议：**立即试用** —— 先在本地的 harness 型 sample 上跑 `inject_status_message=True`，看模型一旦看见 "estimated cost 0.5 / 1" 会不会收敛得更快；再决定是否上生产。
- **三个可执行建议**：
  1. 把 `max_tokens` 当作主锁、`max_cost` 当作保险、`max_duration` 当作兜底（只在流式路径才真正"强"）。
  2. 把 `loop_exit_reason` 写进日志并在监控里立一个"budget 触发率"指标——它是"循环失控"最便宜的前兆信号。
  3. 如果用的是"父 agent + 子工具 agent"结构，照官方 sample 的做法在外层记 `child_costs`，否则你的成本账本是残缺的。
- **对 VLA 线的间接启发**：VLA 的闭环 rollout 也是"迭代到成功"的模式（每一步观测-决策-动作），同样有"跑多久才停"的问题。这个设计的核心可迁移：**在迭代边界计量，而非请求级；把退出原因机器可读化**。如果你的 VLA rollout 评估有"跑到成功为止"的配置，值得借鉴这个 `loop_exit_reason` 的枚举设计（预算耗尽 / 完成 / 迭代上限）。

## 关键代码/配置片段

以下均为源材料原文摘录（出自 `python/packages/core/agent_framework/_harness/_loop_budget.py` 与官方 samples）。

`AgentBudget` 构造签名：

```python
@experimental(feature_id=ExperimentalFeature.HARNESS)
@dataclass(frozen=True, kw_only=True)
class AgentBudget:
    max_tokens: int | None = None
    max_cost: float | None = None
    max_duration: float | None = None
    current_tokens: int = 0
    current_cost: float = 0.0
    costs_per_million: Mapping[str, float] | None = None
    cost_for_usage: Callable[[AgentResponse[Any]], float] | None = None
    inject_status_message: bool = False
```

单价表路径（官方 sample `loop_budget_harness.py`）：

```python
budget = AgentBudget(
    max_tokens=32_000,
    max_cost=1.00,
    max_duration=120,
    costs_per_million=DEFAULT_COSTS_PER_MILLION,  # Adjust for your deployment.
    inject_status_message=True,  # Set to False to enforce limits without adding a message.
)

loop = AgentLoopMiddleware(
    lambda **_: True,
    max_iterations=10,
    next_message=lambda **_: "Continue from your findings. Finish the task and summarize what changed.",
    inject_progress=False,  # FileHistoryProvider already carries the preceding messages.
    budget=budget,
)
```

回调计价路径（`cost_for_usage`，官方 sample `agent_loop_middleware_budget.py`）：

```python
def price_response(response: AgentResponse) -> float:
    """Price one completed pass from its model and usage. Must return a finite, non-negative amount."""
    model = response.model or ""
    input_rate, output_rate = next(
        (rates for prefix, rates in MODEL_RATES.items() if model.startswith(prefix)), FALLBACK_RATES
    )
    usage = response.usage_details or {}
    inputs = usage.get("input_token_count") or 0
    outputs = usage.get("output_token_count") or 0
    return (inputs * input_rate + outputs * output_rate) / 1_000_000
```

超时错误的退出原因常量：

```python
class AgentLoopBudgetTimeoutError(MiddlewareException, TimeoutError):
    loop_exit_reason = "time_budget_exceeded"
    ...
```

读回结果：

```python
report = result.additional_properties["loop_budget"]
print(f"Stop reason: {result.additional_properties['loop_exit_reason']}")
print(f"Run usage: {report['run_tokens']} tokens; estimated USD {report['run_cost']:.6g}")
```

`max_cost` 的硬性约束（构造函数校验）：

```python
if self.max_cost is not None and self.costs_per_million is None and self.cost_for_usage is None:
    raise ValueError("max_cost requires costs_per_million or cost_for_usage.")
```

---
[← Back to Deep Dives](./README.md)
