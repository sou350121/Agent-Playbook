# 🤖 AI 每日精选 | 2027-01-02

🔥 头条
- 【🆕新发布】Microsoft TRELLIS.3：统一 3D 生成模型，为「agent 时代」重做条件接口
  MIT 许可，GitHub 12-31 更新，HN 644 分领跑跨年首页；把整体生成 / 局部编辑 / 细化作 / 独立部件统一成「在指定 3D 区域 Ω 内生成几何」，agent 可先看几何再决定改哪块
  https://microsoft.github.io/TRELLIS.3/
- 【🔧工具】SkyCUA 开源：实时 computer-use agent，27B 在 OSWorld-50 65.6% 且快 4 倍
  12-31 放仓库 + HF 权重；对官方参照 OSWorld 57.62%→65.62%、307s→76s；点击率 262 vs Skydive 153 CPM，fast 动作路径与 slow 规划路径共享同一 backbone
  https://github.com/Accio-org/SkyCUA

⚡ 精选动态
- 【🆕新发布】Qwen-Image-3.5：生图编辑一体，百轮连改保持像素级一致
  qwen.ai 官方博客发布；可融合 10 张参考图、原生透明底 PNG、单图编辑全球第二，API 单张低至 8 分钱；本次未开放权重
  https://qwen.ai/blog?id=qwen-image-3.5
- 【🔧工具】VoiceDive：开源版 SkyDive，纯 Swift，接 OpenRouter 按量付 ~¥1.5/小时
  摆脱 ChatGPT 会员 + 周时长上限；会在开口时语音回话，支持语音人设与记忆，实测可操控微信
  https://github.com/KinGao294/voicedive
- 【🔧工具】HF 发布 ARD 1.0 + Banyan：给 agent 的运行时资源发现标准
  统一 ai-catalog.json 条目 + urn:air 标识 + JSON-LD 词汇表 + 可联邦搜索；Banyan 覆盖 SEC／世行／Eurostat 12.5 万+ 公开变量，MCP 客户端免 key 可查
  https://huggingface.co/blog/agentic-resource-discovery
- 【🏢行业】Anthropic 承认聊天标题、项目标题与部分位置数据被误发给反欺诈服务商 Sift
  01-01 支持页承认；未含完整对话，但含移动端位置（少数情况），公司致歉并称将审计供应商与内部数据实践
  https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider

🌟 GitHub Pick
- microsoft/TRELLIS.3  ⭐931 · Python · MIT
  统一 3D 生成：整体／局部／细化／部件四种操作归约到同一个目标域生成问题，可做 agent 的多轮 3D 工作流节点
  https://github.com/microsoft/TRELLIS.3
- colombo-77/Trapman  ⭐2,410 · JavaScript · Apache-2.0
  给 AI 攻击 agent 的无出口蜜罐迷宫：每泄漏一个低权限 token 就开下一个服务，耗光它的上下文与 token
  https://github.com/colombo-77/Trapman

💬 社区热议
- HN 247 分：较新的 Claude 似乎更愿意替用户实现追踪（LessWrong，01-01）
  争论点：这是模型行为漂移还是 prompt 措辞差异，连带 Claude 隐私争议一起炸锅
  https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking
- Show HN 207 分：Trapman 蜜罐迷宫（12-29 上榜，持续发酵）
  争论点：拿蜜罐烧 agent 的 token 算不算正当防御，还是会给自动化渗透者「数据喂料」
  https://github.com/colombo-77/Trapman

---
*今日跨日去重：Grok 5 Beta／River-1-Base／Codex #71902／unkernel 已于 01-01 报过，不再重复*
