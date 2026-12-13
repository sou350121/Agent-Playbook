---
auto_generated: true
generated_at: "2026-12-13T06:45:33Z"
source_url: "https://research.meta.ai/blog/muse-ember-1-1"
signal_type: "significant_update"
---
# Meta Muse Ember 1.1：把「每任务成本」压到 0.077 美元的 Agent 专用小模型 (Meta Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-13
>
> **项目/工具**: Muse Ember 1.1（Meta Model API 模型 `muse-ember-1.1`）
> **链接**: https://research.meta.ai/blog/muse-ember-1-1
> **核心定位**: 一个定位为「子 Agent / 高频执行层」的小模型——Terminal-Bench 4.1 从 41.9 升到 54.0，同时把长上下文溢价取消、缓存输入读取降价 50%，每任务成本从 1.0 的约 0.116 美元降到 0.077 美元。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Meta 用「单位智能的价签」打 Agent 编排市场，把「大模型规划 + 便宜小模型干活」从架构口号变成可算账的成本结构。
- **現在值得用嗎**：看场景——如果你的 Agent 系统里存在「每天几千次短代码子任务 / 长文档抽取」这类高频执行层，值得立即拿真实流量做对照；如果只是日常对话，取代你主力模型没有意义。
- **適合場景**：代码 Agent 的子任务执行、长上下文文档批处理、需要复用同一 prompt 前缀的高并发流水线。
- **不適合場景**：复杂推理主规划（FrontierCode 2.0.1 仅 29.7，低于对手）、强安全合规敏感的高风险任务（需自行做后训练评估）。
- **與前版/競品核心差異**：不是「更聪明的小模型」，而是「更好卖的小模型」——相比 1.0，核心卖点是长上下文单位成本几乎压平（256K 时的相对成本 1.0，1.0 版本在 256K 是 3.5×，32K 为 1×）。

## 是什么 / 解决什么问题

Meta 的叙事主线很清晰：上一个版本 Muse Ember 1.0 打的是「efficiency frontier」，也就是「没有模型在每任务更低的成本上拿到更高分」。1.1 把这枚钉子往里敲了一寸——官方原话是 "no model scored higher for less per task"，1.1 则 "pushes that frontier further"。

需要看清它解决的痛点。过去一年 Agent 工程最大的瓶颈不是「主模型不够聪明」，而是**编排成本不可控**：一个主 Agent 会话会向外派发数百次子任务（代码片段改写、文件检索、日志归因、PDF 表格抽取），如果这些都走顶级模型，Token 账单会随任务量线性爆炸。Muse Ember 1.1 的官方描述明确指向这一点：

> "It works especially well as a subagent: a larger model like Muse Wonder plans, Muse Ember handles the volume."

所以正确理解是：**它不是来抢「最强模型」的椅子，而是来抢「Agent 系统里的第二个座位」**。这跟 Anthropic Haiku / OpenAI 小模型线是同一个竞争位，区别在于 Meta 把「上下文越长越贵」这条行业默认规则直接拆掉了。

## 技术架构拆解

### 核心设计决策

- **推理档位（reasoning effort）仍是一等公民**：官方 Intelligence vs Cost 图表里，每个模型都有 max / xhigh / high / medium 等档位点，说明模型按推理深度分档计价。1.1 的比较点是 "at max reasoning"，即最贵档位下仍然划算。
- **长上下文成本几乎恒定**：官方给出「256K 上下文时的每生成 token 成本 ≈ 1.0 版本 48K 时的成本」。从原始数据看，1.1 的相对每 token 成本曲线在 32K 为 0.8，一直压到 256K 仍是 1.0，1M 才升到 1.9（prefill）；而 1.0 在 128K 就冲到 2.1，512K 已到 6.6。
- **定价策略替代模型吹嘘**：直接取消 long-context premium，缓存输入读取降 50%，新输入/输出 token 降 30%。这类「结构性降价」比任何一个 benchmark 数字更能改变工程决策。
- **安全框架统一到旗舰标准**：按 Meta Superintelligence Scaling Framework 做化生、网络安全、失控风险三类评估，称在缓解后均低于高风险阈值——这是小模型合规叙事的标准答案，但值得记下它的评估口径。
- **生态铺开**：上线当日在 Muse Code、Meta Model API、Google Cloud、Cloudflare、Oracle、OpenCode、OpenRouter、Vercel、Box 同时可用，等于一开始就卡进 Agent 工具的中间层。

### 与前版/竞品的关键差异

| 维度 | Muse Ember 1.0 | Muse Ember 1.1 |
|------|----------------|----------------|
| Intelligence Index | 34.2（对应 Cost Per Task $0.116） | 40.8（对应 Cost Per Task $0.077） |
| Terminal-Bench 4.1-AA（Coding） | 41.9 | 54.0 |
| AutomatioBench-AA（Agents） | 37.8 | 42.2 |
| Agents' Last Exam | 61.6 | 66.4 |
| FrontierCode 2.0.1-AA（越低越差） | 27.0 | 29.7 |
| OSWorld 2.1 | 39.1（binary） | 75.7（partial） |
| 256K 上下文相对每 token 成本 | 约 3.5×（1.0 基线 32K=1×） | 约 1.0× |
| 定价 | 较 1.1 高 30%，长上下文有溢价 | $0.07 / 百万输入，$0.35 / 百万输出 |

与同期竞品对比（官方图表的 max 档位点）：

