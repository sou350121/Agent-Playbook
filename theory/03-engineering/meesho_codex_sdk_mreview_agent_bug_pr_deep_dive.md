---
auto_generated: true
generated_at: "2026-12-25T13:21:02Z"
source_url: "https://openai.com/business/customer-stories/meesho-code-review-codex"
signal_type: "significant_update"
---
# Meesho 用 Codex SDK 搭 mReview：多 Agent 分工审 PR，低风险改动自动放行 (How Meesho lets AI clear low-risk pull requests)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-25
>
> **项目/工具**: Meesho mReview（基于 GPT-6.1 Sol + Codex SDK）
> **链接**: https://openai.com/business/customer-stories/meesho-code-review-codex
> **核心定位**: 把 code review 从"看 diff"改成"看调用链"——用多个分工 agent 找 bug/安全/性能问题，再派一个 agent 逐条求证，只把能指到代码的发现发到 PR 上

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一个"可复制的 coding agent 落地样本"——不是新模型，是把 Codex SDK 编排成审查流水线：三路并行找问题 → 一个 agent 求证 → 一个 agent 去重排序 → 低风险 PR 自动通过
- **現在值得用嗎**：看场景。如果你的团队已经有大量 `agent 写代码 → 人审 PR` 的流量，这套"分工 + 求证 + 分级放行"骨架值得抄；否则只是多看一个案例
- **適合場景**：多服务强依赖的 monorepo / 微服务体系、PR 量大人手紧的团队、想给 agent 生成的代码加一道"第二意见"
- **不適合場景**：单仓库小团队（收益不抵搭建成本）、没有 CI/PR 基础设施、把"评论采纳率"当考核指标去压人
- **與前版/竞品核心差異**：常规 AI review 工具（只看 diff 或只看改动行）容易漏掉"改动之外被影响的下游服务"；mReview 显式做了跨服务追踪 + 求证门槛

## 是什么 / 解决什么问题

Meesho 是印度电商平台，很多用户是第一次在线购物（"They are new to this entire experience of buying or selling online"，principal engineer Vibin Reddy 原话）。这类业务的代码库是典型的多服务结构：一个服务里的改动看着安全，却可能影响依赖它的服务。

mReview 要解决的就是这个缝隙：**最难在 review 里被抓到的 bug，往往不在工程师改的那几行里**。官方描述原话是：

> "The bugs that are hardest to catch in review often sit outside the lines an engineer changed, so mReview's agents read the code around a change, not just the change itself."

同时它还接下了另一个越来越烫手的活：coding agent 自己在写越来越多的测试，而"一个永远不会失败的测试"在 review 里几乎看不出来——官方把它单独拎出来当例子。

关键的验收方式也很克制：Meesho 只用两个指标衡量——**mReview 自己抓到 bug 的占比**，和**开发者真正处理掉它评论的占比**。Vibin 的判断是：

> "We know the developers are trusting the tool only if they're resolving the comments."

## 技术架构拆解

### 核心设计决策

- **读上下文而非读 diff**：agent 读改动周边的代码。官方明确说这是为了抓"改动行之外"的问题
- **三路并行分工**（不是一个大 prompt 全包）：
  1. 功能正确性 agent → 找代码"怎么工作"上的错误
  2. 安全 agent → 找安全问题
  3. 性能 agent → 找会让应用变慢的改动
- **宁可信其有**：agent 不确定也会标记。官方原话："At this stage, missing a bug costs more than a false alarm."（这个阶段漏掉 bug 的代价高于误报）
- **引入"求证"agent**：每条发现都要在调用方代码和交互服务里追踪到证据。**指不到代码支撑的发现，直接不出现在 PR 评论里** —— 用这一层把上一层的误报打掉
- **再一层聚合 agent**：合并重复发现、挑最重要的发；只有 `blocker` 和 `warning` 两个级别会真正发到 PR 上
- **PR 级风险评级**，不确定时**升高**风险等级，让人来看
- **自动放行条件很窄**：只有评为 low risk **且** 所有评论都已解决，mReview 才自动 approve
- **模型选型理由**：选 GPT-6.1 Sol 是因为"能承受让模型在大量代码上做推理"。Vibin 的说法是 "You can throw very hard problems and also lots of data at it, which previously used to be very costly and just wouldn't scale."

### 与同类做法的关键差异

| 维度 | 常规 AI review（看 diff） | mReview（本次做法） |
|------|------|------|
| 输入范围 | 改动的行 / 周边小窗口 | 改动 + 周边代码 + 调用链 + 交互服务 |
| 分工 | 单 prompt 全包 | 功能 / 安全 / 性能三路独立 agent |
| 误报控制 | 靠模型自我判断 | 独立"求证" agent，必须指到代码才发 |
| 输出 | 把所有发现都贴上去 | 去重 + 排序，只发 blocker / warning |
| 放行 | 人工 approve | low risk 且评论全清 → 自动 approve |
| 验收 | 看 adoption / 留言数 | bug 自捕率 + 评论解决率 |

### 流水线（官方描述的流程还原）

