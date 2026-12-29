# 🤖 AI 每日精选 | 2026-12-29

🔥 头条（1-2 条）
- Claude Desktop 被逆向出隐藏「设备检查」模块 umber-finch，Anthropic 承认测试后静默移除
  HN「Time to DeClaude」破千分，Anthropic 员工在 X 认领测试、官方零公告——本地客户端合规审计一次集体觉醒
  https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md

- FastAPI 0.169.0 正式内置 MCP：app.mcp() 一行把 FastAPI 路由变成 FastMCP 工具
  12-27 合并 PR #17036，Streamable HTTP 挂 /mcp，鉴权直接复用 Depends——Python 后端接 Agent 的门槛再降一档
  https://github.com/fastapi/fastapi/releases/tag/0.169.0

⚡ 精选动态（3-5 条）
- 【🆕新发布】Amazon Bedrock Managed Agents for OpenAI（预览）：AWS 托管 Codex harness，会话状态留在 Bedrock
  12-28 发布，IAM role session + MCP 工具 + 客户侧执行环境，不用自己写 agent loop 的运维
  https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/

- 【🔧工具】WEX 生产级 MCP Gateway 复盘：6,500 人 + 大量 agent 共用一个身份感知网关
  Okta 身份透传到每次工具调用、拒绝共享服务账号——企业 MCP 权限治理的可抄模板
  https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/

- 【💬观点】DeepSeek 研究员刘胜与年终长文：反对 Anthropic 式闭源垄断，谈「大睡理论」与 RSI
  HN 240 分（12-28）；他负责 V4.1 主注意力 kernel，把中美 AI 竞争比作镜像冷战的安全困境
  https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer

- 【🏢行业】Ansible Galaxy 官方 registry 遭零日攻击下线：12-07 起下载的 collection 需校验完整性
  12-26 发现、12-28 Red Hat 承认；攻击者被指或使用 AI 工具，AI 加速供应链攻击的样本
  https://lava.security/blog/ansible-galaxy-compromise

- 【🏢行业】Bitget Wallet 否认被入侵：4 个冒充其 AI Agent 工具的恶意包被 PyPI 隔离
  恶意包窃私钥并篡改转账地址——「AI Agent 工具」名号成了投毒新壳
  https://readhub.cn/topic/8zEgjPrMMye

- 【🏢行业】前 OpenAI / Anthropic 研究人员宣誓证词：指为赶发布压低安全标准（两家均否认）
  12-29 多州检察长诉讼材料，未认定指控，但对 agent 安全评审流程是警示
  https://www.gelonghui.com/live/2832522

- 【🏢行业】Mistral AI 披露 breach，要求 Vibe Sandbox 用户轮换凭据（HN 141 分，12-28）
  HN 讨论集中在 vibe 类沙箱默认凭据边界；官方通告未公开，报道细节有限
  https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/

🌟 GitHub Pick
- Ray-lea/Argus ⭐41.8k（周增 1.1 万）· Rust · AGPL-3.0
  Rust + GPUI 的 Windows 任务管理器，v0.10.0 12-28 发布；内置 MCP 只读查询（进程/性能/历史/服务）默认关闭
  https://github.com/Ray-lea/Argus/releases/tag/v0.10.0

- Leonxlnx/cinetic ⭐15.2k · TypeScript · MIT
  v3.1.0 12-26 发布：给 coding agent 的动效设计 Skills，写脚本→动画→配乐→自检导出，交付成片+可改代码
  https://github.com/Leonxlnx/cinetic

- Thysrael/Horizon ⭐22.6k · Python · MIT
  12-28 GitHub 周榜第 5：自建多源新闻雷达，评分去重后生成中英文日报——和照見同一赛道
  https://github.com/Thysrael/Horizon

💬 社区热议
- HN「Time to DeClaude」（1,000+ 分）与「Check if Claude's trojan ran on your device」（568 分）
  争论点：Anthropic 在付费用户客户端里埋远程解锁的设备检查，算反滥用还是越界暗桩
  https://news.ycombinator.com/item?id=51093837

- HN「The Mind of a DeepSeek Engineer」（240 分）
  争论点：闭源 AGI 垄断风险、RSI 与「人类留在环内就是瓶颈」
  https://news.ycombinator.com/item?id=51093131

---
so_what 摘要：Claude 客户端事件 → 审自己客户端的出站与远程开关；FastAPI MCP → `uv add "fastapi[standard,mcp]"` 复用 Depends；BMA → 会话状态托管、tools 自己做；WEX → 别用共享 service account。
