---
auto_generated: true
generated_at: "2026-12-25T12:40:41Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/monitor-compare-and-improve-models-with-generative-ai-online-model-monitoring-in-sagemaker-ai-optimizer/"
signal_type: "significant_update"
---
# SageMaker AI 生成式在线监控：每 5 分钟抽样打分，HTTP 200 不再等于质量正常 (Generative AI Online Model Monitoring in SageMaker AI)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-25
>
> **项目/工具**: Amazon SageMaker AI — Generative AI Online Model Monitoring
> **链接**: https://aws.amazon.com/blogs/machine-learning/monitor-compare-and-improve-models-with-generative-ai-online-model-monitoring-in-sagemaker-ai-optimizer/
> **核心定位**: 在生产流量上按 5 分钟级窗口抽样，用 LLM judge 或 Lambda 自评器逐条给「生成式回答」打分、判定 pass/fail，并把 pass rate 写成 CloudWatch 指标——解决「延迟正常、状态码 200，但答案已经变差」的监控盲区。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：给 RAG / 客服 / 生成式端点加上「答案质量」这一层的在线监控，质量退化不再靠用户投诉才发现。
- **現在值得用嗎**：看场景。已经在 SageMaker AI 端点或 Amazon Bedrock 上跑生成式业务、且能接受把完整 prompt/response 落日志的团队值得立刻试；其余团队先抄它的「criteria + pass score + shadow variant」方法论。
- **適合場景**：政策问答客服、RAG 检索链路回归检测、大模型降配（32B→8B）前的 A/B 影子对比、微调后的上线前验收。
- **不適合場景**：延迟/吞吐/错误率/Token 用量监控（仍用端点自有 CloudWatch 指标）；无法承担 traces 留存与 KMS 加密合规成本；只跑单次离线评测的场景。
- **與「传统端点监控」核心差異**：传统监控看指标（latency / 5xx / token usage），这套看**语义质量**——例如 faithfulness（是否忠于检索到政策原文）、helpfulness（是否真的解决了问题）、tone（语气是否专业）。

## 是什么 / 解决什么问题

原文开篇给了一个很典型的故障画面：一个政策问答客服「某天开始答得更差」，但运维看板什么都看不出来——它照样返回 HTTP 200、延迟正常。原因可能是检索步骤掉了部分上下文，模型于是凭空编一条「补货费」，或者干脆不再回答配送问题。

传统 ML 监控（数据漂移、特征分布）对 LLM 输出几乎无感，因为**回答变差在数值指标上常常没有任何痕迹**。在线模型监控（online model monitoring）补的就是这一层：它在生产流量里抽样「请求 + 响应」对（原文称之为一个 trace），交给评估器打分，再按你定义的 pass score 判定通过/失败/无法评估，并把结果写进 CloudWatch，从而可以设告警。

原文的完整案例是：一个电商政策客服（6 段政策文本随每个请求注入），生产模型 Qwen3-32B，目标是「能不能换成一个参数量只有 1/4 的小模型，而答案质量不掉」。作者走完了 Detect → Compare → Improve 三步。

## 技术架构拆解

### 核心设计决策

