# 🤖 AI 每日精选 | 2026-12-17

🔥 头条

- DeepSeek V4.1 Flash 1214 上线：agent 长任务能力大跳，价格不变
  官方 changelog 12-14：API 仍用 deepseek-flash 取最新版；Terminal-Bench 4.1 39.2→61.1、Terminal-Bench Science 0.1 11.3→46.5、OSWorld V2.1 74.9→83.3，NVIDIA 与昇腾 950DT 联合训练
  https://api-docs.deepseek.com/updates/

- FTC 与 Google 和解：Google 付 10 亿美元，学校可选退出 AI mode（HN 553 分 / 222 评论）
  12-16 路透：2026 年 AI 监管最大一笔罚款，焦点是 Gemini 在课堂的默认开启
  https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/

⚡ 精选动态

- 【🆕新发布】DeepSeek V4.1 Flash 1214 上 Workers AI：552B MoE 多模态，激活 8B/16B，1M 上下文
  Cloudflare changelog 12-14：agentic 负载低延迟；SWE-sweep 4.9→13.1；12-28 起 1017 别名自动切到 1214
  https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/

- 【📊趋势】Requesty 编码基准：1214 以 $0.13/任务并列第 4（87.6%，129 道 Go 后端题），前 3 名贵 7.7–30 倍
  比 1017 多解 22 题、xhard +37 分；同样修完问题，1214 中位 22 轮 vs 1017 26 轮
  https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark

- 【🔧工具】Weaviate 1.41：Namespace 共享集群隔离 + API key 过期 + Decision model 重排
  一个集群服务多租户，省掉一租户一集群；bounded rescoring 降量化向量检索成本
  https://weaviate.io/blog/weaviate-1-41-release

- 【🔧工具】Fly.io Sprites 2.0 + datasette-agent-sandbox-sprites：给 agent 加沙箱代码执行
  Simon Willison 实测：agent 用临时 Sprite 跑 Python 导入/清洗数据，是 SQL 表达不了时的通用出口
  https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/

- 【🔧工具】pydantic-ai 2.82.0：DurableEngineSuite 公开，第三方持久化引擎可跑一致性套件
  另加 DynamicCapability(per_run_step=True)、run 级 user_id 归因、BackgroundTools 在 run span 下追踪
  https://github.com/pydantic/pydantic-ai/releases/tag/v2.82.0

🌟 GitHub Pick

- saadkamal/opensky  ⭐2,893 total · JavaScript（12-14 创建）
  Skydive 开源替代（macOS/Windows/Linux），语音/文字控桌面，可接 ChatGPT、Gemini Live 或 Ollama+Whisper 离线
  https://github.com/saadkamal/opensky

- walidboulanouar/freefall  ⭐18,310 total · Python（12-15 创建）
  Skydive 首个开源替代，语音 + 屏幕控制；与 opensky 两天内双双上榜，桌面 agent 在开源侧快速铺开
  https://github.com/walidboulanouar/freefall

💬 社区热议

- I don't want your goddamn Claude output（HN 363 分 / 130 评论）
  争点：同事用 Claude 生成大段文字让你「确认一下」，是协作还是把验证成本甩给你
  https://news.ycombinator.com/item?id=50927814

- Own Your Phone（HN 619 分 / 204 评论）
  争点：银行/政务 App 拒收非出厂系统手机，应否立法保护安装任意系统的权利
  https://www.ownyourphone.org/
