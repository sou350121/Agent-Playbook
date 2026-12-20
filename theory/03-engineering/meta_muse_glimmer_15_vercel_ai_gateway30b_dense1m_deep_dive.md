---
auto_generated: true
generated_at: "2026-12-20T05:45:36Z"
source_url: "https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway"
signal_type: "blog_post"
---
# Meta Muse Glimmer 1.5：30B Dense 開源模型的百萬上下文換檔 (Muse Glimmer 1.5: 1M Context, Native Video, Always-Reasoning Agentic Model)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-20
>
> **项目/工具**: Meta Muse Glimmer 1.5（Vercel AI Gateway 上線）
> **链接**: https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway
> **核心定位**: Meta 新一代 30B dense 開放權重模型，把上下文從 131K 擴到 1M、把視頻變成原生輸入，並以「更短推理鏈、更少工具調用」直接對準多步 agentic 任務。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：一個 30B dense 的開放權重模型，主打長上下文（1M）+ 原生視頻 + agentic 工具調用，走「小而全」路線而非「大而強」。
- **現在值得用嗎**：值得——前提是你的瓶頸是上下文長度、長鏈工具調用成本，或需要視頻輸入，而不是極限推理上限。
- **適合場景**：長倉庫/長文檔 agentic coding、需要視頻理解的 agent、想用 BYOK 走統一 API 的團隊。
- **不適合場景**：需要超大模型才有的推理天花板、對零數據保留（ZDR）有硬合規要求的企業。
- **與 Muse Glimmer 1.0 核心差異**：上下文 131K → 1M（約 7.6 倍）、新增原生視頻輸入、推理鏈更短、工具調用更少、且「always reasons（永遠推理）」。

## 是什么 / 解决什么问题

Muse Glimmer 1.5 是 Meta 在 Vercel AI Gateway 上架的新版本，模型 ID 為 `meta/muse-glimmer-1.5`。按 Vercel changelog 的說法，它是一個 **30B dense 開放權重模型**，在 **coding 和 multi-step agentic 任務上比 1.0 有提升**，同時帶來兩個關鍵變化：**推理鏈更短（shorter reasoning traces）**與**更少工具調用（fewer tool calls）**。

真正的質變在於上下文與輸入模態：上下文窗口從 **131K 擴展到 1M tokens（1,048,576）**，並且**視頻成為與文本、圖片並列的原生輸入**。這對 agentic 場景意味著什麼？長上下文讓 agent 可以在一次會話裡塞進整個 repo、長文檔或多輪工具結果而不必頻繁截斷；原生視頻則把「看一段操作錄屏/演示」變成 model 的原生能力，而不是靠抽幀拼圖的描述技巧。

在 reasoning 層面，它支援 tool calling、structured outputs、prompt caching，並且 **always reasons**——即默認就是推理模式。Vercel 頁面還列出它支援 provider-agnostic 的 `reasoning` 檔位（none / minimal / low / medium / high / xhigh，AI SDK 7+），以及「推理 token 通常計入 output 計費」。這點對成本模型很關鍵：always reasoning 意味著你很難再靠關閉思考省錢。

## 技术架构拆解

### 核心设计决策

- **Dense 而非 MoE**：30B dense 意味著每次前向都要激活全部參數，權重更「滿」，但也避免了 MoE 路由帶來的實現與部署複雜度。對於想在本地/邊緣或單供應商上穩定跑的團隊，dense 是更可預測的選擇。
- **上下文拉杆優先**：131K → 1M 是一次跨度很大的擴容，直接服務於「長任務不截斷」的 agentic 用途，而非刷單點 benchmark。
- **動態效率優化**：官方強調「shorter reasoning traces + fewer tool calls」，本質是在同樣的 agent 任務裡降低 token 消耗與工具調用次數——這是 agentic 成本結構裡最痛的兩塊。
- **Always reasoning**：模型默認就開推理，配合 6 檔 reasoning effort，把「要不要想」的選擇權交給調用方而不是模型自動關閉。
- **多模態原生**：文本 + 圖片 + PDF + 視頻四類輸入，視頻是本次新增的原生模態。

### 与 Muse Glimmer 1.0 / 同門模型的關鍵差異

| 維度 | Muse Glimmer 1.0（前版） | Muse Glimmer 1.5（本版） |
|------|------------------------|------------------------|
| 上下文窗口 | 131K tokens | 1M tokens（1,048,576） |
| 視頻輸入 | 不支持 | 原生輸入（與文本/圖片並列） |
| 推理鏈長度 | 較長 | 更短（official：shorter reasoning traces） |
| 工具調用次數 | 較多 | 更少（official：fewer tool calls） |
| 推理模式 | — | always reasons + 6 檔 reasoning effort |
| 計費（Vercel） | — | $0.30/M input、$1.20/M output、$0.04/M cached |

