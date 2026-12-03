---
auto_generated: true
generated_at: "2026-12-03T03:30:56Z"
source_url: "https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models"
signal_type: "blog_post"
---
# Vercel MCP 直接从 Agent 内跑模型：文本 / 图像 / 决策 / 抽取四工具 (Vercel MCP Can Now Run AI Gateway Models)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-03
>
> **项目/工具**: Vercel MCP + Vercel AI Gateway
> **链接**: https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models
> **核心定位**: 把「调模型」这件事从 API key 管理里彻底剥离——Agent 用已有的 MCP 登录态就能直接跑文本、图像、决策、抽取四类模型，并在同一会话里串起来。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：Vercel MCP 新增 4 个 `generate_ai_gateway_*` 工具，Agent 无需 AI Gateway API key，用 MCP 的 Vercel 登录态即可调用 Gateway 上的模型。
- **现在值得用吗**：看场景——如果你已经在 Vercel 上托管项目、且有 Vercel 团队或 AI Gateway credits，这是零摩擦的多模型入口；否则它只是又多了一层计费账户。
- **适合场景**：Claude Code / Cursor 等 MCP 客户端里做「生成 + 打分」闭环、批量结构化抽取（发票、合同、邮件）、多模型 second-opinion 对比。
- **不适合场景**：需要本地/私有模型、需要长时流式对话、不想把推理账单挂在 Vercel 团队下的项目。
- **与 API key 直连的核心差异**：认证复用 MCP 登录（无独立 key），并把「决策 / 抽取」从自由文本生成里拆成**带 calibrated probability 的类型化调用**。

## 是什么 / 解决什么问题

Vercel AI Gateway 原本是一个统一的模型路由层：一个 URL、一套 SDK 访问多家模型的文本、图像、embedding 等能力。但它此前需要单独的 API key 和 SDK 接入。对 Agent 而言，这意味着每加一个模型供应商就多一套凭证管理、多一层调用代码。

这次更新的关键在于**把 Gateway 变成 MCP 工具集**。Vercel MCP 此前主要提供项目部署、域名、日志等运维类工具（见 tools reference）；现在它多出了四个会**真正执行模型推理**的工具，认证直接复用 MCP 已有的 Vercel 登录态——官方原文："The tools authenticate with your existing Vercel MCP sign-in, so no AI Gateway API key is needed."

它真正解决的痛点不是「能不能调模型」，而是 Agent 的**工具调用语义**：过去 Agent 想「判断」「打分」「抽取字段」都只能塞给一个通用聊天模型，靠 prompt 约束输出 JSON。现在有专门的 decision model 和 extraction model 入口，返回值自带类型与置信度。这在工程上是质的差别——从「祈祷模型吐合法 JSON」变成「拿到结构化字段 + 概率」。

## 技术架构拆解

### 核心设计决策

- **认证与计费分离**：认证走 MCP 登录（Vercel 账号），计费走 `teamId` 指定的团队 AI Gateway credits。每一次调用都 billed 到该团队，"a fallback rerun is billed too"。这个设计让个人开发者也能用，但账单清晰归属团队。
- **按「模态/任务」拆工具，而非按「模型供应商」拆**：四个工具对应四类任务（text / image / decision / extraction），模型通过 `model` 参数选，默认值各自不同（决策默认 `openai/gpt-6-luna-decisions`，抽取默认 `scaledown/extract-1`，图像默认 `openai/gpt-image-2`）。抽象层次是任务，而非厂商。
- **决策工具返回概率而非文本**：`generate_ai_gateway_decision` 支持三种问法：`predicate`（yes 概率）、`choice`（多选项 + 各自概率，1–255 选项）、`score`（有序量表打分，2–10 档）。一次调用最多 20 个问题，全部针对同一 input，答案按顺序返回。
- **置信度回退机制**：fallback 对象可在答案不确定时用另一个模型重跑——`confidenceBelow`（choice/score 置信度低于阈值）或 `probabilityBetween`（predicate 概率落在区间内，如 [0.4, 0.6]）。注意：回退答案**不携带置信度**，且回退同样计费。
- **抽取工具单次多字段**：`generate_ai_gateway_extraction` 一次调用可提取 1–20 个命名字段，每字段独立返回 value + confidence(0–1)，模型拒答时返回 `type: refusal`。
- **严格的输入形态**：图像和文件仅接受 **base64 data URL**，明确"External URLs are not supported"；输入+数据+问题合计上限 200,000 字符。
- **明确的能力边界**：文本工具只处理文本，"sends and receives no files, images, or tool calls"；图像工具"runs image-only models"，不支持 via-chat 生成图像的多模态模型（如 `google/gemini-3-pro-image`），也不做图像编辑或描述。

### 与前版/竞品的关键差异

| 维度 | 之前的 Gateway SDK 直连 | 现在 / Vercel MCP 工具 |
|------|------------------------|------------------------|
| 凭证 | 需 AI Gateway API key | 复用 MCP Vercel 登录，无需独立 key |
| 接入方式 | 写代码调 SDK | 在 MCP 客户端里直接调用工具 |
| 分类/打分 | 通用模型 + prompt 约束 JSON | 专用 decision model，返回 calibrated 概率 |
| 字段抽取 | 通用模型 + JSON schema 祈祷 | 专用 extraction model，每字段带 confidence |
| 会话内串联 | 自行编排 | 官方明示可"chain the tools in one session"，如先出图再打分 |
| 计费归属 | API key 所属账户 | `teamId` 指定团队 credits |

### 架构/信息流图

