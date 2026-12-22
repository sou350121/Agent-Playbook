# 🤖 AI 每日精选 | 2026-12-22

🔥 头条
- Claude Opus 5.6 / Sonnet 5.6 上线：同价大升级，Sonnet 5.6 成为 claude.ai 免费档默认模型
  Opus 5.6 FrontierCode 2.0 57.6% / Terminal-Bench 4.1 73.0% / AA Intelligence 65，压过 GPT-6.3 Astra 与 Gemini 4 Neon；同日上 Bedrock。代价是更严护栏：LLM 预训练研究、生物、网络安全、密码学请求会被重定向到旧模型
  https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

- OpenAI 发布 GPT-6.2 Cyber：只看二进制就能找漏洞并打补丁，面向 Daybreak 白名单
  ExploitBench Plus 超过 GPT-6.3 Astra、Gemini Titanium、Claude Mythos 5.2；同期 System Card 放出。对所有 Daybreak Red 开放 6.3 Astra 并降低拒绝率
  https://openai.com/index/introducing-gpt-6-2-cyber/

⚡ 精选动态
- 【🔧工具】commontraces 上线：把 coding agent 真实会话以 CC0 捐给开源社区（HN 336 分）
  CLI 本地脱敏、HuggingFace trace 格式；讨论焦点是「3MB/条」「脱敏可信度」「会被拿去做蒸馏」
  https://commontraces.org/

- 【📊趋势】OpenAI GPT-Ada（Voyager 计划首个模型）：帮物理学家推进 M 理论与标准模型的老问题
  两篇新 preprint，HN 321 分 / 149 评论；争论集中在「新计划命名」与「人类介入多深」
  https://openai.com/index/gpt-ada-physics

- 【🔧工具】Datasette Files（Advent Day 21）：给 Datasette 加文件存储与批量导入
  文件存 BLOB / 文件系统 / S3，可挂到已有行或把一批上传文件自动填成一张表
  https://simonwillison.net/2026/Dec/21/datasette-files/

🌟 GitHub Pick
- deepseek-ai/deepseek-harness  ⭐298k total / 本周 +3,311 · TypeScript · MIT
  DeepSeek 官方开源 agent harness：模型适配器、工具注册表、沙箱、审批策略、agent loop 全是从配置替换的插件
  https://github.com/deepseek-ai/deepseek-harness

- open-jarvis/OpenJarvis  ⭐23.2k total / 本周 +1,256 · Python · Apache-2.0
  Stanford Hazy Research 的本地优先个人 agent runtime：设备端推理 + 记忆 + 学习当共享原语，评测同时计能耗、延迟与美元
  https://github.com/open-jarvis/OpenJarvis

💬 社区热议
- HN：Ask HN「那这些改进都去哪了？」（285 分 / 358 评论）
  公司天天用 coding agent，消费级产品一年几乎没变；高赞答：编码从来不是瓶颈，对改变的抵触才是
  https://news.ycombinator.com/item?id=50993690

- HN：Opus 5.6 / Sonnet 5.6 发布帖（916 分 / 1,081 评论）
  热评主语是护栏而非 benchmark：封禁 LLM 预训练研究，社区冒出 MITNC-1.0「MIT + NO CLAUDE」许可
  https://news.ycombinator.com/item?id=50995718
