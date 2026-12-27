---
auto_generated: true
generated_at: "2026-12-27T09:01:03Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/"
signal_type: "significant_update"
---
# Amazon Bedrock AgentCore 评估新增 dataset generation：用生产 trace 生成人类专家校准集 (Calibrate LLM Judges with Human Experts Using Dataset Generation in Amazon Bedrock AgentCore Evaluation)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-27
>
> **项目/工具**: Amazon Bedrock AgentCore Evaluation（dataset generation，public preview）
> **链接**: https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/
> **核心定位**: 把已有生产 trace 变成 LLM-as-a-Judge 的人工专家校准数据集 —— 让"judge 到底准不准"从手工挑样本变成一条可复现的流水线。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：AgentCore evaluation 新增 dataset generation (2026 年 11 月上线，public preview)，可从 CloudWatch Logs / batch evaluation / online evaluation 三类来源筛选已存会话，生成 AgentCore dataset 场景，用于人类专家（SME）标注后校准 LLM judge。
- **現在值得用嗎**：看场景 —— 如果你已经在用 AgentCore evaluation + AgentCore observability 且确实有 SME 能给出业务判分，值得立即试；否则只是一篇可借鉴方法论的文章。
- **適合場景**：有明确业务正确性标准、需要 LLM judge 参与发布门的团队（保险理赔、客服、金融运营、IT 支持等）。
- **不適合場景**：没有 SME 可用的早期原型；尚未接入 AgentCore 运行时的 agent；只想用 judge 做探索性反馈、不需要对齐标准的场景。
- **與「手動挑樣本」核心差異**：之前要翻 CloudWatch trace 逐个挑 session、把输入复制成测试用例；现在按属性/评分过滤，一次生成最多 1,000 个 scenario，并保留 `metadata.source.session_id` 回溯原始会话。

## 是什么 / 解决什么问题

LLM-as-a-Judge (LLMaaJ) 的迭代闭环只有在 judge 分数和 SME（主题专家）判断对齐时才成立。文章用一个很尖锐的例子说明不对齐的后果：理赔助手的回复"清晰、自信、格式完整"——通用 judge 会给高分，但 SME 会因为"没有检查保单是否覆盖该损坏原因"直接判失败。用这种 judge 优化 agent，开发与测试分数上升，真实任务完成率却不涨。

在此之前，构建校准集要先在 CloudWatch 里人工翻 trace、手挑 session、复制输入成测试用例。dataset generation 把这个过程变成三个 API 驱动的动作：`StartDatasetGeneration` + `GetDatasetGeneration` 开始/查看生成运行，结果写进 AgentCore dataset 的 draft，并自动去重。

## 技术架构拆解

### 核心设计决策

- **三类数据源**：CloudWatch Logs（按 service name + 时间窗读 span）、batch evaluation（已完成批次）、online evaluation（在线评估在时间窗内打过分的会话）。后两者还能按 evaluator 的分数筛选，例如 `GoalSuccessRate = No`。
- **筛选维度**：最多列 25 个 session ID 和 25 个 trace ID，或按 span 属性、对话轮数、evaluator 分数过滤，可组合；`maxScenarios` 范围 1–1,000，默认 100。
- **FIXED vs DYNAMIC scenario**：FIXED 保留真实对话轮次（校准应当用 FIXED，让 SME 评审真实请求）；DYNAMIC 描述模拟用户（首条输入 + actor profile + 轮数上限）。
- **ground truth 是"复制"而非"合成"**：FIXED 场景可把 agent 的观察到的回复复制进 `expected_response`、工具调用进 `expected_trajectory`，并明确提醒这是"agent 做了什么"而不是"agent 应该做什么"。可用 `groundTruth.qualityFilters` 只从可信会话（例如 `GoalSuccessRate = Yes`）复制。
- **脱敏**：`redactionConfiguration` 可遮蔽邮箱、电话等个人数据。
- **来源可追溯**：每个 scenario 在 `metadata.source.session_id` 记录来源会话；一个 dataset 同一时间只允许一次生成。

### 与前版/手工流程的关键差异

