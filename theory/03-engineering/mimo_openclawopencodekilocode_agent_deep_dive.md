---
auto_generated: true
generated_at: "2026-12-05T03:30:35Z"
source_url: "https://platform.xiaomimimo.com"
signal_type: "significant_update"
---
# 小米 MiMo-V2 借 Agent 框架「免费开道」：一场面向全球开发者的分发战 (Xiaomi MiMo-V2's Framework-First Distribution Play)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-05
>
> **项目/工具**: Xiaomi MiMo（MiMo-V2-Pro / MiMo-V2-Omni / MiMo-V2-TTS）
> **链接**: https://mimo.mi.com/docs/zh-CN/news/previous-news/first-week-free
> **核心定位**: 小米新一代自研基座模型，通过与五大主流编程 Agent 框架捆绑「限免」，用分发而非价格直接换取全球开发者使用与心智。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：小米把 MiMo-V2-Pro / Omni / TTS 塞进 OpenClaw、OpenCode、KiloCode、Cline、BLACKBOX.AI 五个 Agent 框架里，首周免费用。
- **現在值得用嗎**：**看場景**——如果你已经在用这五个框架之一、且想零成本试一个新模型，现在是窗口期；如果你需要稳定生产、需要确定价格和 SLA，先观望。
- **適合場景**：Agentic coding 试跑、多模型对比评测、语音合成接入（TTS 长期限免）。
- **不適合場景**：依赖厂商 SLA 的生产管线、需要明确长期成本的预算规划、模型直连且要求可预期定价的团队。
- **與「国内模型出海竞争」核心差異**：多数国产模型的打法是「低价 API」，小米这轮的关键动作是「低价 + 权威 Agent 框架内建通道」，把获客成本前置到生态层。

## 是什么 / 解决什么问题

小米此前发布的三款自研基座模型——旗舰 **MiMo-V2-Pro**、全模态基座 **MiMo-V2-Omni**、语音合成 **MiMo-V2-TTS**——本身是模型发布事件。但真正值得 AI 应用开发者关注的是**落地方式**：小米没有只走传统「开放 API + 价格表」的路径，而是选择与全球五个主流编程 / Agent 框架联合，做首周限免。

这个动作解决了一个具体问题：**新模型的冷启动分发**。对一个新基座模型来说，最难的不是「能不能调」，而是「开发者会不会换」。开发者换模型的摩擦主要有三点——注册新平台、配置新 SDK、承担试错成本。小米的做法是把前两点都绕过去：**用你已经在用的框架，通过你已经在用的网关（如 OpenRouter、OpenCode Zen、Kilo Gateway），换个模型名就切过去**。

官方公告原文写得很直接：「Xiaomi MiMo 联合 OpenClaw、OpenCode、KiloCode、Cline 和 BLACKBOXAI 五大 Agent 框架，向全球开发者开放为期 1 周的免费 API 接口。」并特别注明：「mimo-v2-pro、mimo-v2-omni 仅在上述五大 Agent 框架中可免费使用」——这句话是关键设计约束，意味着这本质是一次**渠道限定**的促销，而不是普遍降价。

## 技术架构拆解

### 核心设计决策

- **框架内建而非自建入口**：绕过自有控制台，把模型挂到开发者已有的工作流里。对 Agentic coding 场景，这几乎是最低摩擦的获客路径。
- **网关即分发层**：OpenClaw 走 OpenRouter，OpenCode 走 Zen，KiloCode 走 Kilo Gateway，Cline 直接作为 Provider——每家框架各自代理，小米只需提供模型端点。
- **渠道限定免费**：免费额度只在五大框架内有效，直连 API 走官方定价。这既制造了「框架用户专属」的稀缺感，也把付费路径留在官方平台。
- **TTS 长期限免**：与 Pro/Omni 的「首周」不同，mimo-v2-tts 明确是「长期限时免费」，作为差异化钩子。
- **多模态分层**：Pro（旗舰推理/编码）、Omni（全模态基座）、TTS（语音合成）三线并进，覆盖 agent 的「思考 / 感知 / 表达」三环节。

### 与前版/竞品的关键差异

| 维度 | 常见国产模型出海打法 | 小米 MiMo-V2 本轮打法 |
|------|----------------------|------------------------|
| 分发入口 | 自建开放平台 / 官网 | 绑定五大主流 Agent 框架内建通道 |
| 获客摩擦 | 需注册新平台、配新 SDK | 用现有框架换模型名即可 |
| 促销形式 | 普遍降价 / 充值赠送 | 渠道限定首周免费 |
| 免费范围 | 通常平台直属 API | 仅在指定框架内免费，直连走付费 |
| 语音能力 | 常作为附加功能 | TTS 单独长期限免，作为独立卖点 |
| 定价透明度 | 官网价格表为主 | **待确认**：官方定价页抓取时未返回正文，需登录或 JS 渲染 |

### 架构/信息流图

