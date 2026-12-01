---
auto_generated: true
generated_at: "2026-12-01T05:46:04Z"
source_url: "https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models"
signal_type: "blog_post"
---
# IBM 开源 Granite Docling V2：单卡可跑的文档结构化 VLM 双档模型 (Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-01
>
> **项目/工具**: Granite Docling V2（2B / 500M）
> **链接**: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
> **核心定位**: 用两个小尺寸 Apache 2.0 开源 VLM，一次性把整页文档（表格/公式/代码/版面顺序）转成结构化 DocLang，替代「版面检测 + OCR + 表格识别 + 后处理」这条多模型流水线

## ⚡ 快速判断（30 秒读完这段就够了）

- **一句話定位**：IBM Docling 团队发布 V2，把「整页理解」压进 2B 和 500M 两个模型，500M 单卡 18.49 页/秒，2B 追求最高精度。
- **現在值得用嗎**：值得——如果你在做 RAG 文档入库、需要自托管、且不想拼装四五个专用模型。前提是你能接受「模型输出格式即 DocLang」这个新协议。
- **適合場景**：批量扫描 PDF / 科学论文 / 财务报告 / 表单 / 幻灯片入库；本地或私有云跑，不能把文档送外部 API 的合规环境。
- **不適合場景**：已经是纯数字原生 Markdown 的文档（用不着 VLM）；超高精度的手写体识别（官方未给出该场景数据）；对亚秒级延迟极敏感的在线场景（Flash 版只在 watsonx 产品里有，开源权重未见）。
- **與 SmolDocling / Granite Docling 258M 核心差異**：仍是「小模型读整页」的思路，但精度大幅提升，且 500M 版本比前代 258M 更快；新增 DocLang 开放格式与 LF AI & Data 工作组背书。

## 是什么 / 解决什么问题

文档转换的老问题是「碎片化流水线」：版面分析做一个模型、OCR 做一个、表格识别做一个、公式识别再做一个，最后拼装时阅读顺序经常错乱。链条越长，误差累积越多，而且工程维护成本随模型数量线性增长。

Granite Docling V2 走的是相反路线：**一个模型，输入整页图像，输出完整的结构化文档**。官方 blog 的原话是「turn any page into a complete, structured document in a single step, with every element in its place」——每个元素保留它的类型、页面位置和阅读顺序，不会被压平成纯文本。

相比前代（SmolDocling-256M、Granite Docling 258M），V2 不是换架构，而是把「小模型读整页」这条路走通到底：2B 版本在官方给出的十个 benchmark 上准确率最高；500M 版本在单张 GPU 上达到 18.49 页/秒，精度紧随其后。一个有意思的设计是 500M 会「按需细看」——只在密集页、小字号页上投入更多计算，其余页快速通过，从而在批量场景保住吞吐。

## 技术架构拆解

### 核心设计决策

- **放弃多模型流水线，改为整页端到端**：减少误差累积和工程复杂度，代价是把负担压在单个 VLM 的容量上，所以才有 2B / 500M 两档。
- **双档位而非单模型**：2B 面向「精度优先」，覆盖密集页、小字、复杂表格和公式；500M 面向「吞吐优先」，服务大规模文档集合转换。
- **自适应计算（500M）**：官方描述为「looks more closely only at pages that need it, such as dense pages and small print, so it stays fast on everything else」。具体触发条件与内部分辨率策略需查技术报告。
- **输出协议化为 DocLang**：不是直接吐 Markdown，而是吐一个保留类型 / 位置 / 阅读顺序的开放格式，再由 Docling 转换成 Markdown / HTML / JSON。这一步分离让下游格式演进不必重训模型。
- **支持部分页抽取**：可以只请求表格、只请求公式或只请求文本，不用整页转换。
- **开放许可**：Apache 2.0，模型权重可自托管；推理支持 HF Transformers、vLLM、MLX-VLM（Apple Silicon）、Docling。

### 与前版/竞品的关键差异

| 维度 | SmolDocling-256M / Granite Docling 258M | Granite Docling V2 |
|------|------------|------------|
| 模型尺寸 | 256M / 258M 单档 | 2B + 500M 双档 |
| 精度定位 | 小模型可用级 | 2B「十项 benchmark 最高精度」；500M 紧随 |
| 速度 | 前代为基准 | 500M 比前代 258M 更快，18.49 页/秒（单 GPU） |
| 输出格式 | —— | DocLang 开放格式（LF AI & Data 工作组） |
| 选择性抽取 | 未提及 | 支持按元素类型（表格/公式/文本）请求 |
| 加速版 | 无 | 2B Flash / 500M Flash（仅 IBM watsonx 产品线） |

> TODO: 官方 blog 未给出与 MinerU、Marker、Unstructured.io 等同类工具的横向数字对比，仅声明「sets the accuracy–speed frontier across ten document conversion benchmarks」。具体每项 benchmark 分数需查 Docling Benchmark Explorer 与 arXiv 技术报告（2611.37727）。

