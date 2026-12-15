---
title: "2026-12-15 - Redis - Learning Point 147"
tags:
  - learning
  - redis
created: 2026-12-15
---

# Cache Warming and Cold-Start Behaviour: What Happens Before Your Cache Is Useful

## English

A cache in front of a slow database is only as good as the fraction of requests it answers. On a freshly restarted or newly deployed Redis instance, the keyspace is empty, so every request misses, hits the database, and then writes the result back. This is the cold-start thundering herd: the database sees the full production read rate with none of the filtering a warm cache normally provides, and latency spikes exactly when your deployment is least able to absorb it. The classic mitigation is warming: replaying the most popular keys (often derived from an access log or a top-N report) into Redis before routing live traffic to it. The catch is that warming only works if you know the hot set, and the hot set drifts.

Two subtler problems hide behind warming. First, a warm-up script that inserts millions of keys one command at a time is itself a load problem; pipelining or a bulk-load path avoids paying a round trip per key. Second, warming with the wrong TTLs recreates the stampede later — if you load 500,000 keys that all expire at the same second, you have simply scheduled the cold start for a later date. Jittering expiry times across a window spreads the refill work out.

A related pattern is probabilistic early refresh: instead of waiting for a key to expire and then letting one unlucky request pay the database round trip, a small percentage of requests that find a key close to expiry refresh it early, so the cache never actually goes cold for hot items. This trades a little extra read traffic for a much smoother latency profile.

It also helps to think about what a warm cache does not fix. If the underlying query is slow, warming just moves the pain to the moment the key expires. If the working set is larger than the memory budget, warming fills the cache with items that will be evicted before anyone reads them again, and the eviction policy may push out genuinely hot keys. Warming is a latency technique, not a capacity technique.

Finally, consider graceful degradation: during the first minutes after a deploy, it is often better to serve slightly stale data (from a previous instance, or from a local in-process cache) than to let every request pile onto the database. Deciding in advance how long you are willing to serve stale data is a design decision, and it is much cheaper to make it on a whiteboard than during an incident.

## 中文

放在慢速資料庫前面的快取，其價值完全取決於它能回答多少比例的請求。在一臺剛重啟或剛部署的 Redis 例項上，鍵空間是空的，所以每個請求都會未命中、打到資料庫，然後把結果寫回快取。這就是冷啟動的驚群效應（thundering herd）：資料庫承受完整的生產讀取速率，卻得不到暖快取平常提供的過濾效果，而延遲尖峰正好出現在你的部署最無力承受的時刻。經典的緩解方法是預熱：在把正式流量導向 Redis 之前，先把最熱門的鍵（通常來自存取日誌或 top-N 報表）重播進去。問題是，預熱只有在你知道熱門集合時才有效，而熱門集合會漂移。

預熱背後還藏著兩個更微妙的問題。第一，一個逐條命令插入數百萬個鍵的預熱指令碼，本身就是一個負載問題；使用管線化（pipelining）或大量載入路徑，可以避免每個鍵都付一次往返延遲。第二，用錯誤的 TTL 預熱，等於把驚群效應預約到未來——如果你載入了五十萬個全部在同一秒過期的鍵，你只是把冷啟動排到了另一個日期。把過期時間在一個時間窗內隨機打散，可以把重新填充的工作攤平。

另一個相關模式是機率式提前重新整理：與其等鍵過期後讓某個倒楣的請求去付資料庫往返的代價，不如讓一小部分發現鍵即將過期的請求提前重新整理它，於是熱門專案永遠不會真正變冷。這用一點額外的讀取流量，換來平順得多的延遲曲線。

也值得思考暖快取「不能」解決什麼。如果底層查詢本身很慢，預熱只是把痛苦推到鍵過期的那一刻。如果工作集大於記憶體預算，預熱會把一堆在被人再次讀取前就被淘汰的專案塞進快取，而淘汰策略可能反而把真正熱門的鍵擠出去。預熱是延遲技術，不是容量技術。

最後，考慮優雅降級：在部署後的頭幾分鐘，服務稍微過時的資料（來自舊例項或行程內本機快取），往往比讓所有請求堆到資料庫上好得多。事先決定你願意服務多舊的資料，是一個設計決策，而在白板上做這個決定，遠比在事故現場做便宜得多。

## Key Takeaway

A cold cache is a load problem disguised as a latency problem, so warming, jittered TTLs, and an explicit staleness budget matter more than the cache's steady-state hit rate.

## Related Concepts
- Cache stampede mitigation
- Cache-aside pattern

## Diagram
```mermaid
flowchart TD
    A[Fresh Redis Empty] --> B[Requests Miss Cache]
    B --> C[Database Hit At Full Rate]
    C --> D[Write Result To Redis]
    D --> E[Warm Cache Filters Reads]
    E --> F[Warm Up Top Keys]
    F --> G[Pipeline Bulk Load]
    G --> H[Jitter Expiry Times]
```
