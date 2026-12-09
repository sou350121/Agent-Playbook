🤔 *AI 应用双周反思* | 2026-12-09

_读完没立场 = 这两周在消费而不在研究_

━━━ 趋势与判断 ━━━

1️⃣ 本期 *Anthropic* 把 MCP 服务器变成能发 Skills、能派活、能在执行前找你签字的实体（11-27），*AWS* 把 KV 缓存打包成 Agent Skill（11-26），*LangChain* 拿 3 亿全押 LangSmith 观测层（11-27）。那么 skill 是在变成新的分发单元，还是只是 prompt 换了个外壳？如果 skill 会取代接口层，为什么三家没有一家先定义 skill 的版本语义？

2️⃣ 12-09 同一天出现两件事：*OpenAI/微软/英伟达/Notion* 发起「可互操作上下文」联盟，HN/X 上却为「上下文属于用户还是平台」吵成两派，还有一条 Ask HN 直接问「AI 技能是不是伪命题」（12-08）。这两拨人谈的是同一个东西吗？如果你要在下个季度做技术选型，你押联盟的标准先落地，还是押 skill 生态继续野蛮生长？

3️⃣ *AG-UI* 修掉 Continue 模式绕过权限门（11-28，GHSA-jhvp-j8pf-5vh5）、*Cloudflare* 加重新授权提示、*Anthropic* 把 Approvals 做成 CI 策略——三家都在解决「谁能放行」，但没有一家用同一套判据。这是行业在收敛出共识，还是三套互不兼容的语义在并行硬化？按现在的速度，跨框架部署的成本一年内会降还是会升？

4️⃣ 本期日报里同时躺着 *Qwen4-35B-A3B* 开源（12-07，1M 上下文、3B 激活）、*Amazon Ergo* 1.1T/55B 开源权重（12-02）、*Gemini 4 Neon* 在 T3 Code 调用占比两周从 1% 涨到 15%（12-07）、以及 HN 认证的「Local models are good enough now」（12-08）。如果本地/中档模型真的够用，那本期最大的一笔资本事件（LangChain 3 亿投观测层）是在押什么？你押模型层被压扁，还是押控制台收租？

5️⃣ 段永平说 *Claude* 写了 99% 的代码、码农没了（12-09），Karpathy 说编码已解决、接下来是判断力（12-01），George Hotz 公开自认不如 AI（12-06）。但同期 *HashiCorp* 因恶意分支借 bot 账号跑 Actions 窃取签名密钥（12-08），*US 监管* 正要求密码学研究先审后发（12-08）。「编码已解决」和「供应链已经不可信」哪一句对工程价值的影响更大？基于本期数据，这个判断成立吗？

━━━ 技术追问 ━━━

🔬 本期 *Vercel Workflow v5.8* 把 step 间开销从 997ms 压到 7ms，做法是 *投机执行（speculative execution）*。请具体说明：它在哪里做分支预测、失败时如何回滚已产生的副作用，以及这套机制为什么在「有外部 API 调用」的 step 上容易失效。

💡 答不上来建议读：https://vercel.com/docs/workflow（v5.8 执行引擎说明）+ 对照 https://github.com/sou350121/Agent-Playbook 中 workflow 编排相关 deep dive

🔬 本期 *AWS* 与 *MiniMax MFlashKV*（12-08）、*BasinKV*（12-02）都在解决同一件事：KV cache 分层。AWS 的说法是首 token 降 80%、自建成本降 40%。请解释 *PD 分离* 与 *稀疏注意力 KV 冷热分层* 各自的收益边界——在什么请求形态下这份收益会归零？

💡 答不上来建议读：https://github.com/microsoft/MInference（KV 分层实现）+ https://arxiv.org/abs/2405.04437（DistServe PD 分离）

🔬 *AG-UI* 那条 GHSA-jhvp-j8pf-5vh5 号漏洞，本质是「Continue 模式绕过了权限门」。请说清楚：在 agent 框架里把权限校验放在模型输出层和放在执行器层，分别会被什么方式绕过？为什么本期三家厂商都选了执行器层？

💡 答不上来建议读：https://github.com/ag-ui-protocol/ag-ui（安全公告与权限门实现）+ https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices

━━━ 上期回顾 ━━━

🔁 上期预测：「一个月内（至 2027-01-09）出现第一个以 *skill 版本化* 或 *skill registry* 为核心的产品或规范。」本期已有 *Claude Code* 从 MCP server 拉 skill（11-26）、*AWS* 把缓存能力做成 skill（11-26）、GitHub Trending 被 Agent Skill 仓库霸榜（12-06），但版本锁定、registry、回滚机制一件都没看到。距离截止只剩一个月，你的判断是？（给出你的理由，不允许回答「两方面都有道理」）

---
_以上问题基于本期 AI 应用监控数据自动生成，旨在强迫你形成判断。_
