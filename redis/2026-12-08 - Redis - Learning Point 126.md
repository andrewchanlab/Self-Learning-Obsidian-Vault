---
title: "2026-12-08 - Redis - Learning Point 126"
tags:
  - learning
  - redis
created: 2026-12-08
---

# The In-Memory Store as a Shared Cache in Front of a Slow Database: Cache-Aside in Practice

## English

Most Redis deployments are not the source of truth — they sit in front of a slower database (Postgres, MySQL, an HTTP API) and absorb the reads that would otherwise hammer it. The dominant pattern is called cache-aside: the application checks Redis first, and on a miss it reads from the database, writes the result into Redis with a TTL, and returns it. The cache is not consulted by the database; the application is the one that decides what to store and when to invalidate. This is simple, but it puts the correctness burden squarely on your code.

The subtle part is invalidation. Suppose a user updates their profile. You write the new row to the database, then either delete the Redis key (so the next read repopulates it) or overwrite it with the new value. Both are correct in isolation, but the order matters: if you delete the key first and then write the database, a concurrent reader can see the miss, read the stale database row, and repopulate Redis with the old value — a race that leaves the cache permanently stale until the TTL expires. The safer order is database-write then cache-delete, and even then you accept a small window where a reader might briefly see the old value.

A TTL is your safety net, not your strategy. Even if invalidation is imperfect, a TTL bounds how long stale data can survive, so a bug in your invalidation logic degrades gracefully instead of permanently. Pick TTLs based on how much staleness the business can tolerate: a product catalog might accept minutes, a bank balance almost none. A common mistake is to set a very long TTL to maximise hit rate and then discover that one missed invalidation poisons the cache for hours.

Hit rate is the metric that matters. If 95 percent of reads hit Redis, your database sees one-twentieth of the traffic. If the hit rate is 60 percent, you have added a network hop to 40 percent of requests and gained little. Cache-aside works best for read-heavy, tolerance-for-staleness workloads — user profiles, product pages, configuration — and badly for data that must be perfectly fresh or is written as often as it is read.

Finally, remember that a cache miss under load is not free: many clients hit the database at once when a hot key expires, a stampede. Mitigations include jittered TTLs (so keys don't all expire together), a short lock so only one client repopulates, or serving slightly stale data while a background refresh runs. The pattern is easy to start and hard to get right at scale — which is exactly why it deserves deliberate design.

## 中文

大多數 Redis 部署都不是真相來源——它們坐在較慢的資料庫（Postgres、MySQL、HTTP API）前面，吸收本來會壓垮資料庫的讀取流量。最主流的模式叫 cache-aside（旁路快取）：應用程式先查 Redis，未命中時才讀資料庫，把結果寫回 Redis 並設定 TTL，然後回傳。資料庫不會主動查快取；是應用程式決定要存什麼、何時失效。這很簡單，但正確性的責任完全落在你的程式碼上。

微妙之處在於失效。假設使用者更新個人資料：你先寫資料庫，再刪掉 Redis 的鍵（讓下一次讀取重新填充），或用新值覆蓋。兩者在孤立看都正確，但順序有講究：若你先刪鍵、再寫資料庫，並行的讀者可能看到未命中、讀到資料庫的舊資料、把舊值寫回 Redis——這個競態會讓快取一直保持舊值，直到 TTL 到期。較安全的順序是先寫資料庫、再刪快取；即使如此，仍要接受讀者可能短暫看到舊值的窗口。

TTL 是安全網，不是策略。即使失效邏輯不完美，TTL 也限制了舊資料能存活多久，讓失效程式的 bug 優雅降級，而不是永久汙染。TTL 長短取決於業務能容忍多少過時：商品目錄可以容忍幾分鐘，銀行餘額幾乎不行。常見錯誤是把 TTL 設得很長以提高命中率，結果一次漏掉的失效就毒害快取好幾個小時。

命中率才是關鍵指標。若 95% 的讀取命中 Redis，資料庫只看到二十分之一的流量；若命中率只有 60%，你等於為 40% 的請求多加了一趟網路往返，卻幾乎沒換到什麼。Cache-aside 最適合讀多寫少、能容忍過時的工作負載——使用者資料、商品頁、設定——最不適合必須絕對新鮮、或讀寫頻率相當的資料。

最後，高負載下的快取未命中不是免費的：熱鍵一過期，大量客戶端同時打向資料庫，這就是快取雪崩（stampede）。緩解方法包括 TTL 加隨機抖動（避免所有鍵同時過期）、用短暫的鎖讓只有一個客戶端重新填充，或先回傳稍舊的資料、背景再刷新。這個模式起步容易、規模化後難做對——正因如此，它值得刻意設計。

## Key Takeaway

Cache-aside puts correctness in your application's hands: write the database first, delete the cache second, and always keep a TTL as a safety net.

## Related Concepts
- Cache invalidation ordering
- Cache stampede mitigation

## Diagram
```mermaid
flowchart TD
    A[App Read Request] --> B{Check Redis}
    B -->|Hit| C[Return Cached Value]
    B -->|Miss| D[Read From Database]
    D --> E[Write Value To Redis With TTL]
    E --> C
    F[App Write Request] --> G[Write Row To Database]
    G --> H[Delete Redis Key]
    H --> I[Next Read Repopulates]
```
