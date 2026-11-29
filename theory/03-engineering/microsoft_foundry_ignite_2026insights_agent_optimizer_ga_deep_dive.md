---
auto_generated: true
generated_at: "2026-11-29T05:45:56Z"
source_url: "https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/"
signal_type: "significant_update"
---
# 生产 trace 变成可测的修复项：Microsoft Foundry Ignite 2026 的 Agent 持续改进闭环 (From Traces to Testable Fixes: Foundry's Continuous-Improvement Loop)

> 🔍 本文由 Moltbot 自动生成 | 2026-11-29
>
> **项目/工具**: Microsoft Foundry（Foundry Agent Service + Agent Optimizer + Evaluation）
> **链接**: https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/
> **核心定位**: 把「生产 trace 里反复出现的失败」自动转成「可评测、可对比、可回滚的候选修复」，形成 Observe → Evaluate → Optimize → Train 的闭环；Agent Optimizer 从不自动改生产 agent。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句話定位**：Foundry 在 Ignite 2026 把原本分散的 tracing、evaluation、optimizer 串成一条流水线，核心动作是「Insights 发现的问题一键送进 Agent Optimizer 跑候选修复」。
- **现在值得用吗**：看你是否有**已上线的 agent 和可用的 trace 数据**——有的话，"从 trace 学技能"（Skill optimization）是目前最实用的一环；没有生产流量的团队暂时没有多少杠杆。
- **适合场景**：已经在 Azure 上跑 agent、有 Application Insights 遥测、被「同一个坑反复踩」折磨的团队；需要多轮对话级评测而非单轮打分的团队。
- **不适合场景**：不想绑定 Azure 生态 / 数据不能出境的团队；纯本地推理、没有云端 trace 的项目；把优化完全交给机器、不想人工审批的团队（官方明确不做自动变更）。
- **与 LangSmith / Langfuse / Braintrust 的核心差異**：那些工具擅长「观测 + 评测」，Foundry 这次补上的是「评测结论 → 候选修复 → 对比基线」的最后一公里，但代价是绑定 Azure 托管与计费体系。

## 是什么 / 解决什么问题

Agent 上生产后最常见的困境是两个：**知道它哪里错了，但不知道怎么修**；**知道大概该改指令/改工具描述，但改完没有可信的对照**。过去这条路要靠人手工从 trace 里挑样本、拼评测集、写 prompt、跑对比，一轮下来往往是几天的工作量。

Foundry 在 Ignite 2026 的更新把这条路径产品化了。按官方描述的闭环：

1. **Establish**：先定义「好答案」长什么样（rubric / 标注数据）。
2. **Observe**：Insights 把生产 trace 聚合成「可执行的发现」——哪里在失败、哪个工具被误用、成本堆在哪里。
3. **Optimize**：把某个反复出现的发现送进 Agent Optimizer，对评测集跑候选修复。
4. **Validate & Repeat**：候选 vs 当前基线对比，人决定是否上线；上线后的版本成为下一轮的基线。

这次更新的实质是**把"观测"和"优化"之间的接口打通**，同时把评测体系从「单轮打分」推进到「多轮对话级 + 音频级 + rubric 可检查」。

从状态看，这轮更新的成熟度分层很清楚：

| 能力 | 状态 |
|------|------|
| Insights（生产信号，含 LangGraph/LangChain/CrewAI 外部 agent） | GA |
| Multi-turn evaluation（多轮对话评测） | GA |
| Human-in-the-loop 标注 / rubric evaluators | Preview |
| Insights → Agent Optimizer 直连、cost optimization | Preview |
| Skill optimization（从 trace 学技能） | Public preview |
| Programmed Training（自定义训练循环） | Public preview |

**判断**：真正能立即用的是前三行（GA），而最有产品想象力的是 Skill optimization——但它仍是 preview。

## 技术架构拆解

### 核心设计决策

- **人必须在回路里**：官方反复强调 "Agent Optimizer never changes a production agent automatically"。所有优化产物都是"候选"，需人工对比后再 promote。这是对 agent 可靠性现实的诚实承认，也避免了自动化 refactor 带来的不可控风险。
- **评测粒度跟随失败模式**：官方给出的理由是 "Multi-turn evaluation scores whole conversations rather than single responses, which is how most agents fail in practice"——agent 的失败往往在对话中累积，单轮打分抓不住。
- **安全评测拆成两个独立指标**：Safety rubric 分别报告 `disallowed_behavior_violated` 和 `allowed_behavior_violated`，让「过度拒答」不再被一个漂亮的 safety 分数掩盖。这是一个细节上很实在的设计。
- **技能是纯文本、不可触碰模型权重**：Skill optimization 只产出 plain-text Agent Skills，**不改 model weights、不改 tools、不改 system prompt**。这条边界让它可以安全地在生产环境打开，也让它的能力上限被钉死在「模型够强、工具没问题」的前提下。
- **可回滚优先**：被接受的 skill 是 immutable 且 versioned，方便回退。

### 与前版/竞品的关键差异

| 维度 | 一般观测平台（LangSmith/Langfuse 等） | Foundry Ignite 2026 |
|------|------------|------------|
| 主战场 | 观测 + 评测 + 数据集 | 观测 + 评测 + **候选修复生成** + 训练 |
| 修复动作 | 人工改 prompt / 改代码 | Insights 发现可直接送进 Optimizer 跑候选 |
| 评测粒度 | 以单轮/单 trace 为主 | 多轮对话、音频原地评测 |
| 判定器成本 | 通常用大模型当 judge | Decision-1 judge（只出概率，无解释） |
| 模型层 | 不绑定 | 可优化 instructions / tool descriptions / model selection |
| 迁移性 | 与云厂商解耦 | 深度绑定 Azure（Application Insights、Entra、AKS 等） |

