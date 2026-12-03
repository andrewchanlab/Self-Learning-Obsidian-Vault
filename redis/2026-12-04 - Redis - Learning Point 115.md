---
title: "2026-12-04 - Redis - Learning Point 115"
tags:
  - learning
  - redis
created: 2026-12-04
---

# WATCH and Optimistic Locking: Coordination Without Blocking

## English

Suppose two clients both want to increment a counter that is stored not as a plain integer but as a field inside a hash, and the new value depends on the old one in a way INCR cannot express. You could use MULTI/EXEC, but a transaction alone does not protect you: MULTI queues commands and EXEC runs them atomically, yet if both clients read the old value before either writes, both compute the same new value and one update is lost. This is the classic read-modify-write race.

WATCH solves it optimistically. Before reading, the client issues WATCH on the keys it cares about. Redis records the current version of those keys. The client then reads, computes, and sends MULTI, the write commands, and EXEC. If any watched key was modified by anyone between WATCH and EXEC, EXEC aborts and returns a null reply instead of executing the queued commands. The client is expected to retry the whole read-compute-write cycle. No locks are held, and no client blocks another.

This is called optimistic concurrency control because it assumes conflicts are rare and only pays the cost when one actually happens. Compare it with pessimistic locking, where you would SET a lock key with NX and a TTL, forcing other clients to wait. Optimistic wins when contention is low and operations are short; pessimistic wins when contention is high, because repeated aborts under heavy contention waste work and can create a livelock where clients keep retrying and colliding.

A few semantics matter. WATCH is per-connection: it applies to the connection that issued it, and it is cleared by EXEC, by DISCARD, or by UNWATCH. A key that is modified and then restored to its original value still counts as modified — WATCH compares versions, not values. WATCH inside MULTI is an error; it must be issued before the transaction begins. And WATCH does not survive a reconnect, so a client that reconnects mid-transaction has lost its watch set.

In practice, WATCH is best for short, low-contention read-modify-write patterns where the computation cannot be expressed as a single atomic command. If your logic fits into INCR, HINCRBY, ZADD GT, SET NX, or a Lua script, prefer those — they are simpler and avoid retry loops entirely. Reach for WATCH when the computation is genuinely conditional on a value you must read first, and always pair it with a bounded retry loop so a pathological conflict pattern cannot spin forever.

## 中文

假設兩個客戶端都想遞增一個計數器，而這個計數器不是普通的整數，而是存在一個雜湊裡的某個欄位，且新值依賴舊值的方式是 INCR 表達不出來的。你可以用 MULTI/EXEC，但光靠事務保護不了你：MULTI 只是把指令排隊，EXEC 把它們原子地執行；但如果兩個客戶端都在對方寫入之前讀了舊值，兩者算出同一個新值，其中一次更新就丟失了。這就是經典的讀-改-寫競爭。

WATCH 用樂觀的方式解決它。在讀取之前，客戶端對它關心的鍵發出 WATCH，Redis 記錄這些鍵目前的版本。客戶端接著讀取、計算，然後送出 MULTI、寫入指令和 EXEC。如果在 WATCH 與 EXEC 之間有任何鍵被任何人修改過，EXEC 就會中止，回傳一個空回覆，而不是執行已排隊的指令。客戶端應該重試整個讀-計算-寫的循環。期間沒有持有任何鎖，也沒有任何客戶端阻塞另一個客戶端。

這叫樂觀併發控制，因為它假設衝突很少發生，只在真的發生時才付出代價。對比悲觀鎖：你會用 NX 和 TTL 去 SET 一個鎖鍵，強迫其他客戶端等待。衝突少、操作短的時候樂觀法勝出；衝突多的時候悲觀法勝出，因為高競爭下反覆中止會浪費工作，甚至可能造成活鎖——客戶端不斷重試、不斷碰撞。

有幾個語意要注意。WATCH 是連線層級的：它只對發出它的那條連線有效，而且會被 EXEC、DISCARD 或 UNWATCH 清除。一個鍵被修改後又還原成原本的值，仍然算被修改過——WATCH 比的是版本，不是值。在 MULTI 裡面 WATCH 是錯誤；它必須在事務開始之前發出。而且 WATCH 不會在重連後存活，所以如果客戶端在事務中途重連，它的 watch 集合就丟了。

實務上，WATCH 最適合短暫、低競爭的讀-改-寫模式，而且計算是無法用單一原子指令表達的。如果你的邏輯能塞進 INCR、HINCRBY、ZADD GT、SET NX 或 Lua 腳本，優先使用那些——它們更簡單，而且完全避開重試迴圈。當計算真的取決於你必須先讀到的某個值時，才動用 WATCH，並且永遠搭配一個有上限的重試迴圈，這樣病態的衝突模式才不會無限打轉。

## Key Takeaway

WATCH gives you optimistic concurrency: EXEC aborts if a watched key changed, so you retry the whole cycle instead of holding locks.

## Related Concepts
- MULTI/EXEC transactions
- Read-modify-write patterns

## Diagram
```mermaid
flowchart TD
    A[Client issues WATCH on keys] --> B[Redis records key versions]
    B --> C[Client reads value]
    C --> D[Client computes new value]
    D --> E[MULTI queues writes]
    E --> F[EXEC attempted]
    F --> G{Any watched key changed}
    G -->|No| H[Commands execute atomically]
    G -->|Yes| I[EXEC aborts null reply]
    I --> A
```
