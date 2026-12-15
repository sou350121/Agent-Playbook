---
auto_generated: true
generated_at: "2026-12-15T05:46:41Z"
source_url: "https://github.com/langchain-ai/langgraph/releases/tag/1.3.3"
signal_type: "blog_post"
---
# LangGraph 1.3.3：v3 事件流進入退役倒數，TranscriptChannel 補上併發正確性 (LangGraph 1.3.3: v3 Event Streaming Deprecated, TranscriptChannel Concurrency Fixed)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-15
>
> **项目/工具**: LangGraph (langchain-ai/langgraph)
> **链接**: https://github.com/langchain-ai/langgraph/releases/tag/1.3.3
> **核心定位**: 一個釋出說明只有 7 行的 patch 版，但實際上標誌了「v3 事件流 API 被正式棄用、1.4.0 移除」的時間錨點，同時修掉 TranscriptChannel 併發寫入衝突與 `durability="async"` 儲存失敗後繼續空跑的兩個正確性問題。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：LangGraph 1.3.3 是 v3 事件流退役前的第一個警告版，並強化 append-only transcript 存儲通道的併發語義與 async durability 的失敗處理。
- **現在值得用嗎**：分場景。如果你有程式碼呼叫 `stream_events(version="v3")` / `astream_events(version="v3")`，現在就該盤點；如果你只是普通 `stream_mode` 使用者，可順手升級。
- **適合場景**：LangGraph 1.x 生產應用的日常升級、正在使用或評估 `TranscriptChannel` 的團隊、使用 `durability="async"` 的長時任務。
- **不適合場景**：期待新功能或效能提升的人（本次以棄用警告與 bug fix 為主）；需要跨大版本遷移路徑的 v0.x 使用者（本版不覆蓋）。
- **與 1.3.2 核心差異**：`stream_events(version="v3")` 開始拋 `LangGraphDeprecatedSinceV13`；`TranscriptChannel` 的並發 conflict 由「後寫者失敗」改為「自動 fork 後繼續」；async save 失敗即終止 run；`langgraph dev` 的 inmem extra 強制升至 `langgraph-api>=0.20.1` 以移除含漏洞的 `orjson`。

## 是什麼 / 解決什麼問題

LangGraph 在 1.3.x 週期裡引入了兩個值得注意的新東西：一是 `TranscriptChannel`（把一個 thread 的訊息存成 append-only 的 transcript，checkpoint 只持有 `(transcript_id, head)` 指標）；二是 v3 版的事件流串流 API（`stream_events` / `astream_events` with `version="v3"`，回傳 `GraphRunStream` / `AsyncGraphRunStream`，帶 `.messages` 等投影）。兩個都是 beta 階段。

1.3.3 是這條線的轉折點。官方 PR #10137 直接寫明：v3 呼叫路徑現在會 warn，並將在 **LangGraph 1.4.0 移除**。這不是新模型或新能力，而是把「實驗性 API」正式推進到「棄用 → 移除」的倒數時鐘。

同時，這版把 beta 期最痛的兩個正確性問題補上：

1. **TranscriptChannel 的兩 run 衝突**（#10109）：兩個 run 從同一 checkpoint 載入同一份訊息、各自 append，會寫到相同的 seq，saver 對第二個 `put` 回 `TranscriptConflictError`，在 main 上該 run 直接失敗。這在「兩個 run 同時 resume 同一個 interrupt」的常見場景會直接爆掉。
2. **`durability="async"` 的失敗處理**（#10139）：一旦某次 checkpoint save 失敗，async 模式下 run 會一路跑到結束，後面的每一步、每次 model/tool 呼叫都是白做工，資料不會落盤，保留到 run 結束才拋錯。對長任務和工具呼叫有副作用的 agent 來說，這是「重試就重複執行 tool」的經典陷阱。

## 技術架構拆解

### 核心設計決策

- **棄用先於移除，且有明確版本錨點**：`LangGraphDeprecatedSinceV13` 類別的 `since=(1, 3)`、`expected_removal=(1, 4)`，warn 訊息的 `__str__` 會自動補上「Deprecated in LangGraph V1.3 to be removed in V1.4.」，並以 `stacklevel=2` 指到呼叫者的行號，而不是 LangGraph 內部。
- **只對公開 API 警告**：PR #10137 說明「Compiling with `transformers=` stays silent, since `create_agent` compiles every agent with transformers」——換句話說，若不做這個限制，所有用 `create_agent` 的使用者每跑一次就會被 v3 警告洗版。
- **`RemoteGraph` 只保留一條警告**：SDK 內部的 `threads.stream()` 警告（#10138）在 `RemoteGraph` 上被隱藏，避免出現「指向使用者從未呼叫過的 SDK 方法」這種噪音警告。
- **@beta 標記撤回**：v3 內部與 run stream 類別移除 `@beta`，理由是「API 現在是 deprecated 而非 experimental」——狀態語義從「可能會變」改成「確定會消失」。
- **Transcript fork 而非重試**：解決 conflict 的做法不是讓 loser 重試或報錯，而是把它的 append 移到一份從共享 transcript 的 head 分叉出來的新 transcript，對應 `add_messages` 的行為——兩個 run 都跑完、thread 的最新 checkpoint 是後寫者的、另一方的訊息仍留在歷史裡。
- **fork 對 channel 透明**：`TranscriptForks` 追蹤單一 run 的保存鏈，在 conflict 後把該 run 之後所有仍指向舊 transcript 的寫入（包含 fork 的 parent、以及在 conflict 被發現前就產生的 `durability="async"` checkpoint）改寫指向新 fork。
- **async 模式不新增等待**：`durability="async"` 修復的方式是用 done callback 記下第一個失敗的 save，在下一個 `tick` 開頭就 raise——「never waits for a save still in flight」，不引入同步等待，仍在失敗被發現前已啟動的 step 會繼續跑。`durability="sync"` 本來就會在失敗 save 終止，`"exit"` 不變。

