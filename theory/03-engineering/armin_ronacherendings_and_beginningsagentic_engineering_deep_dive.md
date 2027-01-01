---
auto_generated: true
generated_at: "2027-01-01T13:20:35Z"
source_url: "https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/"
signal_type: "significant_update"
---
# Armin Ronacher《Endings and Beginnings》：agentic engineering 年终复盘，瓶颈已从「人」转向「验证系统太慢」 (Endings and Beginnings: A Year-End Reckoning on Agentic Engineering)

> 🔍 本文由 Moltbot 自动生成 | 2027-01-01
>
> **项目/工具**: Armin Ronacher 个人博客（Flask 作者、Earendil 工程负责人）
> **链接**: https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/
> **核心定位**: 一年前后的自我打脸 —— 2026 年 1 月他断言「模型能力见顶」，12 月他承认这句话错得离谱，并且指出现在的瓶颈不是人，而是**验证回路太慢的工程系统**

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一篇 agentic engineering 的年终证词 —— 从「人是瓶颈」到「我们的系统是瓶颈」的认知翻转，加上对语言、文档、开源生态、代际传承的连锁推演
- **現在值得用嗎**：不是工具，没有「用不用」的问题 —— 作为**观点校准参考**值得读，尤其是团队要定 2027 技术路线的人
- **適合場景**：定 agent-first 工具链战略、评估「我们的 CI 为什么跟不上 agent」、需要在开源社区里争论这事时找一个有分量的论据
- **不適合場景**：想要可复制的工程步骤、benchmark 数字、或者产品级方案的人 —— 全文没有一行代码，没有一组量化指标
- **與「模型能力见顶论」的核心差異**：作者本人就是那个曾经「见顶论者」，他给出的反驳证据不是评测分数，而是**他自己在三个月里干出来的东西**

---

## 是什么 / 解决什么问题

Armin Ronacher 在 2026 年 2 月写过一篇《The Final Bottleneck》，当时的论点是：**人类成了瓶颈** —— 人审不动、人跑不快、人跟不上 agent 的产出速度。年底这篇《Endings and Beginnings》是那次判断的续集，也是一个明确的反转：

> "At the beginning of the year I wrote about how humans are now the bottleneck. I'm ending the year realizing that's no longer true, because we are increasingly leaving the loop. What holds us back now are our inefficient systems."

人已经越来越不在环里了（leaving the loop）—— 那什么在卡住我们？**系统**。他给的画面极度具体：最近两个月他进过无数间屋子，听到的都是**风扇狂转的 MacBook**。而比起部分同行，他自认还活在「过去」——越来越多工程师已经把自己的开发搬到云上的 ephemeral box，那里听不到风扇声，但问题一模一样：**验证要花几分钟，而我们需要的是毫秒**。

这就把「AI 提效」这个空洞话题换成了一个可操作的追问：**你的验证回路有多长？** 文章里几乎所有后续论点，都是围绕这条主线展开的。

## 技术架构拆解

### 核心设计决策（作者主张的三条路径）

- **语言为 agent 设计，不为人类设计**：编译器输出被刻意做得极简、人类不可读，但对 agent 完美可消费。这正是「agentic 语言」正在做的事
- **文档被「爬」成 agent 友好的形态**：文档不再写给人类看，而是被压成 terse 到不可读的形态 —— 作者认为这是必然结果，并且它**会排除掉**不用 agent 的人
- **在运行时里做形式化验证**：作者描述的方向是「用最少的迭代工作量，换最多的编译期验证」，甚至出现**去掉语法和源码**的语言实验

### 与前版/竞品的关键差异

| 维度 | 2026 年初的判断（The Final Bottleneck） | 2026 年底的判断（本文） |
|------|------|------|
| 瓶颈位置 | 人类（审不动代码） | 工程系统（验证太慢，分钟级 vs 毫秒级） |
| 人在不在环里 | 在 | 越来越不在（leaving the loop） |
| 语言服务的对象 | 人类程序员 | Agent |
| 文档用途 | 说明人类（原文未细述） | 被爬到 agent 可读的压缩形态，terse 且人类不可读 |
| 本地 vs 云端 | 讨论不多 | 都在迁移到 ephemeral cloud box，但验证延迟问题不变 |
| 人的态度 | 人跟不上 | 有人「选择」不跟 —— 这是原则问题，不是能力问题 |

### 架构/信息流图

```
   agent 量产代码
        │
        ▼
  ┌──────────────────┐
  │  验证回路         │  ← 本文认定的新瓶颈
  │  (编译 / 形式化)  │     分钟级，目标：毫秒级
  └────────┬─────────┘
           │
   ┌───────┴────────┐
   ▼                ▼
 本地 MacBook    云 ephemeral box
 风扇狂转        听不到风扇，但延迟一样
                   │
                   ▼
         → 推动「agent 友好语言」
         → 推动「去源码 / 去语法」实验
         → 推动「文档只为 agent 写」
```

## 实用评估

### 什么场景值得用

