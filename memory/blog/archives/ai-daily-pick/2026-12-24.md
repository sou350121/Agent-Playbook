# 🤖 AI 每日精选 | 2026-12-24

🔥 头条
- 智谱开源 GLM-5.4 权重：754B Loop Transformer，商用审查门槛降到 10 亿美元线
  11-23 发布、12-23 补齐权重（HF/ModelScope，vLLM/SGLang 原生支持）；对外提供 API 或微调服务且连续 12 个月营收超 10 亿美元须过智谱安全审查（上代 100 亿美元）。
  https://huggingface.co/zai-org/GLM-5.4

- Kimi K3.2 Flash：月之暗面首个 Flash 模型，1M 上下文 + 原生视频输入，$0.30/$1.20
  官方定位为 K3.1 Pro 的 parallel subagent，APEX-Agents 76.2 / AutomationBench-AA 76.0，缓存输入低至 $0.006/M；HN 927 分。
  https://www.kimi.ai/blog/kimi-k3-2-flash

⚡ 精选动态
- 【📊趋势】OpenAI Voyager：GPT-Ada 只看文字规格，从零写出 64 位乱序 RISC-V CPU 核
  给定书面规格后自选微架构并写 RTL，要求面积极限下超越乱序参考核。
  https://openai.com/index/voyager

- 【💬观点】Tell HN: OpenAI 也在削模型能力，连 Daybreak 白名单都拦（HN 367 分）
  6.1-Sol 连 XOR「加密」都拒解，二进制里一出现 crypto 就停手——护栏误伤已是跨供应商问题。
  https://news.ycombinator.com/item?id=51027707

- 【🔧工具】Show HN: Inferrax — Rust + Metal 4.1 引擎，23 GiB 内存跑 95B MoE
  Apple Silicon 本地推理栈再次补课，95B MoE 落进 32GB 内存的 Mac。
  https://github.com/erfanzar/inferrex

- 【💬观点】HN 热议：Claude 5.6 取消保证 JSON 输出，失败也计费（566 分 / 185 评论）
  structured outputs 不再保证合法 JSON，失败的调用照样收钱。
  https://news.ycombinator.com/item?id=51022703

🌟 GitHub Pick
- NVIDIA/NOCA  ⭐11.2k total · Python · Apache-2.0
  v0.0.2 新增 Qwen/DeepSeek/Kimi/GLM/Nemotron 模型兼容层：schema 适配 + 非法参数恢复 + 截图坐标映射。
  https://github.com/NVIDIA/NOCA

- PycKamil/skyfall  ⭐1.9k total · Swift（12-19 新建，v0.3.1 12-24）
  macOS 本地优先 computer-use agent，Gemma + Apple Core AI 读屏，每步动作前确认。
  https://github.com/PycKamil/skyfall

- kalil0321/reverse-api-engineer  ⭐8.6k · Python · MIT
  把任意网站逆向成 typed API client，已被 Claude Code / Codex / Cursor 接入。
  https://github.com/kalil0321/reverse-api-engineer

- earendil-works/pi ⭐129k · TypeScript · v1.11.0（12-21）
  models.json 新增 classifier / image 模型类型，把「决策模型」做成协议一等公民。
  https://github.com/earendil-works/pi/releases/tag/v1.11.0

---
