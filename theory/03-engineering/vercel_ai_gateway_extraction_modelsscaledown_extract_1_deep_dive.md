---
auto_generated: true
generated_at: "2026-12-20T03:30:51Z"
source_url: "https://vercel.com/changelog/ai-gateway-now-supports-extraction-models"
signal_type: "significant_update"
---
# AI Gateway 接入 Extraction Models：结构化抽取从「拼 prompt」变成「声明字段」 (AI Gateway Adds Extraction Models: From Prompt Engineering to Field Schemas)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-20
>
> **项目/工具**: Vercel AI Gateway — Extraction Models（首发模型 ScaleDown Extract-1）
> **链接**: https://vercel.com/changelog/ai-gateway-now-supports-extraction-models
> **核心定位**: 在 AI Gateway 上新增「抽取」这一独立模态：你只声明字段 schema，网关返回逐字段的答案（+ 置信度 + 原文偏移），不再自己拼 prompt、解析 JSON、写校验回退。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：AI Gateway 新增 extraction 模态，首个专用抽取模型是 `scaledown/extract-1`，从文本/图片/PDF 里按你声明的字段返回独立答案。
- **現在值得用嗎**：看場景。你有「发票号、合同甲乙方、联系人列表」这类**字段固定、要判断没找到、要能人工复核**的抽取需求，就值得试；做自由问答或长文总结的不需要。
- **適合場景**：发票/合同/表单等单据解析；OCR 后的关键字段落表；需要对低置信度结果做人工复核的流程；需要把 PDF/图片直接喂进抽取的场景。
- **不適合場景**：流式输出（抽取是单次非流式调用）；用 OpenAI/Anthropic 兼容端点接入的用户（官方明确不支持）；需要音频/视频输入（返回 400）；字段类型超出 text / list、又没有语言模型兜底的专用模型调用。
- **與「自己用 LLM + JSON schema 拼」核心差異**：专用抽取模型额外给 `confidence`（0–1，逐项）与 `source`（原文字符偏移），语言模型路径只给 `value`。

## 是什么 / 解决什么问题

「让模型从文档里抠字段」是 AI 工程里最重复的劳动之一。典型做法是：写一段 prompt 描述要抽什么 → 要求输出 JSON → 用 zod/ajv 校验 → 解析失败重试 → 字段缺失时靠 prompt 里写「找不到就返回 null」→ 再想办法给低置信度的结果打标让人复核。这一整套在每家公司被重写了几百遍。

AI Gateway 这次的更新把这一层标准化了：它在网关层新增了 **extraction** 模态。按官方 changelog（2026-12-16 更新版），extraction models「find specific details in the content you provide, such as an invoice number or contact names, and return them as separate fields your code can use」。

这个变化的实质不是「多了一个模型」，而是**抽取的接口契约变了**：调用方不再描述"怎么写"，而是声明"要什么"。`fields` 里的每个 key 会在 `result.answers` 里有对应条目，字段不存在时值为 `null`——「没找到」从"模型可能胡说"变成了一个显式状态。

值得一提的另一条线：官方文档写明，**抽取不只在专用模型上跑**，符合条件的语言模型也能作为主模型或 fallback 承接抽取请求，网关会用 structured output 的单次非流式调用完成。

## 技术架构拆解

### 核心设计决策

