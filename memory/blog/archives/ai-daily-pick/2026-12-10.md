# 🤖 AI 每日精选 | 2026-12-10

🔥 头条（1-2 条）
- AWS Bedrock AgentCore Payments 上线：agent 可代付，但模型拿不到支付凭据
  一条 API 打通 Stripe/PayPal/Amazon Pay，配套托管式买家审批、签名授权（signed mandate）、可观测性与幂等重试
  https://aws.amazon.com/blogs/machine-learning/enable-safe-agentic-payments-through-your-agent-with-agentcore-payments/

- Pickle 靠「替人办事」拿下韩国 App Store 双榜第一
  6 人团队，AI 在云端开浏览器逛 Naver/Coupang、用韩语直接打电话办退款找失物；付费/不可逆操作强制弹窗确认，11 月新增下载 54.83 万超 Gemini
  https://www.baijing.cn/article/57659

⚡ 精选动态（3-5 条）
- 【🆕新发布】GPT-6.3 Astra / Sol 6.3 灰测流出：代号 gpt-saffron、gpt-marigold 出现在 AMP CLI 构建中
  部分 GPT-6.2 线上流量已被静默路由到新模型；实测 Astra 比 Opus 5.6 快约 1/3，同一 Blender 任务 API 成本 $4.2 vs $9.8（非官方口径，未见正式公告）
  https://eu.36kr.com/en/p/4104257358448133

- 【🏢行业】OpenAI 首份推理能耗与耗水报告：同时核算数据中心耗水与发电耗水
  基于 2026 年 7 月真实请求，附完整技术报告 PDF；对做 agent 成本模型的人来说，这是目前颗粒度最细的一手数据
  https://openai.com/index/how-much-water-and-electricity-does-ai-use

- 【💰政策】OpenAI × Moonshot 上线对话中途干预：固定于暴力倾向的对话可被中断
  新增 in-chat 警告、强制结束会话，跨会话持续出现时暂停账号 24 小时；讨论暴力新闻本身不触发
  https://openai.com/index/violence-interventions-in-chatgpt

- 【🔧工具】Claude 用不到 5 小时从 NASA TESS 公开数据挖出矮行星候选体
  模型自己写搜索程序、设计去噪算法、跨库串起十余年轨迹，天体直径约 700-900km；MIT 团队用传统普查流程几乎同时独立发现
  https://readhub.cn/topic/8yimGosvl7o

💬 社区热议（0-2 条）
- agent 代付到底该信赖模型还是信赖基础设施（HN / AWS 博客评论区）
  争论点：把支付凭据隔离在模型之外 + 强制 signed mandate，是「更安全的 agent」还是把责任推给了 PSP
  https://aws.amazon.com/blogs/machine-learning/enable-safe-agentic-payments-through-your-agent-with-agentcore-payments/
