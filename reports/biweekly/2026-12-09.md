# AI 应用双周深度推理 | 2026-11-26 – 2026-12-09

> 基于 Agent-Playbook 过去 14 天的系统数据 + 全域分析上下文 | 2026-12-09

## 本期核心信号

**一、竞争单位从「协议」换成了「skill」，而 MCP 已经退到接头的位置。** Claude Code v2.1.332 直接支持 Skills from MCP servers（beta）并加入 PreSkillShellCommand hook（11-26），AWS 把分布式 KV 缓存做成 Agent Skill（11-26）。当 skill 可以被调用、复用和计价，它就取代协议成了生态争夺的实际对象。

**二、权限战争已经开打，但没有任何两家用同一套语义。** AG-UI 修掉 Continue 模式绕过权限门与 ADK 端点鉴权旁路（11-28，GHSA-jhvp-j8pf-5vh5）、Cloudflare 在 MCP 明确提示需重新授权（11-27）、Anthropic 的 Claude Approvals 按仓库策略自动放行合并（11-28）。三家都在解决「谁能放行」，却没有一家定义同一套判据。

**三、能力的衡量标准从「多聪明」变成「每 token 值多少」。** Qwen4-Max 以 65 万 token 单次调用修好 Tornado 真实 bug、成本 0.69 美元（11-26），叙事方式是「修好一个 bug、花了多少钱」，不是跑分。这是本双周最值得记住的语气转变。

## 工具与平台收敛

收敛在接入侧，碎片化在权限侧，胜负落在中间那一层——观测与治理平台。

MCP 沦为公共地基，任何一家的接入都绕不开它，但它本身不再是护城河。真正的产品是 skill：Claude Code 支持从 MCP server 拉 skill、AWS 把缓存能力封装成 skill，skill 成了可分发、可治理、可计价的单元。

玩家的站位也很清楚：Google ADK 继续维持版本迭代（v2.15.1，11-27）；Cloudflare 用 agents@0.34.0 把「工具挂起等人、等信号」做进协议层（11-27）；Anthropic 把审批做成 CI 流程的一部分（11-28）；AWS 用 Quick 更新做对话内编排与多 agent 并行（11-27）。

**赢家是把权限与观测做成平台的那一层。** LangChain 3 亿美元 C 轮、30 亿估值全押 LangSmith（11-27），钱投的不是模型，是 agent 的「控制台」。Microsoft Foundry 在 Ignite 2026 把 Insights 直连 Agent Optimizer、多轮评估 GA（11-29），跟的是同一个方向。

## 工程范式变迁

**缓存工程从优化项变成标准做法。** AWS 分布式 KV 缓存让首 token 降 80%、自建 LLM 成本最多降 40%（11-26）；SageMaker HyperPod Global Inference Gateway 做跨 Region／集群单端点路由（11-25）；Vercel Workflow v5.8 的投机执行把 step 开销从 997ms 压到 7ms（11-29）。成本优化的对象已经从「选哪个模型」变成「请求路径怎么排」。

**工具契约化。** pydantic-ai v2.74.0 把 computer tool 契约并入核心，ComputerTool 成为原生工具（11-25）。这是 agent 工具从约定俗成走向类型约束的分界线。

**Agent 架构走向异步与长跑。** Claude Code 的 PreSkillShellCommand hook、Cloudflare 的工具挂起、AWS Quick 的「关掉标签页仍继续跑」，三件事都在说同一句话：agent 不能再绑在会话上。

退潮的是「模型能力即产品」。能力侧并非没有新闻——Qwen4-Max 的 65 万上下文、Together 的 Qwen3 TTS 首包 97ms、10 语言共用同一声音（11-25）——但传播方式全变成了具体交付与单位成本。

## 战略级事件聚焦

**LangChain 3 亿美元 / 30 亿估值（11-27）。** 这是本期唯一一笔定义方向的资本事件。钱全部投 LangSmith，而不是模型或推理基础设施，说明投资人认为 agent 的价值捕获点在观测、评估与治理，而不是生成。配合 Microsoft Foundry 的多轮评估 GA（11-29），可以判断：**评估层正在成为 agent 平台的收费口。**

**AG-UI 的权限门修补（11-28，GHSA-jhvp-j8pf-5vh5）。** 一个 CVE 比十篇发布更能说明行业现状。Continue 模式绕过权限门，等于承认此前默认「模型会停下来问」的设计是错的。同周 Cloudflare 加了重新授权提示、Anthropic 加了 Approvals，三件事凑成一条隐性的行业共识：权限必须由框架强制，不能由模型自觉。

**AWS 分布式 KV 缓存 Agent Skill（11-26）。** 首 token 降 80%、成本最多降 40%，这是本期最大的单点成本改善。但它真正的意义在于形式——一个降本能力被打包成 skill 分发，而不是写进文档让人自己实现。skill 正在成为「工程最佳实践」的载体。

## 跨信号关联

**关联一：skill 是可复用、可计价的单位，协议只是一次性接入。** Claude Code 支持从 MCP server 拉 skill（11-26）、AWS 把缓存做成 skill（11-26）、LangChain 把资金全押在 skill 的观测与治理（11-27）。三者拼起来是一条完整的价值链：能力被封装成 skill、skill 通过 MCP 分发、分发过程被观测平台监控。谁掌握中间那段，谁收租金。

**关联二：能力叙事与交付叙事出现温差。** Qwen4-Max 修好 Tornado 的 bug、花 0.69 美元（11-26），Together 的 Qwen3 TTS 首包 97ms（11-25），而学术侧 Muted Distillation 研究「封住推理不让学生看到，换 token 效率」（11-25）。产品侧报交付，学术侧报效率，两边同时离开「跑分」这个坐标系。

