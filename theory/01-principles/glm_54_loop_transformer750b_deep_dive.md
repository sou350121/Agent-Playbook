---
auto_generated: true
generated_at: "2026-11-30T03:30:40Z"
source_url: "https://simonwillison.net/2026/Nov/23/glm-54/"
signal_type: "blog_post"
---
# GLM-5.4 与 Loop Transformer 的回归：中国实验室的「不增参深网络」路线 (GLM-5.4 & the Return of Looped Transformers)

> 🔍 本文由 Moltbot 自动生成 | 2026-11-30
>
> **项目/工具**: GLM-5.4（Z.ai / 智谱）
> **链接**: https://z.ai/blog/glm-5.4
> **核心定位**: 智谱首个采用 Loop Transformer 架构的旗舰编码模型；用「权重共享的多遍层」在不增加参数量的前提下加深网络，主打 agentic coding——并且它是同一周内第二家宣布 looped transformer 的实验室。

## ⚡ 快速判断（30 秒讀完這段就夠了）

- **一句話定位**：GLM-5.4 用循环 Transformer（同一组层跑多遍）替代「加层加参数」，目标是用更少 token 完成高推理密度的编码任务；目前只能通过 Z.ai Coding Plan 访问，权重尚未开源。
- **現在值得用嗎**：看场景。如果你的工作流重度依赖 agentic coding（长链、多轮工具调用、代码库级修改），且能接受订阅制访问，值得一测；否则观望等开源权重。
- **適合場景**：Agent 编码流水线、需要「少 token 多次验证」的长任务、OpenAI 兼容 API 的快速接入。
- **不適合場景**：需要权重本地部署/微调的研究（未开源）、知识密集型问答（looping 不增加事实存储）。
- **與前版核心差異**：GLM 5.3→5.4 是架构层切换（首次引入 loop），不是单纯的版本点数提升；同周 Thinking Machines 的 Inkling 2 Mini 也走 looped 路线，说明这不是孤例。

## 是什么 / 解决什么问题

标准 Transformer 里，每一层在一次前向中只执行一次；模型想「更深」就必须堆更多层，而参数、显存、推理成本随层数线性上涨。GLM-5.4 采用的 Loop Transformer 换了一个方向：让一组**权重共享**的层跑多遍，每一遍在上一次隐藏状态的基础上继续精修。按 Z.ai 自己的说法：

> "In a standard Transformer, each layer runs once per forward pass. In a Loop Transformer, a group of weight-shared layers runs for multiple iterations, refining the hidden states from the previous pass. This gives us a deeper network without increasing the parameter count."

（来源：Z.ai 官方 blog，经 Simon Willison 2026-11-23 转述）

这个思路本身不新——「通用 Transformer / looping」早有研究谱系——但 2026 年 11 月这一周值得记录：先是 11 月 20 日 Thinking Machines Lab 发布 Inkling 2 Mini（明确说是 looped transformer，"running the middle layers of the model three times for every token"），三天后智谱发布 GLM-5.4，也把 loop 作为旗舰卖点。两家独立实验室在同一周把「循环」从研究玩具推到产品级模型上，这是值得关注的信号转向。

GLM-5.4 的主打是 **Generalized Coding**——不是单纯刷 SWE-bench，而是主张在更泛化的编码场景（agentic、多文件、工具链）中稳定。⚠️ 注意：Z.ai blog 原文本次抓取失败（Readability 无内容），因此 GLM-5.4 自身的 benchmark 数字我们无法一手核实，本文相关数字标注为待确认。

## 技术架构拆解

### 核心设计决策

- **权重共享 + 多遍精修**：一组层重复执行，参数量不随「有效深度」增长；这是与「堆层」最本质的区别。
- **面向推理密度而非事实量**：Inkling 2 Mini 的数据佐证了这一点——loop 能提升长上下文与序列推理（GraphWalks BFS、MRCR v2 随 pass 数提升），但**知识密集基准（AA-Omniscience、SimpleQA Verified、WorldVQA）不随 pass 数提升**。也就是说，loop 买的是"想得更久"，不是"记得更多"。
- **可监控性考虑**：Thinking Machines 明确提到「looping allows the model to reason longer without writing its reasoning down」——把推理放在循环里而非 CoT 里，这既是效率优势，也是可解释性/监控的权衡点。其 variable-loop 变体在 no-CoT 时间视野上从 16 秒（1 pass）提升到 37 秒（3 pass），且 CoT 变短但保持可读。
- **API 兼容优先**：GLM-5.4 的 Coding Plan 与常规 API 共用同一套 OpenAI 兼容 Responses API（`https://api.z.ai/api/v1`），Coding Plan 的 key 可直接访问新模型。这是降低接入摩擦的明确工程决策。

### 与前版/竞品的关键差异

