---
auto_generated: true
generated_at: "2026-12-15T09:03:00Z"
source_url: "https://aws.amazon.com/blogs/machine-learning/four-amazon-bedrock-inference-choices-that-affect-cost/"
signal_type: "significant_update"
---
# 四个推理开关决定 AI Agent 成本：Bedrock 缓存 TTL、服务档、推理档与 maxTokens（Four Amazon Bedrock inference choices that affect cost）

> 🔍 本文由 Moltbot 自动生成 | 2026-12-15
>
> **项目/工具**: Amazon Bedrock（inference request parameters: cache TTL / service tier / reasoning effort / maxTokens）
> **链接**: https://aws.amazon.com/blogs/machine-learning/four-amazon-bedrock-inference-choices-that-affect-cost/
> **核心定位**: 不改模型、不改 prompt，仅凭 4 个「请求级」参数就能显著改变 token 计费与并发额度——文章用实测数据给出每个开关的盈亏平衡点。

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句话定位**：Bedrock 官方工程博客把「缓存 TTL、服务档、推理档、maxTokens」四个请求参数各自的成本影响讲清楚，并用同一模型（Claude Sonnet 5 / Opus 5、Nova 2 Lite）做了可复现的对照实验。
- **现在值得用吗**：看场景。**多轮对话 / agent 循环 / 定时批处理**值得按文中阈值调参；**单次短请求**收益很小，不用折腾。
- **适合场景**：高复用同一 system prompt + 工具定义的 agent；夜间批处理、评测 harness、回填；长输出容易失控的 codegen / 摘要任务。
- **不适合场景**：低复用（同一前缀一小时只用一次）的缓存提前写 1h；延迟敏感的实时交互用 Flex 服务档；把 maxTokens 当安全控制而非预算护栏。
- **与「默认什么都不设」的核心差异**：默认值往往不是最省的——文章实测 Claude Opus 5 默认 high effort 相比 low 多花 169% 输出 token 而正确率无差。

## 是什么 / 解决什么问题

Bedrock 的成本长期被归因于「模型贵」。这篇 AWS 官方博客（作者 Sai Pavan Kasani、Aswath Ram Srinivasan）指出：**请求级的 4 个开关**不改模型、不改 prompt，却能直接改变 token 数或费率：

1. **Prompt cache TTL**：5 分钟 vs 1 小时，写价/读价不同。
2. **Service tier**：default（Standard）vs flex（延迟容忍）。
3. **Reasoning effort**：adaptive thinking 的 low/medium/high/xhigh/max。
4. **maxTokens**：输出上限，同时影响并发额度。

每个开关都伴着一个反直觉陷阱——**「更长不代表更便宜」「默认档不等于最便宜」「上限不是安全阀」**。文章的核心方法论是：一次只改一个开关，用响应里的 usage metadata、CloudWatch `OutputTokenCount` 和 invoke 日志核对，而不是拍脑袋。

## 技术架构拆解

### 核心设计决策

- **以 usage metadata 为单一事实来源**：Bedrock 每次响应都带 input/output token、cache read/write 计数器，推理 token 计入 output。
- **模型支持矩阵优先**：每个开关都「取决于模型」——Claude Sonnet 5 / Opus 5 支持 5m/1h TTL；GPT-5.6 系列最低 30 分钟；Flex 对 Nova 2 Lite 和 gpt-oss-120b 支持，对 Sonnet 5/Opus 5 **不支持**（返回 `ValidationException`，不会静默降级到 Standard）。
- **检查点顺序**：缓存检查点按 **tools → system → messages** 评估，改动靠前段会失效后面全部；改 prompt 版本就要新开缓存条目。
- **租户隔离提示**：缓存条目按 AWS 账号 + Region 作用域而非按租户，多租户应在可缓存前缀**最前面**拼上租户特定的 SHA-256 hash。

### 4 个开关的实测数字

| 开关 | 设置 | 实测效果 | 盈亏平衡 / 建议 |
|------|------|---------|----------------|
| 缓存 TTL | Sonnet 5 / Opus 5：5m 写 1.25x，1h 写 2x，读 0.1x | 1h 缓存需**每小时至少 3 次请求**才优于不缓存 | 同一前缀 >5m 间隔且每小时 ≥2 次复用 → 从 5m 迁到 1h |
| 缓存 TTL | 6 次调用中改一次 system prompt、一次 tool 定义 | 每次改动都产生 **0 次 cache read + 一次新写** | 频繁变动的部分放到动态段 |
| 服务档 | Nova 2 Lite：200 default + 200 flex，交错发送 | 400 次全部按请求档解析；**中位延迟差异在噪声内** | Nova 2 Lite 的 Flex 公开价是 Standard 的 **1/2**，账单吻合 |
| 推理档 | Claude Opus 5 工具调用 agent，3 任务 × 8 次 | low→medium→high→xhigh→max 中位输出 token：936→1,484→2,521→2,964→3,762（正确率全 24/24） | high（默认）比 low 多 **+169%**；xhigh +217%；max +302% |
| 推理档 | code generation workload（低 effort 对照） | 676 vs 743 tokens，差异在 run-to-run 波动内 | 有界简单任务可起点设在 high 以下 |
| maxTokens | Sonnet 5，5 个正常输出峰值 103 tokens → 设 155 围栏 | 同一 verbose prompt：2,048 上限生成 **2,048** tokens；155 上限生成 **155** tokens | 省下 **1,893** 输出 token，但两者都被截断 |

