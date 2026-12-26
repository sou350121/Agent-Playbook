# 🤖 AI 每日精选 | 2026-12-26

🔥 头条
- Fermion Research 发布 Neutrino-2：26.4B 循环推理模型压到 4.8 GB，九项基准拿回 98.8% 准确率
  11× 压缩后无风扇 16GB MacBook Air 上 >100 tok/s、单 H100 2,073 tok/s；Fermion-KV 让 131K 上下文只吃 6.3GB 内存。12-23 发布，HN 745 分。
  https://www.fermionresearch.com/research/neutrino-2/

- Kimi K3.2 Flash：Kimi 家族首个 Flash，1M 上下文、比 K3.1 Pro 便宜 85%+
  Vercel AI Gateway 12-25 上架 moonshotai/kimi-k3.2-flash，主打浏览器操作、文档提取、分类、实时助手这类多步串行任务；已适配昇腾 950DT 与平头哥真武 890。
  https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-ai-gateway

⚡ 精选动态
- 【🔧工具】yetone/alma：一个 GUI 管住 Claude Code / Codex / pi 所有 agent，手机也能回话
  12-24 发布即 4,844 stars，Go + Mygo 原生桌面（macOS/Windows/Linux）+ iPhone/Android，带 skills、MCP、内置浏览器、本地记忆，MIT。
  https://github.com/yetone/alma

- 【🔧工具】taehnkim/webxtract：99KB 纯 JS 抽取模型，826 篇文章中位 4.24ms 出正文
  零运行时依赖，Node 与浏览器包 <100KB gzip，直接吃 raw HTML 出 metadata + text + Markdown，v0.0.7 于 12-24 发布。
  https://github.com/taehnkim/webxtract

- 【🔧工具】erfanzar/inferrax：纯 Rust + Metal 4.1 推理引擎，95B-A7B MoE 在 23GiB 内存里跑
  不依赖 Python/MLX/llama.cpp，DFlash2 投机解码下 Qwen4-35B-A3B 最高 321 tok/s；可直接 launch claude/codex/opencode/harness。12-22 发布，798 stars。
  https://github.com/erfanzar/inferrax

- 【💬观点】Ask HN 244 分：隐私政策 §10 说不用于训练、§2 又说用于训练——opt-out 的 Claude 轨迹进不进 RL 环境？
  164 条评论追问条款对撞，讨论随后转向订阅制亏损补贴与 API 定价的真实成本结构。
  https://news.ycombinator.com/item?id=51050528

- 【🔧工具】Vercel Labs 开源 vgpu：给 agent 用的 WebGPU 库，无 GPU 沙箱里渲染 shader 并自检像素
  让 coding agent 自己看渲染结果修 shader——视觉产出第一次能被自动验收，用程序化断言替代人工眼检。
  https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents

- 【🏢行业】开源 AI 支持者开始组织起来应对华盛顿（HN 1,892 分）
  12-23 报道，开源 AI 阵营开始形成政策组织与游说力量；同日 HN 上的开源模型入门指南 gist 也拿到 1,382 分。
  https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing

---
