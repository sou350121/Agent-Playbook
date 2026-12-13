# 🤖 AI 每日精選 | 2026-12-13


🔥 頭條

- GPT‑6.3 Astra 正式發布：首個能直接理解影片與聲音的旗艦模型
  Terminal-Bench 4.1 得分 67.3%、每任務 $4.40（同分 Claude Fable 5.2 要 $49.98）；API 標準/快速模式提速 25%，Plus/Pro/Business 額度直接 ×3
  https://openai.com/index/introducing-gpt-6-3-astra

- Claude Managed Agents for Amazon Bedrock 進入 preview
  AWS 接管 agent loop、沙箱與 session state，你的代碼只發消息、讀進度，可中途打斷；工具仍跑在自己可控環境
  https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/

⚡ 精選動態

- 【🆕新發布】DeepSeek Harness 0.3.0-rc.1：插件市場支援 Git 倉庫，IM 插件直連 QQ/Telegram/飛書
  新增代碼審閱頁、MCP 與 CLI 連接器管理（Linear/Notion/騰訊文檔/企微/釘釘）、可從 Codex 與 Claude Code 一鍵導入 MCP 伺服器；Agent/Session 接口有破壞性調整
  https://m.ithome.com/html/1041036.htm

- 【💬觀點】Simon Willison：真正的變化是 Responses API 的 persistent reasoning
  可傳 `reasoning={"experimental":{"persistent":{"deadline":"24h"}}}` 給模型 24 小時跨工具調用朝一個目標推進；影片理解走 video_read_call 工具，客戶端自行返回 2fps 幀與音頻
  https://simonwillison.net/2026/Dec/11/gpt-63-astra/

- 【🔧工具】datasette-graphql 3.2a0：GraphQL 查詢交給 agent 拼
  插件與 Datasette Agent 聯動後，agent 獲得組合與試跑 GraphQL 查詢的工具鏈，等於給 SQLite 數據庫一個能自測的查詢編寫員
  https://github.com/simonw/datasette-graphql/releases/tag/3.2a0

- 【📊趨勢】OpenAI 基準表把「每任務成本」和得分並列
  同一張表裡 Astra 在 Harvey 法律多步任務拿 17.5%（Fable 5.2 只有 7.2%）、Terminal-Bench-Science 78.9%，比「誰分高」更值得看的是成本曲線
  https://openai.com/index/introducing-gpt-6-3-astra

💬 社區熱議

- GPT‑6.3 Astra 發布討論（HN）
  爭點在 Artificial Analysis 仍把 Fable 5.2 Max 評高一分，但要多燒約 230k output token/任務才換來這一分
  https://news.ycombinator.com/item?id=50857431

---

⚠️ 今日待查證未收錄：36kr 報導「Anthropic 緊急叫停 Model 7」頁面被風控攔截，無法取得正文與一手公告，暫不列入。
