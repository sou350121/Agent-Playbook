---
auto_generated: true
generated_at: "2026-12-02T06:45:53Z"
source_url: "https://simonwillison.net/2026/Nov/26/sqlite3-rsync/"
signal_type: "significant_update"
---
# sqlite3_rsync：不用先複製整份資料庫的 SQLite 跨機同步工具 (sqlite3_rsync: Database Remote-Copy Tool For SQLite)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-02
>
> **項目/工具**: sqlite3_rsync（SQLite 官方附加工具）
> **鏈接**: https://sqlite.org/rsync.html
> **核心定位**: 用 rsync 式增量協議，把 SQLite 資料庫的**一致性快照**直接經 SSH 複製到另一台機器，不必先在本機建出完整副本。

## ⚡ 快速判断（30 秒讀完這段就夠了）

- **一句話定位**：官方 SQLite 工具，`ORIGIN REPLICA` 兩個參數，讓 REPLICA 成為 ORIGIN 在指令啟動那一刻的一致性快照，走 SSH、走頁面哈希增量。
- **現在值得用嗎**：看場景——只要你需要在**磁碟剩餘空間不足一半**的小實例上做備份，或定期同步一份遠端副本，它就是目前最乾淨的解法。
- **適合場景**：小 VPS 上 SQLite 的異機備份、把生產庫同步到分析機、CI/測試環境拉取生產快照。
- **不適合場景**：需要同步**多個**資料庫（一次只同步一個）、兩端都要在「另一台機器」上（必須有一端在本機）、需要逐字節完全一致的副本（header 會有些微差異）。
- **與傳統做法核心差異**：`backup API` / `VACUUM INTO` 需要在本機先放得下**兩份**資料庫；`sqlite3_rsync` 不需要，而且仍保證事務一致性——這是普通 `rsync` 給不了的。

## 是什麼 / 解決什麼問題

SQLite 是單檔資料庫，備份看似簡單，實則有三條互斥的取捨。

第一種做法是用 **backup API** 或 **VACUUM INTO**：安全、保證一致性，但都需要在**同一台機器**上先生成一份完整副本才能搬走。Simon Willison 在 2026-11-26 的貼文中點出了這個盲點：「如果你在小實例上、磁碟已經用超過一半，你就完全沒辦法了」——因為你根本放不下第二份。

第二種做法是用 **普通 rsync**：不用本地副本，但 rsync 不懂 SQLite 的事務語義。它複製的檔案可能一半來自某個交易、一半來自另一個交易，結果是**損壞的資料庫**。只有在「整個過程沒有任何程序連著資料庫，且沒有 hot journal」時才安全——而備份場景幾乎從不滿足這兩個條件。

**sqlite3_rsync 是第三條路**：它在 2024 年 10 月（SQLite 3.47.0）以 experimental 身分推出，2025 年 5 月（3.50.0）加強。它用 rsync 式的頁面哈希協議，直接透過 SSH 把差異頁面傳到另一台機器，REPLICA 在本機只收差異頁，不需要中途存在完整副本，同時保證輸出是**某一瞬間的一致快照**。

這次值得寫的，不是「又有新工具」，而是它的特性其實已經存在一段時間，卻被備份場景長期忽略。Simon 自己也承認：「直到今天我才理解它最有吸引力的一個特性」——而 he 發現四年前其實已經寫過一次。

## 技術架構拆解

### 核心設計決策

- **快照語義綁定在指令啟動時刻**：REPLICA 成為 ORIGIN 在 `sqlite3_rsync` 命令**啟動那一刻**的一致性快照。期間其他程序可以繼續寫 ORIGIN、可以讀 REPLICA，寫入不會被傳到 REPLICA。這避免了長時間鎖庫。
- **頁面級別哈希協商**：REPLICA 把頁面（或頁面組）的加密哈希傳給 ORIGIN，ORIGIN 回傳有差異的頁面內容；若多頁哈希不匹配，再要求更細的哈希。這是 rsync 演算法在 SQLite 頁結構上的移植。
- **3.50.0 的分組哈希**：之前每頁都要傳哈希，即使兩邊完全相同，帶寬也要約資料庫大小的 0.5%。3.50.0 起支援頁面組哈希，帶寬可降到 **0.01% 以下**——實測 500MB 資料庫同步約 **20KB** 網路流量。
- **兩端都是活的資料庫**：不像 offline 備份，兩邊都可以有活動連接。
- **只用 SSH 傳輸**：`USER@HOST:PATH` 語法，`USER@HOST` 可以是 SSH alias；允許 `--exe` 指定遠端二進位路徑。

### 與前版/競品關鍵差異

