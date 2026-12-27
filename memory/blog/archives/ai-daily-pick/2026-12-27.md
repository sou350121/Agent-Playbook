# 🤖 AI 每日精选 | 2026-12-27

🔥 头条

- 腾讯 Hy4.1 Flash 开放权重：220B 总参 / 12B 激活，1M 上下文
  含 64B Engram、自带 0.85B DFly2.1 投机解码 drafter，原生支持 computer use 与前端开发；已发 vLLM / SGLang 部署脚本与 INT4 / GGUF 权重
  https://github.com/Tencent-Hunyuan/Hy4.1-flash

- t3os：给 agent 用的 headless 操作系统，Theo 称 agent 侧机器错误降约 70%
  基于 Ubuntu 26.04 Server 定制：每会话独立虚拟屏幕与鼠标键盘、免密 sudo、崩溃自重启、XFS 硬链接省磁盘；alpha 0.0.7，1333 星
  https://github.com/pingdotgg/t3os

⚡ 精选动态

- 【📊趋势】Surge AI：Ergo 在 DeepSWE 赢 Opus 5.5，自家 sudo L7 行为基准却排 26/27
  74.2% vs 71.3% 的领先在 13 项基准里全被 Opus 反超，问题是单榜领先能不能泛化
  https://surgehq.ai/blog/amazon-ergo-coding-benchmarks

- 【📊趋势】HN 735 分：笔记本级开源模型落后前沿约 11 个月
  Epoch AI 量化开放权重与前沿模型的 ECI 差距，滞后约稳定在 11 个月
  https://epoch.ai/data-insights/laptop-open-models-eci-gap

- 【🧪实验】Superintelligence 1：72.9M 参数宣称 SOTA 推理，HN 216 分吵「benchmaxxing」
  20B tokens 训练、训练数据公开，但对照的是 GPT-3 175B / LaMaDA 137B 这类老基线
  https://github.com/CyberTofue/Superintelligence-1

- 【🔧工具】Google Stitch Skills 上 Product Hunt：把 Stitch 的 UI 能力接进 coding agent
  走 Agent Skills 而非再包一层 MCP server，可对比两种工具注册方式的 token 成本
  https://www.producthunt.com/products/stitch-by-google

- 【🏢行业】Anthropic 争议蔓延到国内：声湃、蚂蚁 inclusionAI、原点星辉接连限制 Claude
  起因是 12-18 限制外部用下一代 Opus 做预训练研究；声湃按 User-Agent 封 ClaudeBot，inclusionAI 改用 MITNC-1.0「NO CLAUDE」许可
  https://m.ithome.com/html/1047928.htm

- 【💬观点】Anthropic 的 Sholto Douglas 承认 Opus 5.6「对规则和护栏太偏执」
  起因是学者投诉 Opus 5.6 静默删掉蛋白质序列；他建议定期清理模型自定的规则
  https://simonwillison.net/2026/Dec/26/sholto-douglas/

🌟 GitHub Pick

- pingdotgg/t3os  ⭐1,333 / Trending  · Python
  为 agent 无人值守运行准备的 headless OS，作者实测把机器侧报错压掉约七成
  https://github.com/pingdotgg/t3os

- CyberTofue/Superintelligence-1  ⭐221  · Python
  72.9M 参数推理模型 v1.1.0，Apache-2.0，训练数据公开
  https://github.com/CyberTofue/Superintelligence-1

💬 社区热议

- HN 463 分：Anthropic 员工确认 Opus 5.6 对护栏过度偏执
  模型把随口提到的约束固化成硬规则，内部生产力被拖累——是不是「过度对齐」的新形态
  https://simonwillison.net/2026/Dec/26/sholto-douglas/