- **Schema 声明式接口**：`fields` 里每个字段给 `type` + `instructions`；key 同名映射到 `answers`。每个字段是独立答案，而不是一段自由文本再解析。
- **专用模型 vs 语言模型的能力分层**：`scaledown/extract-1` 只支持 `text` 和 `list(items: 'text')`，但返回 `value / confidence / source` 三件套；语言模型支持全部七种字段类型（text、number、date、time、datetime、duration、list），但**只返回 value**，没有 confidence 和 offsets。这是一个明确的取舍：精度 vs 字段表达力。
- **不支持的类型提前 400**：给专用模型传它不支持的字段类型时，网关**在调用 provider 之前**返回 400 且不计费（unbilled），并仍会尝试 `providerOptions.gateway.models` 里列出的 fallback。这让「专用模型抽文本 + 语言模型兜底数字/日期」成为一条可行的混合路径。
- **能力路由**：语言模型要进抽取资格，至少有一个 provider 实例支持 structured-output；state 里有图片要 vision；有 PDF 要 file-input。缺能力时返回 400 并点名缺的是哪个能力。
- **文件输入作为 state 的一部分**：`state` 接受字符串、对象或 parts 数组，PDF/图片以 `{ type: 'file', data, mediaType }` 传入。音频和视频返回 400。
- **不走兼容端点**：官方明确「It is not supported through the OpenAI-compatible or Anthropic-compatible endpoints」——必须用 AI SDK（`ai@7.0.176` 及以上）或 Vercel MCP。
- **可观测性内置**：抽取请求出现在 AI Gateway logs 和 spend tracking 里，成本和用量天然进同一条账。
- **MCP 侧同步**：Vercel MCP 提供 `generate_ai_gateway_extraction` 工具，agent 也能调抽取；但官方说应用代码里仍走 AI SDK。

### 与前版/竞品的关键差异

| 维度 | 自己用 LLM + JSON schema 拼 | AI Gateway Extraction（专用模型） |
|------|---------------------------|-----------------------------------|
| 接口形态 | prompt + JSON schema + 自己解析 | 声明 `fields`，返回 `answers` 同名 key |
| 「找不到」 | 靠 prompt 约束，结果可能是幻觉或空串 | 显式 `null` |
| 置信度 | 无（要自己二次判断） | 0–1，**列表里每一项也有** |
| 溯源 | 无 | 文本输入时有字符偏移 `source` |
| 字段类型 | 取决于模型 | 专用模型仅 text / list(text)；语言模型支持 7 种 |
| 流式 | 可控 | 不支持（单次非流式） |
| 兼容端点 | 任意 | 不支持 OpenAI/Anthropic 兼容端点 |
| 输入模态 | 看模型 | 文本 / 图片 / PDF；音视频 400 |

### 架构/信息流图

```
调用方 (AI SDK ai@7.0.176+ 或 Vercel MCP)
   │  extract({ model, state, fields })
   ▼
AI Gateway
   ├─ 资格检查：字段类型是否被该模型支持？
   │        ├─ 不支持 → 400（不计费）→ 尝试 providerOptions.gateway.models fallback
   │        └─ 语言模型：检查 structured-output / vision / file-input 能力，缺则 400 点名
   ├─ 路由：primary model → fallback → virtual models → routing rules
   ├─ 单次非流式调用（structured output）
   └─ 日志 + 花费追踪（AI Gateway logs / spend tracking）
   ▼
result.answers.<field> = { value, confidence?, source? }
```

## 实用评估

### 什么场景值得用

- **单据解析流水线**：发票号、供应商、总额、联系人列表。官方示例就是这一套；专用模型返回逐项置信度，可以直接把低分项丢进人工复核队列，而不用整单退回。
- **需要用原文核对结果的场景**：`source` 的字符偏移让你可以在 UI 里高亮「这个值是这里抽出来的」，对法务/合规/财务场景价值明显。
- **本来就是 Vercel 栈的团队**：抽取请求直接进 Gateway logs 和 spend tracking，不用再单独接一套抽取服务、再单独做一份账单对账。
- **Agent 内的字段抽取**：MCP 客户端可以调 `generate_ai_gateway_extraction`，agent 拿结构化字段而不是解析一段 JSON 文本。
- **混合字段类型**：专用模型抽文本 + 语言模型 fallback 承接 number/date，是文档明确支持的组合路径。

### 什么场景不值得用

- **用 OpenAI/Anthropic 兼容端点的接入方式**：官方明确不支持。如果你的 codebase 现在还停留在兼容层，要先迁到 AI SDK 才能用。
- **需要流式**：抽取是单次非流式调用，做不了「边抽边显示」的交互。
- **音频/视频输入**：直接 400，没有兜底。
- **字段类型很复杂**：专用 `extract-1` 只有 text 和 list(text)。要 number/date/datetime 就得走语言模型路径，但那条路**没有 confidence 和 source**——想要置信度又要复杂类型，目前两边都不能同时满足。
- **非 Vercel 生态、且不想引入 AI SDK**：`ai@7.0.176` 是最低版本门槛，对锁死依赖版本的团队是一笔迁移成本。
- **模型选择与定价细节**：本次 changelog 未给出 Extract-1 的单价、延迟、吞吐数据。`> TODO: 抽取模型的定价与延迟需查 AI Gateway Models 页面 / 官方定价文档核实`。