**关联三：VLA 侧与 AI App 侧在解决同一个问题——让不可见的东西变得可见。** 本期 10 条跨域信号全为 R001，关键词 vision-language 占 7 条。Embodied Neuro-symbolic AI 要让机器人行为可审计、安全、可扩展（11-25），RoboHarness-RL 用 agentic RL 做 VLM 机器人操作（11-25），VLAs Execute, Code Recovers 用 3D skill envelope 桥接组合缺口（11-25）。VLA 在问「行为能不能被解释」，AI App 在问「操作能不能被批准」，本质是同一个审计问题。

**关联四：开源压底、治理收顶。** AWS 的 KV 缓存与 HyperPod 单端路由（11-25、11-26）把推理单位成本往下压；LangChain 与 Foundry 把观测治理往上收。两层各赚各的，不冲突，但这也意味着纯模型层的位置越来越窄。

## 非显而易见的洞见

**一、所有人争论 agent 能不能干活，没人争论日志能不能被信任。** 本期权限信号全部来自修漏洞与审批策略，没有一条在谈「agent 的行为日志能否作为审计证据」。当 agent 改代码、开 PR、放行合并，审批记录和执行证据是两回事——这个问题不解决，agent 进生产就永远停在「有审批、没证据」。

**二、VLA 的「权重空间编程」是被忽略的早期信号。** Sparks of Weight-Space Programming for Robot Foundation Models（11-25）暗示：改行为可能不再靠提示或微调，而是直接操作权重空间。如果成立，skill 会从外挂变成内嵌，当前所有关于 skill 分发、版本、治理的假设都要重写——包括 LangChain 刚拿到 3 亿的那个市场。

## 范式转换观察

Software 3.0 的重心已经从「模型即产品」移到「运行环境即产品」。本期最有力的证据是 LangChain 的融资去向与 Microsoft 的评估 GA——资本和大厂同时在为 agent 的控制台买单。

Agent Native 有了明确进展：异步执行（关掉标签页继续跑）、工具契约化（pydantic-ai 原生 ComputerTool）、协议级挂起（Cloudflare）——三件凑齐，agent 第一次具备「常驻进程」而非「一次性会话」的形态。

Vibe Coding 层面，退潮的是「生成即成品」的兴奋，取而代之的是成本与审计的语言。

## 如果你是 AI 工程负责人

**一、把 skill 做成带版本与权限的资产，而不是配置文件。** 因为 Claude Code 与 AWS 都在把 skill 做成可调用单元（11-26），否则一次上游变更会让 agent 行为静默漂移，且没有 commit log 可查。

**二、把推理成本优化的重心放在缓存与路由，而不是模型比价。** 因为 KV 缓存让首 token 降 80%、HyperPod 做跨 Region 单端（11-25、11-26），否则你只会在下一轮报价时再谈一次，永远拿不到结构性收益。

**三、现在就开始做 agent 行为的可审计日志。** 因为权限审批已经产品化（Claude Approvals，11-28），否则当审计或合规要求到来时，你会发现有审批记录，却没有可采信的执行证据。

## 知识缺口

三个问题本期无解：**第一，** skill 的实际复用率未知——Claude Code 与 AWS 都在发 skill，但没有任何数据能区分「开源」与「被采用」。**第二，** 权限语义各家不互通，AG-UI、Cloudflare、Anthropic 三套 Approvals 都没有互操作信号，跨框架部署的成本无法估算。**第三，** 社交信号连续 15 天为 0，54 篇 deep dives 里 42 篇来自 backlog-ai（77.8%），来源高度单一，所有「社群怎么想」的判断都建立在厂商叙事上。

## 上期预测回顾

上期四条预测中，「harness 可迁移层或开放调度规范」未在期内明确出现，评估为 ❌；「记忆可证伪性成为公开验收项」无公开信号，评估为 ⏳；「harness 平台变更导致迁移事故」未出现，评估为 ⏳；「社交信号仍为 0 则降权社群结论」——本期社交信号确为 0，且 deep dives 来源集中度进一步升到 77.8%，该判断成立，评估为 ✅。

## 本期预测

**1. 一个月内（至 2027-01-09）会出现第一个以「skill 版本化或 skill registry」为核心的产品或规范。** 依据：Claude Code 与 AWS 同时把 skill 做成可调用单元（11-26），但没有版本语义；一旦企业采用铺开，依赖冲突会立刻显形。可验证：是否出现 skill 版本锁定、registry 或回滚机制的公开方案。

**2. 两个月内（至 2027-02-09）「agent 行为日志可审计性」会成为至少一家主流平台的功能项。** 依据：审批已产品化（11-28），但执行证据仍缺位；这在合规场景是硬缺口。反证条件：若两个月内仍无任何平台提及日志可采信性，则预测失效。

**3. 一个季度内（至 2027-03-09）会出现第一起「因 skill 上游变更导致 agent 行为漂移」的公开事故。** 依据：skill 已成为分发单元，而版本管理完全缺位，依赖链深度已足够。可验证：是否出现因外部 skill 更新导致 agent 异常的事故报告。

**4. 若下期社交信号仍为 0 且 backlog-ai 占比维持 70% 以上，所有「行业共识」类结论应整体降权。** 依据：本期 77.8% 的单一来源占比已经影响判断可靠性，样本偏斜是结构性问题而非偶发。

---

- 日报：130 条 | 社交：0 条 | Deep Dive：54 篇
