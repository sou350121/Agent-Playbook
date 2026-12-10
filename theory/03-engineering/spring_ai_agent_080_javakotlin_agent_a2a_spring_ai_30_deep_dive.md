---
auto_generated: true
generated_at: "2026-12-10T05:45:42Z"
source_url: "https://spring.io/blog/2026/12/03/spring-ai-agent-announcement"
signal_type: "significant_update"
---
# Spring AI Agent 0.8.0：JVM 企業棧終於有了型別安全的 Agent 圖編排 (Spring AI Agent: Type-Safe Agentic Foundations for Java and Kotlin)

> 🔍 本文由 Moltbot 自動生成 | 2026-12-10
>
> **项目/工具**: Spring AI Agent（Spring 官方孵化專案，JetBrains Koog 團隊協作）
> **链接**: https://spring.io/blog/2026/12/03/spring-ai-agent-announcement
> **核心定位**: 在 Spring AI 2.1 之上，給 Java/Kotlin 開發者一套**編譯期型別校驗**的 Agent 抽象、圖式編排、檢查點持久化與 A2A 互通；0.8.0 是公開試用版，計畫併入 Spring AI 3.0（2027 年 5 月）

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：不是又一個 Python Agent 框架的翻版，而是把「Agent = 模型 + harness」做成 JVM 原生的 `Agent<I, O>` 型別與 `Graph` 編排，讓 IDE 與編譯器替你在執行前抓錯。
- **現在值得用嗎**：看場景。若你的 agent 要進企業 Java 後端、需要審計與人工介入流程，值得立刻評估；若追求最前沿的 agentic coding 能力，JVM 生態工具覆蓋仍落後 Python 一截。
- **適合場景**：Spring 既有微服務團隊要做確定性工作流編排、多子 Agent 分工、需要 checkpoint 斷點續跑與 A2A 跨服務協作。
- **不適合場景**：單一 prompt + 單一 tool 的輕量場景（用 `ChatClient` 就夠，引入圖是過度設計）；需要 Reactor 反應式串流的既有程式（新模型刻意去 Reactor 化，遷移方向相反）。
- **與 LangGraph / Koog 的核心差異**：圖的每個節點與邊都是 `Node<I, O>` 級型別安全，編譯期校驗；LangGraph 是執行期圖校驗，Koog 是 Kotlin-first、Spring AI Agent 則是 Java + Kotlin 雙棲並與 Spring Session/A2A 深度綁定。

## 是什么 / 解决什么问题

JVM 生態做 AI Agent 一直是「能跑，但不好編排」。LangChain4j 解決了模型與工具接入，但面對多步驟、多子 Agent、需要人工審核與斷點續跑的流程，Java 開發者往往被迫退回手寫狀態機，或用 Python 框架再包一層服務——型別在跨語言邊界就斷了，重構時沒有編譯器兜底。

Spring AI Agent 的切入點是承認一個現實：**Agent 就是「模型 + harness」**。Spring AI 2.1 已經給了 `ChatClient`（harness 初級形態）、session memory + compaction、tool call confirmation、以及能跨模型往返保留的 reasoning。Spring AI Agent 0.8.0 則在此之上補三塊：型別化的 `Agent<I, O>` 抽象、`ModelGraphAgent` / `GraphAgent` 圖式編排、以及企業級 durability（SessionFeature + CheckpointFeature）。

官方明說它在 `spring-projects-experimental/spring-ai-agent` 孵化「接下來幾個月」收集社群回饋，之後合併進 Spring AI，隨 **Spring AI 3.0（2027 年 5 月）** 正式發佈。所以現在玩的是設計，不是生產承諾——這一點決定了你的採用策略。

## 技術架構拆解

### 核心設計決策

- **`Agent<I, O>` 作為一等公民**：輸入 `I` 與輸出 `O` 通常是 Java record 或 Kotlin data class，代表領域模型。同步 `AgentRunResult<O> result(I input)` 與非同步 `AgentRun<O> run(I input)` 成對出現，並各自有 `resumeResult` / `resumeRun` 做人工介入續跑。
- **雙向工具化**：`ChatClientAgent.of(...)` 能把既有 `ChatClient` 包成 `Agent<String, O>`（`O` 非 String 時走 structured output）；反過來，任何 `Agent<I, O>` 也能作為 tool 掛給普通 `ChatClient`，由模型決定是否呼叫。
- **虛擬執行緒友善的串流**：這是 Spring 第一個建在 `stream-source` 上的專案。`Source<T>` 用阻塞式 `receiveNext()` 迴圈讀事件，虛擬執行緒上阻塞幾乎零成本；JDK 17 等無虛擬執行緒的環境自動回退平台執行緒池。官方基於 Reactor 的 `.flatMap()` 範例（`</br>` 見官方 blog）明確對比「不必學 Reactive 也能有 backpressure 串流」。**Spring AI 3.0 計畫全面移除對 Reactor 的強制依賴**，轉推 MVC + `RestClient` + 虛擬執行緒。
- **圖 = 可組合的型別安全節點**：`AgentNodes.subgraph()`、`Node.builder()`、`AgentNodes.interrupt()`、`Graph.builder()` 串起模型呼叫、工具迴圈、確定性檢查、人工中斷。**只處理完整輸出**——模型呼叫後的 guardrail 節點作用於最終輸出，而非已串流出去的文字，避免「護欄攔不住已吐出的 token」這個經典坑。
- **確定性路由 vs 模型決策**：在 `GraphAgent` 中「下一個跑哪個 agent」由圖決定；把 agent 當 tool 用時才由模型選擇。這是把可控性交回開發者手上的明確取向。
- **Feature 三機制**：Hooks（同步，run 邊界：start/completion/failure/interruption）、Interceptors（同步，包裝模型呼叫、工具呼叫、節點、對話更新，可修改/重試/跳過）、Listeners（非同步，觀察型別事件或觸發長任務）。裝在頂層 agent 的 Feature 遞歸作用於所有子 agent。

