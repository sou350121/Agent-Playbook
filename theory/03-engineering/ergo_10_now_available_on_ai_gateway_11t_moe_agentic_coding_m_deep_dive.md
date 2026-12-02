---
auto_generated: true
generated_at: "2026-12-02T03:30:52Z"
source_url: "https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway"
signal_type: "blog_post"
---
# 亚马逊 Ergo 1.0 登陆 Vercel AI Gateway：1.1T MoE Agentic Coding 模型的「统一入口」时代 (Amazon Ergo 1.0 on Vercel AI Gateway: A 1.1T MoE Agentic Coding Model Behind a Unified Gateway)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-02
>
> **项目/工具**: Amazon Ergo 1.0（通过 Vercel AI Gateway 分发）
> **链接**: https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway
> **核心定位**: 一个总参 1.1T、每 token 激活 55B 的开源权重 MoE 推理模型，专为 agentic coding 和长跑型专业任务设计；通过 AI Gateway 用一个模型名 `amazon/ergo-1.0` 即可挂进 Claude Code / Codex / Cursor 等现有编码 Agent。

## ⚡ 快速判断（快速判斷 / 30 秒讀完這段就夠了）

- **一句話定位**：Amazon 的首个开源权重超大 MoE 推理模型，主打「规划—调工具—自我验证」的长链路软件开发任务，落地方式是「先上 Bedrock，再经 Vercel AI Gateway 统一分发」。
- **現在值得用嗎**：看場景。如果你已经在用 AI Gateway 或 Bedrock，且手上有长跑型编码/文档流程任务，值得试；如果你的工作流依赖图像/多模态输入，暂时不用——它目前只支持文本输入。
- **適合場景**：设计文档 → 功能实现、多步重构、发票核对、客服工单分流等「有明确验收标准、需要多轮自我核对」的专业任务。
- **不適合場景**：需要视觉理解的任务（截图转代码、UI 还原、PDF 版面解析）；对延迟极敏感的低成本短对话（1.1T 参数别拿来做简单问答）。
- **與前版/競品核心差異**：Amazon 之前的 Nova 系列是**闭源**商业模型；Ergo 1.0 是他们转向**开源权重 + 推理型 MoE** 的首个旗舰，且通过第三方网关（Vercel）而非仅自家渠道分发。

## 是什么 / 解决什么问题

Amazon 的模型线此前是 Nova 家族——Nova Lite / Pro / Micro 等，定位是闭源、通用、性价比友好。Ergo 1.0 换了一套路子：**开源权重（open-weight）**、**MoE 架构**、**推理优先（always reasons before it answers）**，并且明确瞄准 agentic coding 和「长时间跑的专业工作」。

这个定位解决的是一个很具体的痛点：常规 chat 模型能以极快速度写出一段代码，但在「实现一个完整功能、跑测试、发现失败、改、再验证」这类**多轮闭环任务**上容易掉链子——不是不会写，而是缺乏持续规划和自我纠错。Ergo 1.0 的设计目标就是让 Agent「计划步骤、调用工具、验证自己的结果」（官方 changelog 原文：*an agent plans steps, calls tools, and verifies its own results*）。

对开发者来说，真正的变化不在于模型本身，而在于**获取方式**：它没有只锁在 AWS 里，而是同步上架 Vercel AI Gateway，用一个统一的模型名接入你现有的编码 Agent。这意味着「换模型」这件事从「迁移 SDK / 改 base URL / 重新配凭证」降级成「改一个字符串」。

## 技术架构拆解

### 核心设计决策