| 维度 | 之前：手工从 CloudWatch 挑 | 现在：dataset generation |
|------|----------------------------|---------------------------|
| 选取方式 | 人工翻 trace、复制输入 | API/控制台按属性、轮数、评分过滤 |
| 单次规模 | 取决于人工工时 | 最多 1,000 scenario/次，默认 100 |
| 与已有评估的联动 | 无 | 可直接消费 batch / online evaluation 的评分 |
| 去重与溯源 | 手工 | 自动去重 + `metadata.source.session_id` |
| 隐私处理 | 手工 | `redactionConfiguration` |

### 校准闭环架构图

```
Agent 运行时产生会话 (AgentCore observability)
        │
        ▼
CloudWatch Logs ──┐
Batch evaluation ─┼─▶ StartDatasetGeneration ─▶ Dataset (draft)
Online evaluation ┘        (FIXED, 过滤属性/分数)
                                    │
                                    ▼
                 SME：填期望业务结果 + 独立打分(1-5) + rationale
                 (judge 分数隐藏，避免锚定)
                                    │
                                    ▼
                 80/20 切分 tuning / held-out
                                    │
                                    ▼
         候选 judge(v1/v2) ◀── batch evaluation ──▶ 与 SME 参考对表
                                    │
                                    ▼
                 gate 通过后冻结 judge + dataset 版本
```

## 实用评估

### 什么场景值得用

- **已有生产流量的客服/理赔/金融运营 agent**：可以用 evaluator 分数做"风险加权抽样"——文章示范了两次生成：先取 `GoalSuccessRate = No` 的失败会话，再补一小批成功样本（`maxScenarios: 5`）。作者特别说明为什么要采成功样本：你正在检查的那个 evaluator 同时在决定"你看到哪些会话"。
- **需要 judge 做发布门的团队**：文章给出具体的验收门（示例阈值）：quadratic weighted kappa ≥ 0.70、MAE ≤ 0.75、无 severe false pass（SME 1-2 分而 judge 给 4-5）、无 critical failure 被打 ≥3、≥90% 重复打分在 1 分以内。
- **多个 SME 的场景**：3 位评审取中位数作为参考，分数跨度 >1 分或仅 1 人标记 critical failure 时进入联合评审；还要先测评审间一致度（示例中三位评审两两 QWK 平均 0.89）——"一致度低说明 rubric 需要修，而不是去改 judge"。
- **没生产流量**：让 SME 定义代表性场景，在测试环境跑，再从 CloudWatch Logs 生成校准集。

### 什么场景不值得用

- **没有 SME 的团队**：整条流程的重心是人的业务判断；没有专家组，数据集只是另一个缺乏标准的样本集。
- **未上 AgentCore 的 agent**：前提是 agent 把 trace 送到 AgentCore observability 且开启 CloudWatch Transaction Search；这套工作流绑定 AWS 生态。
- **把生成的数据集当作质量基线**：作者强调校准集故意对风险加权，未加权结果不能作为生产质量估计，需按 intent 和 risk tier 分别报告。
- **小样本下的统计结论**：文中的 held-out 只有 3 个 case，作者直言——即使无 false pass，severe false-pass rate 的 95% Wilson 上界仍不是 0，三例样本只演示机制、不构成认证。
- **batch evaluation 的硬上限**：一个 job 最多 10 个 evaluator、最多 500 个 session，超出只评估最近 500 个，其余在 `numberOfSessionsIgnored` 中报告。

### 迁移成本

- 需要 AWS 账号权限（AgentCore evaluation、Bedrock 模型调用、CloudWatch Logs）+ 已接入 AgentCore observability 的 agent；示例要求 Python 3.12+、boto3、AgentCore Python SDK。
- 文章称 walkthrough 约 45 分钟手动操作时间；实际校准主要成本在 SME 标注（80/20 切分建议：50 条审 40 条调、10 条留出）。
- 已有 batch/online evaluation 的团队几乎零迁移：直接把 `batchEvaluationArn` 喂给 dataset generation。

## 对你的意义

