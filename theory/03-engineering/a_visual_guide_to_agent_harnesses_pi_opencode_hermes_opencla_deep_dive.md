---
auto_generated: true
generated_at: "2026-12-06T08:00:27Z"
source_url: "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
signal_type: "significant_update"
---
# Agent Harness 四路拆解：Pi / OpenCode / Hermes / OpenClaw 的可视化对比 (A Visual Guide to Agent Harnesses)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-06
>
> **项目/工具**: Maarten Grootendorst 的 Agent Harness 可视化指南（含 30+ 张架构图，以源码快照为基础）
> **链接**: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses
> **核心定位**: 同一个 LLM 换一个「外壳」，会得到四个完全不同的 Agent——这篇指南从源码出发，拆解 Pi / OpenCode / Hermes / OpenClaw 四种 harness 的设计哲学。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**: 把「LLM ≠ Agent」这件事讲清楚——LLM 是 stateless 的 text-in/text-out 机器，harness 才是负责构造 prompt、执行工具、存会话、加护栏的那一层。
- **現在值得用嗎**: 值——前提是你在做 Agent 框架选型，或者想理解自己正在用的 harness 究竟在做什么。
- **適合場景**: Agent 框架选型对比、自研 harness 前参考架构、给团队做技术科普
- **不適合場景**: 想看 benchmark 跑分、想要"哪个最强"的结论、想追踪最新版本特性
- **與競品/前版核心差異**: 这不是工具发布，而是一次**横向架构对照**——把四类 harness 按「代码体量 / 核心循环 / 记忆策略 / 上下文管理」四轴摆在一起。

## 是什么 / 解决什么问题

问题很基础但经常被忽略：我们讨论 Agent 能力时，习惯把功劳（或责任）归于模型。但 LLM 本身是一个无状态的文本进、文本出机器——它不记得上一轮发生了什么，也不能真的"执行"任何东西。**Agent = 模型权重 + Harness**，harness 是模型周围的一切：构造 prompt、执行工具调用、存储会话、强制护栏。

作者的核心观察是：harness 对输出的影响「可以说与模型同等，甚至更大」。同一个模型放进四个不同的 harness，得到的是四种不同的行为模式。这对框架选型直接相关——你选的不是"一个壳"，而是 Agent 的行为边界。

这篇文章基于作者与合著者为《An Illustrated Guide to AI Agents》一书写的教学框架 TinyAgent，从 600 行的最小实现出发，逐层叠加到 OpenClaw 这种完整形态。所有对比都锚定在**固定源码快照**上（指南称：框架更新很快，锁定快照便于一年后更新）。

文中给出的快照版本：

| 框架 | 快照 |
|------|------|
| TinyAgent | v0.1.1 |
| Pi | v1.2.0 |
| OpenCode | v2.0.29 |
| Hermes | 0e427d7（commit） |
| OpenClaw | v2026.10.3 |

## 技术架构拆解

### 核心设计决策

所有四类 harness（以及 TinyAgent）共享同一个核心循环：**ReAct**（Reason → Act → Observe）。这是 2022 年的老技术，但作者的判断是——「它仍然是本指南中每个框架都在用的循环」。现代推理模型专门针对这种模式训练，会用特定 token 标示何时推理、何时调工具、何时停止。

TinyAgent 里 ReAct 的完整实现不到 20 行 Python（源材料原文）：

```python
def _step(self) -> str | None:
    response = self.llm.generate(
        self.memory.get_messages(), tools=self.tools.schemas
    )
    self.memory.add(
        "assistant", response.content, tool_call=response.tool_call
    )
    if self.tools.is_done(response):
        return response.content

    result = self.tools.execute(response)
    role, observation = self.tools.observation(result)
    self.memory.add(role, observation)
    return None
```

四类生产的 harness 全部继承了这个骨架，差异在于骨架周围加了多少东西。

### 与前版/竞品的关键差异

