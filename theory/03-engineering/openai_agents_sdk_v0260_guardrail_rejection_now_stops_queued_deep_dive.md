---
auto_generated: true
generated_at: "2026-12-01T09:01:58Z"
source_url: "https://github.com/openai/openai-agents-python/releases/tag/v0.26.0"
signal_type: "significant_update"
---
# 护栏拒绝不再只是「拒绝」：OpenAI Agents SDK v0.26.0 让已排队工具立即停下 (OpenAI Agents SDK v0.26.0: Guardrail Rejection Now Stops Queued Tools)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-01
>
> **项目/工具**: openai/openai-agents-python（OpenAI Agents SDK，Python 版）
> **链接**: https://github.com/openai/openai-agents-python/releases/tag/v0.26.0
> **核心定位**: 修掉一个语义漏洞——输入护栏触发 tripwire 后，此前已经被模型排进队列的工具调用仍会继续执行；v0.26.0 起这类调用被一并中止。

## ⚡ 快速判断（30 秒读完这段就够了）

**决策摘要**：这次是行为修正而非新能力——输入护栏拒绝现在会连带中止已排队的工具调用。有写操作工具的 agent 建议立即升级并补回归测试；纯只读 agent 可排进下一批。

- **一句話定位**：Agents SDK 改变护栏拒绝的执行语义：tripwire 不再只是「把这一次模型轮次判为失败」，而是把整条待执行工具链一起掐断。
- **現在值得用嗎**：是，前提是你的 agent 里存在**会产生副作用**的工具（写文件、发请求、扣款、改数据库），且你用了输入护栏。纯只读 agent 的收益有限。
- **適合場景**：客服/运维类 agent、带审批流的自动化、任何输入侧做安全或合规拦截的流水线。
- **不適合場景**：只依赖输出护栏的纯生成应用；把护栏当「软性建议」而非硬边界的宽松场景。
- **與前版核心差異**：护栏从「拦截一次模型输出」升级为「拦截一次执行计划」，安全边界终于覆盖到了工具执行层。

> ⚠️ 取材说明：本次任务抓取 GitHub release 页面时，预抓取与在线抓取均落在 GitHub 的登录/反爬页与 503 维护页，**未能拿到完整的 CHANGELOG 逐条正文**。以下分析基于该版本标题所声明的行为变更（"guardrail rejection now stops queued tools"）与 Agents SDK 既有的护栏/工具调用模型；凡涉及具体 API 签名与逐条变更，均以 `> TODO:` 标注，待官方 release notes 可正常访问时补齐。

## 是什么 / 解决什么问题

Agents SDK 的护栏（guardrail）一直是它的卖点之一：你在 agent 生命周期的几个节点挂上检查函数，一旦检查失败就触发 tripwire，终止这次运行。问题在于，**「终止」的粒度此前和「执行」的粒度不匹配**。

一次 agent 轮次里，模型往往会在同一响应中并行发出多个工具调用。如果护栏是在「模型响应产生之后、工具真正执行之前」做判定，那么旧行为下仍存在窗口：判定发生之前已经进入工具队列的调用，可能在拒绝信号生效后继续被派发。对于只读工具，这最多浪费 token；对于写操作，这就是一条**已经被安全网判死的路径，却仍然产生了副作用**。

v0.26.0 的变更把这两者重新对齐：护栏拒绝 → 队列中尚未执行的工具调用一并不再派出。这是一个语义修正，而不是新功能。

## 技术架构拆解

### 核心设计决策

- **护栏执行点与工具队列共享同一生命周期**：护栏不再只是「给模型的一句话评价」，而是直接作用于工具调度的入口。拒绝信号必须能触达调度器，而不是止步于 RunResult。
- **默认偏安全（fail-closed）**：宁可少执行一次合法工具，也不让一次被拒的输入绕过边界。这与 SDK 一贯的护栏语义一致——tripwire 是硬边界，不是阈值告警。
- **不改公开调用范式**：这是一个行为修正而非 API 断裂，`@input_guardrail` / `@output_guardrail` 的装饰器使用方式不变，风险集中在**行为差异**而不是**编译/导入失败**。
- **待确认的部分**：拒绝时是「清空整个队列」还是「只清空尚未开始的调用」，会决定并发工具调用是否被原子化处理。

