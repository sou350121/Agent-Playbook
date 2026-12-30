---
auto_generated: true
generated_at: "2026-12-30T06:45:49Z"
source_url: "https://github.com/openai/openai-agents-python/releases/tag/v0.30.0"
signal_type: "significant_update"
---
# OpenAI Agents SDK 0.30.0：可中途注入指令、可跨 24h 续跑推理、初始护栏输入格式可配置 (OpenAI Agents SDK Python 0.30.0: Live Run Steering, Resumable Reasoning Deadlines, Configurable Initial Guardrail Input)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-30
>
> **项目/工具**: openai-agents-python（OpenAI Agents SDK for Python）
> **链接**: https://github.com/openai/openai-agents-python/releases/tag/v0.30.0
> **核心定位**: 一个 minor 版本把「跑着的 agent 能不能改方向」「推理超时后能不能接着跑」「护栏拿到的输入长什么样」三件生产环境里最痛的事做成了可配置 API，同时修掉一批 session/compaction/Redis 的静默数据一致性 bug。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：给 agent 运行期加上「中途下指令」和「推理未结束可续跑」两个能力，并把入口护栏的输入格式从隐式行为变成显式开关
- **現在值得用嗎**：看场景 — 已经在生产跑长时任务/人工审批流/HITL 的，值得升；只是简单 chatbot 调用链的，可以等下一版再说
- **適合場景**：需要中途纠偏的长任务、超过单次请求时限的超大推理任务、带 input guardrail 且对输入形态敏感的严格筛选、长会话压缩存储
- **不適合場景**：只用 synchronous 短调用、不碰 session/compaction、没有 Redis/Dapr 存储的轻量脚手架
- **與 0.29.0 核心差異**：新增 `RunInputQueue` + `RunConfig(input_queue=...)` 实时注入、`reasoning.experimental.persistent.deadline` 可恢复推理、`RunConfig.input_guardrail_input_format` 三态配置；**无公开 API 移除**

## 是什么 / 解决什么问题

OpenAI Agents SDK 的 Python 版一直在补「生产可用性」这一层。0.29.0 之前，agent 一旦开始跑，外部就没法改它的方向——你只能等它停下来、或者靠 context 里的旧输入猜它要干什么。同理，一个长推理（reasoning）任务如果撞上 provider 的请求时限，整个 run 就死在那里，重跑要重新烧一遍 token。

0.30.0 针对三个具体痛点给出了答案：

1. **跑着的 run 被卡死**：`RunInputQueue` 允许你在 run 进行中 `add_input(text)`（作为后续输入）或 `steer(text)`（作为纠正）。runner 会在「确定可以安全重放请求」时打断它，否则把纠正内容排队。
2. **推理撞时限**：persistent reasoning 的 deadline 可以设成 `"24h"`，超时后 `result.checkpoint_reason == "reasoning_deadline_exceeded"`，此时可以 `state = result.to_state()` 拿到 checkpoint 再续跑，且 renewal 保持原来的 turn limit 不变。
3. **护栏输入格式不确定**：`RunConfig.input_guardrail_input_format` 三态——`None`（仅流式 run 把字符串包成 user message）、`"preserve"`（字符串保持字符串）、`"input_items"`（一律包成 user message）。默认 `None` 下行为依赖「是否流式」这个隐条件，现在可以钉死。

此外这个版本的 changelog 里密密麻麻的 bug fix 指向同一类问题：**session 与 compaction 的一致性**。比如非空 append 会让 `OpenAIResponsesCompactionSession` 缓存的 response ID 失效（哪怕写入抛错）、Redis 读和 pop 之前不尊重客户端编码、加密 pop 在认证失败时可能破坏历史消息、Dapr 返回条数不足时 SDK 会跳过强制 compaction。

## 技术架构拆解

### 核心设计决策

