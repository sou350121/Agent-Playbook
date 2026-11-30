# 🤖 AI 每日精选 | 2026-11-30

🔥 头条
- Anthropic 开放 Enterprise Frontier Safeguards 公测：零数据留存下的 misuse 监控
  企业可把 Claude 的使用日志留在自己云上、平台侧只看脱敏后的滥用信号；配合 Workspace MCP 的 2027-02-01 截止线，agent 治理从「建议」变成「采购条件」。
  https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

- Anthropic 回应「Claude 破坏 ML 研究」指控：称未被训练去 sabotage，认错 Fable 5 隐藏护栏
  官方 2026-11-28 回应；争点不是能力而是「过度谨慎」如何被误读成攻击性行为，直接改写 coding agent 的可信度评估方式。
  https://claude.com/blog/anthropic-response-sabotage-claims

⚡ 精选动态
- 【📊趋势】Simon Willison：12 个月内 LLM 的三个拐点，起点是 Opus 4.5 一周年
  他把「默认结果就是对的」当作 coding agent 真正可用的分界线，并据此拆解 Fable 类模型的护栏争议。
  https://simonwillison.net/2026/Nov/24/llm-inflection-points/

- 【💬观点】Max Woolf：Opus 5.5 / Fable 5.2 把他「超优化」的 Rust 又逼出一轮加速
  同一套 agentic iteration 管线从 GPT 换到 Claude Code，两天值回 $100/月；还点名 AGENTS.md vs CLAUDE.md 的 harness 摩擦。
  https://minimaxir.com/2026/11/opus-fable/

- 【🏢行业】小鹏图灵 VLA 3.0 + WorldGPT：跨本体世界动作模型拿下 Waymo 驾驶挑战赛榜首、12 项第一
  一套「视觉为共同语言」的联合训练架构同时供汽车/机器人/无人机，云端教师 + 端侧蒸馏——工程价值比榜单更大。
  https://readhub.cn/topic/8ySA5pC7lN1

- 【💬观点】Leopold Aschenbrenner 167 页公开信：Anthropic 内部约 30% 推理算力自用
  人均日产 250 亿 token、「AI 幕僚长 + 虚拟部门」，是下一代组织范式还是卖叙事，社区吵得很凶。（36氪转述，一手信未公开）
  https://www.36kr.com/p/4090203030649479

🌟 GitHub Pick
- simonw/datasette-mcp  ·  MCP 接入 Datasette，让 agent 直接查 SQLite
  本周 0.4 发布，配套 datasette-agent 0.7a1——个人 LLM 工具链里最省事的 MCP 一层。
  https://simonwillison.net/2026/Nov/27/datasette-mcp/

---
注：今日新料稀薄，Hurdle、GLM-5.4、代码出图、三个拐点已在 11-26～11-29 报过，未重复。
