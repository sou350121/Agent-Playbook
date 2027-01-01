# 🤖 AI 每日精选 | 2027-01-01

🔥 头条
- 【🆕新发布】Grok 5 Beta 开放：grok-5-beta，576k 上下文、四段推理档位、beta 半价
  SpaceXSI 12-31 发布：1.8T 参数 looped transformer、10T tokens 训练、22 万张 GB300 11 天跑完；AA 智能指数 60 追平 Gemini 4 Neon，API 仅限企业团队，function calling / web search / code execution 全带
  https://docs.grok.com/developers/grok-5-beta
- 【🆕新发布】River-1-Base：2.66T 开源权重，52.8B 激活（50× 稀疏），~$7.5M 训完
  xAI 前联创 Babuschkin 的 River，4 人 60 天在 2304 张 GB300 上跑完；每层 1536 专家只激活 16 个 + Engram 条件记忆，57.3% MFU，15.42T tokens —— 开源 MoE 稀疏度新上限
  https://river.ai/river-1-base

⚡ 精选动态
- 【🏢行业】Codex Desktop #71902：关掉 analytics 与训练后仍上传原始 Git diff
  12-30 复现，26.1218.102019 版每轮最多 1MiB 明文外发未提交改动与未跟踪文件（含 API key 形状字符串）；HN 1279 分 / 456 评
  https://github.com/openai/codex/issues/71902
- 【💬观点】Brendan Gregg：性能工程第三时代是 prompts / skills / agents
  他在生产用的 optimization prompt 先枚举「收益 + 预期加速比 + 取舍」表格，再按编号执行、自动起 canary 与 PR —— 员工一周修几十个性能 bug
  https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html
- 【🧪实验】HKUDS/Game-Anything：把任何学习内容变成可玩的网页游戏
  港大 MIT 许可，⭐10.2k，npx 一条命令；知识点 → 游戏关卡，同时把游戏当 RL 环境（rl-environment / game-generation）
  https://github.com/HKUDS/Game-Anything

🌟 GitHub Pick
- pithings/unkernel  ⭐8,102 · TypeScript · GPL-2.0
  真 Linux 7.x 内核编译成 WebAssembly，秒级启动到 shell；syscall/调度/ext4 是编译不是模拟，unkernel-rs 可做服务端微 VM 沙箱
  https://github.com/pithings/unkernel

💬 社区热议
- HN：River-1-Base 503 分 / 120 评，社区盯住的是「开源权重 + $7.5M 训完」的成本透明
  开放权重许可证只要求下游模型名带 River，非 GPL
  https://news.ycombinator.com/item?id=51136885

---
*今日无第二梯队新增；36Kr 多条（Claude 木马指控 / Grok 蒸馏）仅二手且原文有墙，未收录*
