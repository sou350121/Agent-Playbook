# 🤖 AI 每日精选 | 2026-12-02

🔥 头条（2 条）
- Amazon Ergo 正式发布：1.1T 总参 / 55B 激活的开源权重 agentic 推理模型，1M 上下文
  美系开源里 DeepSWE 74.2 排第一，coding agent 单任务 14.3 分钟 / $1.41，比 Kimi K3.1 Pro 快 50%；SGLang/vLLM 首日支持，Bedrock 上 400+ tok/s
  https://www.aboutamazon.com/amazon-ergo

- DeepSeek 开源 DeepInfer：生产级推理框架，昇腾 950 与 NVIDIA SM100 双路径
  12-01 大更新补齐昇腾 950DT 融合 attention / Mega-Gate / 原生 DeepSelect，外加 batch-invariant 与确定性采样；26.9k star，Apache-2.0
  https://github.com/deepseek-ai/DeepInfer

⚡ 精选动态（4 条）
- 【🔧工具】ty 1.0 正式版：Astral 的 Python 类型检查器，OpenAI 全面采用
  18 个 CLI benchmark 中 16 个最快，1.46x 快于 Pyrefly；OpenAI 内部迁移后中位 24x 加速、峰值内存降 73%
  https://github.com/astral-sh/ty

- 【🔧工具】BasinKV：给 llama.cpp / SGLang / vLLM 做稀疏 KV 卸载
  把 full-attention head 固定在 2048 token 显存工作集，历史 KV 异步搬去 pinned RAM/NVMe，不改 kernel 也能跑 CUDA graph
  https://github.com/zellige-ai/basinkv

- 【💬观点】Claude 5 分钟 prompt cache vs GPT 30 分钟：pause 的隐性成本
  HN 316 分，实测 cache TTL 差异如何直接决定长会话 agent 的账单
  https://www.requesty.ai/blog/claude-5-minute-prompt-cache

- 【🏢行业】Anthropic 未发布模型发现后量子格密码理论破绽
  从定理假设到误差分析完整推导、四篇论文，动摇 ML-KEM/ML-DSA 的理论基础；但所需量子资源远超现实，短期不影响现有加密
  https://readhub.cn/topic/8yVJDFDGX3Z

🌟 GitHub Pick（2 个）
- deepseek-ai/DeepInfer  ⭐26.9k · Python
  DeepSeek 自家大规模生产推理框架开源版，支持 NV SM100 + 华为昇腾 950
  https://github.com/deepseek-ai/DeepInfer

- NousResearch/hermes-agent  ⭐267.5k · Python
  自进化 agent 框架，skill 从经验自动生成并在使用中迭代，兼容 agentskills.io 标准；v0.23.5 canary 12-01 发布
  https://github.com/NousResearch/hermes-agent

💬 社区热议（1 条）
- Anthropic 一年最忙的一周把客户账号停了（HN 430 分 / 321 评论）
  争论点是 API 供应商自动封禁的触发不透明，以及生产系统对单一模型的依赖风险
  https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/
