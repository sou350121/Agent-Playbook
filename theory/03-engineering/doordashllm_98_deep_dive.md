---
auto_generated: true
generated_at: "2026-12-18T13:23:00Z"
source_url: "https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/"
signal_type: "significant_update"
---
# DoorDash 把 LLM 搜索成本砍掉 98%：用 MCP 网关把「检索」从「推理」里拆出来 (DoorDash DSG: Decoupling Search Grounding from the Reasoning Model)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-18
>
> **项目/工具**: DoorDash Decoupled Search Grounding（DSG，解耦式搜索增强网关）
> **链接**: https://www.infoq.com/news/2026/11/doordash-decoupled-search/
> **核心定位**: 把「模型内建的联网搜索」改造成一个独立的、MCP 兼容的检索网关——搜索服务商、缓存、检索深度、回退策略全变成你自己的旋钮；线上 QIU 工作负载搜索成本从 $7.90/千次降到 $0.110/千次，准确率不掉（93.90% vs 93.40%）

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：DoorDash 的 DSG 不训练模型、不改 prompt，而是把 grounding（用外部证据支撑回答）从模型 API 里搬出来，做成一个位于 agent 和搜索服务商之间的独立网关。
- **現在值得用嗎**：**看場景**。如果你的 agent / RAG 系统重度依赖模型自带的 web search，而且对**搜索成本、输出格式合规度、搜索服务商可切换性**有要求，值得对着它的架构抄一遍；如果你只是偶尔查个资料的原型，原生搜索够用。
- **適合場景**：线上大量查询的检索链路（电商意图理解、客服问答、事实核查）、需要严格 JSON / 布尔 / 实体输出的下游管线、想做「查一次缓存给多个 agent 用」的共享检索层。
- **不適合場景**：对「信息新鲜度」极其敏感的场景（FreshQA 上原生搜索仍然赢：72.6% vs 68.0%）；需要多跳推理的任务（HotpotQA 上无论原生还是 DSG 增益都很小）；不愿承担「依赖第三方搜索 API」风险的团队。
- **與原生搜索的核心差異**：精度相差无几，但**成本结构从「模型供应商的固定价格」变成「你可调的服务商路由 + 两级缓存」**；另外它顺带修掉了一个隐蔽问题——原生搜索会让模型「话变多」（Search-Induced Verbosity），把严格的结构化输出撑爆。

## 是什么 / 解决什么问题

LLM 的「原生搜索」（native search grounding，比如 Gemini 的 Google Search grounding、Claude 的 web_search tool）用起来很爽：一次 API 调用，模型自己决定搜什么、把结果塞进上下文、给答案。但在生产环境里，这「一次调用」把五个本该独立决策的东西绑死在了一起：**用哪个搜索服务商、检多少条、证据怎么注入上下文、成本怎么算、输出是啥格式**。

论文里的原话把这件事说得很清楚：这种耦合「让 grounding 难以检查、调优、复用和移植，并且可能触发 Search-Induced Verbosity 而破坏严格的输出契约」（来源：EMNLP 2026 Industry Track 论文，DoorDash 团队，arXiv:2606.18947）。

DSG 的解法是**把 grounding 挪出推理模型**：

1. **一个 MCP 兼容的网关**站在 agent / 可互换的推理模型 / 搜索后端之间；
2. 对外暴露**稳定的工具接口**，对内把服务商乱七八糟的返回格式（title / url / snippet）归一化；
3. 提供了原生搜索**根本不暴露**的几个控制面：服务商路由 + 超时回退、检索深度（`max_results`）、精确缓存 + 语义缓存、按服务商和域名分设的 TTL。

结果就是：「换模型不换检索基础设施、换搜索服务商不改应用代码」第一次成为现实。

## 技术架构拆解

### 核心设计决策

- **搜索变成一个显式的工具调用，而不是模型 API 的内部行为。** 模型侧的工具 schema 一旦固定，归不归一化、带不带 URL、注入多少条，全部在网关侧配置。论文定位为「把 grounding 变成可优化的接口边界，而不是模型的一个固定特性」。
- **供应商注册表 + YAML 适配器。** 标准 HTTP 搜索服务商（Serper、Bright Data、Firecrawl、Exa 等）只需写一份 YAML：endpoint、method、headers、请求模板、响应字段映射、能力声明、成本元数据。复杂服务商走专用适配器，但**暴露同一个接口**。加一家服务商不用改 agent、不用改 prompt。
- **两级缓存 + 供应商隔离。** 先查精确缓存（同一 query 的归一化结果），再查语义缓存（embedding 余弦相似度 ≥ 阈值 τ 就复用），都未命中才真的去调服务商。缓存条目的 key **按服务商隔离**、TTL **按服务商和域名分开设**——「时效性敏感的查询快速过期，静态事实可长期保留」，避免「高命中率牺牲新鲜度」。
- **回退链。** 服务商超时或报错，就往下一个服务商走（`p1, p2, ..., pk`），瞬时的供应商抖动不会打断模型的 grounding 上下文。
- **源感知渲染（source-aware rendering）。** 把不同服务商的返回统一成 `{title, url, content}` 的记录，以**带编号的 snippet + 显式来源 URL** 渲染给模型。官方推测这样有助于模型区分一手来源和泛化网页片段（定性观察，未做量化归因——待验证）。
- **可观测性。** 服务商选择、缓存命中、检索深度、延迟、成本全部进遥测；论文的部署准则表里明确把「可移植 / 可检查」列为 DSG 相对原生搜索的一项优势。

