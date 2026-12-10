---
title: "2026-12-08 - Redis - Learning Point 128"
tags:
  - learning
  - redis
created: 2026-12-08
---

# Redis as a Coordination Primitive: Rate Limiters, Deduplication, and Distributed Counters

## English

Because Redis is a single, shared, atomic point that every process can reach, it is often used not to store business data but to coordinate between processes that otherwise cannot see each other. Three patterns come up constantly in production and are worth understanding as a family.

A rate limiter built on Redis is the simplest example. One common approach is a fixed window: the key is something like `ratelimit:user:42:2024-06-01T12:34`, and each request runs INCR on that key with an EXPIRE set the first time. When the counter exceeds the limit, you reject. INCR is atomic, so concurrent requests from many app servers all increment the same counter without stepping on each other — a property no in-process counter can offer. A more sophisticated variant, the sliding window, uses a sorted set where each request is a member scored by its timestamp, and you trim old members with ZREMRANGEBYSCORE before counting. The trade-off is memory per user versus accuracy at the window boundary.

Deduplication is a related use. Suppose a webhook can be delivered more than once, or a message queue gives you at-least-once semantics. You can call SET with the NX option and a TTL on a key derived from the event ID: if the SET succeeds, this is the first time you have seen the event and you process it; if it fails, you skip. SET NX is atomic, so two workers racing on the same event cannot both succeed. The TTL bounds how long you remember, which is fine because duplicates arrive within seconds or minutes, not days.

Distributed counters and gauges fall into the same category. A shared page-view counter, a per-tenant quota, a global sequence number — anything where multiple processes need to agree on a single number — maps naturally onto INCR and DECR. The key insight is that the value is not interesting as data; it is interesting as a meeting point. If Redis is down, the coordination is down, which is why these patterns need a fallback: fail open (allow the request, log the miss) or fail closed (reject), depending on which failure your business prefers.

The common thread across all three is that Redis provides atomicity and a single shared view, and you build the semantics on top. That is also the limitation: Redis is a single point of coordination, so its availability becomes your availability. If you need coordination that survives Redis being unreachable, you need a different design — local approximations, idempotent downstream operations, or a system with stronger guarantees. Redis makes coordination easy; it does not make it free.

## 中文

因為 Redis 是每個行程都能觸達的單一、共享、原子的點，它常被用來協調彼此看不見的行程，而不是儲存業務資料。有三種模式在生產環境中反覆出現，值得當作一個家族來理解。

以 Redis 實作的限流器是最簡單的例子。常見做法是固定視窗：鍵長得像 `ratelimit:user:42:2024-06-01T12:34`，每個請求對該鍵執行 INCR，第一次時設定 EXPIRE。計數超過上限就拒絕。INCR 是原子的，所以來自多臺應用伺服器的並行請求都會遞增同一個計數器而不互相踩踏——這是行程內計數器給不了的性質。更精緻的變體是滑動視窗：用有序集合，每個請求是一個成員、以其時間戳為分數，計數前先用 ZREMRANGEBYSCORE 修剪舊成員。代價是每個使用者的記憶體佔用，換取視窗邊界上的準確度。

去重是相關的用途。假設 webhook 可能被投遞多次，或訊息佇列給你至少一次（at-least-once）語意。你可以對由事件 ID 衍生的鍵呼叫帶 NX 選項與 TTL 的 SET：若 SET 成功，代表這是你第一次看到該事件，就處理它；若失敗，就跳過。SET NX 是原子的，所以兩個 worker 對同一事件競爭時不可能都成功。TTL 限制了你記住多久，這沒問題，因為重複通常在幾秒或幾分鐘內到達，而不是幾天。

分散式計數器與儀表也屬於同一類。共享的頁面瀏覽計數、每個租戶的配額、全域序列號——任何多行程需要對單一數字達成一致的地方——都自然對應到 INCR 與 DECR。關鍵洞見是：這個值作為資料並不有趣，有趣的是它作為會合點。若 Redis 掛了，協調就掛了，所以這些模式需要退路：失敗時開放（允許請求、記錄未命中）或失敗時關閉（拒絕），取決於你的業務偏好哪種失敗。

三者共同的線索是：Redis 提供原子性與單一共享檢視，你在其上建構語意。這也是它的限制：Redis 是單一的協調點，它的可用性就成為你的可用性。若你需要能在 Redis 不可達時仍存活的協調，就得換設計——本地近似、冪等的下游操作，或具備更強保證的系統。Redis 讓協調變容易；它沒有讓協調變免費。

## Key Takeaway

Redis is often a coordination primitive rather than a data store — and because it is a single point, its availability becomes the availability of everything that depends on it.

## Related Concepts
- Sliding window rate limiting with sorted sets
- SET NX for idempotent deduplication

## Diagram
```mermaid
flowchart TD
    A[Process Requests] --> B[Shared Redis Atomic Key]
    B --> C{Pattern Choice}
    C --> D[Rate Limiter INCR EXPIRE]
    C --> E[Dedup SET NX TTL]
    C --> F[Counter INCR DECR]
    D --> G[Reject Or Allow]
    E --> H[Process Or Skip]
    F --> I[Agreed Value]
```
