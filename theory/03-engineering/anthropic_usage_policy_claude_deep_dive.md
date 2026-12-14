---
auto_generated: true
generated_at: "2026-12-14T06:45:48Z"
source_url: "https://claude.com/changelog/cyber-safeguards-cryptanalysis"
signal_type: "significant_update"
---
# Anthropic 修订 Usage Policy：密码分析被划出红线的工程含义 (Anthropic Tightens Usage Policy and Cyber Safeguards for Cryptanalysis)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-14
>
> **项目/工具**: Anthropic Claude（Usage Policy + Cyber Safeguards）
> **链接**: https://claude.com/changelog/cyber-safeguards-cryptanalysis
> **核心定位**: 首次把「研发破解广泛部署的密码学方法」写成 Usage Policy 明文禁令，并配套上线模型级安全护栏——把双用途（dual-use）数学研究从「信任边界」变成「条款边界」。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Anthropic 在 2026-12-08 修订 Usage Policy，明文禁止用 Claude 开发「新的或改进的、用于破解广泛部署密码学的方法」，同时在 Opus 5.5 / Fable 5.2 / Mythos 5.2 上线配套护栏。
- **現在值得用嗎**：看场景——如果你在做的是加解密功能、密码库 bug 修复、或非密码学的量子算法，可以照常；如果你的工作在「攻击密码学 / 后量子迁移方案的安全性分析」附近，需要重新评估边界。
- **適合場景**：应用层加密实现、密码库缺陷修复、常规数学/数论研究（但可能被误挡）、协议层 bug 排查。
- **不適合場景**：密码分析研究、针对标准算法及其后量子替代的攻防分析、安全通信协议的攻击设计——这些会被拒绝。
- **與以前 / 竞品核心差異**：以前是「护栏可能拦住」这种模糊的安全策略；现在是「Usage Policy 明文条款 + 覆盖 Cyber Verification Program」这种可被审核、可被追责的硬边界。

## 是什么 / 解决什么问题