```
PR 打开
  │
  ├─ Agent A 功能正确性 ─┐
  ├─ Agent B 安全        ├─ 并行，不确定也标记（漏报 > 误报）
  └─ Agent C 性能        ┘
                         │  原始发现
                         ▼
                  Agent D：求证 agent
                  · 在调用方代码里追踪
                  · 在交互服务里追踪
                  · 指不到证据 → 丢弃
                         │  已验证发现
                         ▼
                  Agent E：聚合 / 去重 / 排序
                  · 只输出 blocker + warning
                         │
                         ▼
                  PR 风险评级（不确定 → 升风险）
                         │
             ┌───────────┴───────────┐
        low risk 且评论全清     其他情况
             │                      │
        自动 approve           交给人来审
```

### 一个被官方点名的真实例子

一个 PR 给 analytics 报表加商品价格，附带一个"每个价格都和页面上对应商品对齐"的测试。问题是**它给每个 item 配了同样的价格**。

mReview 以 `blocker` 级评论指出：把两个 item 对调，结果不会变——测试照样通过，也就根本没检查价格和 item 的归属关系。工程师给每个 item 配上各自的价格、补上缺失的断言，**在改动合并之前几秒内**就推了修复。

这个例子的意义在测试本身：**"一个不可能失败的测试"在 review 里几乎看不见，因为什么都没坏**。而随着 coding agent 开始大量写测试，这类问题会变多。

## 实用评估

### 什么场景值得用

- **多服务强依赖的代码库**：官方卖点就是"改动在别的服务上出问题"，这一层追踪是常规 diff review 拿不到的
- **PR 量大但人手紧**：低风险+评论全清的自动放行是一条明确的快车道，把人的注意力让给高风险改动
- **agent 生成代码占比高**：当测试/实现越来越多由 agent 写，加一道"专门找不可能失败的测试"的第二意见很值
- **想要"可审计的验收指标"**：只用两个数字（bug 自捕率、评论解决率）就能判断工具是否被信任

### 什么场景不值得用

- **单仓库小团队**：搭三路 agent + 求证 + 聚合的成本，远大于人读一个 PR 的成本
- **没有成熟 PR/CI 基础设施**：自动 approve 的前提是风险分级可信，分级不可信就是在放错改动的通行证
- **把评论解决率当考核指标**：这会让开发者为了刷指标去"解决"评论，指标本身会失效
- **想直接照抄"低风险就自动放行"**：官方只在"评为 low risk + 评论全清"双条件下放开，且**不确定时升风险**——这个保守策略是安全阀，不是可以省略的细节
- **依赖具体数字做选型**：本文引用的官方材料没有给出可复制的 benchmark 或吞吐数字 → `> TODO: mReview 的 bug 自捕率 / 评论解决率具体数值、覆盖仓库规模、延迟数据均未公开`

### 迁移成本

没有公开的接入文档，所以只能从 Codex SDK 本身估算。

| 你已有的 | 大概要做什么 | 粗估 |
|---|---|---|
| Codex SDK 已接入 CI | 按官方结构把"单 prompt 抛给模型"拆成 3 路 + 1 个校验 + 1 个聚合；加风险分级分支 | 数天级（要自建 PR 评论回写与证据追踪） |
| 自研 AI review（LLM API 直连） | 换成 SDK 线程模型（`thread.run()` 可接同一 thread，也可 `resumeThread` 续跑） | 需重写编排层 |
| 传统人工 review | 先只跑"flag only"模式，不发 blocker，看评论解决率 | 低风险试点 |

SDK 侧的接入入口（官方文档例）：

```bash
npm install @openai/codex-sdk
```

```ts
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread({
  model: "gpt-6.1-sol",
  modelReasoningEffort: "low",
  sandboxMode: "workspace-write",
});
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);
console.log(result.finalResponse);
```

想要"同一对话继续追问 / 事后续跑"的能力（求证 agent 的形态很像这个）：

```ts
// running the same thread
const result = await thread.run("Implement the plan");

// resuming past thread
const thread2 = codex.resumeThread(thread.id!, {
  sandboxMode: "workspace-write",
});
```

> 注意官方文档同时提醒：`codex mcp-server` 命令和独立 `codex-mcp-server` 二进制**已被移除**，老集成要改用 Codex app server。如果你的审查流水线还挂着 mcp-server，迁移前先改这一处。

## 对你的意义

**这是一个"架构样本"，不是一个"拿来即用的产品"。** Meesho 没有开源 mReview，公开的是设计决策和验收方式。

对 Ken 的两条线：

1. **如果你是做 agent 系统 / AI review 相关的项目**：值得抄的是三条，而不是模型——(a) 读上下文而非 diff；(b) 独立的求证层，指不到证据就不发；(c) 不确定时**往高风险升级**而不是往低风险降。第 (c) 条是很多团队会反着来的地方
2. **如果你在用 agent 写测试**：这个"不可能失败的测试"案例可以当成你自己的检查项——测试里的常量、重复值、以及"交换两个元素结果不变"，恰好是 agent 最爱犯的
3. **指标体系**：两个数字（自捕率、评论解决率）比一堆看板好用，尤其是"评论解决率"这个代理指标——它直接测"人到底信不信这个工具"

**建议动作**：立即试用 → 不，是**观察/借鉴**。没有公开产品可试；但如果你的仓库是多服务结构，可以在一个服务上做小试点：只跑"flag only"，先测评论解决率。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | mReview 已把"低风险 PR 自动放行"作为生产流程的一部分，前提是风险评级可信——这是 agentic coding 从"会写"走向"能独立走完闭环"的工程信号，但官方未公布成功率数值 |

---

[← Back to Deep Dives](./README.md)
