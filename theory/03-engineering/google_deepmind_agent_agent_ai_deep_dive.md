---
auto_generated: true
generated_at: "2026-12-27T06:46:30Z"
source_url: "https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/"
signal_type: "significant_update"
---
# Google DeepMind 给 agent 装实时安全监督 agent：规则主干 + 选择性 AI 推理的混合防线 (Real-Time Security Oversight for AI Agents: Hybrid Rule + Selective AI Reasoning)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-27
>
> **项目/工具**: Google DeepMind — Security Oversight Agent (内置安全监督 agent)
> **链接**: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
> **核心定位**: 在 agent「动手之前」逐动作审阅：大部分判定交给代码规则，只在必要时调用 AI 推理——把 prompt injection / 数据外泄这类攻击的成功率压低，同时不打断 99% 的正常动作。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：不是模型级护栏，而是执行时的「动作审计员」——跨多步工作流检查 agent 真实要做的事，威胁直接阻断，高风险动作（往陌生站点发数据、删除未保存工作）暂停待批或直接终止。
- **現在值得用嗎**：**看場景**——你在做会读写外部内容 + 执行命令的 coding/浏览器 agent，这套「分层判定」架构是当下最可参考的工程蓝本；纯聊天机器人不需要。
- **適合場景**：Coding agent（CLI/IDE）、能读网页/文档并调用工具的 agent、企业内需要审计 agent 权限边界的团队。
- **不適合場景**：只做「提示词级」防护就够了、不想引入任何动作级拦截延迟的流水线；以及对 Google 产品闭环有顾虑的团队。
- **與「纯 AI 监控器」核心差異**：官方给的数据是攻击成功率低 **4 倍**（对抗测试）与约 **3 倍**下降（第三方评估），且正常动作 99% 不被打扰。

## 是什么 / 解决什么问题

自主动 agent 和聊天机器人最大的区别，是它**真的动手**：跑命令、读外部网页/文档/仓库、访问文件，并在多步流程里连续动作。这带来一个新的攻击面——对手可以把恶意指令藏在 agent 会读取的普通内容里（网页、文档、代码仓库中点），诱导它用自己的权限去外泄数据或执行未授权代码。

DeepMind 在 2026-12-21 的放文中把两类现有防线都说成「单独不够用」：

- **静态安全规则**：对明确风险清晰好用，但面对开放式动作（open-ended tasks）经常失灵；
- **独立 AI 监控器**：推理更灵活，但会犯错、长任务里会丢上下文、也可能被内容里藏的指令反过来骗到。

于是他们给出第三条路：一个内置在系统里的 **security oversight agent**，跟模型级与系统级护栏并列，但定位是「主动防御」——在实际执行前检查真实动作，而不是只看 prompt 和输出。

