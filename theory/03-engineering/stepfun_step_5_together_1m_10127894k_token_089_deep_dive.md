---
auto_generated: true
generated_at: "2026-12-16T05:45:34Z"
source_url: "https://www.together.ai/blog/step-5-api"
signal_type: "significant_update"
---
# StepFun Step 5 上架 Together Serverless：1M 上下文、缓存定价与 Agentic 成本实测 (StepFun Step 5 on Together Serverless Inference)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-16
>
> **项目/工具**: StepFun Step 5 (Together AI Serverless Inference)
> **链接**: https://www.together.ai/blog/step-5-api
> **核心定位**: StepFun 旗舰 agentic 模型的升级版（Step 5 Preview → Step 5）正式上架 Together 无服务器推理，1M 上下文 + 自动 prompt caching，并把「单次任务要多少 token」作为核心指标来打

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：StepFun 的 agentic 旗舰升级版，在 Together 上以 `stepfun-ai/Step-5` 提供，主打 1M token 上下文 + 低成本长上下文（缓存输入 $0.10/1M）。
- **現在值得用嗎**：看場景 — 如果你有「长文档/大代码库反复问答」或「需要 1M 上下文的多轮 agent」场景，价格结构很有竞争力；如果只是普通对话/短任务，和现有模型比优势不明显。
- **適合場景**：长上下文文档 QA、带大 prefix 的多轮 agent loop、成本敏感的 tool calling。
- **不適合場景**：需要稳定 reasoning_content 回传的严格链路（实测 19 次 tool-call 回复中有 6 次 reasoning_content 为 null）；对缓存命中率有确定性要求（best effort，首次/第二次 follow-up 可能 0 命中）。
- **與 Step 5 Preview 核心差異**：Artificial Analysis Intelligence Index 29 → 40，Terminal-Bench 4.1 33.8% → 44.4%，DeepSWE 62.0% → 74.8%，且每任务输出 token 减少 45%–63%（均为 StepFun 自报）。


## 是什么 / 解决什么问题

StepFun 把 Step 5 定义为「面向 agentic 工作的旗舰模型升级版」，是根据开发者与用户对 Step 5 Preview 的反馈打磨出来的（据 Together blog 引用 StepFun 公告）。真正的变化不只是分数——而是**每次任务消耗的 token 量被当作一等指标**：StepFun 公告里同时给出了每个评测的分数和「每任务输出 token 变化百分比」。

对于做 agent 的团队，这个指标比单次 benchmark 分数更接近账单：一个 agent loop 跑 5–20 轮 tool call，输出 token 里有大量 reasoning token，费用会被放大。Step 5 的卖点正是「更高的任务成功率 + 更少的输出 token」。

Together AI 的这篇 blog 除了转述 StepFun 的数字，还自己做了一批实测：缓存命中率、894k token 单请求的真实成本、tool calling 样本重复跑 20 次的稳定性。这类**平台侧实测**比厂商自报数据更值得参考。

## 技术架构拆解

### 核心设计决策

- **1M 上下文窗口（1,048,576 tokens）**：面向长代码库/长文档场景，配合 prompt caching 控制成本。
- **自动 prompt caching，价格 $0.10 / 1M cached input**：无固定费率差模型下的 1/10。关键使用方式是把参考资料放 prompt 开头、问题放末尾——前缀匹配才能命中。
- **reasoning_content 字段**：模型回答时把推理内容放在 `choices[0].message.reasoning_content`，且 reasoning token 计入 output token 计费。
- **标准 tools 参数 function calling**：兼容 OpenAI SDK（设置 base_url 为 `https://api.together.ai/v1` 即可）。
- **多模态输入**：支持 text + image（image_url block），输出为 text。

### 与前版/竞品的关键差异

| 维度 | Step 5 Preview（前版） | Step 5（现在） |
|------|------|------|
| Artificial Analysis Intelligence Index | 29 | 40 |
| Terminal-Bench 4.1 成功率 | 33.8% | 44.4% |
| DeepSWE 分数（mini-swe-agent harness） | 62.0% | 74.8% |
| 每任务输出 token | 基准 | 分别减少 53% / 63% / 45% |

以上均为 StepFun 公告自报数据（来源：Together blog 引用的 StepFun announcement）。Together 侧实测的数据是对 endpoint 直接跑出来的：

| Together 实测项 | 结果 |
|------|------|
| 894,064 输入 token 单请求（中间藏一个事实） | 48 个输出 token 内准确返回该事实，成本 $0.8942（其中 $0.8941 为输入） |
| 60 次 follow-up 请求的缓存命中 | 52/60 命中约 95% 输入 token；0 命中的 8 次都是首/第二次 follow-up；第 3 次起 45/45 全部命中 |
| Tool calling 样本 ×20 | 19/20 首次回复即调用 run_sql（两次模型调用收敛）；1/20 直接文本作答 |
| 19 次 tool-call 回复中 reasoning_content 存在率 | 13/19 存在，6 次为 null |
| 38,752 输入 token（其中 36,864 cached）+ 123 输出（93 为 reasoning） | 请求成本 $0.0059；同系列首请求（38,757 输入, 0 cached, 62 输出）$0.0389 |