| 維度 | backup API / VACUUM INTO | 普通 rsync | sqlite3_rsync |
|------|--------------------------|------------|----------------|
| 需要本地完整副本 | 是（磁碟需容納兩份） | 否 | **否** |
| 事務一致性 | 保證 | **不保證**，可能損壞 | **保證** |
| 跨機傳輸 | 需自己搬檔案 | 是 | **內建 SSH** |
| 增量傳輸 | 否（每次全量） | 是（位元組級） | **是（頁面哈希級）** |
| 資料庫是否可同時讀寫 | 可 | 條件性可 | **可** |
| 同時同步多個 DB | 可 | 可 | **否（一次一個）** |

### 架構/信息流圖

```
   ORIGIN (本機或遠端)              REPLICA (另一端)
   ┌──────────────────┐            ┌──────────────────┐
   │ live SQLite DB   │            │ 目標 DB (唯讀)    │
   └────────┬─────────┘            └────────┬─────────┘
            │                               │
            │   ① REPLICA 送出頁面哈希        │
            │<──────────────────────────────│
            │   ② ORIGIN 比對               │
            │   ③ 回傳差異頁 / 要求更細哈希   │
            │──────────────────────────────>│
            │   ④ 反覆直到收斂               │
            │                               │
   寫入繼續發生 ── 但不會被傳到 REPLICA ──> 最終 = 啟動瞬間快照
                        (SSH 通道)
```

## 實用評估

### 什麼場景值得用

- **小磁碟實例備份**：磁碟用超過一半、放不下第二份 DB 時，這是唯一不用擴容的官方解法。
- **定期同步到分析機 / 測試機**：兩邊相似度高時帶寬極低（500MB 庫約 20KB），適合高頻同步。
- **需要拿一致快照做 CI 測試資料**：不用停產線、不用鎖庫。
- **異機備份整體方案**：與 `sqlite3_backup` 相比，省掉了「先本地備份再 scp」的兩段式流程。

### 什麼場景不值得用

- **要同步多個資料庫**：官方明確寫「每次調用只同步一個資料庫，尚不支援 wildcard」。多庫環境會變成寫迴圈。
- **兩端都是遠端**：必須至少有一端在本機，不能遠端對遠端。
- **舊版混用**：3.50.0+ 本地端搭配 3.49.1 或更舊的遠端端，會因協商邏輯缺 `fflush()` 而**掛住**；解法是兩端都升級，或加 `--protocol 1`。
- **需要逐位元組完全一致**：header 的 change counter、version-valid-for 會與原庫不同。
- **Windows 遠端**：官方文件作者直言從沒成功在 Windows 上跑起 SSHD，跨 Windows 同步尚無官方指引。

### 遷移成本

- **極低**：把 `sqlite3_rsync` 執行檔放到兩端的 `$PATH`（建議 `/usr/local/bin`）或遠端 SSH 預設 PATH 內即可。
- macOS 遠端：sshd 預設 PATH 不含可寫目錄，工具會自動嘗試附加 `$HOME/bin:/usr/local/bin:/opt/homebrew/bin`，裝在其中之一即可。
- 替代在跑的 `VACUUM INTO` + scp 流程：只需把兩步驟換成一行 `sqlite3_rsync ORIGIN REPLICA`。

## 對你的意義

對本系統（`/home/admin/clawd` 的 memory、cron jobs、各類 JSON 索引）有一個直接的應用點：如果任何會話/索引資料準備搬進 SQLite，小型 VPS 的磁碟空間就是硬約束——本機 Bash 快照備份的項目可以改為「經 SSH 直接同步到另一台機器」，不必先在原地複製一份。

建議：**觀望但納入工具箱**。目前不必改動任何既有的 JSON/Bash 備份流程；但下次資料量增長到需要 SQLite，或本機磁碟吃緊時，第一選擇就是 `sqlite3_rsync`，而不是 `VACUUM INTO` + 搬檔。

## 關鍵代碼/配置片段

基本用法（來自官方文件）：

```bash
# 讓 REPLICA 成為 ORIGIN 的副本
$ sqlite3_rsync ORIGIN REPLICA ?OPTIONS?
```

跨機同步，並加 verbose 輸出：

```bash
# REPLICA 在遠端，ORIGIN 在本地
sqlite3_rsync sample.db user@backup-host:/data/sample.db -v
```

指定遠端二進位路徑（非預設 PATH 時）：

```bash
sqlite3_rsync sample.db mac:sample.db --exe /some/weird/place/sqlite3_rsync
```

新舊版本混用的相容 workaround：

```bash
# 3.50.0+ 本地端搭配 3.49.1 或更舊遠端端時，避免協商掛住
sqlite3_rsync ORIGIN REPLICA --protocol 1
```

---
[← Back to Deep Dives](./README.md)
