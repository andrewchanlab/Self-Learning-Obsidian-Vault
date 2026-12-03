---
title: "2026-12-03 - MCP - Learning Point 118"
tags:
  - learning
  - mcp
created: 2026-12-03
---

# Tool Result Caching: Paying Twice for the Same Answer

## English

Every MCP tool call costs something: a round trip over the wire, latency the model waits through, and tokens spent stuffing the result back into context. When the same tool is called with the same arguments repeatedly — a lookup of a file that has not changed, a query against a slow database, a call to a rate-limited external API — a server that recomputes the answer from scratch is burning resources for no new information. Caching is the obvious engineering answer, but MCP complicates it because the protocol has no built-in cache semantics. There is no ETag, no Cache-Control header, no conditional request in the base tool-call flow. The server decides entirely on its own whether a given (tool name, arguments) pair can be served from memory, and the client and model have no visibility into that decision unless the server reports it.

The first design question is what the cache key actually is. The naive answer is the tool name plus the JSON arguments, but that is only safe if the tool is a pure function of those arguments. A tool that reads a file is really a function of (path, file mtime, file contents). A tool that queries a database is a function of (SQL, database state at time T). A tool that calls an external API is a function of (endpoint, upstream state, credentials). If the server caches on arguments alone, it will happily return stale answers when the underlying world has changed. The fix is to include a freshness signal in the key — a version stamp, a hash of the source, a TTL — and to treat cache invalidation as a first-class part of the tool's design, not an afterthought.

The second question is whether caching is even the right move for a given tool. Read-only tools are natural candidates: fetching documentation, looking up a record, computing a deterministic transformation. Tools with side effects — sending an email, creating a ticket, charging a card — must never be cached on the result side, because the point of calling them is the effect, not the answer. There is a subtle middle ground: idempotent writes where the first call produces an effect and subsequent identical calls are no-ops. Those can be cached safely if the server is confident the effect already happened, but the cache must record the effect, not just the response body, or the model will believe the write succeeded when it was actually skipped.

A third concern is cache visibility. If the server silently serves a cached result, the model has no way to know the answer might be minutes old. That matters when the model is reasoning about time-sensitive facts — stock prices, deploy status, whether a user is currently online. The honest pattern is to include a freshness marker in the tool result itself: a timestamp, an age field, or a note that says "served from cache, last updated 4 minutes ago." The model can then decide whether to trust the answer or ask for a refresh. Hiding the cache is convenient until the model confidently states something that was true five minutes ago and is no longer.

Finally, caching interacts badly with the model's own behaviour. A model that has just been told a file is empty will often call the read tool again to double-check, and a cache that returns the same empty result makes the model look stubborn rather than careful. Conversely, a model that gets a fast cached answer may over-trust it and skip a verification step it would otherwise have taken. The server cannot control how the model reasons, but it can shape the result so the model's reasoning stays honest: include the freshness, include the source, and make the difference between "fresh" and "cached" visible in the payload. A cache that hides its own existence is a cache that lies to the model by omission.

## 中文

每一次 MCP 工具呼叫都有代價：網路上的一次來回、模型等待的延遲，以及把結果塞回上下文所耗的 token。當同一個工具被用相同引數反覆呼叫時——查一個沒改過的檔案、查一個很慢的資料庫、呼叫一個有速率限制的外部 API——如果伺服器每次都從頭重算，就是在為沒有新資訊的答案燒資源。快取是顯而易見的工程答案，但 MCP 讓這件事變複雜，因為協議本身沒有內建快取語意。基礎的工具呼叫流程裡沒有 ETag、沒有 Cache-Control 標頭、沒有條件式請求。伺服器完全自行決定某個（工具名稱、引數）配對能否從記憶體回傳，而客戶端與模型對這個決定毫無可見性，除非伺服器主動回報。

第一個設計問題是：快取鍵實際上是什麼。天真的答案是工具名稱加上 JSON 引數，但這只有在工具是這些引數的純函式時才安全。讀檔工具其實是（路徑、檔案修改時間、檔案內容）的函式；查資料庫的工具是（SQL、時間 T 的資料庫狀態）的函式；呼叫外部 API 的工具是（端點、上游狀態、憑證）的函式。如果伺服器只依引數快取，當底層世界改變時，它會開心地回傳過期答案。解法是把新鮮度訊號納入鍵中——版本戳記、來源雜湊、TTL——並把快取失效當成工具設計的一等公民，而不是事後補丁。

第二個問題是：對某個工具而言，快取到底是不是正確做法。唯讀工具是天然候選：抓檔案、查紀錄、做確定性轉換。有副作用的工具——寄信、開票、刷卡——絕不能在結果端快取，因為呼叫它們的重點是副作用，不是答案。中間有個微妙的灰色地帶：冪等寫入，第一次呼叫產生效果，後續相同呼叫是 no-op。如果伺服器確信效果已發生，這類呼叫可以安全快取，但快取必須記錄「效果」而不只是回應內容，否則模型會以為寫入成功，實際上卻被跳過了。

第三個顧慮是快取的可見性。如果伺服器默默回傳快取結果，模型無從得知答案可能是幾分鐘前的。當模型在推理時間敏感的事實時——股價、部署狀態、使用者是否線上——這點很重要。誠實的模式是在工具結果本身附上新鮮度標記：時間戳、age 欄位，或一句「來自快取，上次更新於 4 分鐘前」。模型便能決定要信任這個答案，還是要求重新整理。隱藏快取很方便，直到模型自信滿滿地陳述五分鐘前為真、現在已不為真的事。

最後，快取與模型自身的行為會產生不良互動。剛被告知某檔案是空的模型，往往會再呼叫一次讀取工具確認；若快取回傳同一個空結果，模型看起來就像固執而非謹慎。反過來，拿到快速快取答案的模型可能過度信任它，跳過原本會做的驗證步驟。伺服器無法控制模型如何推理，但可以塑造結果讓模型的推理保持誠實：附上新鮮度、附上來源，讓「新鮮」與「快取」的差別在內容中可見。一個隱藏自身存在的快取，就是一個以省略方式對模型說謊的快取。

## Key Takeaway

Caching in MCP is the server's private decision, but the model pays the price when it is invisible — include freshness markers so the model can reason honestly about the age of what it was told.

## Related Concepts
- Tool Result Contract
- Idempotency and Side Effects

## Diagram
```mermaid
flowchart TD
    A[Tool Call Arrives] --> B[Build Cache Key]
    B --> C[Tool Name Plus Arguments]
    C --> D[Add Freshness Signal]
    D --> E{Key In Cache}
    E -->|Hit| F[Return Cached Result]
    E -->|Miss| G[Recompute And Store]
    F --> H[Report Staleness To Client]
    G --> H
```
