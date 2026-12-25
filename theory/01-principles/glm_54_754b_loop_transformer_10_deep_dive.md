---
auto_generated: true
generated_at: "2026-12-25T14:01:14Z"
source_url: "https://huggingface.co/zai-org/GLM-5.4"
signal_type: "blog_post"
---
# 智谱 GLM-5.4 权重补齐：754B Loop Transformer，商用审查门槛从 100 亿砍到 10 亿美元 (GLM-5.4 Open Weights: A 754B Loop Transformer and the New $1B Commercial Gate)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-25
>
> **项目/工具**: GLM-5.4（智谱 / Z.ai，`zai-org/GLM-5.4`）
> **链接**: https://huggingface.co/zai-org/GLM-5.4
> **核心定位**: 智谱首个 Loop Transformer 旗舰，754B 参数把推理能力推到「2T-3T 参数量级」，这次（12-23）补齐了 Hugging Face / ModelScope 的权重，让私有化部署从「API 专用」变成「真能自己跑」。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：754B 的 Loop Transformer 旗舰模型，用「权重共享的循环层」换取深度而不是参数量；这次更新是权重开放 + 部署生态（SGLang / vLLM / TokenSpeed / Transformers）+ 商用协议调整。
- **現在值得用嗎**：看场景。如果你要跑私有化 coding agent 且能吃到 754B 量级的硬件，现在可以；如果只要 API，12-07 就已经能用了。
- **適合場景**：私有化代码 agent、长上下文仓库级任务、需要 Loop 架构做研究对照的实验。
- **不適合場景**：单机单卡、对商用合规路径（营收 ≥ 10 亿美元）敏感的企业。
- **與 GLM-5.3 核心差異**：架构从「标准 Transformer 逐层单跑」变成「一组权重共享层多轮迭代」，官方称能力对标 2T–3T 参数模型；且商用审查门槛从上代的 100 亿美元降到 10 亿美元。

## 是什么 / 解决什么问题

GLM-5.4 的时间线有点拧：**11 月 23 日**发布（z.ai 官方 blog + Simon Willison 的 `llm-glm` 插件就是用 API 试的），**12 月上旬**开放 API，**12 月 23 日**才补齐 Hugging Face / ModelScope 权重。所以「开源」这个词在这里要精确：它开的是权重，不是许可证从那天才开始变。

它要解决的是 coding 这条线上「深度不够」的问题。官方 blog 的定位是 *Generalized Coding* —— **code becomes the foundation for solving a much wider range of tasks**。也就是说它不把自己当「写作/聊天更顺」的通用模型，而是把代码能力当作底座去做 agentic 任务（GLM-5 系列技术报告的标题就写着 *from Vibe Coding to Agentic Engineering*，arXiv 2602.15763）。

这次权重补齐的实际意义：**之前你只能走 Z.ai 的 API，现在可以本地跑**。官方 Hugging Face card 里给了 4 条部署路径（SGLang cookbook / vLLM recipes / TokenSpeed / Transformers 的 `glm_loop` 文档）。而 Loop 架构本身是 2026 年末的一个小浪潮——Simon Willison 在同周的记录里提到，Thinking Machines Lab 的 Inkling 2 Mini 也是 looped transformer，把中间层跑三遍。

## 技术架构拆解

### 核心设计决策

- **Loop 而非堆参数**：官方对 Loop Transformer 的描述——标准 Transformer 每层在前向里只跑一次；Loop Transformer 里「一组权重共享的层运行多轮迭代，精化上一轮的 hidden states」。**给出了更深的网络，但不增加参数量。**
- **对标 2T–3T 参数量级**：官方 Hugging Face card 原话是 *reaching intelligence levels comparable to 2T-3T parameter models*。754B 的权重换来 2–3T 级别的表现预期——这是这套架构的核心卖点。（注：这是厂商自述，尚无第三方复现。）
- **多框架原生支持**：SGLang / vLLM / TokenSpeed / Transformers 四条路都给了 cookbook 或 recipe 链接，说明不是「先放权重，工程你们自己搞」的姿势。
- **许可与合规分层**：许可字段是 `license: other`——不是 Apache/MIT，是带条件的商用协议。这也是这条新闻里最值得单独说的一部分。

### 与前版/竞品的关键差异

| 维度 | GLM-5.3（上一代） | GLM-5.4 |
|------|------------|------------|
| 架构 | 标准 Transformer | Loop Transformer（权重共享层多轮迭代） |
| 参数 | 未在本次来源中核实 | 754B |
| 能力定位 | — | 官方称对标 2T-3T 参数模型 |
| 权重开放 | 已开放 | 12-23 补齐 HF + ModelScope |
| 部署支持 | — | SGLang / vLLM / TokenSpeed / Transformers |
| 商用审查门槛（对外 API / 微调服务） | 连续 12 个月营收 > 100 亿美元 | 降至 > 10 亿美元 |
| 许可证类型 | other（带条件） | other（带条件） |