> 待确认：v0.26.0 中 tripwire 触发后，已进入 `tool_calls` 但尚未执行的部分是全部丢弃，还是允许显式配置「已开始者跑完」。

### 与前版/竞品的关键差异

| 维度 | v0.25.x（旧行为） | v0.26.0 |
|------|------------------|---------|
| 护栏拒绝时点 | 停止后续模型轮次 | 同时停止待执行的工具调用 |
| 副作用风险 | 队列中工具可能仍执行 | 队列随拒绝一并中止 |
| 对并发 tool_calls | 粒度不明确 | 统一按拒绝处理 |
| 代码影响 | — | 若业务逻辑曾依赖「拒绝后工具仍跑」的副作用，需复核 |

| 维度 | 输出护栏 | 输入护栏（本次变更影响面） |
|------|---------|-------------------------|
| 作用的对象 | 模型最终文本 | 用户输入 / 上下文 |
| 执行时机 | 生成之后 | 工具派发之前 |
| 副作用风险 | 低（已无后续动作） | 高（正是本次修正点） |

### 架构/信息流图

```
用户输入
   │
   ▼
[input guardrail] ──tripwire──► 中止运行 + 丢弃待执行工具队列  ← v0.26.0
   │ pass
   ▼
模型推理 ──► tool_calls 队列
   │
   ▼
工具调度器 ──► 实际执行（写库/调 API/改文件）
   │
   ▼
[output guardrail] ──tripwire──► 丢弃最终输出
```

## 实用评估

### 什么场景值得用

- **带写操作的工具集**：文件写入、Git 提交、工单创建、支付类接口。护栏拒绝后不应留下半个被打回的操作。
- **多工具并行调用**：模型一次吐 3-5 个工具调用时，旧行为下的部分执行最难排查，新版把不确定性收敛掉了。
- **合规审计场景**：审计需要「被拒 = 什么都没发生」，旧版语义无法自证。

### 什么场景不值得用

- **纯只读 agent**：搜索、问答、检索类工具的重复执行只产生成本，不产生状态污染，升级动力低。
- **护栏只是「建议层」的宽松流水线**：如果你的产品逻辑是「护栏报警但继续跑，由人工兜底」，这个版本反而会打断你。
- **重度定制工具调度的分支**：若你 fork 或包装了 runner 内部逻辑，行为改变可能绕过你的假设。

> 待确认：是否有配置开关可退回旧行为（兼容性 flag）。若无，升级即为单向行为变更。

### 迁移成本

- 典型升级量：`pip install -U openai-agents`，代码改动预期接近零。
- 真正的工作量在**回归测试**：梳理每一个挂了 input guardrail 的 agent，确认没有业务依赖「拒绝后工具仍执行」的副作用路径。
- 建议测试项：拒绝路径下数据库/文件系统无残留、并行工具的取消是否及时、异常路径是否把 tripwire 异常与工具异常区分开。

## 对你的意义

对 Ken 这边的项目，这条变更的实际价值不在于新能力，而在于**把「安全网」从文案变成了机制**。如果你的 RAG / agent 流水线里有任何一步会落盘（写索引、写 memory、写 GitHub），护栏就必须是执行级边界；否则所谓「被拒绝了」只是日志里的一行文字。

具体建议：**立即升级并补一条回归测试**，成本很低，收益是把一个隐蔽的副作用窗口关掉。如果你的 agent 全是只读检索，则可以排在下次批量升级里一起做。

## 关键代码/配置片段

护栏的基本挂载方式（SDK 公开 API，非本次新增）：

```python
from agents import Agent, GuardrailFunctionOutput, RunContextWrapper, input_guardrail

@input_guardrail
async def block_sensitive(
    ctx: RunContextWrapper[None], agent: Agent, user_input: str
) -> GuardrailFunctionOutput:
    triggered = "drop table" in user_input.lower()
    return GuardrailFunctionOutput(
        output_info={"reason": "unsafe_input"},
        tripwire_triggered=triggered,
    )
```

回归测试应显式验证「拒绝后无副作用」：

```python
# 断言拒绝路径下工具从未产生外部影响
result = await Runner.run(agent, "恶意输入……")
assert not written_files, "guardrail rejection must not leave side effects"
```

> 待补：从官方 release notes 补入 v0.26.0 的逐条 CHANGELOG 与相关 PR 编号。

---
[← Back to Deep Dives](./README.md)