```
Agent (Claude Code / Cursor / 其他 MCP 客户端)
        │  MCP 协议，复用 Vercel 登录态
        ▼
   Vercel MCP Server (https://mcp.vercel.com)
        │  teamId 决定计费账户
        ├──► generate_ai_gateway_text ──────► AI Gateway ──► 文本模型
        ├──► generate_ai_gateway_image ─────► AI Gateway ──► 图像模型
        ├──► generate_ai_gateway_decision ──► AI Gateway ──► decision model
        │         └─ 可选 fallback ─► 另一模型重跑（额外计费）
        └──► generate_ai_gateway_extraction ► AI Gateway ──► extraction model
```

## 实用评估

### 什么场景值得用

- **生成→评估闭环**：官方给的例子就是「生成图像后用 decision call 打分」。对做 A/B 生成、风格筛选的团队，这套组合省掉了自己拼两套 API。
- **结构化文档处理**：发票号码、供应商、合同当事方、邮件联系人——extraction 工具的字段级 confidence 让你能对低置信字段做人工复核分流，而不是全量人工检查。
- **Agent 内部分流**：把「这条工单是不是要退款」「该派给哪个团队」「有多紧急」做成 predicate / choice / score 三类问题，一次调用拿齐，还带 `probabilityBetween` 触发人工介入。
- **多模型 second opinion**：text 工具支持同一 messages 对多个 `model` 分别调用，天然适合模型对比和交叉验证。

### 什么场景不值得用

- **长对话 / 流式输出**：text 工具有 **100 秒硬超时**，中断时返回已生成文本但 `finishReason` 为 `timeout`，且"may still be billed in full"。做 chat 产品不合适。
- **本地或私有模型**：只能调用 AI Gateway 上架的模型，无法接入自托管推理。
- **大规模文件处理**：图像输出单响应上限 4.4 MB，输入文件用 base64 内联——批量高分辨率图像会让 payload 迅速膨胀。
- **成本敏感且调用量大**：每次调用都消耗团队 credits，fallback 重跑也计费，超时还全额计费。用于高并发线上服务时，这层计费叠加需要先算清楚。

### 迁移成本

从「自己写 SDK 调 Gateway」迁到「MCP 工具」并不是一条必经路线——两者可以并存。如果你的 Agent 客户端已支持 MCP，加一行即可：

```bash
npx -y add-mcp https://mcp.vercel.com -g
```

真正的工作量不在接入，而在**重构调用语义**：原来「一个通用模型 + 复杂 prompt」的地方，可以拆成 decision（要概率）+ extraction（要字段），需要重新设计 prompt 与阈值。经验估计：一个中等复杂度 Agent 流水线，改造点主要集中在 3–5 个「分类/抽取」环节，其余继续走 text 工具即可。为准确评估，仍需 TODO: 实际 token 成本对比数据（官方未公布与直连的价格差异）。

## 对你的意义

结合你正在做的 Agent + UI 方向，这条更新有两个真正值得注意的点：

第一，**MCP 正在从「工具调用协议」升级成「能力供给协议」**。Vercel 把自家 Gateway 包成 MCP 工具，意味着 MCP 不再只暴露「读文件 / 查数据库」这类动作，也开始暴露「推理能力」本身。对 A-001（MCP 成为事实标准）是直接的支撑证据：平台方开始把核心商业能力挂到 MCP 上，而不是只做 SDK。

第二，**decision / extraction 的「概率化」抽象值得抄进你自己的设计**。你 Agent-Playbook 里的设计模式如果能引入「返回 calibrated probability + 阈值 → 人工介入」这一层，会比单纯的 JSON 输出健壮得多。尤其在 UI 上呈现「低置信高亮」的地方，这套接口语义天然适配。

建议：**观望为主，小场景试水**。不必立刻迁移，但值得在下一个需要「分类 + 抽取」的小工具里用它做一次对照实验，重点验证 confidence 分数的实际校准度（这是最大未知项）。

## 关键代码/配置片段

安装 MCP 到所有项目的 AI 客户端：

```bash
npx -y add-mcp https://mcp.vercel.com -g
```

决策调用的参数骨架（依据官方 tools reference）：

```json
{
  "teamId": "team_xxx 或 team-slug",
  "model": "typesafe-ai/jev",
  "input": "客户工单正文……",
  "questions": [
    {
      "type": "predicate",
      "name": "wants_refund",
      "instructions": "这条工单是否在要求退款？"
    },
    {
      "type": "score",
      "name": "urgency",
      "instructions": "紧急程度如何？",
      "levels": [
        { "label": "low" },
        { "label": "medium" },
        { "label": "high" }
      ]
    }
  ],
  "fallback": {
    "model": "<另一个 decision 模型>",
    "question": "urgency",
    "confidenceBelow": 0.6
  }
}
```

抽取调用：

```json
{
  "teamId": "team_xxx",
  "text": "发票全文……",
  "files": [{ "url": "data:application/pdf;base64,JVBERi0x..." }],
  "fields": [
    { "name": "invoiceNumber", "type": "text", "instructions": "发票号码" },
    { "name": "contacts", "type": "list", "instructions": "所有联系人姓名" }
  ]
}
```

关键约束（来自官方文档，不要踩）：

- 图像/文件必须是 base64 data URL，**外链 URL 不支持**
- 决策：1–20 个问题，`input`+`data`+`questions` 合计 ≤ 200,000 字符
- 抽取：1–20 个字段，`text`+`fields` 合计 ≤ 200,000 字符
- 文本：1–50 条消息，`maxOutputTokens` 默认 8,000，上限 32,000
- 图像：单响应 ≤ 4.4 MB，最多 4 张

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | Vercel 将模型推理这一核心商业能力以 MCP 工具形式开放（而非仅 SDK），说明平台侧把 MCP 视为一等公民的集成面 |

---
[← Back to Deep Dives](./README.md)