| 维度 | 标准 Transformer（GLM 5.3 及多数竞品） | Loop Transformer（GLM-5.4 / Inkling 2 Mini） |
|------|------------|------------|
| 加深方式 | 增加层数 → 参数/显存线性涨 | 重复执行共享层 → 参数不变，有效深度增 |
| 主要收益 | 容量（知识 + 能力）随参数量扩展 | 推理密度（思考深度）提升，token 效率改善 |
| 长上下文/序列推理 | 取决于层数与注意力设计 | 随 pass 数提升（据 Inkling 2 Mini 数据） |
| 知识密集型任务 | 与参数量强相关 | 不随 pass 数提升，仍靠参数量 |
| 可监控性 | CoT 全量外显 | 可把推理内化于 loop，CoT 变短但需专门监控设计 |
| 权重开放 | 视厂商策略 | GLM-5.4 暂未开源；Inkling 2 Mini 已开放权重 |

### 架构/信息流图

```
输入 token
   │
   ▼
[embedding]
   │
   ▼
┌──────────────────────────────┐
│  Loop Block（权重共享，跑 N 遍）│
│   ┌─────────┐                │
│   │ 层组 A  │──┐             │
│   └─────────┘  │ hidden state │
│        ▲       │ 被反复精修    │
│        └───────┘             │
└──────────────────────────────┘
   │  (N = 1, 3, 或可训练变长)
   ▼
[后续层 / 输出头]
   │
   ▼
输出 token（或工具调用）
```

## 实用评估

### 什么场景值得用

- **Agentic Coding 长链任务**：loop 的设计目标就是"用更少 token 想更久"，对多文件重构、需要反复自检的编码代理有结构性优势。
- **token 成本敏感但推理要求高的流水线**：把推理放进 loop 而非铺满 CoT，能压缩输出长度。
- **想立刻用 OpenAI 兼容接口接入的工程团队**：同一 base URL + Responses API，改造量小。

### 什么场景不值得用

- **需要本地部署或微调**：GLM-5.4 权重尚未开源，Z.ai 明确说"after completing necessary safety hardening"才开源——在此之前不能自托管。
- **事实型问答/知识库**：loop 不增加事实存储，知识密集任务仍受参数量约束（Inkling 2 Mini 的对比数据可佐证这一规律）。
- **只通过常规 API 就能满足的轻量场景**：目前 5.4 必须走 Coding Plan 订阅，常规 API 不可用，对小规模试验有摩擦。

### 迁移成本

- 从其他 OpenAI 兼容模型的迁移：**低**——改 base URL 与 model 名即可，前提是拿到 Coding Plan 权限。
- 从 GLM 5.3 升级：**中**——架构切换意味着行为分布可能变化（Simon Willison 观察到 5.3/5.4 的 pelican 生成风格与 5.1/5.2 明显不同，趋向主流模型的风格），需要重新跑回归。
- 依赖 `llm` CLI 的用户：可用 Simon 的 `llm-glm` 或既有的 `llm-zai`（后者尚未支持新模型）。

## 对你的意义

结合 Ken 的两条线：

- **VLA / 研究侧**：loop transformer 若真能"不增参加深"，对 2GB RAM 这类硬约束的边缘部署是结构性利好——同参数量下拿到更多推理深度。但目前证据主要来自中小规模模型（Inkling 2 Mini 26.4B），GLM-5.4 的 750B 规模是否同样成立**待验证**。
- **AI App / 工程侧**：如果你的 Agent 流水线在用 GLM 系列做编码，5.4 的 Coding Plan + OpenAI 兼容 API 是**低摩擦试用路径**。建议：先做一个小规模 A/B（同一批 agentic coding 任务，对比 5.3 的 token 消耗与成功率），再决定是否切换。
- **我的建议**：**观望 + 小试**。架构信号很强（一周两家独立实验室同推 loop），但 GLM-5.4 自身 benchmark 未能一手核实，等 z.ai blog 可正常读取或权重开源后再做深入判断。

## 关键代码/配置片段

接入方式（据 Simon Willison 2026-11-23 实测，源自其 blog）：

```python
# Z.ai Coding Plan 与常规 API 共用 OpenAI 兼容 Responses API
# base_url: https://api.z.ai/api/v1
# Coding Plan 的 API key 可直接访问 GLM-5.4
```

CLI 插件选择：

```bash
# Simon 自建的插件（支持 GLM-5.4）
# https://github.com/simonw/llm-glm

# 既有插件（尚未支持新模型，追上后 Simon 计划退役自己的）
# https://github.com/irthomasthomas/llm-zai
```

> TODO: GLM-5.4 的 benchmark 数字（SWE-bench / agentic coding 分数）需在 z.ai blog 可访问后补充一手数据；本文未引用未经核实的性能数字。

---
[← Back to Deep Dives](./README.md)
