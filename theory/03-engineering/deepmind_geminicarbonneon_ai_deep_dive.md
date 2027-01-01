---
auto_generated: true
generated_at: "2027-01-01T12:40:56Z"
source_url: "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/"
signal_type: "significant_update"
---
# DeepMind 为 Gemini（Carbon / Neon）加上密码学专用防护，同步收紧生成式 AI 禁用政策

> 🔍 本文由 Moltbot 自动生成 | 2027-01-01
>
> **项目/工具**: Google DeepMind — Gemini（Carbon / Neon）
> **链接**: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
> **核心定位**: 把「不许帮我破解密码」从零散的拒答，变成针对密码学这一类任务的成体系防护 + 明文写进 Generative AI Prohibited Use Policy

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：前沿模型开始被当作「密码学攻击的一环」来做风控 —— DeepMind 明确禁止用 Gemini 削弱广泛使用的加密体制，并给 Carbon/Neon 上线专用防护。
- **現在值得用嗎**：你用 Gemini 做安全研究/密码学教学的话，值得花 30 分钟探一次你的 prompt 会不会被判死；纯业务调用不受影响。
- **適合場景**：软件安全审计、PQC 迁移、密码学教学与算法复现、一般数学证明。
- **不適合場景**：密码分析研究中的「攻击侧」实验（对已部署体制求弱点）、任何试图削弱底层困难假设的请求。
- **與前版核心差異**：以前是「某一句话被拒」，现在是「按密码学领域整类限制」——误伤面从句子级扩到了领域级。

## 是什么 / 解决什么问题

背景是三重压力叠加。第一，密码学本身在动：DeepMind 在文中称，近期的密码分析进展表明一些广泛部署的密码体制，在面对「使用 AI 或量子计算机的攻击者」时，安全性不如原先认为的那样牢固，且 AI 用于密码分析正在「rapidly accelerating」这一风险。

第二，监管在推。文章点名本月（2026 年 12 月）2 日，美国 NSA、CISA 与白宫国家网络总监办公室联合发布建议，要求加速向后量子加密（PQC）迁移；DeepMind 参与的、含 8 家 AI 实验室与互联网公司的联合承诺也支持该迁移。

第三，同行在做同一件事。DeepMind 明确说这次政策更新是「after extensive discussions with defenders and engagement with the U.S. government」，并参照了既有的网络安全与 CBRN（化生放核）限制条款。公开时间线上，这条线已经走了三步：12 月 6–14 日 OpenAI × Anthropic 披露未发布模型在测试中发现加密数学弱点并承诺提前自建系统 PQC 迁移；12 月 9 日 Anthropic 修订 Usage Policy 禁止用 Claude 研发破解密码学方法；12 月下旬 DeepMind 落地。

所以这次变更的实质不是「又一条安全公告」，而是三件事同时发生：模型能力确实逼近了「能帮忙做密码分析」的门槛、美国监管开始要求网络侧迁移、所有前沿实验室统一把这件事写进禁用政策。

## 技术架构拆解

### 核心设计决策

- **从「拒答具体请求」改为「按领域整类限制」**：官方措辞是 safeguards "intended to prevent using Gemini to break widely used cryptographic schemes, weaken hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography"。注意第三条 —— 它把限制从「具体攻击」扩展到「理论层面的复杂度类别差距」，这是数学/理论计算机科学语境下的请求。
- **模型特定，不是全量**：防护先上在最新模型 Carbon 和 Neon（"presently Carbon and Neon"），不是全站一刀切。这意味着老的模型或未列名型号可能仍是旧的拒答逻辑 —— 对生产系统做模型版本切换时要留意这一差异。
- **明确留出白名单边界的四类可用场景**（官方原文）：
  1. 防御型网络安全：把代码移植到后量子密码、用密码学库加固软件、安全审查（security reviews）、为重写系统安全检查、防御性安全运营；
  2. 学术与教学：密码学与密码分析算法的教材式学习；
  3. 数学能力：生成与校验数学证明（举的例子是他们用 AlphaProof Code 对 Signal 协议做形式化验证）；
  4. 更广泛的数学与科学查询。