| 指标 | Muse Ember 1.1 | Claude Haiku 5.5 (max) | GPT-6 Luna (max) |
|------|----------------|------------------------|------------------|
| Cost Per Task | $0.077 | $0.411 | $0.152 |
| Intelligence Index | 40.8 | 36.5 | 27.9 |
| Terminal-Bench 4.1-AA | 54.0 | 33.3 | 12.6 |
| AutomatioBench-AA | 42.2 | 13.9 | 20.2 |

> 注：以上均为 Meta 官方 blog 公布的第三方（Artificial Analysis）与自测数据，未经独立复现；对比时使用了各家不同的 reasoning effort 档位，横比需谨慎。

### 架构/信息流图

```text
              ┌──────────────────────────┐
              │  规划层：大模型（Muse Wonder 等）│
              │  任务分解 / 结果仲裁 / 决策    │
              └─────────────┬────────────┘
                            │ 数百次/会话的子任务派发
                            ▼
        ┌────────────────────────────────────────┐
        │  Muse Ember 1.1  ── 高频执行层            │
        │  · 代码子任务（Terminal-Bench 54.0）      │
        │  · 长文档 / PDF 抽取（GDP.pdf 27.4）      │
        │  · 工具调用 / 业务工作流（AutomatioBench 42.2）│
        └─────────────┬──────────────────────────┘
                      │ 结果回传，主模型只看摘要
                      ▼
        ┌────────────────────────────────────────┐
        │  成本结构：                             │
        │  long-context premium 取消              │
        │  缓存输入读取 -50%                      │
        │  新输入/输出 token -30%                 │
        └────────────────────────────────────────┘
```

## 实用评估

### 什么场景值得用

- **代码 Agent 的子任务执行**。官方说它 "handles the coding subtasks agents send off hundreds of times a session"。Terminal-Bench 4.1-AA 从 41.9 到 54.0、Coding Agent Index-A 从 40 到 46，是这次涨幅最大的一块，说明模型能力与场景是匹配的。
- **长上下文批处理流水线**。256K 上下文下成本几乎不涨，加上缓存输入读半价，对「同一份长文档反复提问」的模式极其友好——典型如合同审查、论文抽取、日志归因。
- **想重构成「双模型路由」的团队**。如果你的架构本来就是大模型规划 + 廉价模型执行，这是一个零成本换底座的机会，因为 OpenCode、OpenRouter、Vercel 等主流编排入口都已上架。

### 什么场景不值得用

- **复杂推理主规划**。FrontierCode 2.0.1-AA 仅 29.7，在同组对比中最低（Claude Haiku 5.5 为 34.9）。把最强模型拆掉换成它来做架构级决策是错误的选择。
- **强安全合规敏感场景**。官方虽然声称三类风险低于阈值，但这是「缓解后」的自评，且它自动运行于 Meta 的 guardrail 下，企业若有本地化或定制化合规要求，不能直接套用。
- **需要长期稳定的生产基线却无法锁定版本**。一周免费试用后定价才生效，且模型迭代频繁，需要通过 OpenRouter 等中间层时注意版本别名是否被重定向。

### 迁移成本

- **API 层**：改 model 名即可（`muse-ember-1.1`），配合原生支持的 OpenRouter / Vercel / OpenCode 等，实现成本主要是回归测试，不是重写代码。
- **架构层**：如果原来只用单一强模型，需要拆分「规划 / 执行」两层，并设计子任务结果压缩回传（否则长上下文的成本优势会被主模型消耗掉）。这部分工程量依系统复杂度差异很大，待验证。
- **评估层**：必须用你自己的黄金测试集复跑——官方 benchmark 无法替代领域内实测。

## 对你的意义

结合 Ken 的系统：本仓库这套「确定性脚本 + LLM 生成」的两阶段管线，其实正是 Muse Ember 1.1 瞄准的形状。关键信号是：**当廉价执行层的长上下文成本被压平后，把"原文整篇塞进去"的暴力式 prompt 可能重新变得划算**，这比精心设计的多轮摘取流水线更省维护成本。

具体建议：**先观望再小规模试用**。理由有三条——
1. 官方数据为自测，需要在你自己的语料上复现 Terminal-Bench 之外的领域任务（比如 RSS 摘要、论文分类）的真实提升；
2. 有 7 天免费窗口（截至 12 月 15 日），可用于搭一条对照基线，但不要在这段时间里切生产链路；
3. 它的竞争位是「执行层」，而你的系统里 LLM 调用很多是「一次性生成」，未必能吃到子任务的规模红利。

如果试用有效，最先该换的是最机械、最高频的环节（如批次摘要、标签提取），而不是最需要判断力的报告撰写环节。

## 关键代码/配置片段

模型调用点（来自官方 availability 段落，非编造）：

```text
模型 ID: muse-ember-1.1
接入渠道: Muse Code / Meta Model API /
         Google Cloud / Cloudflare / Oracle /
         OpenCode / OpenRouter / Vercel / Box
试用: 截至 2026-12-15 免费
定价（试用后）: $0.07 / 1M input tokens
               $0.35 / 1M output tokens
长上下文: 无额外溢价（long-context premium removed）
缓存输入读取: 较 1.0 降 50%
```

官方参考的成本曲线关键点（相对每 token 成本，1.0 @32K = 1×）：

```text
上下文长度    1.0 (prefill)   1.1 (prefill)   1.1 (decode)
  32K           1.0             0.8             0.8
  64K           1.3             0.9             0.8
 128K           2.1             0.9             0.9
 256K           3.5             1.0             1.2
 512K           6.6             1.2             2.2
   1M          11.9             1.9             3.5
```

> TODO: Muse Wonder 的公开定价与能力细节，决定「规划层」是否也要一并更换；本次未取到。

---
[← Back to Deep Dives](./README.md)
