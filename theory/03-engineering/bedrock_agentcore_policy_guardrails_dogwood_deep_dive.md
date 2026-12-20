---
auto_generated: true
generated_at: "2026-12-20T09:00:49Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/introducing-support-for-new-effects-with-amazon-bedrock-guardrails-in-amazon-bedrock-agentcore-policy-authoring/"
signal_type: "significant_update"
---
# Bedrock AgentCore Policy 接入 Guardrails：自然语言写策略，编译成 Dogwood 运行时拦截工具输出 (Guardrails Effects in Amazon Bedrock AgentCore Policy: Natural-Language Policies That Redact, Withhold, or Interrupt Tool Output at Runtime)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-20
>
> **项目/工具**: Amazon Bedrock AgentCore Policy（基于 Dogwood 治理语言 + Amazon Bedrock Guardrails）
> **链接**: https://aws.amazon.com/blogs/machine-learning/introducing-support-for-new-effects-with-amazon-bedrock-guardrails-in-amazon-bedrock-agentcore-policy-authoring/
> **核心定位**: 把"内容安全护栏"从模型 API 层下沉到 Agent 运行时策略层——不仅管请求/响应，还能检查**工具返回值**后再交给 Agent，并新增四种处置动作（脱敏输入、脱敏输出、整段扣留、中断流式输出）

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：AgentCore Policy 在原有 permit / forbid（允许 / 禁止）之外，新增 4 种由 Bedrock Guardrails 驱动的 effect：`redactInput`、`redactOutput`、`suppressOutput`、`interruptOutput`，可在运行时脱敏敏感信息、扣留整段回复或中断流式响应，单个条目可以是**工具输出**也可以是**模型输入/输出**。
- **現在值得用嗎**：看場景——如果你在 AWS 上跑多工具 Agent，且担心"工具返回里夹带 PII / 提示注入"或"流式输出发了不该发的东西"，这是目前少见的在**运行时按主体+动作+字段粒度**拦截的托管方案；不在 AWS 体系内则参考价值大于实用价值。
- **適合場景**：金融/客服类 Agent（要按调用方身份差异化脱敏）、工具返回不可信（工单备注、用户输入回显）、需要可审阅的声明式策略。
- **不適合場景**：非 AWS 部署的 Agent、想靠它替代授权（authorization）控制的人、需要拦截**工具副作用**（如撤销已发出的退款）的人。
- **與之前核心差異**：之前只支持工具输入限制、时间约束、语义内容检查；现在 Guardrails 可检查到**工具输出**，并多了"修改内容"（脱敏）而非仅"放行/拦截"的维度。

## 是什么 / 解决什么问题

Agent 在一个循环里和工具、模型、用户交换信息。AWS 博客开篇点出的问题很直接：工具返回和模型生成的回复，可能违背 Agent 设计者设定的策略。在此之前，AgentCore Policy 的 permit / forbid 只回答"这个调用能不能发生"，Guardrails 的检查也主要覆盖"发送给模型的输入和模型输出"。

这次发布补了两个缺口：

1. **工具输出成为可检查点**：`get_dispute` 返回的 `description`、`analyst_notes`，`file_dispute` 返回的 `acknowledgment`，都可以在交给 Agent 之前被检查——这是 prompt injection 最典型的入口（不可信的文本回流进 Agent 上下文）。
2. **处置动作从二元变多元**：不只是"拦"，还可以"改"（脱敏）或"半拦"（流式响应中断）。

策略既可以用自然语言写成一个规则文档交给 Policy Authoring 服务翻译为 Dogwood 策略，也可以手写 Dogwood。译文可审阅后再部署，运行时由 Dogwood monitor 强制执行。

## 技术架构拆解

### 四种新 effect 的语义边界

| Effect | 做什么 | 适用范围 | 关键副作用 |
|--------|--------|----------|-----------|
| `redactInput` | 请求转发给模型前，遮蔽检测到的敏感信息 | 敏感信息 | 无 |
| `redactOutput` | 回复/工具输出中对敏感信息打码，其余内容正常返回 | 敏感信息 | 无 |
| `suppressOutput` | 检查**完整**响应，发现违规则整段不回 | 敏感信息、内容过滤、提示攻击检测 | 缓冲整段响应 |
| `interruptOutput` | 检测到违规时切断响应流 | 敏感信息、内容过滤、提示攻击检测 | **已返回的内容无法撤回** |