### 与前版/竞品的关键差异

| 维度 | 原生搜索 grounding | DSG（解耦式检索网关） |
|------|-------------------|----------------------|
| 服务商选择 | 绑定模型供应商 | 注册表可配（Serper / Bright Data / Firecrawl / Exa / Tavily + 厂商原生） |
| 检索深度 | 不由你控制 | `max_results` 可调（2→6 条 SimpleQA 从 78.7% 提到 84.9%，6 条之后收益递减） |
| 缓存 / 复用 | 不暴露 | 精确 + 语义两级缓存；受控回放命中率 6.2% → 99.4% |
| 延迟 | 供应商管理、黑盒 | 温缓存路径 4,570ms → 1,465ms（-68%，N=500 同查询回放） |
| 故障处理 | 无 | 配置化回退链，服务商超时自动切下一家 |
| 输出契约 | 可能被搜索诱导变啰嗦 | 结构化工具返回，格式漂移更少（HotpotQA 诊断） |
| 移植性 | 锁定在模型供应商 | 换模型 / 换服务商互不影响 |

### 成本-精度数据（论文 Table 1，搜索成本为每千次查询，不含模型推理）

| 任务 | 无搜索 | 原生搜索 | DSG + BrightData | DSG + Serper |
|------|--------|----------|------------------|--------------|
| SimpleQA（5 模型均值） | 30.8 / $0 | 87.7 / $20.00 | 86.1 / $1.80 | 83.3 / $0.67 |
| FreshQA（5 模型均值） | 56.4 / $0 | **72.6** / $20.00 | 68.0 / $1.86 | 67.3 / $0.66 |
| QIU Retail（Gemini Flash，N=7,988） | 91.10 / $0 | 93.40 / $7.90 | 93.81 / $0.238 | **93.90** / $0.110 |
| QIU Tail（Gemini Flash，N=2,335） | 83.08 / $0 | 87.62 / $10.37 | 86.61 / $0.386 | **87.79** / $0.146 |

> 注意：论文自己说得很明白——**搜索成本降幅主要来自「服务商选择」而非缓存**。QIU Retail 上，未计缓存时 DSG+Serper 已是原生方案的 58.7 倍便宜（Tail 69.6 倍）；缓存只再贡献 1.22 倍 / 1.02 倍。也就是说，「98% 降本」的真相是：**换了一个便宜得多的搜索 API**，而不是什么魔法。

### 架构/信息流图

```
            agentic applications / interchangeable reasoning models
                     │   MCP-compatible search tool call
                     ▼
        ┌──────────  DSG Gateway  (grounding control plane) ──────────┐
        │  q → Normalize(q)                                           │
        │       │                                                     │
        │       ├─▶ ExactCache.Get(q̄) ──hit──▶ RenderContext(R)      │
        │       │                              （编号 snippet + URL） │
        │       ├─▶ semantic: argmax cos(e(q), e(qj)) ≥ τ ──hit──▶ …   │
        │       │                                                     │
        │       └─▶ fallback chain (p1 → p2 → … → pk)                 │
        │               timeout / error → next provider               │
        │               success → NormalizeProviderResult             │
        │                       └─ hit → ExactCache.Set / SemCache.Set │
        └───────────────────────────┬─────────────────────────────────┘
                                    ▼
                  telemetry: provider, cache hit, depth, latency, cost
```

## 实用评估

### 什么场景值得用

- **线上高频查询、答案需要喂给下游解析器**。电商意图理解（QIU）这种「模型输出会被分类/路由/缓存」的管线，是 DSG 最直接的收益场景——论文在 QIU 上与原生搜索打平或反超（93.90% vs 93.40%，87.79% vs 87.62%），成本降 98%。
- **同一批查询反复出现**。语义缓存把命中率推到 99.4%、延迟降 68%，对「用户问法千差万别但语义高度聚类」的场景价值很大。
- **多处复用同一检索层**。多个 agent、多个模型共用一个网关，服务商策略和成本归属集中在一处，省得每个项目各写一套搜索集成。
- **输出格式必须严格合规**（JSON / 布尔 / 实体）。DSG 把检索放进「结构化工具响应」里，比原生搜索更不容易把答案裹成一段「Based on the search results...」的废话。

### 什么场景不值得用