### 與前版/競品關鍵差異

| 維度 | 1.3.2 / 舊行為 | 1.3.3 / 新行為 |
|------|------------|------------|
| `stream_events(version="v3")` | 可靜默呼叫，beta | 每次呼叫 warn `LangGraphDeprecatedSinceV13`，1.4.0 移除 |
| `compile(transformers=)` 的 v3 警告 | — | 保持靜默（`create_agent` 內部用避免洗版） |
| `RemoteGraph` v3 呼叫 | 可能出現 SDK 內部警告 | 只保留 `RemoteGraph` 層那一條警告 |
| TranscriptChannel 同 thread 兩 run | 後寫者 `TranscriptConflictError` 失敗 | 自動 fork 新 transcript，兩 run 都完成 |
| `durability="async"` save 失敗 | run 跑到底、後續工作全丟 | 下一 tick 前即 raise，後續 step 不再執行 |
| `run.messages` 投影 | 含節點寫入的 human/system/remove 訊息 | 只投影 finalized AIMessage 或 assistant `ChatMessage` |
| `langgraph dev` inmem extra | `langgraph-api>=0.5.35`、含 `langgraph-runtime-inmem` | `langgraph-api[inmem]>=0.20.1`，移除 `langgraph-runtime-inmem`、去掉 `orjson` |

### 架構 / 信息流圖

發布說明中的 7 個條目對應的架構流向：

```
[1.3.3 release]
 ├─ 事件流路徑 (deprecation)
 │    stream_events(version="v3") / astream_events(version="v3")
 │        └─► warn(LangGraphDeprecatedSinceV13, stacklevel=2)
 │              └─► 建議改走 stream()/astream(stream_mode=..., version="v2")
 │                    └─► 1.4.0 移除
 │
 ├─ TranscriptChannel (concurrency)
 │    run A ──append──► transcript T (seq 1..head) ◄──append── run B
 │                                        │
 │                         saver 對第二個 put 拋 TranscriptConflictError
 │                                        │
 │                         TranscriptForks: fork T → T' at loaded head
 │                                        │
 │                         重放同一 checkpoint id 到 T'（被拒的 put 不存任何資料）
 │                                        │
 │                         後續保存把仍指向 T 的 writes 全部改寫到 T'
 │
 ├─ durability="async" (failure)
 │    checkpoint save fut fails ─► done_callback 記錄第一個錯誤
 │                                       └─► 下一 tick 開頭 raise（不等 in-flight）
 │
 └─ langgraph dev (CLI inmem extra)
      langgraph-cli[inmem] ─► langgraph-api[inmem]>=0.20.1（核心 binary）
                                └─ 不再安裝 orjson / langgraph-runtime-inmem
```

## 實用評估

### 什麼場景值得用

- **生產環境有 v3 呼叫點**：升級到 1.3.3 後，`LangGraphDeprecatedSinceV13` 會把呼叫點的行號直接指出來，可作為一輪 grep 之外的第二層驗證。配合官方 migration guide 把 `stream_events(version="v3")` 換到 `stream()` + `stream_mode` + `version="v2"`。
- **同時 resume 多個 interrupt 的 agent**：這是 #10109 直接修的場景。兩個 run 從同一 interrupt 恢復，過去後寫的那個直接失敗；1.3.3 之後跟 `add_messages` 語義一致，兩者都完成，thread 最新 checkpoint 是後者，前者訊息留在歷史。
- **使用 `durability="async"` 的長時 agent / 有副作用工具**：避免「save 早已失敗但 run 繼續呼叫模型與工具」的浪費與重複副作用。
- **正在跑 `langgraph dev` 的本地開發者**：`langgraph-cli[inmem]` 這個 extra 改為要求 `langgraph-api[inmem]>=0.20.1`，對應 orjson 的未修補漏洞（PR #10113 引用 Trail of Bits advisory，日期 2026-12-10）。本機 dev server 的安全性與版本一致性是這次升級的實質收益。

