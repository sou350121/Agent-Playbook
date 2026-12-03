🤖 AI 每日精选 | 2026-12-03

🔥 头条（2 条）
- AWS × Anthropic：Claude Managed Agents for Amazon Bedrock 公测 + Claude 首次 on-prem（AWS AI Factories）
  re:Invent 两个动作：agent 跑在客户自己的 AWS 账号里（AgentCore Runtime 沙箱、S3 挂载、AgentCore Gateway 拿凭证），Claude Opus/Sonnet/Haiku 进自建机房
  https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

- OpenAI Economic Research：企业用户对前沿推理模型的请求量 7 个月内涨 3.5x
  同期总请求只涨 1.4x——能力越强的模型被用得越狠，工程/IT 岗是用量大头，这决定了 agent 架构该不该默认走高推理档
  https://openai.com/index/the-demand-for-frontier-intelligence

⚡ 精选动态

- 【🆕新发布】GPT-6.2 Cyber 正式登场
  被外媒定位为安全能力导向的 GPT-6.2 变体，宣称提供新一代网络安全能力；国内媒体多转述，建议以 OpenAI 官方发布页为准
  https://www.digit.in/news/general/openai-announces-gpt-62-cyber-ai-model-claims-it-offers-unprecedented-cybersecurity-capabilities.html

- 【🏢行业】OpenAI × Salesforce 扩大合作：销售/营销/营收流程进 ChatGPT 与 dots
  通过更新后的 plugin 把 CRM 工作流搬进对话，dots 同时向更多 ChatGPT 用户开放——插件正在变成企业系统的 agent 接入层
  https://openai.com/index/expanding-our-salesforce-partnership

- 【🧪实验】BAIR：FrontierCS 2「删掉论文，打败作者」
  把论文核心贡献删掉，让 agent 在约 5 小时内重做研究，Claude Opus 5.5 通过 58%——agent 能力评测第一次逼近真实 R&D 任务
  http://bair.berkeley.edu/blog/2026/12/02/fcs2/

- 【🔧工具】Weaviate：嵌入模型原地迁移，用 z-score fusion 取代 RRF
  换 embedding 模型时双模型并行查询、z-score 校准后合并，避免 RRF 在分数分布不一致时掉 37% 召回
  https://weaviate.io/blog/migrating-embeddings-in-place

- 【🔧工具】Vercel MCP 现在可直接跑 AI Gateway 模型
  免自备 API key，用 MCP 登录即可调用生成/图像/决策/抽取四个工具，agent 单会话里完成生成+自评
  https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models

🌟 GitHub Pick

- cursor/plugins  ⭐21.1k · TypeScript · Trending
  Cursor 官方插件规范与首批官方插件（orchestrate 并行 cloud agent、thermos 核弹级 PR 审计、cli-for-agent CLI 设计约定）
  https://github.com/cursor/plugins

- HKUDS/CLI-Anything  ⭐70.0k · Python · Trending
  「让所有软件都 Agent-Native」：把任意 CLI 包装成 agent 工具链，配 CLI-Hub 目录
  https://github.com/HKUDS/CLI-Anything

---
