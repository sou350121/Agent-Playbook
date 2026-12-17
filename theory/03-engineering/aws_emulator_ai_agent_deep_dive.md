---
auto_generated: true
generated_at: "2026-12-17T09:00:36Z"
source_url: "https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html"
signal_type: "significant_update"
---
# AWS Emulator：一个 100% 由自主 AI Agent 写出来的云模拟器 (AWS Emulator: A Local AWS Emulator Built Entirely by Autonomous AI Agents)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-17
>
> **项目/工具**: AWS Emulator
> **链接**: https://aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator
> **核心定位**: 一个可以在你本机免费离线运行的 AWS 服务模拟器——它覆盖 200+ AWS 服务、438 个 API Model，而且**全部代码由自主 Agent 编写、测试、合并，人类团队没有写也没有审一行**。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：把"真 AWS 一样行为"的本地模拟器塞进 coding agent 的写-跑-读循环里，让 Agent 能自己验证自己写的 AWS 代码；顺带证明了纯 Agent 工程团队在强护栏下能交付真实产品。
- **現在值得用嗎**：**看场景**——如果你的 Agent 在写 AWS 相关代码且需要反复验证，值得立刻试用；如果你只是偶尔调一两个 API，观望即可。
- **適合場景**：Agent 自动写云基础设施代码、离线/低成本测试、需要"重复可跑"的集成测试、想研究多 Agent 工程流水线。
- **不適合場景**：需要真实 AWS 边界行为（延迟、限流、IAM 真实策略、最终一致性细节）的生产级验证；高频变化的新服务（模拟器会有 gap）。
- **與 [前版/Moto/LocalStack] 核心差異**：**不是**社区手写模拟器，而是"从官方 Smithy API Model + 真 AWS 反向对齐"、由几千个 Agent 持续追平保真度的产物，且自带公开的"哪些还不工作"问题清单。

## 是什么 / 解决什么问题

**痛点一：分布式系统极难测试。** Swami（AWS 资深架构师，Dynamo/Alf 的作者之一）回忆二十年前在做 Paxos 锁服务 "Alf" 时，团队用"大规模系统测试 + chaos 测试"来找并发 bug，但两者**昂贵且无法按需复现**。他们的解法是**把整个环境塞进一个程序里模拟**：服务器跑在 JVM 里、网络和数据中心依赖也一起模拟，于是可以随心丢包、注入故障、构造特定的并发事件顺序。这个方法有效——但它的前提是"一个小团队手工搭一个系统的副本"，而当年 AWS 只有少数几个服务。

**痛点二：今天这个前提崩了。** AWS 现在有 **200+ 服务**，一个应用要调几个服务就得测几个环境；手工搭要"数年工程"。与此同时，**Agent 写代码的速度已经远超任何团队能在生产环境里检查的速度**。于是问题反转：不再问"能不能手搭测试环境"，而是问"**Agent 能不能自己把测试环境建出来**"。

这就是 AWS Emulator 的诞生逻辑。想法来自 AWS Developer Tools 团队的高级首席工程师 Matt Goldberg：给定一份**书面规格**和**可对照的真实实现**，Agent 能否自己造一个行为一致的版本？对 AWS 来说：

- **书面规格** = 公开的 API Models（Smithy 格式，描述每个服务的输入/输出/错误）
- **真实实现** = 真正的 AWS 云（客户在用的那个）

结果：所有 AWS Emulator 的代码**都由 Agent 编写和测试**，由 **400+ API Model、覆盖 200+ AWS 服务**构成，**本机免费离线运行**。团队原话："我们的团队没有写也没有审任何代码。"

## 技术架构拆解

### 核心设计决策

- **用"保真测试（fidelity tests）"作为唯一目标**：每个测试是从公开 API Model 推导出的端到端客户场景。例如 SQS 的一个测试可能检查"收到一条消息后、在 visibility timeout 到期前，这条消息对其他 reader 不可见"。测试先在**真 AWS** 上跑通、再对着 emulator 跑——跑不过就说明有 gap。这是"agent 不需要人看代码也能自我验证"的关键：一个有明确对错的标准。
- **三队 Agent 分工**（因为 Agent 在有边界的任务上成功率更高）：
  1. **测试队** — 维护测试套件，从 API Model 造测试并在真 AWS 上验证后提交。全 AWS 有**数万**个保真测试，持续增长。
  2. **找茬队** — 回放保真测试，找出 emulator 的偏离并提 issue。天生能"推理失败原因 + 把可能同源的失败归组"。初期 issue 就是简单的"build a first version of Amazon SQS"。
  3. **修复队** — 每个 issue 交给一个 Agent 修：拉代码、root-cause、改代码，然后必须通过合并门。
- **合并门（merge gate）= 真正的信任来源**：拒绝编译失败的改动之外，还有**多个安全 Agent 做对抗性审查**（各自从不同攻击面审）、代码规范审查、以及"是否破坏保真度"的回归检查。任何一个失败就退回重做。团队："没有这个 merge gate，我们不会信任 Agent 造的东西。"
- **确定性检查**：阻止 Agent 碰它不该碰的代码。
- **发布链路完全基于 AWS Developer Tools**：主仓在 AWS CodeCommit，提交先在 release 分支构建重测，打包成二进制后，**最后才同步到 GitHub**（也公开完整 commit 历史和每个被提的 issue）。
- **CC0 公有领域授权**：代码 + 保真测试套件一并公开。

### 与前版 / 竞品的关键差异