- **超大总参 + 稀疏激活**：1.1T 总参数、每 token 仅激活 55B。这是当前超大 MoE 的主流路子——用参数量换知识容量与推理深度，用稀疏激活把单 token 计算成本压到可控区间。
- **推理优先**：模型「总是先推理再回答」，并提供 low → max 的推理强度档位（AI Gateway 侧映射为 `none / minimal / low / medium / high / xhigh`）。这让同一个模型能同时服务「快问快答」和「深挖重构」两种调用模式。
- **1M 上下文 + 131K 最大输出**：1M 上下文让整个中型仓库或一整份长文档能一次装进窗口；131K 输出上限对应「一次生成完整模块 + 配套测试 + 文档」的现实需求（注意：推理 token 计入这个上限）。
- **结构化输出 + 工具调用 + prompt 缓存**：三件套是 Agent 工程的基础设施。prompt 缓存尤其关键——长上下文场景下，把稳定前缀缓存住能显著降低重复计费与延迟。
- **只走文本输入**：这是它的边界，也是它的取舍。不做多模态，换来的是架构与工程上的简化。

### 与前版/竞品的关键差异

| 维度 | Amazon 前代（Nova 系列） | Ergo 1.0 |
|------|------------|------------|
| 权重开放性 | 闭源商业模型 | **开源权重** |
| 架构定位 | 通用对话/嵌入 | 超大 MoE **推理型** agentic coding |
| 上下文 | Nova 系列约 128K–1M（因型号而异） | 统一 **1M** |
| 推理控制 | 有限 | 显式 **low → max** 档位 |
| 分发渠道 | AWS 自有 | **Amazon Bedrock + Vercel AI Gateway** 双通道 |
| 输入模态 | 部分型号支持图像 | **仅文本** |

| 维度 | 典型 API 直连 | 经 AI Gateway 接入 |
|------|------------|------------|
| 模型切换成本 | 改 base URL / SDK / 凭证 | 改模型名字符串 |
| 故障转移 | 需自建 | 内置 retries / failover |
| 计费透明度 | 按供应商 | 无加价、无平台费，BYOK 也走此规则 |
| 可观测性 | 自建 | 内置用量/成本追踪、自定义报表 |

> 注：上表「Nova 系列上下文」为按官方模型列表归纳的区间，具体型号数值以 Vercel 模型页为准（见 npm amazon/nova-* 条目链接）。

### 架构/信息流图

```
开发者 (Claude Code / Codex / Cursor)
        │
        │  统一 OpenAI / Anthropic / AI SDK 调用格式
        ▼
┌──────────────────────────────────┐
│      Vercel AI Gateway           │
│  · 认证 / 配额 / 预算            │
│  · retries / failover / 路由     │
│  · 用量 & 成本追踪              │
│  · reasoning 档位格式转换        │
└──────────────┬───────────────────┘
               │  model: amazon/ergo-1.0
               ▼
┌──────────────────────────────────┐
│        Amazon Bedrock            │
│  Ergo 1.0 (1.1T MoE / 55B active)│
│  · 先推理 → 再回答              │
│  · 1M ctx / 131K out            │
│  · tool calling / struct output │
└──────────────────────────────────┘
```

关键点：Gateway 不仅做转发，还把不同 API 方言的 **reasoning 配置做归一化映射**——你在 Chat Completions 里传 `reasoning.effort`，或在 Anthropic Messages 里传 thinking token budget，Gateway 都会转成 Ergo 的原生配置。这是「统一入口」的真正价值所在。

## 实用评估

### 什么场景值得用

- **从设计文档实现功能**：官方明确点名「implementing a feature from a design doc」。1M 上下文能整份装下设计稿 + 相关代码，131K 输出能一次生成完整实现 + 测试。
- **长跑型多步任务**：发票核对、客服工单分流等结构化文档流程，本质是「读一批 → 判断 → 结构化输出」，正好命中 tool calling + structured outputs 的组合。
- **已在 Agent 编码工具里的团队**：`npx vercel ai-gateway setup` 之后直接在 Claude Code / Cursor 里选 `amazon/ergo-1.0`，迁移成本几乎为零，适合做「同任务多模型对比」的实验。

### 什么场景不值得用

