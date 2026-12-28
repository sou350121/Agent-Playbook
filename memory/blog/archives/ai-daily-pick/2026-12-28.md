# 🤖 AI 每日精选 | 2026-12-28

🔥 头条

- Google DeepMind：给 Gemini 加上「密码分析」专用护栏
  明确表态「用 Gemini 削弱广泛使用的密码学」属禁用用途，Carbon / Neon 已上线护栏并同步改 Prohibited Use Policy
  https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/

- Kimi K3.2 Flash：Moonshot 首个 Flash 模型，1M 上下文 + 原生视频输入
  输入 $0.30 / 输出 $1.20 per M token，缓存输入 $0.006（-98%），官方定位「K3.1 Pro 编排 + Flash 子代理并行」
  https://www.kimi.ai/blog/kimi-k3-2-flash

⚡ 精选动态

- 【🆕新发布】DeepMind 给 AI Agent 装「实时安全监督员」
  动手前检查真实动作而非只查 prompt：比纯 AI 监控少 4 倍攻击成功，Gray Swan 第三方评测降近 3 倍
  https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/

- 【🔧工具】Vercel AI Gateway 上线 Auto Routing：缓存感知的模型路由
  vercel/decision 分四档难度选模型，session affinity 保住热 prompt cache，缓存热时不降级
  https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway

- 【🔧工具】Kimi K3.2 Flash 上架 AI Gateway，比 K3.1 Pro 便宜 85%+
  模型名 moonshotai/kimi-k3.2-flash，面向文档处理、抽取、分类、浏览器使用
  https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-ai-gateway

- 【🔧工具】Vercel 开源 vgpu：为 agent 设计的 WebGPU 库
  agent 自己渲染 → 读像素断言 → 自修；Linux 上 CPU 渲染器让无 GPU 沙箱也能跑
  https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents

- 【🔧工具】MCP Observability 现在显示响应体积
  MCP 工具把几十 KB 文本灌进上下文，是账单与上下文溢出的隐形元凶，现在 trace 里能直接看到
  https://vercel.com/changelog/mcp-observability-now-shows-response-sizes

- 【💬观点】Armin Ronacher 年终回顾：「人类已不再在环内」
  瓶颈从人审代码转到环境验证速度（几分钟一次 vs 期望毫秒级），并预判编程语言将不为人类设计
  https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/

🌟 GitHub Pick

- yetone/alma  ⭐6.9k · Go · 12-24 创建
  AI agent harness + herdr 的 GUI 客户端，跨五端，标出「哪个 agent 在等你」
  https://github.com/yetone/alma

- pingdotgg/t3os  ⭐1.6k · Python · v0.0.8 alpha（12-27）
  专给 agent 用的无头 OS：修掉权限报错、无法截图、并行线程互踩
  https://github.com/pingdotgg/t3os

- thom-heinrich/piratecontextprotocol  ⭐1.2k · Python · MIT
  PCP：用普通 HTTPS 链接让 agent 操作你的应用，不要 plugin / SDK / 厂商批准
  https://github.com/thom-heinrich/piratecontextprotocol

💬 社区热议

- HN：有没有完全由人类写的软件？（58 分）
  一查 GitHub 就有 AGENTS.md 或 LLM commit——争论点是代码来源不可追溯时怎么审
  https://news.ycombinator.com/item?id=51073954

- HN：Anthropic 工程师主张 Claude 应有「有条件的致命授权」（59 分）
  当模型被授予真实生死决策权，护栏的「条件」如何可验证
  https://news.ycombinator.com/item?id=51079241