### 與前版/競品的關鍵差異

| 維度 | 之前（Spring AI 2.1 的 ChatClient） | 現在（Spring AI Agent 0.8.0） |
|------|-----------------------------------|------------------------------|
| 抽象單位 | prompt + tools，單一 agent | `Agent<I, O>` 型別，可巢狀組合 |
| 編排方式 | 手寫 Java 控制流 | `Graph` / `ModelGraphAgent` 型別安全圖 |
| 型別校驗 | 執行期（錯在 runtime 才發現） | 編譯期（`loop` 推斷為 `Node<ResearchRequest, Report>`） |
| 串流模型 | Reactor 反應式為主 | `Source<T>` + 虛擬執行緒，Reactor 選用 |
| 中斷/續跑 | 基本 tool confirmation | `interrupt()` 節點 + CheckpointFeature 斷點續跑 |
| 跨服務協作 | 無官方協議 | A2A（`A2ARemoteAgent` + 暴露任意 Agent 為 A2A server） |
| 多 agent 平行 | 自行實作 | `AgentNodes.parallel(..., SelectionPolicy)` + 超時與取消 |

對比 Python 側：LangGraph 的圖是執行期組裝與校驗，節點間靠共享 state dict 傳遞，型別資訊靠 Pydantic 人工維護；Spring AI Agent 把型別編進節點簽名，重構時編譯器會直接報錯。Koog 的 DSL 更 Kotlin-idiomatic，Spring AI Agent 則同時提供 Java builder 與 Kotlin DSL，並直接吃 Spring Session / A2A 這些「已經在企業裡」的積木。

### 架構/信息流圖

```
                    ┌─────────────────────────────────────────┐
                    │           Agent<I, O> 統一介面            │
                    │   result(I) / run(I) / resume...(id, R)   │
                    └───────────┬─────────────┬────────────────┘
                                │             │
                 ┌──────────────▼──┐     ┌────▼─────────────────┐
                 │  ChatClientAgent │     │  ModelGraphAgent      │
                 │ (包既有 ChatClient)│     │ (模型+工具+確定性節點) │
                 └──────────────┬──┘     └────┬─────────────────┘
                                │             │
                                │     ┌───────▼────────┐
                                │     │  GraphAgent     │  ← 無模型的確定性編排
                                │     │ 子 Agent 作為節點 │
                                │     └───────┬────────┘
                                │             │
        ┌───────────────────────▼─────────────▼─────────────────────┐
        │              Feature 管線（Hooks / Interceptors / Listeners）│
        │  SessionFeature(記憶+壓縮)  CheckpointFeature(斷點續跑)       │
        └───────────────────────────┬───────────────────────────────┘
                                    │
                    ┌───────────────▼──────────────┐
                    │  Source<AgentEvent> 事件觀察流 │ → 虛擬執行緒阻塞讀取
                    └──────────────────────────────┘

    跨服務：  A2ARemoteAgent ←→ [A2A 協議] ←→ 遠端 Agent（可與本地 Graph 混編）
```

## 實用評估

### 什麼場景值得用

- **銀行/航空/客服類有審計需求的流程**：官方範例就是「航班取消→triage 解析成 `Disruption`→三個搜尋 Agent 平行找改簽→first() 最先找到者勝、其餘取消，30 秒超時」。這類流程要求可控、可解釋、可中斷，正是圖式確定性編排的強項。
- **需要 least privilege 的多 Agent 系統**：每個 subagent 可擁有獨立模型、工具、instructions 與**權限**，配合圖的確定性路由，權限邊界清晰。
- **既有 Spring 微服務要加 Agent**：`ChatClientAgent` 讓你把已經調好的 ChatClient 直接變成 agent，不必重寫。
- **需要跨組織/跨服務 agent 互通**：A2A 支援讓你既能把任意 `Agent<I, O>` 暴露成 server，也能把遠端 A2A agent 當本地節點或 tool 混編。

### 什麼場景不值得用