值得注意的是它的分布状态：官方称它已经在 Google 内部保护**数千万次**开发者动作，并已开始在 Google Antigravity 的 [Auto mode](https://antigravity.google/docs/cli/modes/#automatically-evaluate-commands-with-auto-mode)（先覆盖执行命令、访问网链等关键动作）以及 Gemini app 的代码执行里向个人用户灰度。也就是说这不是一篇纯研究，而是有线上数据的早期评估。

## 技术架构拆解

### 核心设计决策

| 设计选择 | 做法 | 理由（官方表述） |
|------|------|------------------|
| 选择性调用 AI | 大部分判定在**代码**里完成，只在需要时对**定向任务**调用 AI 推理 | 「invoke AI selectively」，让判定更可靠、更难被绕过，而不是把安全决策整体交给一个巨型 AI 监控器 |
| 动作级而非提示级 | 在多步工作流间**检查真实动作**，部署在「before it acts」 | 只看 prompt/输出抓不住藏在第三方内容里的间接注入 |
| 自动阻断高风险动作 | 常规工作静默通过；已检出威胁设计为自动阻断；高风险动作暂停审批或直接终止 | 举例：往陌生站点发数据、删除未保存工作 |
| 逐会话的数据溯源 | 「track where files and data come from within a session」 | 抓多步组合攻击（单步看起来都合法） |
| 外部动态情报 | 按需调用 [Open Source Insights](https://deps.dev/) 等 Google 常更新工具 | 在恶意代码运行前就拦住已知恶意包 |
| 融入纵深防御栈 | 与模型级护栏、多层 AI 监控、隔离沙箱、DLP、身份访问控制并列 | 只补其中一层，不宣称单点守护 |

### 关键数字（官方口径，逐条标注来源）

| 指标 | 数值 | 来源/场景 |
|------|------|----------|
| 对比「纯 AI 监控器」的攻击成功率 | **4 倍更低** | 外部开源攻击框架直接攻击本系统（对抗测试） |
| 对比「仅现有护栏」的 prompt injection 成功数 | **接近 3 倍更低** | Gray Swan AI 的 IPI Black 2026 第三方评估，agent 用的 Gemini 3.8 Flash |
| 自动化红队（多 agent 协作构造间接注入） | 成功攻击**减半** | 基于其近期红队研究（arXiv:2611.11861） |
| 正常动作不被打断比例 | **接近 99%** | Google 内部线上工作流实测 |

> 注：以上均为官方 blog 自述，未见独立复现；「4x / 3x」是相对比值而非绝对成功率，不宜直接当成「拦截率 75%」。

### 与前版/竞品的关键差异

| 维度 | 纯规则 | 纯 AI 监控器 | DeepMind 监督 agent |
|------|--------|--------------|---------------------|
| 判定主干 | 代码 | AI | **代码为主 + 定点 AI** |
| 面对开放式动作 | 弱 | 中～强 | 强（但有条件：AI 仅被问定向问题） |
| 长任务上下文 | 无 | 易丢 | 会话级数据溯源 |
| 可否被内容里的指令骗到 | 不会（但不理解） | 可能 | 设计上缩小攻击面（代码路径更难被语言引导） |
| 对用户的门槛 | 低 | 中 | 仅 Google 自家产品内测/灰度 |

### 架构/信息流图

```
[外部内容: 网页/文档/仓库] --→ [Agent 计划下一步动作]
                                      |
                                      v
                        ┌────────────────────────────┐
                        │ Security Oversight Agent   │
                        │ (in-path, before it acts)   │
                        └────────────────────────────┘
                          | 代码规则判定（主干）
                          |   ├─ 高风险动作模式匹配 → 阻断/暂停
                          |   ├─ 会话数据溯源 → 多步组合检测
                          |   └─ 必要时调用 Open Source Insights (deps.dev)
                          | 选择性 AI 推理（仅定向问题）
                          v
         ┌──────────────┬───────────────┬────────────────┐
         │ 常规 → 放行   │ 可疑 → 阻断   │ 高风险 → 暂停/终止 │
         └──────────────┴───────────────┴────────────────┘
                    结果回写 → 动作真正执行
```

## 实用评估

### 什么场景值得用

- **Coding agent / CLI agent（如 Antigravity Auto mode）**：每一条 shell 命令与网页访问都会经过它；这是官方灰度先覆盖的两类关键动作。
- **会读取外部内容的 agent**：浏览器 agent、文档处理、代码仓库分析——间接 prompt injection 的主要入口。
- **企业内需要「审计 + 权限收口」的 agent 部署**：99% 不打扰意味着可以上线拦截而不用担心噪声。

### 什么场景不值得用 / 真实局限

- **不想增加任何执行前延迟**的批处理流水线：虽然 99% 不打扰，但那 1% 需要人批准的高风险动作会**阻塞流程**。
- **脱离 Google 生态**：目前只有 Antigravity / Gemini app 的官方说明，**通用 SDK / 开源接入路径未公开**（待确认）。想抄架构的人只能看白皮书。
- **把它当成「不会有注入」**：官方明说「No single safeguard stops every attack」，这是纵深防御中的一层，不是替代品。
- **多 agent 协作**：红队数据显示「多 agent 协作构造间接注入」攻击成功只是减半，不是归零。
- **成本/延迟数据缺失**：blog 没给每动作的判定耗时与 token 成本；选择性 AI 推理虽然省，但不是零成本（TODO: 查白皮书是否有延迟/成本数字）。

### 迁移成本

- 对已经在 Antigravity Auto mode 上的开发者：**自动生效**，只需理解「为什么有些命令会被暂停」。
- 自建 agent 的团队：**高**——这套东西没有开源库可直接用；可迁移的是「代码主干 + 定点问 AI」的判定分层思路与会话溯源数据结构，需要自己实现约等于自建一个动作防火墙。

## 对你的意义

结合 Ken 的 AI 应用开发线（Agent + UI、RAG 工具链、评估与安全）：

1. **评估类产品**：你追踪的「评估与安全」赛道里，这篇给出了新的可对标指标组合——**攻击成功率相对下降** + **正常动作不打扰率**（99%）。以后写 agent 安全评估报告时，建议把「误拦率 / 打扰率」同攻击拦截一起量，否则数字很好看但用不了。
2. **如果你的 agent 会读用户上传或网页内容**：优先做「动作前检查」，而不是再叠一层 prompt 防护。最便宜的最小实现：所有外发网络调用 + 删除类操作先拦截，用一个代码前缀判定；AI 只在边界不明时被问一个问题（「这一步的意图和风险是什么」）。
3. **提示词注入不是 prompt 问题**：DeepMind 用的是数据溯源 + 动作判定。这跟你做 RAG 时的「引用溯源」是同一套思路——知道「这份数据从哪来」是判断动作合法性前提。

**建议：观望为主、架构转向立即。** 工具本身现在不可直接用（Google 内测/灰度），但「代码主干 + 选择性 AI + 动作级 + 数据溯源」这四个设计决策值得马上写进 agent 安全评估表。

## 关键代码/配置片段

以下仅为**架构伪代码示意**（根据白皮书自称的「大部分决策在代码」编写，**不是官方代码**，不要当成 API 引用）：

```text
# 动作执行前判定（示意，非官方 API）
def oversee(action, session_ctx):
    # 1) 代码主干：确定性规则，便宜、不可被语言引导
    if is_delete_unsaved_work(action):      return PAUSE_FOR_APPROVAL
    if is_send_to_unknown_host(action):     return PAUSE_FOR_APPROVAL
    if is_known_malicious_package(action):  return BLOCK   # deps.dev
    if provenance_violates_sources(action, session_ctx):
        return BLOCK                          # 多步组合攻击

    # 2) 选择性 AI 推理：只问定向问题
    if not code_can_decide(action):
        verdict = ai_classify(action, question="intent_and_risk?")
        if verdict.risk == "high": return PAUSE_FOR_APPROVAL

    return ALLOW   # 官方：接近 99% 的线上动作走这条
```

官方给出的最具体可落地规则是**风险动作分流**（来自 blog）：

| 动作类型 | 处理策略 |
|------|------|
| 常规工作 | 静默放行 |
| 已检出威胁 | 自动阻断 |
| 往陌生站点发数据 / 删除未保存工作 | 暂停待批 / 直接终止 |
| 已知恶意代码依赖 | 运行前阻断（Open Source Insights） |

---

[← Back to Deep Dives](./README.md)
