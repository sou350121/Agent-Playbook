---
auto_generated: true
generated_at: "2026-12-27T08:00:44Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/"
signal_type: "significant_update"
---
# Zuora 用生产 trace 做 agentic RL：P2 事故召回 45.3% → 93.3% (Closing the Agent Optimization Loop with Production Traces)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-27
>
> **项目/工具**: Zuora CRE agent × Amazon Bedrock AgentCore × Amazon SageMaker AI
> **链接**: https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/
> **核心定位**: 不用任何人工标注，只靠线上 trace，把生产环境里的 Claude Sonnet 4.5 换成开源权重 Qwen3.6-27B，P2 事故召回率从 45.3% 拉到 93.3%

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一套「trace → 可重放 mock 环境 → prompt 优化 → 多轮 RL」的闭环，把 agent 的线上轨迹变成训练和评测资产
- **現在值得用嗎**：看场景——只有当你的 agent 已是**多轮 + 工具调用 + 有稳定确定性判定指标**时，这条闭环才转得起来
- **適合場景**：有线上流量、有可跨模型对比的「参考答案」、要降本或做强模型定制
- **不適合場景**：单轮问答、没有可冻结的数据库快照、无法用代码定义 reward 的场景
- **與前版核心差異**：以前是「读 trace → 手改 prompt → 重启评测」的人工反复，现在是「trace 直接喂进优化器和 RL 训练器」

## 是什么 / 解决什么问题

Zuora 内部有一个多 agent 平台 Ananta，工程师在 Slack 里和它对话。其中最关键的是 **CRE（Customer Reliability Engineering）agent**：当监控发现某个租户的指标异常（volume、errors、p95 latency 等），它负责找出相关 dashboard 和查询模板、计算分析窗口、对遥测数据库跑 SQL，最后给出一个结构化 verdict：P2 / P3 / P4 / 无事故。

这个 agent 单次 session 约 **6–9 轮、20–30 次工具调用**，每天处理 **80–100 条告警**。它在线上跑的是 Claude Sonnet 4.5。Zuora 想把它换到开放权重的 Qwen3.6-27B 上，理由是「fit its requirements for model customization」——但当时代替上去的 base 模型，P2 召回率只有 **45.3%**。

难点在于没有人工标签。Zuora 的做法是：把线上 Sonnet 4.5 的 verdict 当作参考标准（reference）。他们部署了一个 **shadow agent** 挂在 AgentCore runtime 上，和生产 agent 一起接收同样的请求、同样把 trace 送进 AgentCore observability，但它的 verdict 不落到 on-call 工程师那里。**P2 召回率**的定义就是：线上生产 agent 判为 P2 的事故中，shadow agent 判成 P2 / P3 / P4 的比例（即不算「漏掉」）。

要用上这个信号，Zuora 要解决三个问题：

| 挑战 | 具体卡点 |
|------|---------|
| 没有可重放环境 | agent 跑的是每分钟都在变的遥测数据库，离线评测和 RL 都需要静态数据库 |
| harness 手工调太慢 | system prompt 里有一大段 instruction playbook，要找出「哪条指令导致漏掉 P2」得人肉读 trace、改 prompt、再评测 |
| 没有 RL 训练管道 | RL 需要任务数据集、reward 函数、同时跑推理和权重更新的 GPU 基础设施 |

## 技术架构拆解

### 核心设计决策

- **先做可重放，再谈优化**。第一步专门花力气重建 mock 环境，因为后面所有步骤（离线评测、RL rollout）都依赖「同样的输入能重跑一遍」。这是整篇文章的核心观点：*Make the environment replayable first*。
- **mock 环境不是录播**。lookup 类工具（租户详情、dashboard、查询模板）直接回放 trace 里记录的结果；但遥测数据库是**重建的冻结快照**，上面跑的是**真实 SQL 引擎**——所以 agent 发出的**新**但合法的 SQL 也能拿到有效结果，不是只能命中历史查询。
- **reference 不必是人**。没有人工标签时，把已经在线跑的生产 agent verdict 当参考答案，奖励信号由此而来。Zuora 明确说，这条经验打破了一个常见假设：「Many teams assume that RL requires a hand-built dataset.」
- **prompt 优化和 RL 是互补的，不是二选一**。prompt 优化改输入指令（不改权重、低风险、快），RL 改模型行为（按业务 reward 调权重）。两者叠上去是加法。
- **reward 用代码写，不用通用质量分**。CRE agent 用的是一个 code-based evaluator：把每条 verdict 和 Sonnet 4.5 生产 agent 的 verdict 对比，**向「抓到 P2」加权**——把自家业务指标直接做成评测器。
- **训练数据留在数据边界内**。文中声明 Zuora 数据留在其 AWS 数据边界内，未与模型提供方共享、未用于训练基础模型。