博客给出的一个关键区分：内容过滤（ContentFilter）和提示攻击（PromptAttack）的命中**没有可脱敏的文本片段**，因此只支持阻断 / 扣留 / 中断，不支持 redact——redaction 仅对敏感信息类发现可用。

### 规则的三要素：主体 + 动作 + 字段路径

Dogwood 规则的匹配维度来自 AgentCore Gateway 生成的 schema：

- **principal**：`AgentCore::OAuthUser`（可具体到用户 ID，如 `dispute-reviewer`）或 `AgentCore::IamEntity`（如 `customer-service-agent`）
- **action**：工具名为 `{target}___{tool}`（如 `BankingTools___get_dispute`）；模型 API 为 `{target}___POST:/v1/messages`、`POST:/model/{modelId}/invoke`、`POST:/model/{modelId}/invoke-with-response-stream`
- **inspection target**：``.messages[*].content`、`context.output.description`、`context.output.analyst_notes`、``.content[*].text`
- **confidence**：如 `confidenceScore.greaterThanOrEqual(decimal("0.6"))`

### 与之前版本的关键差异

| 维度 | 之前 / 仅 permit-forbid | 现在 |
|------|-----------------------|------|
| 检查对象 | 工具输入、时间约束、语义内容；模型侧检查 | 增加**工具输出**及模型输入输出的 Guardrails 检查 |
| 处置方式 | 放行 / 禁止 | 脱敏（输入/输出）、整段扣留、中断流 |
| 按字段粒度 | 粗粒度 | 可指定单个/多个输出字段（如 description + analyst_notes 同一次检查） |
| 流式响应 | 无专门语义 | `interruptOutput` 显式区分"已发送内容不回滚" |
| 策略编写 | 手写 Dogwood | 自然语言 → 可审阅的 Dogwood |

### 架构/信息流图

```
调用方 (OAuthUser / IamEntity)
        │
        ▼
┌───────────────────┐   permit/forbid    ┌───────────────────────┐
│  AgentCore Policy │◀───────────────────│  Dogwood monitor      │
│  (Dogwood 策略)    │   工具输入约束/授权   │  (运行时强制执行)        │
└───────────────────┘                    └──────────┬────────────┘
        │                                           │ redactInput
        ▼                                           ▼
 ┌──────────────┐  tool call  ┌──────────┐   模型请求 → Bedrock Guardrails 检查
 │ AgentCore    │────────────▶│ 工具工具 │
 │  Gateway     │◀────────────│ (银行示例)│
 └──────────────┘  tool output └──────────┘
        │  get_dispute → description / analyst_notes
        ▼
   Guardrails: SensitiveInformation("US_SOCIAL_SECURITY_NUMBER")
   → redactOutput 打码
   Guardrails: PromptAttack("PROMPT_INJECTION") ≥ 0.6
   → suppressOutput 整段扣留，Agent 看不到

   模型流式回复 → Guardrails: ContentFilter("HATE") ≥ 0.6
   → interruptOutput 切断流（已发部分保留）
```

## 实用评估

### 什么场景值得用

- **按调用方身份差异化处理**：同一工具，对 `dispute-reviewer` 才回原样、对其他 Agent 打码——策略里直接写 `principal == AgentCore::OAuthUser::"dispute-reviewer"`。
- **工具返回被当作不可信输入**：工单备注、用户填写的描述、外部 API 回显，都可能在 Agent 上下文里触发 prompt injection。博客的示例正是对 `file_dispute` 的 `acknowledgment` 做 PromptAttack 检测并 `suppressOutput`。
- **流式体验 vs 安全的折中**：`interruptOutput` 先增量返回降低感知延迟，命中再切断；对延迟敏感但又需要护栏的客服场景是一个可用的折中。
- **可审计**：自然语言规则文档 → 审阅 Dogwood → 部署，比在代码里散落 if-else 更容易审。

### 什么场景不值得用