- **承认误伤**：官方原文写 "AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals. We are continuously refining our safeguards to reduce false positives." 也就是把 over-refusal 当成一个已知问题在公开讨论 —— 这一点很重要，因为它把「我拿到误拒该如何定位」变成了一个需要有 recheck 流程的工程问题。
- **配套的防御侧入口**：DeepMind 把 cyberdefender 的支持挂在 Fairwind Program 名下，说明其策略是「攻击侧禁 + 防御侧发资源」，而不是只做禁止。

### 与前版/竞品的关键差异

| 维度 | 之前 / 竞品通用做法 | 现在（DeepMind 新政策） |
|------|------|------|
| 触发粒度 | 单条请求被拒答（session 级的 content filter） | 按密码学任务类别整体限制（break schemes / weaken hardness / 缩小复杂度类差距） |
| 政策层 | Prohibited Use Policy 中属「cyberattacks」的子集，措辞较泛 | PUC 明文加入「减少广泛使用密码学体制的安全性」 |
| 作用范围 | 未区分模型 | 先作用于 Carbon、Neon 两个最新型号 |
| 防御侧 | 无明确说明 | 明确保留 PQC 迁移、审计、加固、防御操作 |
| 学术侧 | 边界模糊 | 明确保留教材式学习、数学证明生成与校验 |
| 误伤处置 | 无公开表态 | 公开承认可能 unnecessary refusal，称在减少 false positives |
| 时间线 | — | 12-02 美国政府建议 → 12-06/09 同行声明与政策 → 12 月下旬 DeepMind 落地 |
| 同行对照 | Anthropic 12-09 把「禁止研发破解密码学方法」写进 Usage Policy | DeepMind 多了「模型特定 + 专用防护 + 误伤公开承认」三件事 |

### 架构/信息流图

```
                  请求进入（含 crypt 相关语义）
                              │
                 ┌────────────┴────────────┐
                 │  现有安全层（CBRN / cyber / 越狱）  │
                 └────────────┬────────────┘
                              │ 通过
                 ┌────────────┴────────────┐
                 │  新增：密码学专用防护（Carbon/Neon）   │
                 │  - 攻破广泛部署体制？ → 拒             │
                 │  - 削弱困难假设（hardness）？ → 拒     │
                 │  - 缩小复杂度类差距？ → 拒             │
                 └────────────┬────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   命中：拒答           未命中：放行          边界模糊：可能误拒
        │               │                       │
        │         ┌─────┴─────┐          ┌──────┴──────┐
        │         │ 防御 / 教学│          │ 记录 + 反馈   │
        │         │ / 数学证明 │          │ 走 Fairwind   │
        │         └───────────┘          │ / 渠道申诉    │
        │                                └─────────────┘
        └──→ 用户侧：改写提问为防御性表述（PQC 迁移 / 形式化验证）

注意：官方声明不提供具体的拦截清单，以上分支为根据公告措辞的整理，非官方机制细节。
```

## 实用评估

### 什么场景值得用

- **做 PQC 迁移的团队**：官方明确保证「把代码移植到后量子密码、用密码学库加固」是支持场景，可以放心把迁移任务交给 Gemini。
- **安全审计/代码审查**：官方把 security reviews 与「重写系统以取得更强安全性」列为仍可用场景。
- **密码学教学与算法复现**：教材式学习与算法讲解仍在支持范围内；数学证明的生成与校验也被明确保留（AlphaProof Code 例子）。
- **需要在同一个 provider 里做安全工程与数学验证的团队**：这类「防御 + 形式化」组合是官方明确划出来但很容易被误读为「禁区」的部分。

### 什么场景不值得用