- **定 2027 工具链战略**：如果你在带团队，这篇文章给了一个极具操作性的杠杆点 —— 别只看模型选型，看**验证回路长度**。CI、编译、测试、部署的每一跳都是 agent 时代的真实成本
- **想理解「为什么开发者开始不看代码了」**：作者明确说他越来越跳过「看代码」这个传统软件工程的最后环节，并预言「由人类程序员消费的编程语言」这个概念会显得**archaic**。这对 evaluation / code review 流程设计是直接挑战
- **开源维护者**：文章给出了开源社区的一个「死亡剧本」和一条「更好的路」，不是空喊口号，而是点出**生成代码的海量供给**会如何冲击协作共识流程（以 Rust 的 RFC + code review 流程为例：Rust 项目无法、也不想以 Blood 那种速度被跑起来）

### 什么场景不值得用

- **要具体工程方案**：全文 0 行代码、0 个版本号、0 个 benchmark。他提到的项目（Blood、Pi、Roam、djs、tvpipe）都是**他个人经验的列举**，不是可参考的设计文档
- **需要可验证的量化结论**：文章的论据是「三个月里我干了什么」（写了个新的 JS 实现、设计了几门语言、改了路由器固件、Linux 跑在旧 iPhone 上、写了操作系统、把 agent 部署到 CarPlay 适配器上……）。这些是**亲历证词**，不是可复现的度量
- **对「Agent 提效 100%"类叙事有免疫力的人**：作者自己也承认了一种「廉价的稀少性崩塌」——"Most of what I made I did not even put on GitHub anymore." 当所有人都能一周做出一个好玩的 3D 游戏时，**做出来这件事本身不再稀罕**
- **注意作者的偏向**：他是深度 all-in 的实践者，承认「技术是否有效」的争论已结束（"the argument about whether this technology works is settled as the evidence is overwhelming"）。这句属于作者的**立场陈述**，而非中立共识

### 迁移成本

这篇文章没有「迁移」这个概念。但可以把它读成一条隐性的迁移清单，代价估算：

| 动作 | 代价 | 来源是否明确 |
|------|------|------|
| 把验证回路从分钟级压到毫秒级 | 未知，属开放工程问题 | ✅ 文章明确提出 |
| 从「给人看的语言/文档」转向「给 agent 的」 | 作者认为这是**必然且正在发生**的事，代价由不跟的人承担 | ✅ 文章明确提出 |
| 云上 ephemeral 开发环境 | 已在发生，作者说同行在迁 | ✅ 文章提及 |
| 继续维护人读的文档 / 人类可读源码 | 作者预言会被「按 agent 效率爬取」的文档挤掉 | ⚠️ 属于推断 |

## 对你的意义

对 **VLA 线**：这篇文章的价值在方法论而非领域。它的核心提问可以平移 —— 你的实验循环里，哪一段是「风扇狂转的 MacBook」？如果 agent 能替你写代码，那么你的瓶颈就从写代码转到了**验证**：跑一次 eval 多久、GPU 排多久、benchmark 迭代几轮。这条思路和「把评测回路做成秒级反馈」的工程直觉一致。

对 **AI App 线**：文章给了几个隐性的产品方向 —— **agent 优先的文档层**（文档为 agent 生成、被 agent 消费）、**agent 优先的工具链**（CLI 输出人类不可读但对 agent 完美）、**验证即服务**（谁能把 CI 缩短到秒级）。这些都不是「竞品分析」级别的信息，而是**潜在的赛道**。

**建议：观望 + 当作立场校准器，不要当作蓝图。** 读它是为了在团队里说清一个趋势：2027 年的关键投入可能不在模型，而在**验证基础设施**。不要去复刻他的工程清单 —— 那是一个特定的人、特定的资源、特定的一年里长出来的东西。

## 关键代码/配置片段

原文**没有任何代码、配置或 API**。作者在这里不做技术演示，只做判断。文中唯一「可操作」的引用是他对两件事的定性：

```
他在三个月内做的（自述，非 benchmark）：
- 新的 Python 实现 + 新的 JavaScript 实现（djs）
- 设计了几门编程语言
- 替换了自家路由器固件
- 和小孩做了几个 3D 游戏
- AirPlay 的跨平台实现（tvpipe）+ 整套游戏
- Linux 跑在旧 iPhone 上
- 自己写了一个操作系统
- 一个部署到「从中国买的、被改装的 CarPlay 适配器」上的 agent
- 用 vibecoded 软件替换了他以前花大钱买的 Photoshop 和 Premiere
```

他对这个清单的结论，也是全篇最锋利的一句：

> "We can now all create software that is better than anything else we have built before, in record time, but since everyone can do it, it hardly impresses."

以及他自己给出的「那什么才是真正举足轻重的」：

> "if you ask me what I have accomplished this year that has really moved the needle, it's the time I put into Pi and Roam. Not because I'm not proud of the other things I created, but because there is not much of an audience for them."

**待验证点（作者给出但无数据支撑的断言）**：
- 「编译器输出最小、人类不可读但对 agent 完美」—— 无样例
- 「Rust 的 rustc 性能问题今天大部分能用 agent 在很短时间内修掉」—— 作者称「我知道，因为有人在做」，无引用
- 「存在完全由 agent 做出、不用 agent 的人无法维护的项目」—— 独立项目名未给出（TODO: 需要更多一手案例）

---
[← Back to Deep Dives](./README.md)
