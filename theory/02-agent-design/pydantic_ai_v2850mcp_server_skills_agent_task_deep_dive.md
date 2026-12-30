---
auto_generated: true
generated_at: "2026-12-30T05:45:52Z"
source_url: "https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0"
signal_type: "blog_post"
---
# pydantic-ai v2.85.0：MCP Skills 進入延遲能力目錄，子 Agent 中途載入也拿回任務控制權 (pydantic-ai v2.85.0: MCP Server Skills as Deferred Capabilities)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-30
>
> **项目/工具**: pydantic-ai
> **链接**: https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0
> **核心定位**: 一個 Python Agent 框架的發版——把 MCP 伺服器上的 Skills 變成「延遲載入能力」，並修好「執行中途才被載入的能力拿不到執行期狀態」這類結構性縫隙

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：pydantic-ai 的 capability（能力）系統走向「按需載入 + 可重建」的又一次補完：MCP Skills 進入目錄，延遲子 Agent 拿到任務控制，run 級狀態能撐過 compaction。
- **現在值得用嗎**：看場景。你已經在用 pydantic-ai 的 deferred capability / compaction / sub-agent 這套機制，且開發期即可升級——值得；只是想接 MCP 工具，用不到 skills，不必為此升級。
- **適合場景**：MCP 伺服器端發布 `SKILL.md` 工作流指引、長會話中需要按需載入能力、durable 執行需要上下文壓縮後重建。
- **不適合場景**：想要 MCP 認證/權限治理、只想用最簡單的 tool calling、或依賴 durable execution 又要用 server skills（官方文件明說尚未支援）。
- **與前版核心差異**：以前 capability 只在 run 開始前掛上才享有完整執行期 setup，現在「中途載入」與「一開始就在」走同一條路徑。

## 是什么 / 解决什么问题

pydantic-ai 這幾個月的主線是把 capability 變成「延遲能力（deferred capability）」：模型先在目錄裡看到一個 id + 描述，確定要用時才呼叫 `load_capability`，把它的指令與工具拉進來。這解決的是上下文預算問題——工具/技能越多，system prompt 越不能無腦塞。

v2.85.0（2026-12-28 發布）的看點是所有 Feature 幾乎都指向同一主題：**按需載入的東西，在執行期應該跟「一開始就掛上」的東西享有同樣的權力與狀態**。這包含三個彼此扣合的修補：

1. `MCP(include_skills=True)` —— MCP 伺服器上的 Skills（SEP-2640 擴充）成為延遲能力，不再是「框架自己的工具」。
2. `SubAgents(defer_loading=True)` 在 run 中途被載入後，終於能用 task control。
3. `DynamicWorkflow` / `RepoContext` 的 run 級部件改用 `CompactionSurvival(lifetime='run')`，在 compaction 後由 core 負責放回，而不是靠自己重送。

這份 release notes 體積不小（Features 35 條、Bug Fixes 197 條），但真正的架構訊息是上面這三件事；其餘大量條目是同一條主題的邊界條件修正。

## 技术架构拆解

### 核心設計決策

- **Skill 不是工具，而是延遲能力**。PR #18628 明確寫道：「each skill is a deferred capability loaded with `load_capability`, not a tool of our own」。模型看到的是 `load_capability` 目錄裡的 `<capability id>/<skill path>`，載入後把 `SKILL.md` 作為該能力的指令。
- **權威（authority）沿能力傳遞**。低於 `'operator'` 權威時，目錄條目與 `SKILL.md` 以 framed data（`InstructionDeltaPart`）送出，**不會**進 system prompt；`read_mcp_skill_file` 也要走 gate tool。這條設計有測試釘住。
- **文件必須先驗證再生效**。客戶端只讀「本次 run 的 listing 有列出」的檔案，且 size 與 SHA-256 摘要必須匹配；`SKILL.md` 的 frontmatter 必須與 listing 一致（用 PyYAML safe loader、拒絕 alias）。不匹配、格式壞掉、伺服器錯誤都以「模型讀到的文字」形式呈現（`SKILL.md` 走指令說明、其他檔案走可重試訊息），**不會讓整個 run 失敗**。
- **`"dynamic"` skills 預設拒絕**。伺服器若把檔案標成 `"dynamic"`，代表檔案在讀取時才生成，無法比對摘要。SEP-2640 允許 host 拒絕，所以預設不提供，要開發者顯式疊 `{'allow_dynamic': True}` 才開。
- **durable 重啟沿用既有機制**。載入了什麼直接從歷史重建，官方稱 `assert_restart_reproduces_every_request` 在「一次載入 + 一次檔案讀取」上通過；檔案工具的 capability id 固定為 `<id>.skill_files`，讓重啟能叫回同一個名字。

### 與前版/競品的關鍵差異

| 維度 | 之前（v2.84 及更早） | v2.85.0 |
|------|----------------------|---------|
| MCP server skills | 只能把伺服器上的工具/資源當工具載入，無 skills 概念 | `MCP(include_skills=True)`，skills 進 `load_capability` 目錄 |
| Skill 檔案讀取 | 無 | `read_mcp_skill_file`，且只在載入該 skill 後才給 |
| 延遲子 Agent 的 task control | `wrap_run` 才做執行期 setup → 中途載入的子 Agent 靜默失效 | `wrap_run` 與 `on_activate` 共用 `_set_up_run` |
| run 級部件在 compaction 後 | 能力自己在下一次請求末尾重送 | core 在 compaction 的「丟了什麼」記錄處放回，並標 `origin_run_id` |
| durable 引擎的 replay 補丁 | 只在 patch 首次被問時才補，中途載入可能走舊路徑 | `DurableTraits.deferred_replay_patches`，run 開始時就問 |