- **多模态任务**：只支持文本输入。截图转代码、UI 像素级还原、PDF 图表解析统统不适用。
- **成本敏感的大流量短对话**：$1/M 输入、$3/M 输出不便宜，1.1T 参数的前沿模型拿来做客服闲聊是浪费。
- **延迟敏感场景**：AI Gateway 实测数据显示 TTFT 约 3.9s（P50，24h 观测窗口，仅 Bedrock 一个供应商可用）。对需要亚秒级响应的交互不友好。
- **强一致性的生产关键任务**：目前只有 Bedrock 单一供应商，Gateway 的 failover 能力在此模型上**无处可逃**——Bedrock 抖动时没有第二家兜底。

### 迁移成本

从现有模型切到 Ergo 1.0：

1. 安装最新 Vercel CLI，执行 `npx vercel ai-gateway setup`；
2. 在编码 Agent 里把模型选成 `amazon/ergo-1.0`；
3. 若直接调 API，把 model 字段改成 `amazon/ergo-1.0` 即可（OpenAI Chat Completions / Responses / Anthropic Messages 三种格式都支持）；
4. 按需在 `providerOptions.gateway` 里配置路由（`sort: 'cost' | 'ttft' | 'tps'`）、`zeroDataRetention`、`only`/`order` 等。

总工作量：**半天以内**（主要是压测与 prompt 适配，而非代码改造）。真正的成本在「重新校准 prompt 与工具定义」——超大推理模型的输出风格跟轻量模型差异明显。

## 对你的意义

对你的 Agent + UI 双线来说，这个发布有两点值得注意：

第一，**「模型即网关下游」的格局在固化**。Ergo 1.0 不只是 AWS 的模型，而是被摆进了 Vercel 的货架——这说明模型厂商越来越愿意通过第三方网关分发，而开发者侧的默认范式正在从「选模型供应商」转向「选网关 + 选模型名」。如果你的 Agent 架构还在硬编码 single provider，这里是一个重构信号。

第二，**reasoning 档位成了一等公民**。Gateway 把各家不同的思考预算统一成 `none → xhigh` 六档，并用 `providerOptions` 做优先级覆盖。这是设计自己 Agent 的推理策略时可以直接借用的抽象——它印证了一个判断：未来 Agent 的成本控制主要靠「按任务难度动态调推理档位」，而不是靠「换便宜模型」。

建议：**观望 + 小规模实测**。先在你现有的编码流水线上挂一个 `amazon/ergo-1.0` 做 A/B，重点观察「多轮自我验证」是否真的比现有模型强——这比任何 benchmark 都更能说明它值不值 $3/M 的输出价。

## 关键代码/配置片段

来自官方 changelog 与模型页的真实配置：

```bash
# 安装/升级 Vercel CLI 并完成 AI Gateway 接入
npm i -g vercel@latest
npx vercel ai-gateway setup
```

```text
# 在 Claude Code / Codex / Cursor 中选择模型
amazon/ergo-1.0
```

```python
# 通过 AI SDK 调用（模型名固定为 creator/model 形式）
# 参考模型页参数表：
#   model: "amazon/ergo-1.0"
#   maxOutputTokens: 最大 131072（reasoning tokens 计入此上限）
#   reasoning: 'none' | 'minimal' | 'low' | 'medium' | 'high' | 'xhigh'
#   providerOptions.gateway: { only, order, sort, zeroDataRetention }
```

```javascript
// Gateway 路由选项示例（按延迟优先；仅限制在允许的供应商内时用 only）
providerOptions: {
  gateway: {
    sort: "ttft",              // 'cost' | 'ttft' | 'tps'
    zeroDataRetention: true,   // 只路由到支持 ZDR 的供应商
    // only: ["bedrock"],      // 硬白名单，失败即报错不回落
  }
}
```

> TODO: 官方 changelog 未提供 benchmark 对比数据（无 SWE-bench 等评测分数）。该模型的实际编码能力待独立评测验证。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | Ergo 1.0 以「实现设计稿功能、自我验证结果」为核心定位，说明头部厂商正把 agentic coding 当作主力战场投入超大模型资源；但其任务成功率缺少公开数据，假设仍待验证 |

---
[← Back to Deep Dives](./README.md)