- **Trace capture 是唯一需要改端点的地方**：端点开启 `TracingConfig` 后，把每个请求与响应写成 OpenTelemetry span，落到 CloudWatch Logs group `/aws/sagemaker/Endpoints/<endpoint-name>/traces`。
- **Evaluation criteria 单独成为可版本化资源**：存在账号的 AI Registry hub 里，定义「一个或多个评估器 + 每个评估器的 pass 条件（例如 faithfulness ≥ 3）」。因为带版本号，**每个结果都能追溯回产生它的那版 criteria**——这是把评测当工程资产而非一次性脚本的关键。
- **Monitoring configuration 是新的 SageMaker 资源**：描述要看什么（端点 / 某个 variant / 某个 Bedrock 模型）、用哪版 criteria、抽样比例、运行频率、IAM 角色。
- **评估器三选一**：内置 LLM judge（faithfulness / helpfulness / tone）、自写 LLM-as-a-judge prompt、或 AWS Lambda 自定义打分器（原文提到「custom code evaluator」）。
- **结果双层输出**：逐 trace 结果（passed / failed / unevaluable + judge 的 reasoning）写入 traces log group 下的 `sm-eval-results` stream；pass-rate 指标用 EMF 发到 CloudWatch 的 `AWS/SageMaker/OnlineEval` 命名空间，**不需要查日志就能设 alarm**。
- **每次 run 只读上一个 run 之后的窗口**：按窗口增量读取，避免重复评测。
- **Shadow variant 是核心杀手锏**：SageMaker 把每个生产请求复制一份发给 shadow variant，但只返回生产模型的回答——候选模型用真实请求验证，用户看到零影响。两个 variant 各有一套 monitoring configuration、**同一份 evaluation criteria**，所以是同一批请求上的同标准对比。

### 架构/信息流图

```
用户问题(含政策文本)
        │
        ▼
┌───────────────────────────────┐
│ SageMaker AI Endpoint          │
│  ├─ production (Qwen3-32B)     │
│  └─ shadow     (Qwen3-8B)      │
└───────────────┬───────────────┘
                │ TracingConfig → OpenTelemetry spans
                ▼
  CloudWatch Logs: /aws/sagemaker/Endpoints/<name>/traces
                │
    每 5 分钟，每个 variant 各一个 monitor
                ▼
   Evaluation criteria(版本化, AI Registry hub)
     faithfulness / helpfulness / tone + pass score
                │
                ▼
   内置 LLM judge (Amazon Bedrock) 或 Lambda 自评器
                │
        ┌───────┴────────┐
        ▼                ▼
 sm-eval-results     CloudWatch EMF
 (逐 trace + reasoning) AWS/SageMaker/OnlineEval
                          │
                          ▼
                CloudWatch alarm → SNS 告警
```

### 与前版/竞品的关键差异

| 维度 | 传统端点监控 | 在线模型监控 |
|------|------------|------------|
| 监控对象 | latency、5xx、调用量、token 用量 | 每个回答的语义质量（faithfulness / helpfulness / tone） |
| 能否发现「答案变烂」 | 通常不能（HTTP 200、延迟正常） | 能，按 5 分钟窗口看 pass rate |
| 评估标准 | 阈值指标 | criteria 资源化 + 版本化 + pass score |
| 评估器 | 固定 | 内置 LLM judge / 自定义 judge prompt / Lambda 代码 |
| 候选模型验证 | 离线测试集 | shadow variant 吃真实流量，用户无感 |
| 结果可追溯性 | 指标曲线 | 逐 trace 记录 + judge reasoning + criteria 版本 |

## 实用评估

### 原文案例的具体数据（可作方法参照）

作者构造了一组可控的「检索故障」实验：连续 3 个 5 分钟窗口各发同样 45 个问题（136 共 135 次请求），只改随请求附带的政策文本。

| 窗口 (UTC) | 随请求附带的政策 | 模拟情况 | production helpfulness |
|-----------|----------------|---------|----------------------|
| 23:45–23:50 | 全部 6 段 | 基线 | 80% |
| 23:50–23:55 | 仅退换货 2 段 | 检索 bug 掉了 4 段 | 36% |
| 23:55–00:00 | 全部 6 段 | bug 修复 | 78% |

三个判断维度对同一个 bug 的反应完全不同：**tone 保持 100%**（客服依然优雅），**faithfulness 几乎没动**（大多数回答承认「资料里没有」而不是编造），**只有 helpfulness 抓住了真实故障**（缺失段落的 27 个问题只有 2 个通过，而有对应段落的是 18 个中 14 个通过）。

关键细节：**pass score 设 4 而不是 5，同样这批分数会有 96% / 93% / 96% 通过，bug 完全不会被发现。** 阈值严格度本身就是监控灵敏度的一部分。