### 架构/信息流图

```
你发请求 ──► Together 无服务器推理 (stepfun-ai/Step-5)
                 │
                 ├─ 前缀匹配 ──► Prompt Cache ($0.10/1M)
                 │                └─ 缓存 best-effort，约 1h 有效
                 ├─ 新输入 ────► $1.00/1M
                 └─ 生成 ──────► reasoning_content + content
                                  └─ 全部计入 output ($2.70/1M)

成本 = 输入 token × $1 + cached 输入 × $0.10 + (含 reasoning 的输出 token) × $2.70
```

## 实用评估

### 什么场景值得用

- **长文档 QA / RAG 中的大 chunk 反复提问**：200k token 文档首次读 $0.2054，若按实测 95% 命中缓存再问新问题只需 $0.0344（假定条件：缓存命中比例取 38,752-token 测试得到的 95%）。
- **带大静态 prefix 的多轮 agent**：第 3 次 follow-up 起 45/45 全部命中缓存，意味着把系统提示 + 工具定义 + 检索结果固定放前面的 agent loop 能稳定吃到 $0.10/1M 的价格。
- **成本敏感的工具调用**：19/20 次日均正确完成「两表 join + 聚合」的 SQL tool call，推理输出 token 减少 63%（自报）。

### 什么场景不值得用

- **需要可靠回传 reasoning_content 的链路**：实测 6/19 的 tool-call 回复 reasoning_content 为 null。如果你的流程依赖「把推理一起塞回历史」，这 31% 会改变行为。
- **要求确定性缓存命中率**：缓存是 best-effort，首/第二次 follow-up 有 7/15 命中、8/15 未命中。短会话场景基本吃不到缓存红利，价格按 $1.00/1M 算。
- **把 reasoning 回传历史后以为免费**：Together blog 明确指出，发送回历史的 reasoning 会在后续调用中被当作输入计费。
- **多模态输出需求**：只输出 text，不支持图片生成。

### 迁移成本

- 已经是 Together Serverless 用户：改 model 字符串为 `stepfun-ai/Step-5` 即可，约数分钟。
- 用 OpenAI SDK 的用户：把 base_url 设为 `https://api.together.ai/v1`、API key 换成 Together AI key，引用 `reasoning_content` 时需要自己适配字段（标准 OpenAI 格式没有）。
- 从 Step 5 Preview 迁移：接口层面无变化，但要注意 reasoning token 已计入 output 计费，prompt 里的「先展示推理」指令会直接转化为成本。

## 对你的意义

对 Ken 目前的 AI 应用线来说，这个更新的真实价值是**给出了一个可代入预算的成本公式和一组平台侧实测数字**，而不是「又上了一家模型」。如果你在做 RAG 工具链或带大量静态上下文（系统提示、工具定义、知识库片段）的 agent，可以把它当作一个具体的比价基准：$1 / $0.10 / $2.70，以及「前缀固定才省、首次不保证命中」的缓存语义。

建议：**观望并在已有关键性长上下文任务上做一次 A/B**，不要为它重构整条链路。重点检验两件事：(1) 你自己的任务里缓存命中率与「第 3 次起稳定命中」是否成立；(2) reasoning_content 有时为 null 会不会打断你的 tool call loop。

## 关键代码/配置片段

最小的 chat completion（curl，来自 Together blog）：

```bash
curl -X POST "https://api.together.ai/v1/chat/completions" \
 -H "Authorization: Bearer $TOGETHER_API_KEY" \
 -H "Content-Type: application/json" \
 -d '{
 "model": "stepfun-ai/Step-5",
 "messages": [
 { "role": "user", "content": "Write a SQL query that returns the five customers with the highest total order value from tables customers(id, name) and orders(id, customer_id, total)." }
 ]
}'
```

注意回复里的 reasoning 字段和 usage 结构（Together blog 提供的实测 usage 片段）：

```json
{
 "prompt_tokens": 38752,
 "completion_tokens": 123,
 "prompt_tokens_details": {"cached_tokens": 36864},
 "completion_tokens_details": {"reasoning_tokens": 93}
}
```

Tool calling loop 的关键点（来自 blog 示例）：把模型回复 **原样** append 回 messages（含 reasoning_content，如果存在），再为每个 tool_call 加一条 tool 消息，直到返回文本。blog 明确提醒：**回传历史中的 reasoning 在后续调用中按输入计费**。

---
[← Back to Deep Dives](./README.md)
