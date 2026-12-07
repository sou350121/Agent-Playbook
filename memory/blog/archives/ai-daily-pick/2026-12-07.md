# 🤖 AI 每日精选 | 2026-12-07

🔥 头条（2 条）

- Qwen4-35B-A3B 开源：Apache-2.0、原生多模态、1M 上下文、35B 总参/3B 激活
  混合专家 + 小激活量让它能落在单机甚至消费级硬件上跑，官方 HF 博客同步发了「Cutting-edge intelligence on-device」——开源模型的可部署性这条线被拉到了百万上下文这一档
  https://huggingface.co/blog/qwen4

- DeepMind 开源 formal-papers：用 Gemini 4 把 2.8 万篇论文形式化成 Lean
  AI 做数学形式化第一次从「demo 数量级」跨到「语料库数量级」，直接可当 agent 的验证基准语料用
  https://readhub.cn/topic/8ydKXqyoAve

⚡ 精选动态（5 条）

- 【🆕新发布】StepFun Step 5 上架 Together 无服务器推理：1M 上下文、$1/$0.1/$2.7、单请求最多 894k token
  一个请求塞进约 89 万 token，cache 价低到 $0.1/M——长上下文 agent 的成本模型终于可以按「整仓库灌进去」来算账
  https://www.together.ai/blog/step-5-api

- 【🔧工具】Simon Willison 的 Datasette Agent：直接在 SQLite 上跑数据分析 agent
  只读数据库 + 自然语言问答 + 可复用 panel，一行命令起服务；这就是「不做 RAG、直接让模型写 SQL」路线的参考实现
  https://simonwillison.net/2026/Dec/5/datasette-agent/

- 【🔧工具】Cloudflare agents 0.35.0：AiSdkHarness 被 ThinkHarness 取代，引入 Code Mode 与 OTel tracing
  把 agent 的执行循环从「Vercel AI SDK 胶水」收进自己的 harness，Code Mode 让 agent 直接写代码调工具而不是疯狂 tool call
  https://github.com/cloudflare/agents/releases/tag/agents%400.35.0

- 【🆕新发布】Spring AI Agent 0.8.0：Java/Kotlin 类型安全的 agent 图编排 + 检查点恢复 + A2A
  企业后端栈终于有了「LangGraph 等价物」，检查点恢复和 A2A 协议开箱即用，将并入 Spring AI 3.0
  https://spring.io/blog/2026/12/03/spring-ai-agent-announcement

- 【📊趋势】Gemini 4 Neon 两周内在 T3 Code 的调用占比从 1% 涨到 15%
  一个非头部模型靠价格/延迟在真实编码 agent 里抢下两位数份额——编码场景的模型切换成本比想象中低得多
  https://readhub.cn/topic/8ycXwuKz1Ni

🌟 GitHub Pick（1 个）

- cloudflare/agents · TypeScript · Cloudflare 官方 agent 运行时，0.35.0 刚换了执行 harness
  把 durable execution、Code Mode、OTel 三件事塞进一个 Worker 原生包，适合部署在边缘的常驻 agent
  https://github.com/cloudflare/agents

💬 社区热议（1 条）

- Anthropic 早期核心工程师离职，公开称公司 AI 安全红线在后退
  争论点：前沿实验室的安全承诺到底是产品话术还是可审计的工程约束？
  https://readhub.cn/topic/8ydeYAdx8L3