- **不在 AWS 上**：策略依赖 AgentCore Gateway 生成的 schema 与 Dogwood monitor，强绑定 AgentCore Gateway + Bedrock Guardrails。
- **想用 suppressOutput 代替授权**：博客明确写了——扣留工具响应**不会撤销工具已经执行的动作**。"想阻止退款，就得在退款发生前拦截"，`suppressOutput` 只是不让 Agent 看到回执。
- **流式场景下期望"撤回"**：`interruptOutput` 切断时前面已经发出的 token 无法收回；如果需要一段都不发，得用会缓冲整段响应的 `suppressOutput`，代价是首字延迟。
- **只有敏感信息需要处理之外的脱敏**：ContentFilter / PromptAttack 的发现没有可脱敏的 span，不能指望它们做遮罩。
- **非流式大响应 + interruptOutput**：语义上不适用；interrupt 是为 stream 设计的。

### 迁移成本

- 前提：已在用 AgentCore Policy（熟悉 Dogwood）或至少有 AgentCore Gateway 暴露工具 schema。
- 手写 Dogwood 的团队：在现有 permit/forbid 策略旁追加新规则，改动集中在 `when {}` 条件体与 effect 名，估计小时级。
- 通过 Policy Authoring 用自然语言的团队：把规则写成"在哪个工具的哪个字段、对哪个主体、检查哪种 Guardrails 发现、置信度阈值、要做 redact 还是 suppress"，生成后人工审阅。

## 对你的意义

**值得关注，不急于迁移。** 这次最有价值的不是"又多了一个 Guardrails 点子"，而是把护栏的落点从模型调用层移到了 **Agent 运行时策略层**，并且第一次把**工具输出**作为一等检查对象。

对 Agent + UI / RAG 工具链方向的意义：

- 如果未来 Loom / 自建的 Agent 用 MCP 或类似网关接工具，**"工具返回是不可信输入"需要一条独立的策略环节**——不应只信任模型侧过滤。博客的 `PromptAttack` 检测打在 `context.output.acknowledgment` 上，这是很清晰的范式：在工具返回→Agent 上下文之间设检查点。
- 四种 effect 的区分（redact vs suppress vs interrupt）可以作为**概念词汇**用在任何运行时策略设计里：能改就别拦，要整段就别用流中断。
- 不建议现在就在 AWS 体系外复制 Dogwood 语义——不过它的规则匹配结构（principal / action / field path / confidence / effect）是干净的，值得借鉴。

**建议**：观望。等 1-2 个实际落地案例或是否有对应开销/延迟数据出来再判断。

## 关键代码/配置片段

> 以下代码引自 AWS Machine Learning Blog（原文示例，未经改写）。

脱敏工具输出中的美国社会安全号（仅对 `dispute-reviewer` 这个 OAuthUser）：

```
redactOutput (
  principal == AgentCore::OAuthUser::"dispute-reviewer",
  action == AgentCore::Action::"BankingTools___get_dispute",
  resource
)
when {
  BedrockGuardrails::SensitiveInformation(
    ["US_SOCIAL_SECURITY_NUMBER"],
    [context.output.description, context.output.analyst_notes]
  ).count() > 0
};
```

工具输出检测到提示注入时整段扣留：

```
suppressOutput (
  principal == AgentCore::OAuthUser::"dispute-intake-agent",
  action == AgentCore::Action::"BankingTools___file_dispute",
  resource
)
when {
  BedrockGuardrails::PromptAttack(["PROMPT_INJECTION"], [context.output.acknowledgment])
    ["PROMPT_INJECTION"].confidenceScore.greaterThanOrEqual(decimal("0.6"))
};
```

流式模型回复检测到 hate 内容时中断：

```
interruptOutput (
  principal == AgentCore::IamEntity::"customer-service-agent",
  action == AgentCore::Action::"BankingModels___POST:/model/{modelId}/invoke-with-response-stream",
  resource
)
when {
  BedrockGuardrails::ContentFilter(["HATE"], ["$.content[*].text"])
    ["HATE"].confidenceScore.greaterThanOrEqual(decimal("0.6"))
};
```

模型请求前脱敏信用卡号：

```
redactInput (
  principal is AgentCore::OAuthUser,
  action == AgentCore::Action::"BankingModels___POST:/v1/messages",
  resource
)
when {
  BedrockGuardrails::SensitiveInformation(
    ["CREDIT_DEBIT_CARD_NUMBER"],
    ["$.messages[*].content"]
  ).count() > 0
};
```

> TODO: 本次发布的具体定价、各 effect 引入的延迟开销、Guardrails 检查的吞吐限制——博客未提供，需查 AgentCore Policy 定价页与 Guardrails 文档确认。

---
[← Back to Deep Dives](./README.md)