2026-12-08，Anthropic 同步做了两件事：更新 [Usage Policy](https://www.anthropic.com/legal/aup)，并扩展模型层的 cyber safeguards。官方给出的动机说得相当直白——「advanced models 的数学能力正在加速」（原文：*accelerating mathematical capabilities of advanced models*），而这恰好撞上密码学的软肋：密码学的安全性，本质上建立在「某些数学问题很难解」这个假设上。

换句话说，问题不是「Claude 会不会写恶意代码」，而是「一个数学能力越来越强的模型，会不会在无意间推进了攻破真实部署密码学的方法」。这是双用途风险里最不好处理的一类——同一个数学推导，往左一步是学术贡献，往右一步是攻击方法。过去这类边界靠的是隐性的、不成文的安全策略；这次它被写进了条款。

从行业角度看，这是一个信号：前沿实验室开始把「模型能力本身的二阶层效应」纳入产品治理。而在这之前，绝大多数政策都停留在「不让模型直接帮你干坏事」这一层，没有触及「不让模型变强到能干某些坏事」。

## 技术架构拆解

### 核心设计决策

- **条款分明文禁令，不是「尽量帮忙」**：Usage Policy 现在明确禁止「用 Claude 开发破解广泛部署密码学的新方法/改进方法」，以及「求解其安全性所依赖的数学问题」。这把规则从运营层拉到合同层。
- **护栏挂在模型版本上，而非账户上**：护栏在 Opus 5.5、Fable 5.2、Mythos 5.2 上生效——即直接在推理侧拦，而不是等事后风控。这意味着你本地调用 API 也会撞上。
- **影响面被量化得很保守**：官方称预计影响 Opus 上 **不到 0.006% 的会话**。这个数字很关键——它把「安全收紧」和「普遍降效」区分开，暗示绝大多数正常用户感觉不到变化。
- **分类标签可见化**：受影响的请求会很快在界面里出现在一个「cryptanalysis」类目下。这给了用户一个可观测的信号：你不是被莫名拒绝，而是被归类了。
- **覆盖 Cyber Verification Program**：即使是已被验证的网络安全客户，也被这条护栏覆盖。这是最狠的一刀——意味着「你之前被信任」不再自动豁免。
- **显式划出「不算违规」区**：官方明确说了三件事不算违规——给应用**加**加密、开发**非密码学**的量子算法、在密码学代码里**找 bug**。客户仍应能修掉过时的 cipher suite、弱随机种子等问题，并按当前最佳实践更新代码。

### 与前版/竞品的关键差异

| 维度 | 之前 / 普遍做法 | 现在（本次更新） |
|------|----------------|------------------|
| 规则层级 | 运营层安全策略，弹性解释 | Usage Policy 明文条款，合同约束 |
| 执行点 | 账号/行为风控为主 | 模型版本级护栏，实时拦截 |
| 对已验证客户 | 视情况给宽限 | 明确覆盖 Cyber Verification Program |
| 影响可见性 | 黑盒拒绝 | 「cryptanalysis」类目标签 |
| 合规豁免 | 不清晰 | 明文列出三项不算违规 |

### 架构/信息流图

```text
用户请求
   │
   ▼
[模型版本护栏：Opus 5.5 / Fable 5.2 / Mythos 5.2]
   │
   ├─ 命中 cryptanalysis 边界 ──► 拒绝 + 标注 "cryptanalysis" 类目
   │
   ├─ 命中误伤（数论 / 复杂性理论 / 新密码设计）──► 可能被挡
   │                                     └─► /feedback 上报
   │
   └─ 通过 ──► 正常推理
              │
              └─ 仍受 Usage Policy（合同层）兜底约束
```

## 实用评估

### 什么场景值得用

- **应用层加密**：给 app 加 AES-GCM、TLS 配置、密钥管理——官方明确不算违规，照常做。
- **密码库缺陷修复**：过时 cipher suite、弱随机种子、常量时间实现问题——官方点名鼓励修。
- **非密码学的量子算法**：量子模拟、量子优化算法，与「后量子密码分析」无关的那部分，不受影响。
- **常规数学研究**：如果你只是做数论、复杂性理论的正常研究，绝大多数时候没事——但注意下面的误伤条款。

### 什么场景不值得用（/限制必须说清楚）

- **密码分析研究**：任何试图找当前标准算法、其后量子替代、或安全通信协议漏洞的方向，会被拒绝。
- **后量子迁移的安全性分析**：这一块边界最模糊，官方说会「也挡掉一些非违规工作」，所以别指望它能稳定帮你做迁移方案的安全性论证。
- **数论 / 计算复杂性理论中与密码学重叠的部分**：官方自己承认会误挡（false positive），而且说要「持续优化减少误挡」。这意味着当前阶段你会遇到莫名其妙的拒绝。
- **被划入 Cyber Verification Program 的团队**：别以为有了验证就能豁免——这次政策覆盖了你。

### 迁移成本

- 若你在用 Claude 做安全相关分析：需要 **重读一遍 Usage Policy 与 Cyber safeguards 页面**，梳理自己哪些请求可能落进 cryptanalysis 类目。工作量取决于你的请求面，通常 1 个工作日能过一遍。
- 若你是纯应用开发者：**几乎零迁移成本**——前提是你没在做加密攻防分析。官方的影响面 0.006% 就是给你们的定心丸。
- 若你被误挡：路径是用 Claude Code 里的 `/feedback` 上报。没有自动化豁免流程，只能人工反馈。

## 对你的意义

结合你 Agent + UI 的工程方向，这条更新的实际冲击大概是这样：

- **正面**：你日常做的 RAG、工具链、UI 自动化，完全不在刀刃上。这条政策写紧，对你的开发节奏没有拖累。
- **需要留意的**：如果你的某个 agent 在做「安全审计 / 代码漏洞扫描」类任务，尤其碰到加密库、协议、随机数，要注意它会撞上护栏，并出现「无法解释的拒绝」。设计 agent 时应该把这类失败当成预期分支处理，而不是当成 bug。
- **一个判断信号**：这是「前沿实验室把二阶风险写进条款」的第一例，而且可观测、可量化（0.006%）、有 feedback 通道。它预示着接下来其他实验室可能会跟，尤其是数学/物理/生物这类双用途能力。做企业级 agent 产品时，「模型会主动拒绝某些请求并打标签」应该被建模为系统能力，而非异常。

**建议**：立即花 10 分钟读一遍 Usage Policy 与 cryptanalysis 相关的差异，确认你现有 agent 的提示词里没有踩线的地带；其余保持观望。

## 关键代码/配置片段

本次更新没有代码级 API 变化，但有一个行为契约值得记在实现里：护栏会给受影响请求打上 `cryptanalysis` 类目标签。官方原话：

```text
User requests impacted by these safeguards will soon show under a
"cryptanalysis" category, and the safeguards apply to all customers,
including those in the Cyber Verification Program.
```

误挡的官方反馈路径（来自 changelog 原文）：

```text
They may also flag permitted work by mistake, and we'll keep refining
our safeguards to reduce these false positives. To report one, use
/feedback in Claude Code.
```

> TODO: 不同模型版本（Opus 5.5 / Fable 5.2 / Mythos 5.2）的具体护栏阈值与判定规则未公开，实际误挡率需自行观测。

---
[← Back to Deep Dives](./README.md)