- **注入队列留在内存，不写进 RunState**：官方明确说「Save `updates.pending_input` separately from `RunState`」——意味着未发送的输入不参与 checkpoint 序列化，避免了 schema 污染，但代价是你得自己负责在进程迁移时把 `pending_input` 带过去。
- **「可重放才打断」的保守策略**：runner 只在能安全重复请求时才中断当前请求，否则排队。这是一个明确的工程取舍：宁可延迟纠偏，也不冒「请求已发出但被丢弃」的风险。
- **checkpoint 用 schema 版本兜底**：本版引入 `RunState` schema 1.29。0.29.0 能读到 1.28，所以**必须先升级 reader（消费者），再升级 writer（生产者）**，回滚期间也要保留兼容 reader。
- **持久化推理是 opt-in + beta**：要求 Responses 系列顶层 agent，并要求 `openai` 客户端带 `ResponseReasoningDeadline`（官方举例 `openai==3.67.0`），且 `reasoning.effort` 和 `truncation` 必须留空。约束条件写得很硬，说明这条路径还在收敛。
- **工具可观测性作为独立切片**：在 `TracingProcessor` 子类上新增 `on_agent_run_start` / `on_model_call_start` / `on_model_call_end` / `on_local_tool_start`——`on_model_call_end` 会拿到 usage；tool start 计一次 attempt，即使参数校验随后失败。

### 与前版/竞品的关键差异

| 维度 | 0.29.0 | 0.30.0 |
|------|--------|--------|
| run 中注入指令 | 无（只能等 run 结束） | `RunInputQueue` + `add_input()` / `steer()` |
| 推理超时 | run 失败 | `reasoning_deadline_exceeded` checkpoint，可续跑 |
| 初始护栏输入 | 仅流式 run 包字符串 | `input_guardrail_input_format` 三态显式配置 |
| RunState 兼容 | read ≤ 1.28 | 新增 schema 1.29，旧版读不了 |
| Redis 加密 pop | 认证失败可能破坏历史 | 保留未通过认证的消息 |
| compaction response ID | append 后复用旧 ID | 非空 append 即清除缓存 ID |
| 公开 API 移除 | — | 无 |
| Python 最低版本 | 3.10 | 3.10（不变） |

相关体量：官方 release readiness review 记录该版本改动 **275 个文件（+37,817 / −8,500）**，其中 `src` 90 个、`tests`+`integration_tests` 67 个、`docs` 101 个、`examples` 11 个。

### 架构/信息流图

```
① 实时注入
   外部调用 ──▶ RunInputQueue.add_input() / .steer()
                     │
                     ├─ 请求可安全重放？ ──是──▶ 中断当前请求，插入新输入
                     └────────否──▶ 排队进入 pending_input
                                          │
                                          ▼ (需自行持久化)
                                     RunConfig(input_queue=...)

② 推理超时续跑
   deadline="24h" ──▶ reasoning_deadline_exceeded
                          │
                    state = result.to_state()
                          │
              state.has_remaining_turns ?
                          │ 是
              add_input([persistent_reasoning_update()])
                          │
                       resume（turn limit 不变）

③ 会话一致性
   append → 清除 response ID ──▶ 手动 run_compaction({"response_id": fresh_id})
                                  或改用 "input" 模式
```

## 实用评估

### 什么场景值得用

- **长时任务是常态的**：跑上一二十分钟甚至更久的 agent，用户/系统能在中途 `steer` 纠正方向——这是本版最大的行为性升级。
- **带 input guardrail 的严格筛选**：如果你的 guardrail 期望拿到字符串而不是 `{"role":"user","content":...}`，`"preserve"` 就消除了「流式与非流式走两条路径」的坑。
- **用了 session/compaction 或 Redis 存储**：这版修的是静默数据一致性 bug——非空 append 后复用旧 response ID 会导致**遗漏新消息**；加密 pop 认证失败会破坏已存历史。这两条是「不出声的错」，值得为了它升级。
- **需要按 agent 做 tracing**：新的四个 callback 让「哪个 agent 在跑、那次 model call 用了多少 token、tool start 在参数校验失败时也计一次 attempt」变成可以量化的东西。

### 什么场景不值得用

- **同步短调用、没有 session**：新特性你全用不上，还要承担 schema 1.29 带来的升级顺序约束。
- **不允许任何行为变更的封闭系统**：官方明说「manual compaction 和 sandbox restores 有会打破现有工作流的行为变化」，加上 reader-first 的升级要求，运维窗口是实打实的成本。
- **依赖旧版读新 checkpoint 的回滚方案**：0.29.0 读不了 1.29。回滚路径必须先保住兼容 reader，否则 rollback 期间那些 run 直接卡住。
- **还没升 `openai` 客户端**：persistent reasoning 需要带 `ResponseReasoningDeadline` 的客户端（官方举例 3.67.0），且 `effort`/`truncation` 必须留空，条件不满足就是用不上。
- **Redis Cluster**：官方在风险评估里明确写了「I did not test Redis Cluster」。