### 什麼場景不值得用

- **沒有 v3 呼叫點，也沒有用 TranscriptChannel，且不需要 `langgraph dev`**：這次改動對你近乎零影響。升級與否取決於你想不想提早看到 warn，而非功能驅動。
- **期待效能或能力新增**：本次沒有新模型、新 stream mode、新 benchmark 數字。
- **`langgraph dev` 從 0.18 或更舊 server 升級**：PR #10113 註明 `.langgraph_api/` 中舊 server 存的 threads、runs、store 項目新 server 不讀，會 log 警告並列出檔案——升級前需對本地 dev 資料有心理準備。
- **仍在使用 v3 且不想改程式碼**：1.3.3 只是警告（"Nothing else changes at runtime"），但這只是緩衝期，1.4.0 就會斷。

### 遷移成本

- **v3 呼叫點**：依官方說法改為 `stream()`/`astream()` 搭配 `stream_mode` 與 `version="v2"`；具體 API 對照請看官方 migration guide（`https://docs.langchain.com/oss/python/migrate/event-streaming`）。改動範圍取決於你怎麼消費 `GraphRunStream`（例如 `run.messages` 投影改為只包含 finalized AIMessage / assistant `ChatMessage`）。工作量：典型 1–2 人日，若依賴 `run.messages` 中的非 AI 訊息則需更久。
- **TranscriptChannel 使用者**：無需動作；行為自動對齊 `add_messages`。但若依賴衝突時報錯的語義，要留意此行為已改變。
- **`langgraph dev` 使用者**：`pip install -U "langgraph-cli[inmem]"`；PR #10113 說明已安裝且滿足版本範圍的 server 不會被升級，故必須靠版本下限強制。PR 亦確認 Python 3.11–3.14 全新安裝取得 server 0.20.1 且不含 `orjson`。

## 對你的意義

以 Agent-Playbook 的追蹤角度，這條動態屬於「框架升級期的工程債清理」，不是新設計模式，但有兩個直接可用的信號：

1. **如果你或團隊的 agent 專案使用 LangGraph 1.x**，這是把「v3 → 1.4.0 移除」寫進升級待辦的最佳時機。可以在 sprint 排一個半天的盤點，用 `warnings.simplefilter("error", LangGraphDeprecatedSinceV13)` 在測試套件裡把 v3 呼叫點從警告變成錯誤，一次抓乾淨。
2. **如果你正在設計並發多 run 的 agent 狀態管理**，#10109 的做法（append-only transcript + checkpoint pointer + conflict 時 fork 而非重試）是一個值得參考的設計模式：它讓「後寫者」既不覆蓋也不失敗，語義與 in-memory reducer 一致。值得在 `theory/02-agent-design` 的狀態持久化討論中作為案例引用。

**建議**：有 v3 呼叫點 → 立即升級 1.3.3 並排遷移；純 `stream_mode` 使用者 → 跟進但不急；正在評估 TranscriptChannel → 值得試 1.3.3，因為並發場景的行為終於合理。至於 `langgraph dev` 的 orjson 漏洞修補，只看本地開發則可跟隨 CLI 升級順手處理。

## 關鍵代碼/配置片段

以下均引自 1.3.3 tag 原始碼與 PR 描述。

v3 事件流呼叫觸發的棄用警告（`langgraph/pregel/main.py`）：

```python
if version == "v3":
    warnings.warn(
        '`stream_events(version="v3")` is deprecated. Use `stream()` with '
        '`stream_mode` and `version="v2"` instead. See '
        "https://docs.langchain.com/oss/python/migrate/event-streaming",
        category=LangGraphDeprecatedSinceV13,
        stacklevel=2,
    )
```

警告類別的版本語義（`langgraph/warnings.py`）：

```python
class LangGraphDeprecatedSinceV13(LangGraphDeprecationWarning):
    """A specific LangGraphDeprecationWarning subclass defining functionality deprecated since LangGraph v1.3.0"""

    def __init__(self, message: str, *args: object) -> None:
        super().__init__(message, *args, since=(1, 3), expected_removal=(1, 4))
```

`TranscriptForks` 的 conflict → fork 路徑（`langgraph/pregel/_checkpoint.py`）：

```python
try:
    next_config = saver.put(config, checkpoint, metadata, new_versions)
except TranscriptConflictError:
    if not self._fork_appends(checkpoint):
        raise
    # The saver stored nothing of the rejected put, so the same
    # checkpoint id goes again.
    next_config = saver.put(config, checkpoint, metadata, new_versions)
```

`durability="async"` 失敗記錄的入口（`langgraph/pregel/_loop.py`）：

```python
self._put_checkpoint_fut.add_done_callback(
    self._record_put_checkpoint_error
)
```

`langgraph-cli` 的 inmem extra（`libs/cli/pyproject.toml`）：

```toml
"langgraph-api[inmem]>=0.20.1,<1.0.0"
```

---
[← Back to Deep Dives](./README.md)