```
开发者已在用的 Agent 框架
  ├── OpenClaw ──→ OpenRouter ──┐
  ├── OpenCode ──→ Zen ─────────┤
  ├── KiloCode ──→ Kilo Gateway ┤
  ├── Cline    ──→ Provider ────┼──→ Xiaomi MiMo 模型端点
  └── BLACKBOX.AI (调试中)──────┘     ├─ mimo-v2-pro
                                      ├─ mimo-v2-omni
                                      └─ mimo-v2-tts (TTS 长期限免)

直连开发者 ──→ mimo.mi.com 官方 API ──→ 按官方定价计费
```

## 实用评估

### 什么场景值得用

- **多模型横向评测**：想在相同 Agent 框架里跑同一批 prompt、对比 MiMo-V2-Pro 与其他模型表现的团队，这周是零成本窗口。
- **Agentic coding 试水**：OpenCode（官方称超 12 万 GitHub Star、月活超 500 万开发者）、Cline 等框架内直接 FREE 标记切换，不需要改变现有 coding agent 工作流。
- **语音 Agent 原型**：mimo-v2-tts 长期限免，适合给对话式 Agent 加一个有情感的语音层做 PoC。
- **多模态感知探索**：MiMo-V2-Omni 作为全模态基座，适合需要图文混合输入的 agent 场景试验。

### 什么场景不值得用

- **生产级依赖**：「首周免费」是促销，不是 SLA 承诺。免费期结束后价格与限速规则需自行核实。
- **预算敏感的长期管线**：官方定价页在抓取时未返回正文，**无法确认每百万 token 的实际费率**——没有明确成本模型前不建议把核心负载迁过去。
- **必须直连 API 的架构**：免费额度只在五大框架内，若你的架构要求直连官方端点，免费红利不适用。
- **对模型稳定性要求高的场景**：新模型早期版本的输出稳定性、长上下文表现尚无公开 benchmark 数据支撑（本轮材料未提供）。

### 迁移成本

- **框架内切换**：极低。多数是改一行模型名或在下拉框选择 `FREE` 标记的模型（以 OpenClaw 为例，`/model openrouter/xiaomi/mimo-v2-pro` 即可）。
- **直连 API**：中等。需处理官方 SDK / 鉴权与计费，且要自行确认定价。
- **从其他模型迁移的关键风险**：prompt / tool-calling 格式差异、长上下文截断策略差异——建议先在评测集上跑一轮再换默认模型。

## 关键代码/配置片段

以下均引自小米 MiMo 官方文档（2026-12-05 抓取）：

OpenClaw 接入（聊天内设置）：

```
/model openrouter/xiaomi/mimo-v2-pro
```

OpenClaw 接入（终端设置）：

```
openclaw models set openrouter/xiaomi/mimo-v2-pro
```

OpenClaw 接入（配置文件）：

```
将 model.primary 设置为 'openrouter/xiaomi/mimo-v2-pro'（或 v2-omni）
```

其他框架为 UI 选择式接入（文中描述）：

| 框架 | 接入方式 |
|------|----------|
| OpenCode | 选择 OpenCode → Zen → MiMo V2 Pro / Omni（FREE 标记） |
| KiloCode | 选择 Kilo Gateway → MiMo V2 Pro / Omni（FREE 标记） |
| Cline | Provider 选 Cline → 模型选 mimo-v2-pro（FREE 标记） |
| BLACKBOX.AI | 官方称「还在最后调试阶段中，即将上线」**待确认** |

> TODO: 官方定价页（https://mimo.mi.com/docs/price/pay-as-you-go）抓取时仅返回占位内容，具体费率与限速需登录后核对。

## 对你的意义

对同时追踪 VLA 研究线 和 AI 应用开发线的你来说，这条动态有两个层面值得留意：

**应用层（直接可用）**：如果你的 RAG / Agent UI 原型需要一个便宜甚至免费的多模态或编码模型来跑评测，这周是最好的实验窗口——尤其是通过 OpenCode / Cline 这类你本来就在用的 coding agent 时，切换成本几乎为零。建议**立即试用**，但把它当作「评测样本」而非「生产依赖」。

**研究层（观察信号）**：小米的打法是「模型能力 + 生态分发」组合拳。这提示一个趋势——**基座模型的竞争正在从「benchmark 数字」转向「分发渠道」**。谁能进主流 Agent 框架的默认模型列表，谁就拿到了开发者的注意力和数据反馈回路。这与 VLA 领域「模型 + 仿真环境 + 硬件」的生态绑定逻辑其实是同构的：单点能力不再是护城河，**被集成进工作流**才是。

**结论**：值得花半小时在 OpenCode 或 Cline 里试一下 mimo-v2-pro 的实际编码表现，与你现在的主力模型做同 prompt 对比；TTS 可以顺手接到任何一个语音 Agent PoC 里。不要在这周内做架构级迁移决策——等定价明确、且有独立 benchmark 后再评估。

---
[← Back to Deep Dives](./README.md)
