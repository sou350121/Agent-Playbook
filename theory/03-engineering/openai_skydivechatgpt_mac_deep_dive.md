---
auto_generated: true
generated_at: "2026-12-31T09:00:45Z"
source_url: "https://openai.com/index/meet-skydive"
signal_type: "significant_update"
---
# OpenAI Skydive：把 computer use 从「截图轮询」改成「实时视频流」 (Meet Skydive: ChatGPT turns into a real-time desktop copilot)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-31
>
> **项目/工具**: OpenAI Skydive（ChatGPT 桌面端内置的 computer use 界面）
> **链接**: https://openai.com/index/meet-skydive
> **核心定位**: 一个「用说话/打字直接操作你 Mac 桌面」的新交互层——不是新模型，而是把 GPT-6 系列的 computer use 从请求-截图-再请求的循环，重建成「全程视频流 + 语音流」的实时回环，官方称响应速度比旧版 ChatGPT computer use 快 17×（Default）/ 26×（Fastest）。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：ChatGPT 桌面端新增的「桌面遥控器」——实时看你的屏、动你的鼠标、还能在屏幕上画标注教你点哪里。
- **現在值得用嗎**：**看場景**。如果你的日常有大量「重复但界面很笨」的桌面操作，值得试；如果你已经习惯 CLI / API 自动化，收益有限。
- **適合場景**：跨 App 的多步 GUI 流程（报销、填表、批量整理）、软件教学（实时圈出该点哪里）、不熟悉的专业软件上手。
- **不適合場景**：需要精确、可重复、可审计的生产流水线（有 OSWorld 2.0 数据说明长任务成功率很低）；对数据出域极度敏感的组织（功能目前排除 EEA / 英国 / 瑞士的 Pro 用户）。
- **與前版 computer use 核心差異**：从「截图轮询」变成「持续视频流 + 音频 token 流」，单任务耗时从约 11 分钟降到约 2 分钟。

## 是什么 / 解决什么问题

Skydive 是 ChatGPT 桌面 App 里的一个新入口（左下角、头像右侧的新图标；也可用 dock 图标或快捷键唤起）。进入会话后，你说话或打字，它就**在你的屏幕上**点击、输入、切换应用，你可以全程看着它做、随时打断改方向。

它要解决的核心痛点不是「AI 不会用电脑」，而是**「AI 用电脑太慢，慢到协作感消失」**。旧版 computer use 的流程是：模型要求截图 → 截图发回模型 → 模型决定动作 → 请求新截图确认结果。这个循环在长任务上会累积成十几分钟。「While accuracy was similar to that of the same model (GPT‑6.1 Terra) in the existing ChatGPT computer use feature, Skydive takes around 2 minutes per task compared to 11 minutes before」——换句话说，**准确率没变，时间变了**。这才是这次更新的实质。

第二个变化是交互形态。Skydive 可以在屏幕上层叠绘制图形、在 App 上做标注（例如「教我用修图工具的图层蒙版」时直接圈出该点的位置）、用屏幕文字回复——官方说法是比逐轮语音更快迭代。这些都不是新能力，而是「实时」这个前提解锁的。

## 技术架构拆解

### 核心设计决策

- **放弃截图轮询，改成持续视频流**。官方原文：「In past iterations of computer use, models would operate in a loop of asking to take a screenshot, sending that screenshot to the model, then asking to take a new screenshot to see what happened after their actions. Skydive instead sends a live video feed of the entire desktop」。关键收益有三条：速度、**模型对「时间的流逝」有了感知**、以及实时音视频协作成为可能。
- **语音直接以 audio token 流送进模型**，而不是先 ASR 再走文本。这意味着「你还没说完，它已经开始做第一步」——官方明确说「will often start working on the first step of a task while you're still describing the full request」。
- **inference stack 为实时性重建**（stream audio/image 尽可能快），**模型-电脑连接层也重写**（强调实时控制）。这是全栈改造，不是调用变快。
- **安全系统同步改成实时拦截**：safeguard 能在动作发生**之前**检查「Skydive 即将说什么/做什么」，不安全就阻断。
- **隐私边界写得很明确**：Skydive App 的图像、视频、麦克风音频「never stored or retained」；但**会保留**提示词/语音的 transcript、屏幕内容的**文字摘要**，以及安全告警时的动作记录。
- **用户输入永远优先**：移动鼠标即可夺回控制权；发送消息、永久删除文件等动作前会暂停几秒请求确认。
- **可调鼠标速度**：减速便于你跟踪它在干嘛，加速则让它跑满。

### 与前版 / 竞品的关键差异

| 维度 | 旧版 ChatGPT computer use | Skydive |
|------|--------------------------|---------|
| 视觉输入 | 离散截图，逐轮请求 | 整桌面持续视频流（动作执行期间也看得到） |
| 语音输入 | 文本为主 | audio token 直入模型 |
| 响应延迟 | 基准 | 17× 更快（Default）/ 26× 更快（Fastest，同为 GPT‑6.1 Terra Fast 基线） |
| OSWorld 2.1 单任务耗时 | 约 11 分钟 | 约 2 分钟（>5×） |
| 准确率 | 基准 | 「similar」——**官方未宣称准确率提升** |
| 屏幕标注 | 无 | 可在屏幕上绘制/圈注/文字提示 |
| 安全 | 事后检查 | 动作前实时拦截 |
| 平台 | — | 先 macOS（Pro 非 EEA/UK/CH + Business Premium 全球），12/18 起 Windows 可用 |

### 架构/信息流图

