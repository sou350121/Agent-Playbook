🤖 AI 每日精选 | 2026-11-29

🔥 头条（1-2 条）
- Karpo 开源 karpo-browser：System 1 决策小模型 + System 2 通用大脑，浏览器 Agent 成本压到 8%
  每步只让通用模型做规划/阅读，点击滚动交给逐选项决策模型；自研 Karpo Decision 27B 权重与 KBB 评测集一并开源（Apache-2.0，Node ≥22.18，带 MCP server + Claude Code 插件）
  https://github.com/machinepulse-ai/karpo-browser

- Vercel Workflow v5.8：投机执行让 step 间开销从 997ms 降到 7ms
  5 轮 agent loop 总开销 9.7s → 0.9s；纯写操作（如发邮件）可设 maxRetries=0 退出投机，需 World spec v9
  https://vercel.com/changelog/workflows-speculative-execution

⚡ 精选动态（3-5 条）
- 【🆕新发布|📊趋势】DeepSeek 或将推出付费模式 / 新增对话资费查询
  Token 消耗与价格直接可见，API 与 Chat 侧的用量成本开始被摆上台面
  https://readhub.cn/topic/8yPFdwssUOD

- 【🏢行业】OpenAI 推出隐私推理，GPT-6.2 修正额度错误
  隐私推理 + 额度口径修复，开发者对账与合规链路要跟着调整（二手报道，具体条款以官方 changelog 为准）
  https://www.36kr.com/p/4088907395070594

- 【💬观点】Simon Willison：代码驱动的 AI 插图比专用图像模型更实用
  让模型写 SVG/HTML 出图，比扩散模型更可控、可复现、可版本化
  https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/

- 【🔧工具】mvanhorn/last30days-skill：跨 Reddit/X/YouTube/HN/Polymarket 一键研究近 30 天
  一个 agent skill 直接产出带来源的综述（total ⭐76.9k）
  https://github.com/mvanhorn/last30days-skill

🌟 GitHub Pick（1-2 个）
- machinepulse-ai/karpo-browser  ⭐193 total / Trending  ·  TypeScript
  AI agent 的浏览器：快脑管页面动作、慢脑管规划，MCP 可直接挂进 Claude Code
  https://github.com/machinepulse-ai/karpo-browser

- google-labs-code/stitch-skills  ⭐293 stars today / ⭐13.9k total  ·  TypeScript
  基于 Stitch MCP server 的 Agent Skills 库，遵循 Agent Skills 开放标准，可跨 coding agent 复用
  https://github.com/google-labs-code/stitch-skills