### 架構/信息流图

```
Run 開始
  ├─ MCP 伺服器 listing skills（skills/list + resources/read）
  ├─ 每個 skill → 延遲能力 id: <capability id>/<skill path>
  │     └─ 模型在 load_capability 目錄看到 id + 描述
  │
  ├─ 模型決定載入某 skill → on_activate
  │     ├─ 讀 SKILL.md → 變成能力指令
  │     │    └─ 驗證：listing 有列 + size + SHA-256 + frontmatter 一致
  │     └─ 之後才拿到 read_mcp_skill_file（只限已載入的 skill）
  │
  ├─ 中途載入的 SubAgents(defer_loading=True)
  │     └─ on_activate → _set_up_run → 擁有 task 控制權
  │
  └─ Compaction 發生
        └─ lifetime='run' 的部件由 core 放回 summary 之後（帶 origin_run_id）
```

官方文件另外給了兩個硬性前提：`include_skills` **必須有 `id`**，且**必須是非延遲的能力**（延遲能力不能再裝其他能力），且只能用 `url=` / `local=` 建出的本機 toolset（自建 toolset 或純 native MCP 會拋 `UserError`）。

## 实用评估

### 什么場景值得用

- **伺服器端負責治理「任務級指引」**：你們的 MCP 伺服器同時發布工具與 skills，想讓不同類型的任務按需注入不同指令，而不是把全部說明塞進 system prompt。理由：skills 走 existing `load_capability` 目錄，模型自己決定要不要載，零額外目錄 API。
- **長會話 + compaction 的 agent**：`lifetime='run'` 讓「描述本 run 的部件」不會因為壓縮而消失，少了「壓縮後能力要自己重送一次」的抖動。理由：#19720 用 `CompactionSurvival` 取代了兩處自訂重送邏輯。
- **durable 執行的可靠性**：`DurableTraits.deferred_replay_patches` 修掉一種隱性錯誤——引擎在「後續嘗試才首次問 patch」時會回傳舊路徑（PR #19534 點名 pgtask），導致 `RepoContext` 載不到指令檔。
- **不可信伺服器的降權**：低於 `'operator'` 權威的 skills 不但不進 system prompt，連檔案工具也要過 gate——這是可直接落地的安全邊界。

### 什么場景不值得用

- **只想用 MCP 工具**：不開 `include_skills`，這次改動幾乎與你無關。
- **要 MCP 認證/身分治理**：skills 的 `allowed-tools` 欄位被**忽略**。官方文件明寫「這些檢查只確認檔案是伺服器列出的那一份，不確認照著做是否安全」。
- **依賴 durable execution 又要用 server skills**：官方文件寫明 server skills 尚未支援 durable execution，這樣會拋 `UserError`。
- **標準化尚未定案**：需要 FastMCP 4.1.2+、MCP 協議修訂 `2026-07-28` 以上、外加 PyYAML，並安裝 `mcp-skills` 附加群組。這是協議層的早期方案（SEP-2640），跨實作相容性還不清楚。

### 遷移成本

- **升級**：`pip install "pydantic-ai-slim[mcp-skills]"`，零程式碼改動即可繼續用；要開 skills 才需要改 `MCP(..., include_skills=True)`。
- **要檢查的**：`include_skills` 不能與 `defer_loading` 同時作用在該能力上；多個伺服器都帶 skills 時，請給各自的 `tool_prefix`，否則兩個 `read_mcp_skill_file` 會撞名。
- **預期工作量**：一行程式碼開啟；加上「為每個伺服器指定 id / tool_prefix」、「確認模型端的工具審批與沙箱」這類設定工作，大約半小時到一小時。

## 对你的意义

如果你們的 agent 會同時掛多個 MCP 伺服器，這次更新真正提供的是「技能目錄」而不是「工具目錄」下的一個新維度——模型可以在需要時才把某個伺服器的 `SKILL.md` 拉進上下文。對 Horizon 這類以「按需載入」為核心的 agent 殼層，這是一個可直接複用的舊模式：**能力目錄 + 摘要驗證 + 權威降級**，三段式其實就是 MCP skills 的分發骨架。

建議：**观望**。協議（SEP-2640）還年輕，FastMCP 版本要求會卡住你的環境；但你完全可以在自己的 MCP 伺服器上先把 work-flow 指引整理成 `SKILL.md`，等相容性穩了再開 `include_skills=True`。另有一個不得不記的警告：skill 可以叫模型跑腳本或命令，開 `include_skills=True` 時，執行碼工具必須放進審批或沙箱。

## 关键代码/配置片段

```python
from pydantic_ai import Agent
from pydantic_ai.capabilities import MCP

agent = Agent(
    '{{ openai:medium }}',
    capabilities=[MCP(url='http://localhost:8000/mcp', id='docs', include_skills=True)],
)
```

如果要接受伺服器動態生成的 skills（檔案無法驗證，只在信任伺服器時開）：

```python
agent = Agent(
    '{{ openai:medium }}',
    capabilities=[MCP(url='http://localhost:8000/mcp', id='docs', include_skills={'allow_dynamic': True})],
)
```

條件：`include_skills` 需要一個 `id`，該能力必須是非延遲的，伺服器必須在 MCP 協議修訂 `2026-07-28` 以上、FastMCP 4.1.2+、並安裝 `mcp-skills` 附加群組。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-001: MCP 成为 AI Agent 工具集成事实标准 | 支持 | 框架把 MCP 伺服器的 skills 納入自己的能力目錄，MCP 不只是工具來源，而是開始承載「工作流指引」的分發。 |

---
[← Back to Deep Dives](./README.md)
