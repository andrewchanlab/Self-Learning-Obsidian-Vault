---
title: "2026-12-05 - MCP - Learning Point 125"
tags:
  - learning
  - mcp
created: 2026-12-05
---

# The Idle Server: What an MCP Server Does When Nobody Is Calling It

## English

Most discussions of MCP servers focus on the moment of a tool call. But a server spends the overwhelming majority of its life idle: it has been started, its capabilities have been negotiated, and then it waits. What happens during that waiting period is a design decision, and it quietly shapes everything about how the server behaves when it is finally asked to do something. There are two broad models. A pull server does nothing until a request arrives: it holds no state beyond what it needs to answer, it computes lazily, and it treats every call as if it might be the first. A push server keeps working in the background: it watches files, polls upstream APIs, maintains caches, and emits notifications when things change. Both are legitimate, but they have very different failure profiles.

A pull server is easy to reason about. If it crashes, it crashes during a call, and the error comes back on that call. If it is slow, the slowness is attributable to a specific request. It has no clock, no timer, no background thread quietly leaking memory. The cost is latency: every call pays the full price of fetching or computing from scratch. A pull server that reads a large database on every `get_user` call will feel sluggish, but it will never serve stale data. For tools that are rarely called or whose data changes unpredictably, pull is often the right default, because the simplicity is worth more than the speed.

A push server is the opposite trade. It pays a fixed cost at startup, then answers calls quickly from a warm cache. It can also do things a pull server cannot: watch a directory and notify the client when a file changes, so the model's view stays fresh without polling. But push servers have their own hazards. If the background refresh silently fails, the server keeps serving stale data with no error, and the model has no way to know. If the refresh loop holds a lock, a call can block behind it. If the server was started in a container that was then paused, the refresh may not have run for hours. The protocol does not police any of this; it only carries whatever the server chooses to say.

A useful middle ground is lazy initialization with explicit freshness. The server does nothing at startup, but on the first call it warms a cache, records a timestamp, and on subsequent calls decides whether the cache is still fresh enough. If it is not, it refreshes synchronously and reports the timestamp in the result. That way the model sees not just the answer but when the answer was computed, and can decide whether to trust it. This is a small design choice with a large effect: it turns an invisible staleness problem into a visible one the model can reason about.

The deeper point is that idle time is a resource, and the server decides how to spend it. A server that spends idle time pre-computing is buying speed with complexity and staleness risk. A server that spends idle time doing nothing is buying simplicity with latency. Neither is free, and neither is right for every tool. The question to ask when designing a server is not "what does it do when called?" but "what does it do between calls, and is that choice visible to anyone who needs to know?"

## 中文

關於 MCP 伺服器的討論，大多集中在工具被呼叫的那一刻。但伺服器一生中絕大多數時間是閒置的：它被啟動、能力已協商完畢，然後就等待。那段等待期間發生什麼事，是一個設計決定，而它會悄悄塑造伺服器終於被要求做事時的一切行為。大致有兩種模型。拉取式伺服器在請求抵達前什麼都不做：除了回答所需之外不持有狀態、惰性計算、把每次呼叫都當成可能是第一次。推送式伺服器則在背景持續工作：監看檔案、輪詢上游 API、維護快取，並在東西改變時發出通知。兩種都合理，但失敗特徵非常不同。

拉取式伺服器容易推理。如果它崩潰，就是在呼叫期間崩潰，錯誤會回到那個呼叫上。如果它慢，慢可以歸因到某個具體請求。它沒有時鐘、沒有計時器、沒有悄悄洩漏記憶體的背景執行緒。代價是延遲：每次呼叫都付全額的代價去抓取或從頭計算。一個每次 `get_user` 都讀大型資料庫的拉取式伺服器會感覺遲鈍，但它永遠不會提供過期資料。對於很少被呼叫、或資料變化難以預測的工具，拉取往往是正確的預設，因為簡單性比速度更值錢。

推送式伺服器則是相反的交換。它在啟動時付固定成本，之後從暖快取快速回答。它也能做拉取式做不到的事：監看目錄並在檔案變更時通知客戶端，讓模型的視野保持新鮮而不必輪詢。但推送式有自己的危險。如果背景更新默默失敗，伺服器會繼續提供過期資料且不報錯，模型無從得知。如果更新迴圈持有鎖，呼叫可能會卡在它後面。如果伺服器跑在後來被暫停的容器裡，更新可能好幾小時沒跑過。協議不管這些，它只負責傳遞伺服器選擇要說的內容。

一個有用的折衷是惰性初始化加上明確的新鮮度。伺服器啟動時什麼都不做，但第一次呼叫時暖起快取、記錄時間戳，後續呼叫再決定快取是否還夠新鮮。如果不夠，就同步更新並在結果中回報時間戳。這樣模型看到的不只是答案，還有答案是何時算出來的，可以自行判斷是否該信任。這是一個小設計選擇、大效果：把看不見的過期問題，變成模型能推理的可見問題。

更深一層的重點是：閒置時間是一種資源，伺服器決定怎麼花它。花在預先計算上的伺服器，是用複雜度與過期風險換速度。花在什麼都不做上的伺服器，是用延遲換簡單性。兩者都不免費，也都不是對每個工具都正確。設計伺服器時該問的不是「被呼叫時它做什麼？」，而是「呼叫之間它做什麼，而那個選擇對需要知道的人來說是可見的嗎？」

## Key Takeaway

A server's behaviour between calls is a design decision that determines whether staleness and latency are visible or silent.

## Related Concepts
- Resource Subscriptions and Live Data
- Tool Result Caching

## Diagram
```mermaid
flowchart TD
    A[Server starts] --> B[Capabilities negotiated]
    B --> C{Design model}
    C --> D[Pull server]
    C --> E[Push server]
    D --> F[Waits idle until request]
    F --> G[Computes lazily per call]
    G --> H[Errors surface on call]
    E --> I[Works in background]
    I --> J[Watches and caches]
    J --> K[Emits notifications]
    J --> L[Silent refresh failure risk]
```
