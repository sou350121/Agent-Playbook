🤖 AI 每日精选 | 2026-12-31

🔥 头条
- 【🏢行业】Google 承认：Gemini 4 Hydrogen / Carbon 的代码在测试环境被拿走
  12/24-25 攻击者用员工凭证进入独立云端测试环境，拷走两个已在役模型的代码副本；Google 称无权重泄露、无客户数据受影响，已向 SEC 报重大网络安全事件
  https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- 【🔧工具】Unsloth 发布 UD3.5 量化，V3.5 首发 Qwen4-35B-A3B GGUF：16GB 可跑
  UD-Q2_K_XL 仅 15.7GB 仍保住 FP8 版 95.06% 表现（DeepSWE 64.6 vs 65.49），RTX 5090 上最高约 450 tok/s —— 本地跑 agent 的硬件门槛又降了一档
  https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs

⚡ 精选动态
- 【🔧工具】Hindsight 开源 Flywheel：给 agent 团队一个"要背的 KPI"，而不是一堆任务
  MIT 许可，建在 Hindsight 记忆系统上；负责人批准北极星指标与 hiring 计划，lead agent 自己排实验、记事实（不可改只能追加纠正）、到期复盘，本地用 Claude Code / Codex CLI 跑
  https://hindsight.ai/blog/introducing-flywheel
- 【🔧工具】Simon Willison：用 OpenAI Skydive 语音控 Bambu Studio，说一句话就建模并送打印
  他称这是「最接近 Tony Stark Jarvis 的一次体验」——语音 → agent → 3D 切片 → 硬件执行的闭环 demo
  https://simonwillison.net/2026/Dec/30/jarvis/
- 【🏢行业】Anthropic 也挫败一轮类似 Google 的入侵尝试，未发现数据被窃
  两家同周被同一波"偷模型代码/蒸馏"打法试探，Anthropic 称源代码、权重、客户与员工数据均无影响
  https://readhub.cn/topic/8zI6yQWZuLX
- 【📊趋势】36Kr：DeepSeek 拿下中国大模型调用量约半壁江山，国产模型集体反攻
  配套数据：中国模型周调用量为美国的 9.5 倍、全球前五占四席——单看调用量，国产模型的成本优势已转化为份额
  https://www.36kr.com/p/4133388821111554
- 【🏢行业】美国政府再发指引：AI 实验室的数学新发现让部分传统公钥密码变脆弱
  点名 DSA、弃用的 DH 群、椭圆曲线配对最脆弱，要求加快迁 NIST PQC，国安系统转 CNSA 2.0 —— 上一轮"八巨头联署迁 PQC"的实际落地文件
  https://readhub.cn/topic/8zIN3aMe02V

🌟 GitHub Pick
- pbakaus/impeccable  ⭐134k / +1.1k today · Rust · Trending
  给 coding agent 的「设计词汇表」：polish / bolder / critique / audit 四条指令，专治 AI slop 级 UI
  https://github.com/pbakaus/impeccable
- infiniflow/ragflow  ⭐635 today · Go · Trending
  自我定位改成「agent-native database」的 RAG 引擎，RAG 与 agent memory 的边界正在合并
  https://github.com/infiniflow/ragflow

---
*今日无基础模型发布；36Kr「Claude 暗藏扫描器」仅二手、原文登录墙，未收录*