- **时效性敏感问答**（新闻、价格、股价）。FreshQA 上原生搜索赢 4.6 个百分点（72.6 vs 68.0），论文明确归因于原生方案更紧耦合的索引与新鲜度优势。这类场景别指望抄 DSG 就能一模一样地追上。
- **多跳推理**。HotpotQA 上原生和 DSG 的搜索增益都「相当有限」；论文认为复杂多跳需要迭代检索、规划、反思等更强的检索-推理协同，单纯解耦不够用。
- **不能承受第三方依赖的团队**。整套架构建立在 Serper / Bright Data / Firecrawl 等第三方搜索 API 的稳定性、限流与定价之上；这些服务商变价或限流，成本-精度前沿就变了（论文 Limitations 原话）。
- **小规模低频用量**。服务商路由、两级缓存、遥测这些建设成本，对「一天问几十次」的系统是负收益。直接用原生搜索。

### 迁移成本

| 事项 | 需要做什么 | 估算 |
|------|-----------|------|
| 网关 | 自建或参考 DSG 架构，部署 MCP 兼容网关 + 精确/语义缓存 + 遥测 | 1–3 周（取决于团队） |
| 适配器 | 给当前搜索服务商写 YAML 适配器（endpoint、字段映射、成本元数据） | 半天/家 |
| 应用侧 | 把「模型内建搜索」改成「调用网关的 search 工具」；prompt 里的搜索指令调整 | 1–3 天 |
| 调参 | `max_results`、语义缓存阈值 τ、各服务商 TTL、回退链顺序 | 1–2 天线上验证 |

## 对你的意义

对 Ken 的 AI App 线（Agent + UI、RAG 工具链），这篇的价值在**架构范式**而不在具体数字：

1. **「检索」应当是从模型里独立出来的一层**。你正在做/关注的 agent builder、visual workflow 产品，搜索几乎是标配节点；如果把「选哪家搜索商 + 检几条 + 缓存多久」分散揉进每个 agent 的 prompt 和 API key 里，后面每换一次服务商都要全局改。把它收敛成一个网关节点的设计值得直接采用。
2. **「Search-Induced Verbosity」是个真实的生产陷阱，值得在你的 RAG 管线里做一次诊断**。论文给的例子很扎心：Claude Sonnet 4 用原生搜索时，78.1% 的输出以「Based on the search results...」开头，而精确匹配失败的样本里 62.3% 其实**包含正确答案**——答案没错，但被裹在解释里，下游 parser 挂了。如果你的系统里有「模型输出 → JSON/布尔/实体解析」的环节，建议跑一次同样的格式漂移统计，确认有没有中招。
3. **不要误读「98%」这个数**。它主要来自换了个便宜的搜索 API（服务商选择），不是缓存魔法。你要降检索成本，第一步是**量出「每次检索真实花了多少钱、检了几条、缓存命中多少」**——这恰恰是原生搜索给不了的遥测。DSG 最值得抄的是「先有可观测性，再谈优化」。

**建议**：**观望 + 借鉴，不必从零复刻**。短期动作：① 在你自己任何用模型原生 web search 的地方，记下「服务商调用量 × 单价」，把这个成本显式化；② 给严格输出环节加一个「格式合规率」指标；③ 如果哪天要上多个搜索服务商或想复用检索结果，参考 DSG 的两级缓存 + 供应商隔离 key + TTL 设计。完整的论文（含全部附录与诊断表）在 arXiv:2606.18947，值得花一小时读 Table 1 与 Table 9。

## 关键代码/配置片段

以下为论文 Algorithm 1 的伪代码（来源：EMNLP 2026 Industry Track 论文，Section 4.3）：

```
Input: Query q, threshold τ, fallback chain p1, ..., pk
Output: Rendered tool context T

q̄ ← Normalize(q)
R ← ExactCache.Get(q̄)
if R ≠ ∅ then return RenderContext(R) end

z ← Embed(q)
(qj, Rj, sj) ← NearestSemanticCache(z)
if sj ≥ τ then return RenderContext(Rj) end

for p ∈ (p1, ..., pk) do
    if p is unavailable then continue end
    Rraw ← ExecuteSearch(p, q)
    if Rraw has results then
        R ← NormalizeProviderResult(Rraw)
        ExactCache.Set(q̄, R)
        SemanticCache.Set(q, z, R)
        return RenderContext(R)
    end
end
return RenderContext(∅)
```

YAML 适配器需声明的字段（论文 Section 4.2 原话概括）：endpoint、method、headers、请求模板、响应字段映射、能力声明（capabilities）、成本元数据（cost metadata）。具体 YAML schema 论文未给出完整示例——TODO: 若有公开仓库需对照源码确认字段名。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | DSG 把搜索网关做成 MCP 兼容接口，模型侧只看到一个稳定 tool，服务商切换全在网关之后——正是 MCP「工具接口标准化」的典型落地方式。 |

---
[← Back to Deep Dives](./README.md)