### 迁移成本

| 步骤 | 要做什么 | 工作量 |
|------|----------|--------|
| 1 | **先升 reader 再升 writer**；回滚期间保留兼容 reader | 小，但顺序错了就是事故 |
| 2 | `OpenAIResponsesCompactionSession` 的调用方：非空 append 后自行刷新 response_id，或改用 `"input"` 模式 | 中 |
| 3 | Redis 权限核查：Cluster/专用连接需要单键 `EVAL` + `LINDEX` + `RPOP`；池化 standalone 需要 `WATCH`+`LINDEX`+`LTRIM` 事务 | 小 |
| 4 | sandbox 快照：含 mounted 数据的旧 archive 需要只用 workspace 文件重建 | 小到中 |
| 5 | 若启用 persistent reasoning：升 `openai` 客户端并清空 `effort`/`truncation` | 小 |

另外还要注意：检查 `checkpoint_reason` 和 `interruptions` 再发布答案——官方明说 deadline 会让 run 暂停且**没有最终答案**，以及被打断的请求仍会计入 turn limit。

## 对你的意义

**建议：观望一个版本，但如果你的 agent 已经在跑长任务 + HITL，就升。**

理由分层：

- **立刻能用的**：`input_guardrail_input_format`（一行配置，无破坏性）和 `on_model_call_end` 的 usage 上报（对 token 预算监控直接有用）。就算不整体升级，这两个特性也值得单独评估是否值得 cherry-pick。
- **需要设计的**：live input 的 `pending_input` 持久化——官方把它从 RunState 里摘出去了，意味着你得多写一份状态存储、并在进程迁移时带上它。这是一个**你必须做的作业**，不是白拿的功能。
- **风险点**：reader-first 升级顺序、compaction 的 response ID 刷新——如果你的 pipeline 用 `previous_response_id` 模式跑 compaction，**不刷新 ID 会漏消息**，这是本次最值得单独写个回归测试的地方。

跨领域提醒：这里「推理撞时限 → checkpoint → 续跑」的模式，跟 VLA 那边的长程任务恢复思路是同一个问题（状态必须可序列化、可跨进程恢复、可校验）。值得把 `to_state()` / `checkpoint_reason` 这套设计拿来当参考。

## 关键代码/配置片段

以下均引自 GitHub release notes（v0.30.0）与官方 release readiness review。

**1. 实时注入运行中的 run**

```python
updates = RunInputQueue()
config = RunConfig(input_queue=updates)

# 后续输入
updates.add_input(text)

# 纠偏
updates.steer(text)

# 注意：pending_input 不随 RunState 保存，需要单独持久化
updates.pending_input
```

**2. 推理 deadline 与续跑**

```python
# reasoning.experimental.persistent.deadline = "24h"
# 且 reasoning.effort 与 truncation 留空
# 需要带 ResponseReasoningDeadline 的 openai 客户端（官方举例 openai==3.67.0）

if result.checkpoint_reason == "reasoning_deadline_exceeded":
    state = result.to_state()
    if state.has_remaining_turns:
        state.add_input([OpenAIResponsesModel.persistent_reasoning_update()])
    # resume；renewal 保持原 turn limit
```

**3. 初始护栏输入格式**

```python
RunConfig(
    input_guardrail_input_format="preserve",   # 字符串保持字符串
    # 或 "input_items"                        # 一律包成 user message
    # 默认 None：只有流式 run 才包字符串
)
```

**4. 在挂起的 handoff 之前补输入（本版修复）**

```python
# 0.30.0 起可用：resume 时允许在 pending handoff 之前 add_input
state.add_input(...)
```

**5. compaction response ID（本版行为变更）**

```python
# 非空 append 会清除 OpenAIResponsesCompactionSession 缓存的 response ID
# 即使写入抛错也清除 → "previous_response_id" 模式下需手动刷新
await session.run_compaction({"response_id": fresh_id})
# 或改用 "input" 模式发送选中的历史
```

**6. 按 agent 粒度的 tracing**

```python
class MyProcessor(TracingProcessor):
    def on_agent_run_start(self, ...): ...
    def on_model_call_start(self, ...): ...
    def on_model_call_end(self, ...): ...      # 拿到 usage
    def on_local_tool_start(self, ...): ...    # 计 attempt（参数校验失败也算）
```

---

[← Back to Deep Dives](./README.md)