### 架构/信息流图

```
┌──────────────┐
│  PDF / 图像页 │
└──────┬───────┘
       │ 整页渲染
       ▼
┌──────────────────────────────┐
│  Granite Docling V2 (2B/500M) │
│  - 500M: 自适应按需细看        │
│  - 可选：只抽表格/公式/文本     │
└──────────────┬───────────────┘
               │ DocLang
               ▼
┌──────────────────────────────┐
│  DocLang 结构化文档            │
│  元素类型 + 页内位置 + 阅读顺序  │
└──────────────┬───────────────┘
               │ Docling 转换器
       ┌───────┼────────┐
       ▼       ▼        ▼
   Markdown  HTML     JSON
       │
       ▼
   RAG / 检索 / Agent 上下文
```

## 实用评估

### 什么场景值得用

- **RAG 文档入库管道**：结构化输出保留表格与阅读顺序，直接减少「表格被拍平成一行乱码」这类典型 chunk 质量问题。
- **合规受限的自托管环境**：Apache 2.0 权重 + 单卡推理，文档不出内网，这是云 API 方案做不到的。
- **文档类型混杂的批处理**：官方明确覆盖科学论文、财报、表单、报纸、幻灯片，一个模型通吃，免去按文档类型切分路由。
- **Apple Silicon 本地开发**：MLX-VLM 支持意味着 Mac 上也能跑，不必先买 GPU 卡。

### 什么场景不值得用

- **纯数字原生文本**（已有干净 Markdown/HTML 的内容）：用 VLM 是杀鸡用牛刀，还引入幻觉风险。
- **要求逐字符 100% 还原的法务/档案场景**：VLM 是生成式输出，必然可能出现漏字、合并单元格误判。前代工具在这一点上不会更差，但 VLM 的失败模式更「像模像样」——错得不容易发现，这是必须写进验收流程的风险。
- **极低延迟在线服务**：18.49 页/秒是批处理视角的数字，Flash 加速版只在 IBM watsonx 商业产品中提供，开源权重是否同等可用，官方未说明。
- **手写体为主的文档**：官方 blog 未提供手写场景数据，不要假设它能直接替代专用 ICR 方案。

### 迁移成本

从 SmolDocling / 258M 迁移：模型接口在 Docling 里兼容，主要工作是**重跑评测**——因为输出格式变成 DocLang，任何依赖旧输出结构的后处理脚本都要改。如果之前是自己拼 OCR 流水线，迁移是「删掉三个模型 + 换一个」的结构性简化，工程上是净收益，但验收标准要重写（旧的字符级 diff 指标不再适合生成式输出）。

> TODO: 官方未给出具体迁移工时指引，实际工作量取决于下游解析器的耦合深度。

## 对你的意义

对 Ken 的 AI 应用开发者身份，这条线的价值在**数据入口**。做 RAG 工具链的人都有共识：检索效果的上限由 chunk 质量决定，而 chunk 质量的上限由文档解析决定。Granite Docling V2 是目前少数「小到能自托管、好到能替代商业 OCR」的选项，值得进你的 RAG 技术选型清单。

我的判断：**可以立刻在旁路上试用，但别急着替掉主链路**。先拿你手上最容易翻车的一批 PDF（我猜是带合并单元格的财报或双栏论文）跑一轮，人工抽查 30 页，对比现有解析器的表格结构准确率。如果表格这一项明显胜出，再谈切换。

一个值得留意的信号：DocLang 背后是 IBM、NVIDIA、Red Hat、ABBYY、HumanSignal 在 LF AI & Data 下成立的工作组——这是在试图把「文档中间表示」做成标准，类似 structured output 之于 Agent。如果这个格式被上游工具采信，解析层的可替换性会显著提高，长期看比单个模型精度更重要。

## 关键代码/配置片段

官方 blog 未给出可直接复制的推理代码，只列出支持的运行栈。以下为 blog 原文列出的生态，非编造：

```
推理后端（官方列出）:
- Hugging Face Transformers
- vLLM            (fast serving)
- MLX-VLM         (Apple silicon)
- Docling         (转换到 Markdown / HTML / JSON)

模型：
- ibm-granite/granite-docling-v2-2b
- ibm-granite/granite-docling-v2-500m

许可：Apache 2.0
输出格式：DocLang (doclang.ai)
```

```
实测入口（官方提供）:
- Playground: huggingface.co/spaces/ibm-granite/granite-docling-v2-playground
- 基准对比:   docling.ai/benchmarks/
- 技术报告:   arXiv 2611.37727
```

> TODO: 具体调用示例（如 `from docling.document_converter import DocumentConverter` 的 V2 配置参数）待从 Docling GitHub 或技术报告补充后再写入，避免编造 API。

---
[← Back to Deep Dives](./README.md)