### 迁移成本

从「自拼 prompt + JSON schema」迁过来，大致三件事：

1. 升级 `ai` 到 `7.0.176` 及以上（并使用 `experimental_extract`，注意 experimental 前缀意味着 API 可能变）。
2. 把原来的 JSON schema 改写成 `fields` 声明：每个字段拆成 `type` + `instructions`。好处是原来的字段描述基本可以直接搬进 `instructions`。
3. 替换解析逻辑：从「解析 JSON 字符串 + 校验」变成直接读 `result.answers.<field>.value`；原本的空值重试逻辑可以换成「读 confidence 做阈值分流」。

工作量估计：单个抽取接口是小时级的事；如果有几十个抽取 schema，主要是机械改写。真正的隐性成本是**如果团队停在 OpenAI 兼容端点，要先把调用层迁到 AI SDK**。

## 对你的意义

**结论：观望偏试用。**

你手上的 RAG 工具链和 Agent 工作流里，如果有「从非结构化文档里抽固定字段」的环节（比如把外部情报源里的公司名/日期/数字落成记录），这套接口比自拼 prompt 干净——尤其是 `null` 显式化 + confidence 逐项这两点，能直接省掉一层校验代码。

但三点要注意：其一，接口还是 `experimental_extract`，API 可能变，**别把它放进核心链路**；其二，专用模型只支持 text/list，想要数字和日期得靠语言模型 fallback，而那条路没有置信度——这正是「发票金额」这种最关键字段最需要的；其三，官方文档没给定价和延迟，`scaledown/extract-1` 是新模型，建议先做一个旁路对比再决定是否替换现有方案。

另外值得留意的是这条产品线本身：把 extraction 和 decision 一起作为 Gateway 的「模态」来标准化，说明网关正在从「转发 + 计费」往「带类型契约的推理原语」演进。这个方向对 Agent 工程比单个模型更有意义。

## 关键代码/配置片段

最简文本抽取（来自官方 changelog）：

```javascript
import { experimental_extract as extract } from 'ai';

const result = await extract({
  model: 'scaledown/extract-1',
  state: 'Invoice INV-2041 from Acme Corp. Contacts: Ana, Bo.',
  fields: {
    invoiceNumber: { type: 'text', instructions: 'The invoice number' },
    contacts: { type: 'list', items: 'text', instructions: 'Contact names' },
  },
});

console.log(result.answers.invoiceNumber.value); // 'INV-2041'
console.log(result.answers.contacts.value);      // ['Ana', 'Bo']
```

PDF 抽取（来自官方 changelog）：

```javascript
import { readFile } from 'node:fs/promises';
import { experimental_extract as extract } from 'ai';

const result = await extract({
  model: 'scaledown/extract-1',
  state: [
    {
      type: 'file',
      data: await readFile('./invoice.pdf'),
      mediaType: 'application/pdf',
    },
  ],
  fields: {
    vendor: { type: 'text', instructions: 'The company that issued the invoice' },
    total: { type: 'text', instructions: 'The total amount due' },
    lineItems: { type: 'list', items: 'text', instructions: 'The line items' },
  },
});

console.log(result.answers);
```

版本与路由要点（来自官方文档）：

- AI SDK 需 `ai@7.0.176` 及以上；provider 实例需 `@ai-sdk/gateway 4.0.149` 及以上，用 `gateway.extractionModel(...)` 指定抽取模型。
- 字段不存在时 `answers.<field>.value === null`。
- 路由：`providerOptions.gateway.models` / virtual models / routing rules 均可；**routers 不会为抽取请求选择语言模型**。

---
[← Back to Deep Dives](./README.md)
