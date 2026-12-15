---
title: "2026-12-15 - Redis - Learning Point 148"
tags:
  - learning
  - redis
created: 2026-12-15
---

# Deleting Redis from Your Architecture: How to Migrate Away Without a Big Bang

## English

Teams add Redis quickly and remove it slowly. The usual reason is that a cache, a session store, a rate limiter, a leaderboard, and a job queue have all quietly accumulated in the same instance, each with different durability requirements and different owners. Before you can delete anything you need an inventory: which keys are reconstructible from a source of truth, which are the only copy of something, and which are being watched by a feature nobody remembers building. A keyspace audit — sampling keys by prefix with SCAN, then grouping them by naming convention — usually reveals that a handful of prefixes carry almost all the risk.

Some roles are easy to remove. A read-through cache can be replaced by an application-level cache, a database materialized view, or simply by making the query fast enough that caching is unnecessary. A rate limiter can move to the API gateway or to a database-backed token bucket if the throughput is low. Others are hard: distributed locks, deduplication sets, and counters that assume atomicity have no drop-in replacement, and moving them means accepting a different consistency model or introducing a real coordination service.

The migration itself is a traffic-shifting exercise, not a cutover. The safe pattern is dual-write with read-from-old: write to both the old Redis path and the new store, read from Redis, and compare results in the background to find discrepancies. Once the comparison is clean for long enough, flip reads to the new store while still writing to both, then stop writing to Redis. At every stage the old path is a rollback that takes seconds rather than hours.

Watch for the failure modes that only appear when Redis is gone. Code paths that silently swallowed Redis timeouts may now surface database errors instead. Session data that lived in Redis with a TTL now needs an explicit expiry in the new store, and a forgotten expiry is a data-retention problem, not just a bug. Rate limits that were approximate because of eviction may suddenly become exact, which can break assumptions in load tests.

Finally, resist the urge to keep Redis 'just for the cache'. A small cache is cheap and useful; a small Redis that still holds a lock and a queue is a dependency with an on-call rotation. The honest question is not whether Redis is good — it usually is — but whether each individual use of it earns the operational cost of the whole instance.

## 中文

團隊加入 Redis 很快，移除它卻很慢。常見原因是快取、session 儲存、速率限制器、排行榜和任務佇列都悄悄累積在同一個實例裡，而它們各有不同的持久性需求和不同的負責人。在刪除任何東西之前，你需要一份清單：哪些鍵可以從真實來源重建、哪些是某樣東西的唯一副本、哪些正被一個沒人記得是誰做的功能監看著。一次鍵空間盤點——用 SCAN 依前綴抽樣鍵，再依命名慣例分組——通常會揭露：少數幾個前綴承擔了幾乎全部的風險。

有些角色很容易移除。直通式快取可以換成應用層快取、資料庫物化檢視，或者乾脆把查詢優化到不需要快取。速率限制器在吞吐量不高的情況下，可以搬到 API 閘道或資料庫支撐的令牌桶。其他角色則很難：分散式鎖、去重集合、以及依賴原子性的計數器沒有現成替代品，搬移它們意味著接受不同的共識模型，或引入真正的協調服務。

遷移本身是一場流量轉移的演練，而不是一次硬切換。安全的模式是雙寫、讀舊：同時寫入舊的 Redis 路徑和新的儲存，從 Redis 讀取，並在背景比對結果以找出差異。等比對乾淨得足夠久之後，把讀取切到新儲存而仍雙寫，最後停止寫入 Redis。在每一個階段，舊路徑都是一個只需幾秒而非幾小時的回滾方案。

要留意那些只有 Redis 消失後才會出現的失效模式。過去默默吞掉 Redis 逾時的程式路徑，現在可能浮現資料庫錯誤。原本放在 Redis 裡帶 TTL 的 session 資料，現在需要在新儲存裡明確設定過期，而忘記設定過期是資料保留問題，不只是個 bug。過去因為淘汰而只是近似的速率限制，可能突然變得精確，這會打破壓力測試裡的假設。

最後，別抱著「就留著當快取吧」的念頭。一個小快取便宜又有用；一個還背著鎖和佇列的小 Redis，則是一個要輪值待命的依賴。誠實的問題不是 Redis 好不好——它通常很好——而是它的每一個用途，是否都值得整個實例的維運成本。

## Key Takeaway

Removing Redis is a staged traffic migration with dual-writes and background comparison, and the real blocker is rarely the cache — it is the locks, counters, and queues nobody inventoried.

## Related Concepts
- Dual-write migration patterns
- Keyspace audit with SCAN

## Diagram
```mermaid
flowchart TD
    A[Inventory Keys by Prefix] --> B[Classify by Durability]
    B --> C[Easy Roles Replace]
    B --> D[Hard Roles Redesign]
    C --> E[Dual Write Read Old]
    D --> E
    E --> F[Compare Results Background]
    F --> G[Flip Reads New Store]
    G --> H[Stop Writing Redis]
```