- **單一 prompt + 少數工具**：`ChatClient` 已足夠，引 `Graph` 只是徒增樣板。
- **既有大量 Reactor/WebFlux 串流程式**：新專案刻意去 Reactor 化，短期內你的響應式程式碼與新模型心智模型相反；雖然提供了 `Source<T>` ↔ `Publisher<T>` 雙向 adapter，但雙軌並存仍是成本。
- **需要最前沿 agentic coding / 最豐富 MCP 工具生態**：JVM 側工具與社群規模仍落後 Python，短期內別指望這裡出現最新玩法。
- **要求生產穩定性的專案**：0.8.0 明言孵化期，API 還會動，且 2027 年 5 月才併入 Spring AI 3.0——現在上生產等於賭設計不變。

### 遷移成本

- **從 ChatClient 升級**：低。`ChatClientAgent.of(client, O.class)` 即可，之後按需逐步把控制流改成 `Graph`。
- **從 LangChain4j**：中。概念可映射（tool → Node/Action），但 state 傳遞從共享 dict 變成 `Node<I, O>` 輸入輸出，需重整資料模型。
- **從 Koog**：較低，設計同源（Spring 明言汲取 Koog 最佳設計），但 Kotlin DSL 細節與擴充 API 不同。
- **版本綁定**：需 Spring AI 2.1 基底；JDK 17/21 可用（平台執行緒回退），JDK 25 才能吃到完整虛擬執行緒串流紅利。

## 對你的意義

對 Ken 的「Agent + UI / RAG 工具鏈」方向，這篇的價值不在「要不要換 Java」，而在**兩個可借鏡的設計思路**：

1. **型別安全圖**：`Node<I, O>` 的編譯期校驗，對你任何型別化 workflow（無論 Python 的 Pydantic 或 TS 的 Zod）都是可對照的範本——把「節點只吃完整輸出」寫進設計，就從結構上堵住串流場景下護欄失效的問題。
2. **確定性路由 vs 模型決策的顯式二選一**：`GraphAgent`（圖決定）與「agent 當 tool」（模型決定）分離，值得套用到你自己 agent 系統的架構決策裡。

建議：**觀望 + 小規模試點**。如果你的 RAG pipeline 有一天要落地到 Java 後端客戶環境，Spring AI Agent 是目前 JVM 上最值得押的候選；但別現在把生產架構綁死在 0.8.0，等 API 穩定或 3.0 合併後再評估。

## 關鍵代碼/配置片段

以下皆引自官方 blog（https://spring.io/blog/2026/12/03/spring-ai-agent-announcement）：

Java 端：型別安全圖（研究流程 + guardrail + 人工審核中斷）
```java
var loop = AgentNodes.subgraph("toolCallLoop", ToolCallLoop.builder()
    .inputType(ResearchRequest.class, r -> "Research %s over the next %d months"
        .formatted(r.ticker(), r.horizonMonths()))
    .outputType(Report.class).build());
var guardrail = Node.builder("guardrail").inputType(Report.class)
    .outputType(Review.class).action(Compliance::review).build();
var approve = AgentNodes.interrupt("approve", Review.class, Report.class,
    review -> "Approve this report? " + review.issues());

var graph = Graph.builder()
    .inputType(ResearchRequest.class).outputType(Report.class)
    .build(g -> g.edge(g.start, loop).edge(loop, guardrail)
        .edge(guardrail, g.end, Review::isClean, Review::report)
        .conditionalEdge(guardrail, approve, Review::isFlagged)
        .edge(approve, g.end));

var agent = ModelGraphAgent.builder(graph, chatModel)
    .instructions("You are a financial research assistant").tools(new MarketDataTools()).build();
```

啟用持久化與審計（Feature 堆疊）：
```java
GraphAgent.builder(graph)
    .enable(new SessionFeature(sessionService))
    .enable(new CheckpointFeature(checkpointStore))
    .interceptor(piiRedaction)
    .listener(auditTrail)
    .build();
```

多子 Agent 平行 + 最先勝出（30 秒超時）：
```java
Node<Disruption, Option> rebook = AgentNodes.parallel("rebook",
    List.of(AgentNodes.subAgent("flights", flights), AgentNodes.subAgent("partners", partners),
        AgentNodes.subAgent("rail", rail)),
    SelectionPolicy.<Option>first().withTimeout(Duration.ofSeconds(30)),
    options -> options.stream().filter(Objects::nonNull).findFirst().orElseThrow(), Option.class);
```

虛擬執行緒友善串流（Java 25）：
```java
try (AgentRun<String> run = agent.run("Weather in Paris?")) {
    Source<AgentEvent> events = run.events();
    while (events.receiveNext()) {
        if (events.next() instanceof ModelFrameEvent(_, TextDelta(var text))) {
            IO.print(text);
        }
    }
}
```

> TODO: 官方 blog 未提供 benchmark 數字（延遲/吞吐/成本對比），亦未公開 0.8.0 完整 changelog 明細；上述為公告所述能力，非效能實測。

---
[← Back to Deep Dives](./README.md)