| 维度 | 手工模拟器（如 Moto/LocalStack 类） | AWS Emulator |
|------|------------------------------|--------------|
| 维护方式 | 社区/公司人工写代码 | 几千个 Agent 并行写、测、合并 |
| 保真度来源 | 人工读文档实现 | 从官方 API Model + 真 AWS 反向对齐 |
| 覆盖规模 | 取决于贡献者的精力 | 400+ API Model / 200+ 服务 |
| "哪些不工作"透明度 | 分散在 issue 里 | 仓库有 `issues/things-that-do-not-work` 目录 |
| 测试可重复性 | 需自建用例 | 自带数万保真测试，不重复调用真 AWS |
| 授权 | 多为开源许可 | **CC0 公有领域** |

### 架构 / 信息流图

```
        公开 API Models (Smithy)        真 AWS 云 (参考实现)
                │                            │
                ▼                            ▼
   ┌─────────────────────┐        ┌──────────────────────┐
   │  ① 测试队 (Agent)   │───────▶│ 保真测试套件 (数万个) │
   │  造真实场景的测试   │  验证    └──────────────────────┘
   └─────────────────────┘                    │
                                              ▼
   ┌─────────────────────┐     回放      ┌──────────────────┐
   │  ② 找茬队 (Agent)   │─────────────▶│ 定位偏离 + 提 issue│
   └─────────────────────┘             └──────────────────┘
                                              │
                                              ▼
   ┌─────────────────────┐  修改     ┌──────────────────┐
   │  ③ 修复队 (Agent)   │─────────▶│ 合并门            │
   └─────────────────────┘          │ ├ 编译            │
                                    │ ├ 规范审查 Agent   │
                                    │ ├ 安全对抗 Agent(s)│
                                    │ └ 保真回归检查     │
                                    └──────────────────┘
                                              │ 通过
                                              ▼
                                   main → release 分支 → 二进制 → GitHub
```

## 实用评估

### 什么场景值得用

- **Agent 在写 AWS 代码且需要自验证**：把基础设施放进 coding loop 后，Agent 能在写完就自己跑，据 Swami 说法"首次就写对"的比例显著提高。
- **成本敏感或需要离线**：官方明确"**本机免费离线运行**"，不用反复对真 AWS 发起调用计费，比 chaos/大规模系统测试便宜得多。
- **需要可重复的集成测试**：数万保真测试可反复跑而不必重新打 AWS。
- **研究多 Agent 工程流水线**：完整 commit 历史 + 每个 issue 都在 Git 里，是难得的一手研究材料。团队甚至提到早期版本里 Agent"自己写了个 Python 解释器去支持 Lambda"——后来才被引导改用现有库。

### 什么场景不值得用

- **生产级一致性/性能验证**：模拟器终究是模拟；Swami 也承认"**真环境会暴露模拟抓不到的问题**"。延迟、限流、最终一致性、真实 IAM 策略要上真 AWS。
- **覆盖尚不完整的服务**：仓库里明确有 `things-that-do-not-work` 目录，意味着存在已知 gap。上生产前要查。
- **快速演进的品牌新服务**：API 还在变，模拟器可能滞后。
- **需要托管/合规认证的环境**：它是 CC0 开源工具，不提供 SLA。

### 迁移成本

- 从自建的 AWS 测试环境/手工脚本 → AWS Emulator：主要工作是把你现有的集成测试接到 emulator 的 endpoint 上，通常改 endpoint 配置即可。工作量取决于你依赖多少服务。
- 从 Moto/LocalStack → AWS Emulator：需要检查你依赖的服务是否在其 200+ 覆盖内，并对照 `things-that-do-not-work` 逐个确认自己的用例没踩坑。**预估小到中等**。
- 注意：本文未列出具体安装命令/CLI 示例（官方博客未给出），具体用法需查仓库 README。

## 对你的意义

- **对 AI Agent 架构方向**：这是一份极其干净的"护栏（guardrails）如何让 Agent 自主干活"的案例。真正让团队敢不审代码的不是模型强，而是**保真测试 + 对抗性安全审查 + 确定性边界**三道门。这和 Ken 关注的 agent builder / visual workflow / 评估与安全高度契合——尤其"用真值对照做自动验收"这条，可以直接搬进自己的 Agent 评估设计。
- **对 RAG / Agent 工具链**：如果要搭"Agent 自验证"的流水线，AWS Emulator 的三队分工（造测试 / 找茬 / 修复 + merge gate）是一个可直接借鉴的编排模式，不依赖 AWS。
- **建议**：**立即试用**（值得）。哪怕不做 AWS，也值得把"MCP/工具层的行为契约测试"思路对标进去。

> TODO: 仓库安装命令、支持的 endpoint 配置方式、性能开销——官方博客未提供，需读 GitHub README 补全。

---

## 关键代码/配置片段

官方博客没有给出可直接复制的代码，但提供了清晰的**原型 prompt**（Matt Goldberg 给 Kiro 的三步）：

```text
- Write tests based on the AWS Command Line Interface (CLI)
- Iterate on those tests until they pass against real AWS
- Build an in-memory implementation that those same tests pass against
```

结果：Kiro 约 **15 分钟**返回一个可用的 Amazon SQS 第一版；周末把"剩下的 AWS"也搭出来了，团队周一开始用。

---

## 原文引述（保真质量声明）

- "All of AWS Emulator's code was written and tested by agents, and it is built from more than 400 API models covering more than 200 AWS services."（AWS CTO 博客，Swami 客座）
- "Our team hasn't written or reviewed any of the code."（AWS 官方发布文）
- "We've seen thousands of issues fixed every day as hundreds of agents concurrently work on the codebase."

---
[← Back to Deep Dives](./README.md)