> 註：表格中 1.0 的細項以本次 changelog 的描述為準（「improves on Muse Glimmer 1.0 at coding and multi-step agentic tasks」）；1.0 的 reasoning 細節本次未直接引用，標記為待確認。

### 架构/信息流图

```
                 ┌────────────────────────────────────────┐
  Text ─────────▶│                                        │
  Image ────────▶│   Muse Glimmer 1.5 (30B dense)         │──▶ 文字輸出
  PDF ──────────▶│   130K→1M context | always reasons     │
  Video ────────▶│   tool calling + structured outputs    │
                 └────────────────────────────────────────┘
                          │                     ▲
                          ▼                     │
                    Tool Calls ────────▶ 結果回填 context
                          │
                 ┌────────┴─────────┐
                 │  Provider 路由    │   DeepInfra 等
                 │  (failover/成本)  │   無平台加價、BYOK
                 └──────────────────┘
```

供應商側：Vercel 頁面顯示截至抓取時，Muse Glimmer 1.5 在 Gateway 上由 **DeepInfra** 提供，實測顯示 1M context、約 **0.8s TTFT**、**197 tps**、發佈日 **12/18/2026**，來源地美國，**未提供 ZDR（Zero Data Retention）**、**No Training** 標記也未見打勾。這些數字是 Gateway 的即時觀測值，會隨時間漂移，引用時請注明日期。

## 实用评估

### 什么场景值得用

- **長上下文 agentic coding**：1M 上下文讓「整庫分析 + 多步改代碼」的任務不容易被截斷，配合更短推理鏈與更少工具調用，長任務的 token 成本結構更友好。
- **視頻原生理解的 agent**：需要看操作錄屏、演示視頻做判斷的場景，原生視頻輸入免去了抽幀拼接的工程技巧。
- **走統一 API 的多模型團隊**：想用 `ai-gateway setup` 在 Claude Code / Codex / Cursor 等 agent 裡換模型，借 Gateway 的 failover、routing rules、budgets 做成本治理。
- **需要速度的場景**：Gateway 側觀測到約 197 tps 的吞吐與 0.8s TTFT（DeepInfra，12/20 觀測），屬於響應偏快的檔位。

### 什么场景不值得用

- **對推理天花板有硬要求**：30B dense 規模決定了它不是超大模型推理能力的替代品，極限推理任務請先用你的 eval 集對比。
- **強合規 / ZDR 要求**：抓取時 DeepInfra 側**未提供 ZDR**，對數據保留有硬性要求的企業場景需確認 provider。
- **對成本極度敏感的批量任務**：always reasoning 意味著無法簡單關掉推理省 token，推理 token 還計入 output 計費。
- **依賴穩定可預測計費的場景**：這些價格是 Vercel Gateway 的即時列價（input $0.30/M、output $1.20/M、cached $0.04/M），供應商變更可能影響。

### 迁移成本

- **从 Muse Glimmer 1.0 迁移**：模型名改為 `meta/muse-glimmer-1.5` 即可；主要工作是**重新驗證**——1M 上下文與視頻輸入可能讓你的 prompt 策略需要針對長上下文重調，always reasoning 也可能改變延遲/成本曲線。
- **从其他模型迁移**：通過 AI SDK 的 `generateText` / `streamText` 或兼容 OpenAI Chat Completions / Responses / Anthropic Messages 的 base URL 接入；工作量主要在複測工具調用與結構化輸出（Zod schema）在 1.5 上的表現。

## 对你的意义

對 Ken 的 AI App + Agent 工程線，這個版本的價值不在「又一個模型排行」，而在於它是**「長上下文 + 原生視頻 + 少工具調用」這三件事打包到一個 30B dense 開放權重模型**上的信號。如果你的 agent 瓶頸是長任務被截斷、或多步工具調用的 token 黑洞，值得立刻用你自己的 eval 集做 A/B；如果你的瓶頸是推理上限或強合規，則先觀望。

建議：**觀望 + 定向試用**。先用已有 eval 集在 coding / multi-step agentic 兩個場景對比 1.0，確認「更短推理鏈、更少工具調用」在你的任務上真的省了 token 而不是犧牲了正確率，再決定要不要切換默認模型。

## 关键代码/配置片段

按 Vercel changelog，模型名為 `meta/muse-glimmer-1.5`；在 Claude Code、Codex、Cursor 等 agent 裡使用，需安裝最新 Vercel CLI 並執行 setup：

```
npx vercel@latest ai-gateway setup
```

然後在 agent 裡選擇 `meta/muse-glimmer-1.5`。changelog 亦指出可透過 AI SDK 的 `generateText` / `streamText`，或切換 base URL 使用 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages API 調用；API key 設為 `AI_GATEWAY_API_KEY`。

> TODO: changelog 的「always reasons」與 reasoning effort 具體對應的 provider 參數映射，需以 AI Gateway reasoning guide 補完實例代碼。

---
[← Back to Deep Dives](./README.md)