```
用户语音/文字
     │  audio token 流          ┌──────────────────┐
     └────────────────────────▶ │  GPT-6 系列模型   │
                                │  (computer use)   │
     ┌──────────────────────────┴──────────────────┘
     │ 实时视频帧流（整桌面，含动作执行中）        │ 动作指令
     ▼                                            ▼
┌────────────────┐  鼠标/键盘   ┌──────────────────────────┐
│ Skydive 采集层 │ ◀─────────── │ Skydive 执行层（重写）    │
│ screen capture │              │ 点击 / 输入 / 导航        │
│ mic audio      │              └──────────────────────────┘
└────────────────┘                          │
                                    实时 safeguard：动作前可阻断
     ┌────────────────────────────────┐
     │ 屏幕叠加层：文字 / 图形 / 标注 │
     └────────────────────────────────┘
```

### 额度与经济性

Skydive 消耗你现有的 ChatGPT + Codex 额度（动作与聆听都计费）。官方给的「全部额度都用 Skydive」的理论时长：

| 套餐 | 每周时长 |
|------|---------|
| Pro 100 | 5 小时 |
| Pro 200 | 10 小时 |
| Pro 500 (Default) | 25 小时 |
| Pro 500 (Fastest) | 2.7 小时 |
| Business Premium | 5 小时 |

注意 Fastest 档从 25 小时掉到 2.7 小时——**速度是用额度换的**，约 9 倍价差。

## 实用评估

### 什么场景值得用

- **跨 App 的脏活**：需要在浏览器、邮件、表格之间来回搬运信息的流程，Skydive 的「视频流 + 语音」设计对这种切换场景最友好。
- **教你怎么用软件**：官方举的例子（教图层蒙版，在屏幕上圈出点击位置）是真实的差异化能力——现有工具里几乎没有同类形态。
- **你盯着它做**：Skydive 的产品假设是「你在旁边」。半监督模式下，它的优势（实时、可打断）才能发挥。

### 什么场景不值得用

- **长程、有状态的自动化**。同一批新发布的 OSWorld 2.0 数据（108 个长程任务，人类中位耗时约 1.6 小时）显示：**没有任何模型在 163 分钟以上的任务段保持非零完成率**；最好的配置（Claude Opus 4.8）在 500 步预算下也只完成 20.6%。Skydive 的加速解决的是「每步很快」，**不等于**解决「步数一多就丢约束」。原文也承认「Skydive still has to wait for apps and websites to respond just as you do」。
- **需要审计与复现的流水线**：屏幕内容是摘要级别留痕，不是完整日志；动作记录的保留还与安全告警挂钩。
- **地区限制**：macOS 版 Pro 用户排除 EEA / UK / 瑞士；Business Premium 全球可用的同时，**这意味着你在这些地区的 Pro 账号无法使用**。
- **成本敏感**：Fastest 档 2.7 小时/周的额度，对高频使用者很快见底。

### 迁移成本

如果你已在用旧版 ChatGPT computer use：**零迁移**——它在同一个 App 里，换成左下角那个图标即可。真正的成本是**信任重建**：因为速度快了 5-10 倍，一次错误点击的破坏面也按同样倍率放大；建议前几次先调慢鼠标速度、在非关键目录/账号上试。
从 RPA（Playwright / Selenium / 自建 Agent）迁来的成本高得多，且不建议：GUI agent 目前不是一个「更便宜的选择性替代」，它在正确率和稳定性上仍劣于确定性脚本。

## 对你的意义

- **对 AI App 线**：Skydive 提供了一个值得抄的**交互范式**——「实时视频流 + 用户随时夺权」是 computer use 类产品（浏览器 agent、IDE agent、桌面 agent）接下来都要回答的问题。你的 Agent-Playbook 里如果讨论 agent UI，这个「谁是主体」的设计取向值得单独记一条。
- **对 VLA 线**：有意思的交叉点。Skydive 的「连续观测 vs 离散关键帧」取舍，和机器人策略里 **10–30Hz 观测 + 动作执行中持续感知**的架构高度同构——都是用高频观测换「对时间的感知」。官方那句「significantly improve speed, grant the model understanding of the passage of time」几乎是 policy 领域的原话。
- **建议**：**试一次，不要迁**。花 10 分钟在非关键任务上跑一遍，重点观察两件事：(1) 打断它的手感如何；(2) 它对「屏幕上已经变了的东西」反应是否真的比截图轮询好。如果它解决了你在 browser 里那些「点半天没点对」的体验，再考虑拿到本周工作里用。

## 关键代码/配置片段

Skydive 没有公开 API 或 SDK；下面是源材料里可引用的**操作与配置事实**，不是代码：

```
启用位置   ChatGPT 桌面 App 左下角，头像右侧的新图标
中断方式   屏幕上的停止按钮 / 连按两次 Esc / 与启动相同的快捷键
快捷键     与启动会话相同（官方未公布具体键位）
临时打断   移动鼠标即可（用户输入优先级高于 agent 输入）
额度来源   现有 ChatGPT + Codex 用量
鼠标速度   可调（慢 → 便于跟踪；快 → 跑满）
```

> TODO: 官方未公布具体键盘快捷键组合与「某些动作前暂停几秒」的动作白名单；需要等 GPT‑6.1 Terra system card 的 Skydive appendix（https://deploymentsafety.openai.com/gpt-6-1-terra/skydive）细读确认。

> TODO: 官方未给出 Skydive 分别在 OSWorld 2.1 上的具体百分比分数——只给了「accuracy similar」和 2min vs 11min 的耗时对比。任何声称「Skydive 提升了 X% 准确率」的说法均无来源。

---
[← Back to Deep Dives](./README.md)
