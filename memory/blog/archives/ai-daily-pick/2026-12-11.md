# 🤖 AI 每日精选 | 2026-12-11

🔥 头条
- 【🏢行业】Google Gemini Agent 全面开放：Claude Opus/Sonnet 5.5 今日可插，OpenAI 模型下周进场
  一个工作 agent 跑通 Workspace/Slack/CLI/MCP 多端，并首次把 Anthropic 与 OpenAI 模型做成企业 agent 的可选底座——企业 agent 从"选平台"变成"选模型"。
  https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent

- 【🆕新发布】Gemini Transcribe Live 1 / Transcribe 1：流式 WER 2.6%、实体识别榜第一
  首个按新命名规则发布的 Gemini Audio 模型，面向实时语音 agent 和 8kHz 电话音质，支持 1000 条自定义词表。
  https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/

⚡ 精选动态
- 【🆕新发布】Gemini agent 的 "minis"：团队版 mini 有自己的 Workspace 账号、邮箱和日历
  agent 从"工具"变成"同事"——独立身份意味着权限、审计和成本都要按员工来治理，统一控制台在 gemini.admin.google.com。
  https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent

- 【🔧工具】AWS：WebRTC + IVS + Nova 2.5 Sonic 搭无头 Go 服务做语音 agent
  浏览器音频直连 IVS stage 的参考架构，绕开传统 SIP/PSTN 链路，适合做低延迟客服与内部语音助手。
  https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs/

- 【📊趋势】Databox 用 Bedrock AgentCore Memory 给 AI 分析师做跨会话长期记忆
  小团队自建记忆 vs 托管记忆的成本取舍实录，说明了"记忆"正在成为 agent 平台的标准件而非自研模块。
  https://aws.amazon.com/blogs/machine-learning/how-databox-built-personalization-into-genie-with-amazon-bedrock-agentcore-memory/

- 【🆕新发布】OpenAI 发布 openai/mcpfs：用普通 Unix 工具访问 MCP 的 Rust 实现
  Apache-2.0，把 MCP 服务器挂成文件系统，agent 用 ls/cat/grep 就能读到远端工具与资源，省掉一轮工具调用协议开销。
  https://github.com/openai/mcpfs

🌟 GitHub Pick
- stablyai/orca  ⭐172,695 · TypeScript
  用你已有的 Claude Code / Codex 订阅跑 agent 舰队：每个任务独立 git worktree、可并行、Slack/Linear 触发返回已测 PR。
  https://github.com/stablyai/orca

- hindsightai/hindsight  ⭐69,650 · Python · MIT
  会学习的 agent 记忆层：retain / recall / reflect + 心智模型，宣称 LongMemEval 第一（Virginia Tech 与 WaPo 复现）。
  https://github.com/hindsightai/hindsight

💬 社区热议
- DeepSeek 传以 2500 亿美元估值赴上海 IPO（HN 324 分 / 191 评论）
  争论点：估值是算力堆出来的预期，还是开源模型商业化终于跑通。
  https://news.ycombinator.com/item?id=50842707