### 架构/信息流图

```
生产 agent ──(OTel traces)──► Application Insights
                                      │
                                      ▼
                              Insights（聚类失败/误用工具/成本热点）
                                      │  发现
                                      ▼
                       Agent Optimizer（候选：指令/工具描述/模型选择/技能）
                                      │
                            ┌─────────┴──────────┐
                            ▼                    ▼
                   Baseline vs Candidate   Skill versions（不可变、可回滚）
                            │
                            ▼
                   人工对比 → 决定是否 promote → 成为新基线
                            │
                            └──► 下一轮 Observe
```

## 实用评估

### 什么场景值得用

- **已上线且被同一类 bug 反复困扰的 agent**：Insights 的聚类能力正好对应这类问题——把零散 trace 收敛成少数几个"发现"，再送进 Optimizer 跑候选，比人工翻日志高效得多。
- **对话型 / 语音型 agent**：多轮评测 GA、音频级四种对话评测（Task Completion / Groundedness / Customer Satisfaction / Coherence Audio）是这轮更新里相对少见的实用能力——直接对录音打分，不需要先转写。
- **非 Foundry 上跑的 agent 也想借这套评测**：External-agent registration GA，只要把 OTel trace 送进 Application Insights 并带 `gen_ai.agent.id` 属性即可用 Insights / 持续评测（但 Foundry 只给建议，不能改外部 agent 的代码）。
- **想省钱又不想降质量**：cost optimization（preview）会找更便宜但仍满足质量线的配置；Model router 的 `model="auto"` 让每个请求动态选模型，两者分工不同（一个是"发布什么配置"，一个是"这个请求谁来答"）。

### 什么场景不值得用

- **没有生产流量的新项目**：整个闭环的燃料是 trace。没有真实对话，Insights 无从聚类，Skill optimization 无从学习。
- **数据不能出 Azure / 需要网络隔离**：Decision-1 judge preview **不支持** network-isolated 项目；很多功能依赖 Application Insights 与托管评测模型。
- **需要 judge 给出理由**：Decision-1 judge 只返回概率，**不生成解释**。如果你依赖 LLM-as-judge 的解释来定位问题，这个选择会削掉信息。
- **想完全自动化**：不自动改生产是硬设计，团队必须有人负责审批。
- **工具本身坏了 / 模型能力不够**：官方明说 "a skill can't fix a broken tool, missing data access, or a model that isn't capable enough"——技能优化不是万灵药。

### 迁移成本

- 从自建 tracing 迁到 Foundry：需要把 OTel trace 接入 Application Insights（外部 agent 需加 `gen_ai.agent.id` 属性、需要 Foundry User + Monitoring Reader 权限）。
- 平台内 prompt agent 用 portal 流程即可；**hosted agent 需要做 optimizer-ready 集成**（`load_config()` 一类），这是最实际的工程量。
- CLI 侧需要 `azd ai agent` + `azure-ai-projects >= 2.11.0`；评测侧 Decision-1 judge 需 `azure-ai-evaluation >= 1.18.12`。
- 预估：一个已成熟的中等复杂度 agent，接入 trace + 基���评测集大约数天到两周（取决于现有可观测性水平）；TODO: 官方未给出明确的迁移工时指引。

## 对你的意义

如果你在追踪「Agent 工程化」这条线，这篇的价值不在具体功能清单，而在**它揭示的产品方向**：头部云厂商开始把"agent 质量工程"当作独立品类来做，而不再是附属于 LLM 观测。

值得借鉴的三个模式，即使你不用 Azure：

1. **"发现 → 候选 → 对比基线"作为一等公民**：把修复动作和评测动作做成一次运行、一个可对比的对象，而不是散落在 notebook 里。
2. **技能（plain-text）作为独立可版本化的产物层**：在 prompt、工具、权重之外多一层"可回滚的经验沉淀"，这个分层很干净。
3. **多轮/音频级评测**：单轮评测的盲区在对话 agent 上非常明显，这是个该提前补的坑。

具体建议：**观望 + 借鉴架构，不急于迁移**。如果你手上有 Azure 侧项目，可以先用免费的 Insights + External-agent registration 做一轮基线评测，感受 trace 聚类的实际质量；Skill optimization 等它转 GA 再看。

## 关键代码/配置片段

外部 agent 注册（官方示例，需 `azure-ai-projects >= 2.11.0`）：

```python
from azure.ai.projects.models import ExternalAgentDefinition

project.agents.create_version(
    agent_name="contoso-trip-planner",
    definition=ExternalAgentDefinition(otel_agent_id="contoso-trip-planner"),
)
```

Skill optimization 任务配置（官方 YAML 示例片段）：

```yaml
target_configuration:
  type: foundry_agent
  name: support-agent
  version: "3"
optimization_configuration:
  type: skill_optimization
  context:
    - type: agent_traces
      trace_window:
        type: fixed
        start_time: 1792454400   # Unix 秒，含起点
        end_time: 1793059200     # Unix 秒，不含终点
        max_traces: 20
```

提交与查看：

```bash
azd ai agent optimize --config "./skill-optimization.yaml" \
  --project-endpoint $ProjectEndpoint --no-wait
azd ai agent optimize status `JobId --project-endpoint `ProjectEndpoint --watch
```

⚠️ 注意：`trace-derived evaluation data isn't independent held-out evidence`——从 trace 生成的评测数据不能当作独立留出证据。另外 `Succeeded` 只代表 job 跑完，**不代表候选优于基线**。

---
[← Back to Deep Dives](./README.md)