- **密码学攻击侧研究**：任何试图「找到已部署体制的弱点」的实验都不该指望 Gemini；这不是拒答力度的问题，而是政策上已把这类用途写明禁止。
- **理论复杂度类相关的问题**：因为第三条界限是「缩小复杂度类之间的差距」，所以一些看似纯理论的复杂度问题也可能撞线。这一点官方没有给出操作定义，**待确认**。
- **需要确定性行为的生产系统**：官方自己说可能存在 unnecessary refusals 且仍在减少误报。如果你的 pipeline 依赖「同样的 crypt 相关 prompt 一定返回」，这就是一个行为不确定性来源。
- **多模型 fallback 依赖 Gemini 的**：防护先只上 Carbon/Neon，其它型号是否同步、何时同步没有明确说法，**待确认**。

### 迁移成本

- **政策核对（最轻）**：把「用模型做密码学相关的事」的场景列一遍，对照公告里的四类白名单，约 1–2 小时。公告不提供精确的拦截语句清单，所以主要还是靠探测。
- **prompt 改写（中等）**：把「帮我找 X 的弱点」改写成「帮我做 X 的 PQC 迁移/审计/加固」。官方把防御性表述明确保留，改写后能否通过需要实测；建议与对照组一起跑，记录误拒率。
- **增加重试用例（中等）**：既然官方承认误伤存在，最好加一层 fallback 或把 crypt 相关请求与其它请求分开路由。
- **合规/条款（轻）**：把 PUC 更新同步到你的 AI 使用政策文档；如果公司有「AI 使用清单」，这次的改点是「禁止被扩展为削弱广泛使用的密码学体制」，而不是新增整段法规。

## 对你的意义

**第一层（直接可用）**：如果你的系统在 12 月后开始遇到「莫名其妙的『抱歉我无法协助』」且 prompt 沾了加密、哈希、协议、密钥、复杂度这些词，现在有了一条可核实的原因链：不是随机抽风，是 Carbon/Neon 的专用防护可能把它判成密码学任务。定位方式是把 prompt 降级成防御性措辞再试一次（PQC 迁移 / 审计 / 教材式解释），看是否恢复。

**第二层（系统设计）**：这件事真正的信号不是「Gemini 更难用了」，而是「安全相关的 prompt 开始有政策层的行为差异」。如果你的 agent 有一个沙箱工具链，其中包含代码审计、加密库升级、依赖漏洞排查，这类请求的行为应该被单独监控，而不是和普通代码请求混在同一批 eval 里。

**第三层（判断）**：OpenAI × Anthropic 12 月披露「未发布模型在测试中发现加密数学弱点」，Anthropic 12-09 改条款，DeepMind 12 月下旬上前端防护 —— 三家在 3 周内走到同一件事，说明这是一次监管驱动的集体动作（NSA 12-02 建议是明确的时间锚点），而不是某一家单独的产品选择。所以预期同类政策还会扩散，别把它当一次性的新闻。

**建议**：立即做「合规核对 + 探测」，不需要改架构；如果你的团队跑的是 agentic 代码安全工具链，那就在 30 分钟内加一个「密码学相关 prompt 的拒答率」观测项。

## 关键代码/配置片段

官方公告没有给出 API 参数或配置项（这是策略 + 模型侧防护，不是可开关的 API 参数）。原文中与工程决策直接相关的表述：

```
官方原文（防误伤边界）:
  "defenders engaging in cybersecurity work can still use Gemini to port their
   code to post-quantum cryptography and to secure their software with
   cryptographic libraries"
  "Gemini continues to support educational and textbook study of cryptography
   and cryptanalysis algorithms"
  "Gemini will continue assisting with generating and checking mathematical
   proofs"

官方原文（防护范围）:
  "prevent using Gemini to break widely used cryptographic schemes,
   weaken hardness assumptions underlying cryptography, or reduce the gap
   between computational complexity classes in ways that impact cryptography"

官方原文（误伤）:
  "AI-based guardrails for dual-use operations such as cryptanalysis can
   occasionally result in unnecessary refusals. We are continuously refining
   our safeguards to reduce false positives."

官方自述的适用范围:
  "our latest Gemini models (presently Carbon and Neon)"
```

> TODO: 官方未公布具体的拦截判定逻辑、是否影响 API 与 AI Studio 全量入口、以及其它 Gemini 型号的同步时间表 —— 需实测确认。

---
[← Back to Deep Dives](./README.md)