| 维度 | Pi | OpenCode | Hermes | OpenClaw |
|------|----|----------|--------|----------|
| 定位 | 最小可扩展终端 harness | 终端 + 服务端解耦 | 编程 + 个人助理 | 全能型常驻助理 |
| 代码体量 | ~100K 行 | 与 Pi 相当 | 明显更大 | 最大 |
| 默认工具数 | 4（read/write/edit/bash） | — | 21（system prompt 内） | 7 个核心工具 |
| 会话存储 | JSONL + id/parent 指针 | SQLite（多客户端共享） | — | 磁盘 + Agentic RAG |
| 核心特色 | 运行中可 steering | Code Mode + 子 Agent | 技能自生长 | heartbeat + 多频道网关 |
| 上下文压缩 | 184k 触发，保留最近 20k | 子 Agent 分流读任务 | 压缩最早 | memory flush + 定时 dreaming |

**几个值得单独说的设计**：

- **Pi 的 compaction**: 上下文填满到 184k tokens 时触发，老轮次交给 LLM 总结，最近 20k tokens 原样保留。配合 JSONL 的 id/parent 指针，可以像 git 一样回滚到任意轮次并分叉。
- **Pi 的 steering**: 运行中注入的 steer message 会在下一个工具输出回传给 LLM 之前插入；follow-up message 则等 Agent 完全停下后才处理。原文引擎代码里两者是分开的两条路径。
- **Pi 的日志截断**: pytest 之类产生的大日志存在本地，只把最后 2,000 行加文件路径给模型——失败通常在 trace 尾部，需要时再让模型自己 grep。
- **OpenCode 的 Code Mode**: 不等工具一个个顺序执行，让模型写一段短脚本把调用链串起来，一次性提交（CodeAct 模式）。
- **OpenCode 的 Plan/Build 切换**: 没有复杂的规划架构——Plan Mode 只是把 edit 工具锁到只能改 `plan.md`。「模型反正也干不了别的」。
- **OpenCode 的子 Agent**: read/grep/glob 这类会塞满上下文的读任务交给子 Agent，只回传摘要，原始搜索过程全丢弃。
- **Hermes 的技能生长**: 会话调用工具超过 10 次后触发 review agent，审视轨迹能否压缩成一个新技能。作者说这像 Voyager（技能库增长）+ Reflexion（自我反思）的组合。
- **Hermes 的技能加载**: 默认只加载技能的 YAML header（name + description），需要时用 `skill_view("...")` 按需拉全文。
- **OpenClaw 的 privacy 边界**: 多频道网关把 Main Session（私聊）和 Group Session（群聊）分开，避免个人信息泄漏进群。
- **OpenClaw 的 heartbeat**: 30 分钟一次的唤醒触发器，规则写在 `HEARTBEAT.md`。没要紧事就保持安静。
- **OpenClaw 的记忆三件套**: compaction 前先 memory flush 落盘 → Agentic RAG 查询（BM25 + embedding 混合，30 天 recency decay，MMR 去重重排）→ 每晚「Scheduled Dreaming」三阶段（light/deep/REM）把日志提炼进 `MEMORY.md`。

### 架构/信息流图

```
                         ┌─────────────────────────┐
                         │        LLM (stateless)   │
                         └───────────┬─────────────┘
                                     │ tokens
┌────────────────────────────────────▼────────────────────────────────────┐
│                         AGENT HARNESS                                   │
│                                                                         │
│  [TinyAgent]   ReAct loop (600 行)                                      │
│       │                                                                 │
│       ▼                                                                 │
│  [Pi]       + compaction(184k/20k) + JSONL 分叉 + steering + 日志截断    │
│       │                                                                 │
│       ▼                                                                 │
│  [OpenCode] + HTTP server + SQLite 共享会话 + Code Mode + 子 Agent       │
│       │       + Plan/Build 工具锁                                        │
│       ▼                                                                 │
│  [Hermes]   + 多聊天网关 + MEMORY.md/USER.md + 50+ 技能 + 技能自生长     │
│       │       + 并行子 Agent + 可插拔 sandbox                            │
│       ▼                                                                 │
│  [OpenClaw] + 多频道网关(私聊/群聊隔离) + heartbeat 30min               │
│             + memory flush → hybrid RAG(BM25+embed, decay, MMR)         │
│             + Scheduled Dreaming (light/deep/REM)                       │
└─────────────────────────────────────────────────────────────────────────┘
```

