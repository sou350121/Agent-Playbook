# 🤖 AI 每日精选 | 2026-12-06

🔥 头条

- OpenAI 与 Anthropic 联合声明：在测试未发布模型时，各自发现互联网底层公钥密码学的数学缺陷
  双方强调缺陷一直存在、非即时公共威胁、不影响 NIST 后量子标准，并支持 CISA 加速迁移到抗量子算法；这是两家第一次联合发网络安全警报
  https://openai.com/index/joint-statement-recent-advances-cryptography/

- Anthropic 首次公开预训练 Loss 曲线，Jared Kaplan 反驳「用 loss 给前沿 AI 限速」——Claude 今年模型多数单次训练算力竟低于 1e26 FLOPs
  首度坐实外界长期高估前沿模型训练算力；Kaplan 论证只盯 loss 会把行业推向疯狂堆 RL 的路径，主张改用 ECI/AECI 这类综合能力指数
  https://www.36kr.com/p/4098562168521729

⚡ 精选动态

- 【💬观点】SIMON WILLISON 引自 OpenAI/Anthropic 原文的关键一段
  声明特别声明「与 Anthropic 近期格点密码学论文无关」，暗示外界别把两件事拼成 AI 破解密码学的故事
  https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/

- 【📊趋势】BAIR：LLM 只在「可验证进度」的领域做到超人——数学、理论 CS 被攻破，实证 ML 仍无突破
  Berkeley 团队和「Fantastic ML Discoveries」agent benchmark（专家逐条核验）一起给出这条结论，AI for research 的评价标准正在从 paper count 转向可验证发现
  https://bair.berkeley.edu/blog/2026/12/05/fantasticml/

- 【💬观点】开发 25 年的硬核黑客 George Hotz 自认编程能力不如 AI，并点名 DeepSeek 梁文锋
  190 天前还断言「智能体不会写代码」，现在公开转向；高信念资深工程师倒戈是 coding agent 已经被默认接受的信号
  https://m.ithome.com/html/1037528.htm

- 【📊趋势】OpenAI 科学家 Dan Roberts 辟谣 P=BQP「证明」
  传言称 OpenAI 已向美国情报界披露密码学突破，本人 12/5 直接否认——和上面联合声明一起看，AI 参与密码学的噪音已经大于事实
  https://readhub.cn/topic/8ybKCMhmd8e

- 【🏢行业】OpenAI 与马斯克 96 天内从「断供」到 xAI 侧上架最强 GPT
  一年前还在打官司的两方重新供货，说明模型分发渠道比创始人恩怨更值钱
  https://www.36kr.com/p/4098562313454597

🌟 GitHub Pick

- Niko1221/Strata ⭐51,921（+787）· C++
  本地推理引擎，6GiB 显存可跑，Intel/AMD/NVIDIA/Apple 全硬件，并暴露 OpenAI 兼容 API 可直接接 Claude Code、Codex CLI
  https://github.com/Niko1221/Strata

- thesysdev/openui ⭐18,130（+969）· TypeScript
  生成式 UI 的开放标准规范（spec，非又一个 SDK）——如果 agent 要输出动态界面，这是目前最像「HTML 之于浏览器」的候选
  https://github.com/thesysdev/openui

- Jakeschincariol/instagram-agent-skill ⭐12,217（+185）· Python · MIT
  13 个 Instagram 运营 Claude skill，hook 评分器用 74 条真实 hook 验证，草稿在 Claude 内完成、发布强制人工确认
  https://github.com/Jakeschincariol/instagram-agent-skill

💬 社区热议

- GitHub Trending 今日清一色 Agent Skill 类仓库（mattpocock/skills 34 万星、awesome-design-md、ui-ux-pro-max-skill 同时上榜）
  争论点：skill 数量爆炸后，选型成本已超过自己写 prompt 的成本——「skill 市场」是不是新的 npm 依赖地狱
  https://github.com/mattpocock/skills
