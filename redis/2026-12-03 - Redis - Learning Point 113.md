---
title: "2026-12-03 - Redis - Learning Point 113"
tags:
  - learning
  - redis
created: 2026-12-03
---

# Choosing Between Redis and a Real Database: The Source-of-Truth Question

## English

The single most consequential design decision with Redis is not which data structure to use — it is whether Redis is allowed to be the only place a piece of data lives. A cache is a copy that can be thrown away; a source of truth is the original that cannot. Redis can play either role, but the operational consequences are completely different, and mixing them up is how teams lose data.

When Redis is a cache, the failure mode is benign in principle: Redis goes away, requests fall through to the database, the database gets slower, and you may need to protect it with request coalescing or a circuit breaker. Eviction is fine — losing keys is the point. This is the classic cache-aside pattern: read from Redis, on a miss read from the database and write back, with a TTL as a safety net against stale data. The hard parts are stampedes (many clients missing the same key at once) and invalidation (making sure the cache does not serve a value the database has already changed).

When Redis is a source of truth, every one of those properties flips. Eviction is now data loss, so maxmemory-policy must be noeviction and you must monitor memory headroom. Persistence is not an optimisation but a contract, so you need AOF with an appropriate fsync policy, or RDB plus replication, and you must understand what each promises. A failover that loses the last few writes is acceptable for a cache and unacceptable for a ledger. Redis offers durability, but the guarantees are weaker than a relational database's: asynchronous replication means a primary can acknowledge a write that a replica never receives before the primary dies.

The middle ground is where most systems actually live, and it is worth naming explicitly. A session store, a rate-limit counter, a distributed lock, a leaderboard — these are data whose loss is annoying but recoverable, or whose value decays so fast that durability is moot. A shopping cart is a good example: losing a cart is bad, so you persist it, but you also accept that a rare failover might lose the last few seconds of edits. The honest question is not "can Redis be durable?" but "what is the cost of losing the last N seconds of this data, and is that cheaper than the cost of a slower write path?"

A useful discipline: write down, per key family, whether it is a cache (evictable, TTL'd, reconstructible) or a record (persisted, no eviction, backed up). If a key family does not fit cleanly, that is a signal the design is confused. And remember that the answer can change over time — a prototype that treats Redis as a database is fine until it becomes production, at which point the durability question becomes real.

## 中文

使用 Redis 時最具影響力的設計決定，不是選哪種資料結構——而是某份資料是否只准存在於 Redis 一處。快取是一份可以丟棄的副本；真相來源（source of truth）則是不可丟棄的正本。Redis 可以扮演任何一個角色，但營運後果截然不同，把兩者混淆就是團隊丟失資料的方式。

當 Redis 是快取時，故障模式原則上是良性的：Redis 消失，請求落到資料庫，資料庫變慢，你可能需要用請求合併或斷路器來保護它。淘汰（eviction）沒有問題——丟失鍵正是它的本意。這就是經典的 cache-aside 模式：從 Redis 讀，未命中時從資料庫讀並寫回，以 TTL 作為防止陳舊資料的安全網。難處在於雪崩（stampede，眾多客戶端同時未命中同一個鍵）與失效（invalidation，確保快取不會提供資料庫已改動的值）。

當 Redis 是真相來源時，上述每一項性質都反轉。淘汰現在等同資料丟失，所以 maxmemory-policy 必須是 noeviction，而你必須監控記憶體餘裕。持久化不再是最佳化而是契約，所以你需要配合適 fsync 策略的 AOF，或 RDB 加複製，並且要明白各自承諾什麼。一次故障轉移丟失最後幾筆寫入，對快取可接受，對帳簿則不可接受。Redis 提供永續性，但保證比關聯式資料庫弱：非同步複製意味著主節點可以確認一筆副本從未收到的寫入，然後主節點就死掉。

中間地帶才是大多數系統真正所在之處，值得明確命名。會話儲存、限流計數器、分散式鎖、排行榜——這些資料丟失雖討厭但可復原，或其價值衰減得很快，令永續性變得無關緊要。購物車是很好的例子：丟失購物車很糟，所以你把它持久化，但你也接受罕見的故障轉移可能丟失最後幾秒的編輯。誠實的問題不是「Redis 能否持久？」，而是「丟失這份資料最後 N 秒的代價是多少，是否比寫入路徑變慢的代價更低？」

一個有用的紀律：按鍵族逐一寫下它是快取（可淘汰、有 TTL、可重建）還是記錄（持久化、不淘汰、有備份）。若某鍵族無法乾淨歸類，那就是設計混亂的訊號。並要記住答案會隨時間改變——把 Redis 當資料庫用的原型沒問題，直到它變成生產系統，屆時永續性問題就變得真實。

## Key Takeaway

Decide per key family whether Redis is a disposable cache or a durable record, because that single choice dictates eviction, persistence, and failover requirements.

## Related Concepts
- Cache-Aside Pattern
- Durability Spectrum

## Diagram
```mermaid
flowchart TD
    A[Data Question] --> B[Only Copy]
    A --> C[Disposable Copy]
    B --> D[Source of Truth]
    C --> E[Cache]
    D --> F[No Eviction AOF Durable]
    E --> G[Eviction TTL Cache Aside]
    F --> H[Data Loss Risk]
    G --> I[Benign Failover]
```