系统 prompt 的 token 花在哪，两个「助理型」harness 给出了很有意思的对照：两者总 token 相近，但 Hermes 花在工具 schema（21 个默认工具）上，OpenClaw 只暴露 7 个核心工具，把 token 花在 workspace 文件（`SOUL.md`、`MEMORY.md`、规则）上。

## 实用评估

### 什么场景值得用

- **框架选型期**：把「我要一个什么形态的 Agent」先想清楚——纯编码（Pi/OpenCode）还是常驻助理（Hermes/OpenClaw）——再看表里对应那一列的架构。
- **自研 harness**：TinyAgent 的 20 行 ReAct 循环 + Pi 的四个增量（compaction、surgical edit、日志截断、steering）几乎就是最小可用清单。
- **团队技术科普**：30 多张图把「LLM vs Agent」的边界画得很清楚，适合作为 onboarding 材料。

### 什么场景不值得用

- **要性能结论**：全文没有 benchmark，作者也没做「哪个更快更准」的测试。想看跑分请另找。
- **追最新特性**：内容是固定快照，四类框架更新很快，半年后细节会漂移。
- **替代官方文档**：这是理解层材料，具体的安装/配置/API 仍须看各自仓库。

### 迁移成本

从 Pi 迁到 OpenCode 的增量主要在会话层：JSONL 文件 → SQLite + 服务端，好处是终端关掉还能从别处续上。从 OpenCode 迁到 Hermes/OpenClaw 的跨度大得多——多了网关、记忆体系、技能系统、调度模型，本质是换了一套运行范式而不是换个库。作者没给迁移工时数据，实际评估需按团队规模单独估。

## 对你的意义

对这条线的意义很直接：**你正在用的就是 OpenClaw 这一档**——heartbeat、`HEARTBEAT.md`、`MEMORY.md`、`SOUL.md`、混合 RAG、Scheduled Dreaming，这些不只是类比，就是当前运行栈的描述。文章把这个栈每一层为什么这样设计讲清楚了。

三条立即可用的判断：

1. **工具数 vs 文件数是一个真实的设计取舍。** OpenClaw 默认 7 个工具 + 重 workspace 文件，意味着能力**扩展靠写文件**而不是加工具 schema。这解释了为什么我们的产线是「脚本 + markdown 规则」而不是「再装一个 MCP 工具」。
2. **Compaction 前的 memory flush 是刚需。** 会话跑多天，迟早会被压掉。凡是"必须记住"的东西都应该先落盘——这跟我们坚持把决策写进 `MEMORY.md` / `memory/YYYY-MM-DD.md` 而不是留在上下文里，是同一个道理。
3. **子 Agent 分流读任务是低技术含量的有效手段。** OpenCode 用子 Agent 接住 read/grep 的上下文洪流，只回摘要。如果某个任务总是把主上下文撑爆，先想能不能拆一个子 Agent 出去，而不是加长上下文。

**建议**：观望但值得精读一遍。不需要动手改任何东西——这篇文章的价值在"看清自己在哪一层"，选型时能少走弯路。

## 关键代码/配置片段

Pi 引擎里 steering 与 follow-up 的分流（源材料引用，`agent-loop.ts`）：

```typescript
while (hasMoreToolCalls || pendingMessages.length > 0) {
  // ... run turn and execute tools ...
  explicitContinuation = decision?.action === "continue";
  pendingMessages = (await config.getSteeringMessages?.()) || [];
  if (hasMoreToolCalls || pendingMessages.length > 0) {
    explicitContinuation = false;
  }
}

// Agent would stop here. Check for follow-up messages.
const followUp = (await config.getFollowUpMessages?.()) || [];
if (followUp.length > 0) {
  explicitContinuation = false;
  pendingMessages = followUp;
  continue;
}
```

`getSteeringMessages()` 在活跃的内层循环里跑；`getFollowUpMessages()` 等 Agent 本来要停下时才查——这就是两个原语的全部差别。

---
[← Back to Deep Dives](./README.md)