### 架构/信息流图

```
                  单个 token 的前向
                        │
                        ▼
                 ┌──────────────┐
   标准 Transformer│   Layer 1    │
   ─────────────  │   Layer 2    │  每层跑一次
                  │   Layer 3    │
                  └──────────────┘
                        │
                        ▼  (输出)

                 ┌──────────────┐
   Loop Transformer│ 共享权重层组  │◄──┐
   ─────────────  │  (weight-     │   │ 多轮迭代
                  │   shared)     │───┘ 精化 hidden
                  └──────────────┘       states
                        │
                        ▼  (输出)
```

## 实用评估

### 什么场景值得用

- **私有化 coding agent**：754B 权重可以自部署，vLLM / SGLang 都有现成 recipe；对「代码不出内网」的团队是当前最直接的选择。
- **长上下文仓库任务**：Loop 架构的价值在「用更多轮精化换深度」而非堆参数，适合需要多步推理的 agentic 任务（官方定位就是 agentic engineering）。
- **研究对照**：如果你想验证「loop 层是不是**真的**比堆层数划算」，这是目前少数有完整权重 + 多框架支持的样本。

### 什么场景不值得用

- **单卡 / 消费级硬件**：754B 是量级上的硬门槛，不是量化就能绕过去的（即使量化后也不是个人机器的活）。
- **营收 ≥ 10 亿美元且做对外 API / 微调服务**：商用前**必须**过智谱安全审查，这是新增的合规负担，门槛比上代紧了 10 倍。
- **不接受 `license: other` 的团队**：这不是 OSI 认可的开源许可，法务需要单独过一遍。

### 迁移成本

从 GLM-5.3 或别的开权重模型迁过来：换 checkpoint + 换推理框架配置（`glm_loop` 这套模型类是新的），**但真正的成本在合规**——如果你的营收在 10 亿美元线以上并且对外提供 API 或微调服务，要预留安全审查的排队时间，别等上线才发现要等批复。API 侧则简单：`https://api.z.ai/api/v1` 是 OpenAI-compatible 的 Responses API，现有 OpenAI 兼容客户端改个 base_url + model 名就能试。

## 对你的意义

给你（Ken）的判断：**值得试用，但不急着重训生产线。**

三件事值得记：

1. **架构信号 > 单个模型**：GLM-5.4 和 Inkling 2 Mini 在同一周都用 looped transformer，这不是巧合，2026 末的主流在从「堆层」转向「迭代同一个层」。这也正好落在 VLA 的世界模型那条线上——「权重共享的迭代」在 embodied 里比在语言里更自然。
2. **合规门槛是新的竞争维度**：从 100 亿降到 10 亿，说明厂商开始用许可证当杠杆筛掉「API 转卖商」。如果你以后要把模型能力包成服务，这条线要提前看。
3. **不要相信「对标 2T-3T」这个数**：这是官方自述，没第三方复现。评估时看自己的任务集，不看宣传。

具体建议：**观望 1–2 周再上手**——等社区把 SGLang / vLLM 的 recipe 跑通、看到真实吞吐数字之后。如果只是试 API，今天就能试（Coding Plan 订阅就能摸到 5.4）。

## 关键代码/配置片段

官方 card 给的部署入口（原文链接，非编造）：

```text
SGLang     → https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4
vLLM       → https://recipes.vllm.ai/zai-org/GLM-5.4
TokenSpeed → https://lightseek.org/tokenspeed/recipes/models#glm-5-4
Transformers → docs/source/en/model_doc/glm_loop.md
```

API 侧（Simon Willison 实测记录里的写法）：coding plan 与常规 API **共用同一个 OpenAI-compatible Responses API**，base URL 是 `https://api.z.ai/api/v1`，coding plan 的 key 也能直接用，并且能拿到 5.4。

许可相关（源材料未给出完整协议文本，需要自己读）：

```text
license: other
商用审查触发条件：对外提供模型 API 或微调服务
                 且连续 12 个月营收 > 10 亿美元
```

> TODO: 许可证全文条款、审查流程与时效，需到 Hugging Face 仓库 LICENSE 文件核实。
> TODO: 官方未在 card 里公开 benchmark 数字；2026 年 Loop 架构的第三方复现结果待补。

---
[← Back to Deep Dives](./README.md)