### 与前版/竞品的关键差异

| 维度 | 手工 harness 调优 | 本方案 |
|------|-----------------|--------|
| 找失败原因 | 人肉读 trace，猜是哪条指令漏掉 P2 | AgentCore 优化推荐分析 trace，找出拉低 evaluator 分数的失败模式，返回改写后的 system prompt 并**逐条解释改动** |
| 可优化的对象 | 只能改 prompt 文本 | prompt 之外还能推荐改进后的 **tool descriptions** |
| 评测依据 | 通用质量分 | 内置 evaluator / LLM-as-judge / code-based evaluator（需返回数值分数），可对齐业务指标 |
| 模型适配 | 换模型后只能重新调 prompt | 再加一筹多轮 RL 改权重 |

### 架构/信息流图

```
               生产请求 ──┬──> 生产 CRE agent (Sonnet 4.5) ──> verdict 告 engineer
                          └──> shadow agent (Qwen3.6-27B) ──> verdict 不告警
                                        │
                     trace 都进 AgentCore observability
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        ▼                               ▼                               ▼
  Step1 可重放 mock 环境       Step2 prompt 优化推荐           Step3 多轮 RL 训练
  ─ 冻结遥测 DB 快照            ─ traces + 当前 prompt          ─ 3098 训练 task + 快照存 S3
  ─ 真实 SQL 引擎                ─ 一个 target evaluator        ─ SageMaker AI Managed Trainer
  ─ lookup 工具回放 trace        ─ 返回改写 prompt + 理由        ─ 并行 mock session (AgentCore runtime)
  ─ 回放 ~6000 个 session       ─ 先 mock 里测再上线           ─ reward: Lambda 比对 Sonnet verdict
  ─ 保留 ~85% P2 模式                                            ─ 权重更新 → 下一批 rollout
```

**Step 3 的 RL 训练回路**：训练数据是 3,098 个训练 task，每个 task 配一份遥测数据库快照，都放在 S3。每个训练步，SageMaker AI Managed Trainer 读一批 task，把每个 task 作为一次 rollout 发到 AgentCore runtime 上的 mock agent。每个 task 在**独立的隔离 session** 里跑，多个 session 并行；每个 session 从 S3 载入自己的 DB 快照，然后逐轮跑 CRE 调查——发 prompt 给 policy model、拿下一个 action、对 mock 环境执行工具调用——直到给出最终 verdict。policy model 本身就是 SageMaker AI 服务的 Qwen3.6-27B，通过**OpenAI 兼容端点**暴露，agent 调它的方式和调任何 chat model 一样。agent 把最终 verdict 发给 AWS Lambda 里的 reward function，它和同一告警的 Sonnet 4.5 生产 verdict 比对、返回分数；trainer 用这一批 rollout 的 reward 更新 policy model 权重，下一批用更新后的 policy。这里的接入成本很低：**在 AgentCore runtime 上给 agent 入口加一个 decorator**，再准备数据集和 reward 函数，不需要改工具，也不需要另外搭训练 harness。

## 实用评估

### 结果数据（原文表格）

| 配置 | P2 召回（离线） | P2 召回（线上） |
|------|---------------|---------------|
| Qwen3.6-27B (base) | 55.6% | 45.3% |
| + 优化后的 system prompt | 74.2% | 60.0% |
| + 多轮 RL | 92.5% | 89.7% |
| + 两者 | **95.7%** | **93.3%** |

- **离线测试**：从训练里留出 **1,000** 个历史 session，在 mock 环境里重放，部署前做可复现的对比。
- **线上测试**：每个配置都部署到 shadow agent，接真实请求、查 Zuora 真实遥测数据库。

Zuora 的经验值是：prompt 优化带来 **15–20 个百分点**（绝对值）的 P2 召回提升，RL 再叠 **20–30 个百分点**。原文明确提醒这些数字**取决于他们自己的 agent、数据集和 evaluator，换别的配置会不一样**。

### 可观测的行为变化（trace 分析 / 均为原文数字）

| 变化 | base | 优化后 |
|------|------|--------|
| 会查近 30 天历史的 session 占比 | 30% | **99%** |
| 平均轮数 | 7.6 | 6.8（parallel 查询变多） |

RL 带来的行为改变：base 模型经常**发现了异常（如重复的指标尖峰）却不把它当事故**，RL 之后这类模式会被升级为事故；同时每个 session 的指标查询多了约 **44%**、更常搜 dashboard，但写的推理文字少了约 **36%**、引用的数字多了约 **70%**——更彻底、更简短、更有证据。

### 什么场景值得用

- **有持续线上流量、需要换模型降本**：先用 shadow 部署拿到对照，不必等人工标注积累。
- **判定标准可以确定性写出来**：本案例的 verdict 只有四个固定值，可以直接写 code evaluator；任何「输出是枚举 / 能对参考答案打分」的 agent 都适配。
- **agent 已经是多轮 + 工具调用的形态**：mock 环境的价值随「会话轮数 × 工具调用数」增长。

