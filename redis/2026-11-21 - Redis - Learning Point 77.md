---
title: "2026-11-21 - Redis - Learning Point 77"
tags:
  - learning
  - redis
created: 2026-11-21
---

# Server-Assisted Client Caching: The Invalidation Channel in Practice

## English

Client-side caching is the idea that the application process keeps a copy of hot values in its own memory, so a GET never crosses the network. That can be orders of magnitude faster than even a local-network Redis call, because it avoids serialization, TCP, and the server's event loop entirely. The obvious problem is staleness: if another client changes the key, your local copy is wrong until you notice. Redis addresses this with a server-assisted invalidation channel — the server remembers which keys each client has cached and pushes invalidation messages when those keys change. The mechanism is called client tracking, enabled with CLIENT TRACKING ON, and it works over RESP3 (or over RESP2 with a separate connection in redirect mode).

In the default mode, the server keeps a table of key → set of client IDs that have read that key. When the key is modified, the server sends an invalidation message to each tracking client. The cost is memory on the server proportional to the number of tracked keys, which is why the tracking table has a configurable limit and why Redis offers BCAST mode: instead of tracking individual keys, the client subscribes to key prefixes and receives invalidations for any key matching those prefixes. BCAST trades precision (you get invalidations for keys you never cached) for bounded server memory and simpler bookkeeping.

There are subtleties that bite in production. First, invalidation messages are delivered on the same connection as command replies, so a client that is blocked waiting for a reply must still process invalidation frames — RESP3's push type exists precisely for this. Second, if the connection drops, the server forgets what you cached; the client must assume its entire local cache is stale and flush it. Third, invalidation is best-effort within the connection: if the client is slow to read, the server's output buffer grows, and Redis may eventually close the connection, which again means a full flush. Fourth, keys that expire send invalidations too, so TTL-based invalidation and tracking compose, but you should not rely on expiry as your only invalidation path.

A common design is a two-tier cache: a local in-process map (say, an LRU with a few thousand entries) backed by Redis, with tracking enabled so the local map is invalidated promptly. The local map absorbs the hottest keys and the network call only happens on a miss. The tricky part is that you must handle the 'invalidation arrives while I am computing a fresh value' race — the standard fix is to record a version or timestamp alongside the cached value and to discard a freshly computed value if an invalidation for that key arrived during the computation. Without that, you can cache a stale value forever, which is exactly the failure mode client-side caching is supposed to avoid.

Finally, client-side caching is not free on the server: the tracking table is real memory, and BCAST mode still costs CPU to match prefixes on every write. It pays off when reads vastly outnumber writes and the same keys are read repeatedly by the same process — configuration data, feature flags, product catalogs, user profile fragments. It is a poor fit for keys that change constantly or that are read once per request, because you pay tracking overhead for no reuse. Measure the hit rate of your local cache before enabling tracking broadly; a local cache with a 20% hit rate is mostly overhead.

## 中文

客戶端快取（client-side caching）的概念是：應用程式行程在自己的記憶體中保留熱門值的副本，因此 GET 永遠不用跨網路。這比即使是在本地網路的 Redis 呼叫還要快上好幾個數量級，因為它完全避開了序列化、TCP 和伺服器的事件迴圈。明顯的問題是過期：如果另一個客戶端改變了該鍵，你的本地副本就是錯的，直到你察覺為止。Redis 用伺服器輔助的失效通道（invalidation channel）處理這點——伺服器記住每個客戶端快取了哪些鍵，並在那些鍵改變時推送失效訊息。這個機制叫客戶端追蹤（client tracking），用 CLIENT TRACKING ON 啟用，透過 RESP3（或在 RESP2 上用另一條連線的重新導向模式）運作。

在預設模式下，伺服器維護一張「鍵 → 讀過該鍵的客戶端 ID 集合」的表。當鍵被修改時，伺服器向每個追蹤中的客戶端傳送失效訊息。代價是伺服器上與被追蹤鍵數成正比的記憶體，這就是為什麼追蹤表有可設定的上限，也是為什麼 Redis 提供 BCAST 模式：客戶端不追蹤個別鍵，而是訂閱鍵字首，並接收任何符合那些字首的鍵的失效通知。BCAST 用精確度（你會收到從未快取過的鍵的失效通知）換取有界的伺服器記憶體和更簡單的記帳。

在生產環境中有些微妙之處會咬人。第一，失效訊息與指令回覆在同一條連線上傳遞，所以正在阻塞等待回覆的客戶端仍必須處理失效訊框——RESP3 的 push 型別正是為此存在。第二，如果連線中斷，伺服器會忘記你快取了什麼；客戶端必須假設整個本地快取都已過期並清空它。第三，失效在連線內是盡力而為：如果客戶端讀取緩慢，伺服器的輸出緩衝區會增長，Redis 最終可能關閉連線，這又意味著要全部清空。第四，過期的鍵也會傳送失效，所以基於 TTL 的失效和追蹤可以組合，但你不應該把過期當作唯一的失效路徑。

常見設計是兩層快取：一個行程內的本地對映（例如幾千個條目的 LRU），背後有 Redis 支撐，並啟用追蹤，讓本地對映能及時失效。本地對映吸收最熱的鍵，網路呼叫只在未命中時發生。棘手之處是你必須處理「失效在我計算新值時到達」的競態——標準修法是：在快取值旁記錄版本或時間戳，如果在計算期間有該鍵的失效到達，就丟棄剛計算出的值。沒有這個，你可能永遠快取一個過期值，而這正是客戶端快取本應避免的失敗模式。

最後，客戶端快取在伺服器上並非免費：追蹤表是真實的記憶體，而 BCAST 模式在每次寫入時仍花 CPU 匹配字首。當讀取遠多於寫入，且同一行程反覆讀取同樣的鍵時，它才划算——組態資料、功能旗標、產品目錄、使用者個人檔案片段。對於不斷改變或每請求只讀一次的鍵，它不適合，因為你付了追蹤開銷卻沒有重用。在廣泛啟用追蹤之前，先量測本地快取的命中率；命中率 20% 的本地快取大多是開銷。

## Key Takeaway

Client-side caching trades server memory and a push channel for near-zero-latency reads, and it only pays off when hot keys are read repeatedly by the same process.

## Related Concepts
- RESP3 push messages
- Cache invalidation races

## Diagram
```mermaid
flowchart TD
    A[App keeps hot value in local memory] --> B[GET served without network]
    B --> C[CLIENT TRACKING ON]
    C --> D[Server records key to client IDs]
    D --> E[Another client modifies key]
    E --> F[Server sends invalidation push]
    F --> G[App marks local copy stale]
    G --> H[App refetches or flushes cache]
```
