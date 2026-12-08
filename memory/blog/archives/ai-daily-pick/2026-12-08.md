# 🤖 AI 每日精选 | 2026-12-08

🔥 头条（1-2 条）
- 监管急刹车：OpenAI / Anthropic 暂停前沿模型密码学研究
  NSA 拟要求密码学相关研究持安全许可、重大发现先审后发；两家已联合声明 RSA-2048 仍安全（未持一手声明原文，谨慎看待）
  https://www.36kr.com/p/4101424672802050

- Cohere Transcribe 2 + Nano 开源（Apache 2.0，2B / 450M）
  7 项英文集 WER 4.39%，登顶 HF Open ASR 榜首位开源模型；Nano 933MB 跑赢 ElevenLabs Scribe v3
  https://cohere.com/blog/transcribe-2

⚡ 精选动态（3-5 条）
- 【🆕新发布】MiniMax 开源 MFlashKV：加速器内核直读 NVMe SSD 上的 KV Cache
  稀疏注意力做 KV 冷热分层 + PD 分离解码侧动态加载，压低单请求 HBM 占用，拉高并发 Agentic 对话吞吐
  https://github.com/MiniMax-AI/MFlashKV

- 【🔧工具】simonw/cohere-transcribe-ui：手机遥控 Claude Opus 5.5 搭出的实时转写 Web App
  「实时」并非模型原生能力，而是检测语音停顿后对 ≤20s 音频片段反复重解，值得作为流式 ASR 工程范本
  https://github.com/simonw/cohere-transcribe-ui

- 【📊趋势】腾讯混元 HyMath：开源模型能否成为数学家的可靠研究助手
  HN 971 分；开源模型 + 形式化验证（Lean）做长期研究任务的路线，正被当作 agent 可靠性的压力测试场
  https://hy.tencent.ai/research/hymath?langVersion=en

- 【💬观点】OpenAI 研究员 Vie McCoy 辞职信：「p(doom) → p(zoo)」
  X 210 万浏览；争论点是对齐成功也可能把人变成被养护的标本，直接影响 agent 产品的「人机决策权」设计
  https://www.36kr.com/p/4101481348891912

- 【💬观点】Ask HN：AI「技能」是不是伪命题？（HN 热议）
  核心争论：个体 prompt 技巧差异远小于流程编排与验证成本，工具化/可评测流程比「会用 AI」更值钱
  https://news.ycombinator.com/item?id=50800417

🌟 GitHub Pick（1-2 个）
- BaaRai/ARTEX  ⭐34.2k · Go
  自托管、模型无关的自主渗透测试 agent，带可复现证据链（Autumn-27/ARTEX 社区续作）
  https://github.com/BaaRai/ARTEX

- pierridotite/mobile-agent-testers  ⭐3.9k · Python
  用 GitHub 免费 runner 并行跑 20 台 iOS 模拟器/Android 模拟器上的 Claude Code 测试 agent，专抓 App 级 broken flow
  https://github.com/pierridotite/mobile-agent-testers

💬 社区热议（0-2 条）
- HashiCorp 发布密钥泄露，Terraform / Vault 下个版本签名权外流（HN 高热）
  CI/CD 信任边界问题：恶意分支能跑 GitHub Actions 即可窃密，agent 自动提 PR 的仓库尤其危险
  https://readhub.cn/topic/8yfJFyTCm4s

- 本地模型够用了吗？（HN 488 评论）
  「local models are good enough now」对 agent 常驻任务的成本/隐私取舍，是今年最实际的一次路线投票
  https://www.potluria.com/blog/local-models-are-good-enough-now