### 什么场景不值得用

- **没有可冻结的外部状态**：如果要查的是必须「实时」的数据库，冻结快照本身就失真；文中这个 mock 环境也**只保留了约 85% 的 P2 模式**，剩下的误差会传播到 RL 奖励。
- **reference 不可信**：这套流程把 Sonnet 4.5 的 verdict 当 ground truth，如果生产 agent 本身有系统性盲区，RL 只会把它固化。
- **reward 难以自动化**：如果不能把业务目标写成返回数值分数的函数，就只能退回到 prompt 优化这一步。
- **合规边界硬性禁止数据进云服务**：虽然原文强调数据留在 AWS 数据边界内、未用于训练基础模型，但整条链路依赖 AgentCore + SageMaker + S3 + Lambda +（可能的）Bedrock，自托管场景需要评估。
- **单点任务 / 短会话**：6–9 轮、20–30 次工具调用是这类方法起作用的土壤，简单任务上 mock 环境和 RL 的投入很难回本。

### 迁移成本

从「跑着某个模型 + 手改 prompt」到这套闭环，需要准备的清单：

1. **trace 采集**：把线上 session 的 span 收集起来（AgentCore observability 或自行上传 session spans）。
2. **mock 环境**：为每个 session 做 DB 快照 + 工具回放。这是**最大的一块工作量**，且原文没说具体怎么重建快照（`> TODO: 快照重建的具体做法与耗时，原文未给出`）。
3. **evaluator**：写一个 code-based evaluator，把「和参考 verdict 比对」并且「向关键 class 加权」的逻辑落成数值分。
4. **训练数据**：从 trace 生成任务集（本例 3,098 条）+ 每个任务配 DB 快照。
5. **reward 函数**：一个 Lambda 就行。
6. **训练入口**：在 AgentCore runtime 的 agent 入口加 decorator。

因此这条路**更像一次基础设施投资，不是给 prompt 加个工具**。优点是不需要改 agent 的工具层。

## 对你的意义

这篇是给「已经有生产 trace，但把它当日志放着」的团队的一份操作蓝图，值得读的地方不在工具，而在三个决策：

1. **把 trace 变成资产的第一道坎不是 RL，是可重放性**。没有可重放的 mock 环境，后面 prompt 优化和 RL 都无法建立「改一个东西、看指标变多少」的反馈。如果我们的采集类管线（VLA RSS、AI 日报、精选）想引入类似的自动优化，最先该投入的也是「能冻结并重放一次完整 run」的能力，而不是直接跳去训练。
2. **prompt 优化 15–20pp + RL 20–30pp 的层数顺序**值得抄：先做无训练、低风险的 prompt 优化拿到基线，再决定要不要上 RL。
3. **「用小模型换大模型」的可信路径是 shadow + 参考 verdict**：不是靠离线 benchmark，而是把两个模型的 verdict 在真实请求上并排比较。我们目前的多 agent（ai_app_monitor / ai_daily_pick / reports）切换模型时，可以照这个思路：用当前模型当 reference，影子跑一段时间再换。

建议：**立即读 + 观望工具链**。如果我们有带固定评测口径的 agent 决策（例如精选是否入选、watchdog 是否告警），可以先把 code evaluator 和 trace 重放做起来；专门上 SageMaker 多轮 RL 目前不着急，除非确认更换模型能省下显著成本。

## 关键代码/配置片段

原文没有给可执行的代码，只有接口级描述。以下是原文中明确提到的接入方式（非原文代码，是对文字的直接还原）：

```
接入多轮 RL 需要的三样东西（原文：
"You add a decorator to your agent's entry point on AgentCore runtime
 and prepare a training dataset and a reward function."）：

1) agent 入口加 decorator ──> 把 mock agent 暴露成训练时的 rollout 目标
2) training dataset ───────> 3,098 task + 每个 task 的 telemetry DB 快照，放 S3
3) reward function ────────> AWS Lambda：比对 final verdict 与 Sonnet 4.5 verdict，返回分数

policy model 的暴露方式（原文）：
"SageMaker AI serves Qwen3.6-27B, the model being trained, through
 an OpenAI-compatible endpoint. The agent calls it the same way that
 it calls any chat model."

prompt 优化推荐接口文档：
https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/recommendations-system-prompt.html

SageMaker AI 多轮 RL 文档：
https://docs.aws.amazon.com/sagemaker/latest/dg/model-customize-mtrl.html
```

> TODO: 具体 harness 代码、奖励函数实现、以及 mock 快照的重建脚本原文均未公开，需查阅上两篇官方文档。

---
[← Back to Deep Dives](./README.md)