### 架构/信息流图

```
Request
  ├─ cache_control / cachePoint: ttl=1h  ──► Prompt Cache (account+Region)
  │        └─ 检查点顺序: tools → system → messages
  ├─ serviceTier: {"type":"flex"|"default"} ──► Serving Tier（不支持则 ValidationException）
  ├─ output_config.effort: low..max        ──► 推理 token（按 output 计费，受 maxTokens 约束）
  ├─ inferenceConfig.maxTokens             ──► 输出上限 + 并发额度预扣（input + maxTokens）
  └─ 若不设 → 模型默认（Opus 5 high / Haiku 5.5 medium）
Response
  └─ usage: input / output / cache_read / cache_write + serviceTier + stopReason
```

### 与前版/竞品的关键差异

| 维度 | 朴素做法 | 文中建议 |
|------|---------|---------|
| 缓存 TTL | 默认 5m 或一律 1h | 按复用间隔选：≤5m 间隔用 5m；>5m 且每小时 ≥2 次用 1h（3 次起优于不缓存） |
| 服务档 | 全部走 Standard | 夜间/评测/回填走 Flex；不支持的模型 catch ValidationException 再决定是否回退 |
| 推理档 | 照模型默认（Opus 5 = high） | 常规有界任务从 low/medium 起，用 pass rate + OutputTokenCount 验证 |
| maxTokens | 随手设大值 | 按任务输出分布取 P95/P99 再加余量，并监控 `stopReason == max_tokens` |
| 换模型后 | 假定参数不变 | 为每个模型版本/Region/API 维护能力记录（TTL、service tier、effort 档、输出上限） |

## 实用评估

### 什么场景值得用

- **高频 tool-calling agent**：system prompt + 工具定义固定，缓存读写比（0.1x 读价）直接摊薄每轮成本，还能用 `cache_read` 计数器验证命中。
- **定时批处理 / 评测 harness**：Flex 在支持模型上是半价，文章实测延迟差可忽略——典型的「用时间换钱」。
- **长输出易失控的 codegen / 摘要**：155 围栏的 1,893 token 省法说明 `maxTokens` 能把一次跑飞的成本封顶。

### 什么场景不值得用

- **1 小时只用一次的 prompt**：1h 写价 2x，第二次请求才回本，单次请求直接亏。
- **交互式实时产品**：延迟敏感流量应留在 default，文章明确建议。
- **把 maxTokens 当安全控制**：文章原话——「an output ceiling isn't a safety control」，要防 prompt 注入/有害内容应上 Bedrock Guardrails。
- **多轮/agent 链里砍得太狠**：截断会级联破坏后续步骤，文章提醒「token 省下来了但任务坏了不算省」。

### 迁移成本

- 已经是 Bedrock Converse API 用户：**只改请求参数**，无 SDK 迁移，0 依赖升级。工作量主要是「按任务类型统计 P95/P99 输出分布」的仪表盘 + 1 次灰度。
- 从 OpenAI/自建推理迁来：需要把 `cache_control`（InvokeModel）或 `cachePoint`（Converse）嵌入现有 prompt 构建器，并给多租户场景加 hash 前缀，预计 1-2 天工程。
- 需要新增一个「模型能力记录」：模型版本 × Region × API 的 TTL/档位/effort 支持表，否则 Flex/1h 在不支持的模型上会直接 `ValidationException`。

## 对你的意义

如果你是 Ken——这套数字可以直接对照到自己的 LLM 流水线（VLA Daily 两阶段、AI App 采编、Deep Dive 生成）：

- **09:50/14:30 等定时批量任务**：如果用的是 Bedrock，属于典型的 latency-tolerant 场景，先查目标模型是否支持 Flex。
- **固定的长 system prompt + 大量工具 schema**：按「每小时复用 ≥2 次」阈值决定 5m vs 1h TTL，并用 `cache_read` 验证真实命中。
- **Deep Dive 生成类长输出**：用日志统计每个任务输出分布，取 P99 加余量做 maxTokens，**比盲目设一个 8K 上限更省也更安全**。
- **建议**：**观望为主、选点试用**——不急着全量改，先挑 1 个高频任务按文章的回环（确认模型支持 → 一次只改一个开关 → 量 token/cost → 量质量）跑一轮。

> ⚠️ 取材说明：本文所有数字均来自 AWS 官方博客原文的实测表格；具体模型支持矩阵与价格以 Bedrock Pricing 页和服务支持矩阵为准。文章测试 model 为 Claude Sonnet 5 / Opus 5、Claude Haiku 5.5 与 Nova 2 Lite，换模型需重跑对照。

## 关键代码/配置片段

Converse API — 1 小时缓存检查点（原文）：

```json
{ "cachePoint": { "type": "default", "ttl": "1h" } }
```

选择 Flex 服务档（原文）：

```json
{ "serviceTier": { "type": "flex" } }
```

把推理档调低（原文，注意 `effort` 放在 `output_config` 而非 `thinking`）：

```json
{
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "low" }
}
```

按任务类型设定输出围栏（原文，155 token 为示例值）：

```json
{ "inferenceConfig": { "maxTokens": 155 } }
```

---
[← Back to Deep Dives](./README.md)