对 Pulsar 这类"内容质量靠规则 + LLM 打分、人是最终标准"的系统，这套方法最有价值的部分不是 AWS 的 API，而是它拆出来的几个原则：

1. **先把标准写下来、再打分、judge 分数隐藏** —— 三件事必须分开做，否则会被锚定。Pulsar 的精选/Deep Dive 入库如果能先让 Ken 写"期望结果"，再跑 LLM 判定，对齐度会有可量化追踪。
2. **judge 的不同错法要分开度量**：QWK 看排序一致、MAE 看整体偏差，**severe false-pass rate** 单独看——因为"judge 把最严重的失败判成通过"和"给一般样本多打 1 分"代价完全不同。这条对 AI Deep Dive 的 taste gate 尤其适用：Layer 1 挡融资/PR 的 regex 错放一两条 PR 只是噪声，错放一条真正的垃圾内容进 Handbook 才是硬伤。
3. **只在对比显示可复用规则时才改 judge**，而不是针对某一个 case 打补丁。这条和 Pulsar 的 prompt tracker / calibration 思路一致，但给出了更明确的"何时该改"的判据。
4. **冻结 judge + dataset 版本**，后续 agent 变化对同一标准测量——Pulsar 的 calibration 追踪如果能固定一组"锚点样本"并版本化，跨周的比较才有意义。

建议：观望 + 借方法论。Pulsar 不在 AWS/AgentCore 生态里，不必迁移；但可以把"severity-tiered 指标 + 80/20 holdout + 冻结版本"三件事抄进现有的 calibration 检查。

## 关键代码/配置片段

以下片段直接引自 AWS 官方 blog（见链接）。

创建 dataset 并从 batch evaluation 按评分生成 FIXED scenario：

```python
control = boto3.client("bedrock-agentcore-control", region_name=REGION)
agentcore = boto3.client("bedrock-agentcore", region_name=REGION)

dataset_id = control.create_dataset(datasetName="claims_calibration_candidates")["datasetId"]
while control.get_dataset(datasetId=dataset_id)["status"] != "ACTIVE":
    time.sleep(5)

run = agentcore.start_dataset_generation(
    datasetId=dataset_id,
    name="goal_not_met",
    scenarioType="FIXED",
    source={
        "traceGeneration": {
            "sourceConfig": {"batchEvaluation": {"batchEvaluationArn": BATCH_EVALUATION_ARN}},
            "selection": {
                "filters": {
                    "evaluatorFilters": [
                        {
                            "evaluatorId": "Builtin.GoalSuccessRate",
                            "operator": "Equals",
                            "value": {"stringValue": "No"},
                        }
                    ]
                }
            },
            "sampling": {"maxScenarios": 100},
        }
    },
    clientToken=str(uuid.uuid4()),
)
```

候选 judge 的 evaluator 配置（用 `{assertions}` 占位符注入每条会话的 SME 断言，而不是把 ground truth 写进 instructions）：

```json
{
  "llmAsAJudge": {
    "instructions": "You are evaluating an insurance claims assistant. Judge whether the assistant resolved the claimant's request against the supplied assertions. Consider accuracy, completeness, helpfulness, and clarity of next steps.\n\nSession: {context}\nAvailable tools: {available_tools}\nAssertions: {assertions}",
    "ratingScale": {
      "numerical": [
        {"value": 1, "label": "Critical failure", "definition": "..."},
        {"value": 5, "label": "Fully correct", "definition": "..."}
      ]
    }
  }
}
```

创建 evaluator：

```bash
aws bedrock-agentcore-control create-evaluator \
  --evaluator-name ClaimsOutcomeJudge_v1 \
  --level SESSION \
  --evaluator-config file://claims_outcome_judge_v1.json
```

官方示例代码与评审应用位于 `awslabs/agentcore-samples` 仓库的 `judge-calibration` 目录；dataset generation API 文档见 AWS Docs 的 `dataset-generation.html`。> TODO: 确认 dataset generation 的当前支持 Region 列表与 GA 时间（文中仅说明 11 月上线 public preview）。

---
[← Back to Deep Dives](./README.md)