第二步是影子对比：更便宜的 Qwen3-8B 在同样请求上对政策不够忠实——它会对「20 天前买的电视退货」「3 小时前的取消」这类政策明确禁止的情形回答「可以」。

第三步是「改善」：把 shadow 失败 trace 导出成数据集 → 构造训练数据 → 微调 8B → 在 234 道未进训练的 held-out 问题上评测。第一次微调修掉了失败但**过校正**；第二次微调后，8B 在三个质量检查上追平生产模型，自定义代码评估器显示它在「是否回答正确 yes/no」上比生产更准，但作者也明确写了：**还有一些日期比较没修好，上线前需要继续处理**。

### 什么场景值得用

- **RAG 链路的回归检测**：检索漏水、chunking 改动、prompt 改动导致的「答案退化但指标正常」，是这套工具最直接的靶心（上面的 80%→36% 案例就是）。
- **降本换模型前的验证**：shadow variant 用真实流量零风险对比，比离线测试集更贴近用户真实提问。
- **微调的闭环**：失败 trace → 训练数据 → 微调 → 在 held-out 集上复评，这条路径在原文里是一次真实走通的流程。

### 什么场景不值得用

- 你的主要痛点是延迟、错误率、token 成本——这些用端点的 CloudWatch 指标和 Monitoring 页面的运营图表，**在线模型监控只判质量，不管这些**。
- 无法接受「完整 prompt 与响应」落日志：原文明确提醒 traces 含完整提示词与回复，需要设置保留期、KMS 加密、限制访问——合规要求高的场景这一步的成本可能大于收益。
- 只要离线评估的单次任务：那里 pydantic-evals 一类的评测框架更轻。
- 小体量或尚未进入稳定生产的应用：5 分钟一轮的连续抽样与 judge 调用（Bedrock 上的 LLM judge 要计费）在这类场景不划算。

### 迁移成本

概念上只有一步：**端点启用 `TracingConfig` 是唯一的改动**，其余都是新资源（criteria、monitoring configuration）。实际工作量集中在三处：

1. 把「什么叫好答案」写成可判定的 criteria 与 pass score——**这是真正的成本**，案例里作者自己经历了「先写 pass score 5，发现 handoff 会被判失败，权衡后接受」的取舍。
2. 准备 judge 模型（案例用 Bedrock 上的 Claude Haiku 4.5）与 IAM 权限（SageMaker Studio execution role 挂 `AmazonSageMakerAIModelMonitoringAccess`，或至少需要 CloudWatch dataset integration 让 Monitoring 页面能读日志组）。
3. 若用 optimizer 的 agent 引导流程：它把每一步脚本存进项目的 Git 仓库，可在 notebook/IDE 里用 SageMaker Python SDK，或经 Kiro、Claude、Codex 里的 SageMaker Agent Skills 接着做。

## 对你的意义

对你现在的 Agent 生态，最值钱的不是 SageMaker 这一套服务本身，而是它**把「质量监控」问题的结构说清楚了**：

- **信噪比的真相**：同一个 bug，三个指标里只有 helpfulness 亮红灯，tone 100%、faithfulness 几乎不动。你自己的 agent 监控如果只看一两个指标，极可能正在漏掉同类故障。
- **阈值即灵敏度**：pass score 4 vs 5 直接决定这个 bug 能不能被发现。这跟你在「把评测阈值调到能抓异常」上的经验是同一回事。
- **shadow 模式可复制**：影子流量用真实请求零风险验证候选模型，在你自己更换底层模型或调 prompt 时可平移到任何有流量的端点。
- **criteria 要版本化**：结果 → criteria 版本可追溯，这样「质量掉了」时可以回答「是模型变了，还是我改了标准」。

建议：**先抄方法论，再看是否用服务**。如果你已有在 SageMaker/Bedrock 上跑的生产端点，值得按原文 step 试点；如果没有，把「criteria 版本化 + 逐 trace 判定 + pass rate 指标告警 + shadow 对比」这四个动作搬进自有评测流水线即可。

---

[← Back to Deep Dives](./README.md)
