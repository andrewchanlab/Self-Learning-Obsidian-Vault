---
title: "2026-12-14 - Redis - Learning Point 146"
tags:
  - learning
  - redis
created: 2026-12-14
---

# Scripting vs Functions vs Transactions: Choosing the Right Atomicity Tool

## English

Redis offers three different ways to make several operations behave as one unit, and they are not interchangeable. MULTI/EXEC (a transaction) queues commands on the client and sends them together, but the server executes them one after another with no other client's commands interleaved. Crucially, a transaction cannot read a value and branch on it: you cannot say "if this counter is below N, increment it" inside MULTI/EXEC, because the decision must be made before the commands are sent. WATCH gives you optimistic locking, but it fails and retries rather than deciding server-side.

Lua scripting (EVAL, EVALSHA) runs a script on the server atomically. Inside the script you can read a key, compute, and write, all without any other command running in between. This is the right tool for read-modify-write logic that must be atomic, such as a rate limiter that increments a counter and sets an expiry only on the first increment. The catch is that the script runs on the single-threaded event loop, so a slow script blocks everything. Scripts are also cached by SHA1 digest, and EVALSHA fails with NOSCRIPT if the cache was flushed, which is why clients typically fall back to EVAL on that error.

Redis Functions (FUNCTION LOAD, FCALL) were introduced in Redis 7 as a more durable form of server-side code. Instead of sending the script body with every call, you load a library once, and it persists in the RDB and is replicated to replicas, so a failover does not lose it. Functions also get their own namespace and can be managed with FUNCTION LIST, FUNCTION DUMP, and FUNCTION RESTORE. The tradeoff is that library management is an operational concern: you must deploy, version, and clean up libraries, and a bug in a library affects every caller.

A useful decision rule: use MULTI/EXEC when you only need to batch writes with no conditional logic; use WATCH when you can tolerate optimistic retries; use Lua or Functions when the logic must read and decide atomically on the server. Functions are preferable to scripts when the logic is long-lived and shared across many clients, because they survive restarts and are managed like schema rather than embedded in application code.

All three share a common hazard: they run on the event loop, so their cost is your latency. A transaction with a thousand commands, a script with a loop over a large set, or a function that scans keys will stall every client. Measure execution time, keep the work small, and remember that atomicity is a guarantee about interleaving, not about speed.

## 中文

Redis 提供三種不同方式讓多個操作表現為一個單位，而它們並非可互換。MULTI/EXEC（事務）在客戶端排隊命令並一起送出，但伺服器會依序執行它們，中間不會插入其他客戶端的命令。關鍵在於，事務無法讀取一個值並據此分支：你不能在 MULTI/EXEC 內說「若此計數器低於 N 就遞增」，因為決策必須在命令送出前就做好。WATCH 提供樂觀鎖，但它會失敗並重試，而不是在伺服器端做決定。

Lua 腳本（EVAL、EVALSHA）在伺服器上原子地執行腳本。腳本內你可以讀取鍵、計算、寫入，全程不會有其他命令插進來。這正是必須原子的讀取-修改-寫入邏輯的正確工具，例如只有在第一次遞增時才設定到期時間的速率限制器。陷阱在於腳本跑在單執行緒事件迴圈上，慢腳本會阻塞一切。腳本也會以 SHA1 摘要快取，若快取被清空，EVALSHA 會以 NOSCRIPT 失敗，因此客戶端通常會在此錯誤時回退到 EVAL。

Redis Functions（FUNCTION LOAD、FCALL）在 Redis 7 引入，是更持久的伺服器端程式碼形式。你不必每次呼叫都送出腳本本體，而是載入一次函式庫，它會持久化於 RDB 並複製到 replica，因此 failover 不會遺失。Functions 也有自己的命名空間，可用 FUNCTION LIST、FUNCTION DUMP、FUNCTION RESTORE 管理。取捨是函式庫管理成為維運關注點：你必須部署、版本化與清理函式庫，而函式庫中的一個 bug 會影響所有呼叫者。

一個實用的決策規則：若只需批次寫入而無條件邏輯，用 MULTI/EXEC；若能容忍樂觀重試，用 WATCH；若邏輯必須在伺服器端原子地讀取並決定，用 Lua 或 Functions。當邏輯長期存在且被多個客戶端共用時，Functions 優於腳本，因為它們能挺過重啟，且像 schema 一樣被管理，而不是嵌在應用程式碼中。

三者共有同一個風險：它們都跑在事件迴圈上，成本就是你的延遲。一個含上千命令的事務、一個對大型集合迴圈的腳本，或一個掃描鍵的函式，都會讓每個客戶端停頓。要量測執行時間、保持工作小巧，並記住原子性是對交錯的保證，而不是對速度的保證。

## Key Takeaway

MULTI/EXEC batches writes but cannot branch on data, Lua and Functions run atomically on the server but block the event loop, and Functions are the durable, manageable evolution of scripts for long-lived logic.

## Related Concepts
- WATCH optimistic locking
- Redis Functions lifecycle

## Diagram
```mermaid
flowchart TD
    A[Client request] --> B{Need atomic multi step}
    B -->|No| C[Plain commands]
    B -->|Yes| D{Read then branch}
    D -->|No| E[MULTI EXEC queue]
    D -->|Yes| F{Code durability}
    F -->|Ephemeral| G[Lua EVAL EVALSHA]
    F -->|Durable| H[Redis Functions FCALL]
    E --> I[Server runs queued block]
    G --> I
    H --> I
```
