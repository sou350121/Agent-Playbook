# 🤖 AI 每日精选 | 2026-12-18

🔥 头条
- Perplexity 开源 Hydra 1 Flash：321B MoE 多 agent 研究模型，MIT 许可
  同策略 4 个 peer 经共享消息板异步协作，K=1→4 均值奖励 65.5%→80.6%、建模时延反而 97→69.3 分钟，零样本泛化到 K=8/16；基座 GLM-5.3-Flash，官方 harness 已放出
  https://huggingface.co/perplexity-ai/hydra-1-flash
- NVIDIA 开源 Nemotron 3.5 Decision + Switchyard：coding agent 模型交接点
  把「何时从贵模型切到便宜模型」训成小判定模型；Terminal-Bench 2.1 上 actor API 花费降 44.2%、解决率持平，DeepSWE 1.1 上 72.9% 请求交给便宜模型只占 15.4% 花费
  https://huggingface.co/blog/nvidia/nemotron-decide-handoff

⚡ 精选动态
- 【🆕新发布】Gemini Titanium：网络安全专用前沿模型，Chrome 140 个未知漏洞
  Chromium 多进程 C++ 代码库上验证漏洞数是同类 5×，97% 场景补丁质量更好；但被 Fairwind Beacon 层卡死，不向公众开放
  https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- 【🔧工具】Vercel Agent Plugins 1.1：hooks.json 便携钩子跨客户端通用
  PostToolUse 等执行点可跑命令并回传上下文，file.modify 等 portable tool profiles 抹平各家入参差异；Codex、Copilot、Antigravity、Grok Build、Kiro 五家同时支持
  https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents
- 【🔧工具】vLLM 给 Molmo 3 补上分割与无文本指向
  自定义 grounding head 进推理引擎，视觉指向与生成同引擎跑，多模态 agent 少一次网络跳转
  https://huggingface.co/blog/allenai/molmo3-vllm
- 【🏢行业】火山引擎 Agent-Native Cloud：AgentKit 覆盖构建/运行/治理
  云厂商第一次把 agent 当第一类负载，veStack 3.0 做混合算力调度
  https://readhub.cn/topic/8ywfRGPPfGk
- 【🏢行业】Anthropic Enterprise Frontier Safeguards 进 beta
  基于 Claude 的第三方产品可为客户提供零数据留存（ZDR），带自动化滥用监测，Bedrock / Google Cloud 已覆盖
  https://claude.com/changelog/enterprise-frontier-safeguards-for-platforms-beta
- 【📊趋势】OpenAI Skydive 上线两天就被逆向：freefall 两天 25.8k star
  12-15 推送 macOS Pro（computer use 提速 10×+），12-16 社区就出开源对标（Python，语音+屏幕，支持任意模型后端）
  https://github.com/walidboulanouar/freefall

🌟 GitHub Pick
- xzx34/PaperDraw ⭐617/1d · Python
  给 Claude Code/Codex 用的论文图表绘制 harness
  https://github.com/xzx34/PaperDraw
- DanielOu1208/stardive ⭐240/1d · Swift
  手机上跑的语音 iPhone 操控 agent
  https://github.com/DanielOu1208/stardive

💬 社区热议
- GitHub 日榜被 agent 控制面霸榜：t3code（104k star）、mattpocock/skills（350.8k star）
  注意力从「模型」转到「控制面 + 技能资产」，agent 控制与调度类仓库占掉前 20 多个位置
  https://github.com/mattpocock/skills
