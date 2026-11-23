---
title: "2026-11-22 - Redis - Learning Point 78"
tags:
  - learning
  - redis
created: 2026-11-22
---

# Redis Functions: Server-Side Code That Outlives the Connection

## English

Lua scripting in Redis has a well-known weakness: the script text travels with every EVAL call, and the script cache is volatile — a restart, a failover to a replica, or a SCRIPT FLUSH wipes it, and the next EVAL must resend the source. Redis Functions, introduced in Redis 7.0, solve this by making the code itself a persisted, named part of the dataset. You load a library once with FUNCTION LOAD, giving it a name and an engine (currently 'LUA'), and thereafter call FCALL <function> <numkeys> [keys...] [args...], where a function belonging to a library is addressed as <libname>.<functionname>. Because the library is replicated to replicas and written into the AOF/RDB, it survives restarts and failovers without the client resending anything.

The second gain is naming and structure. Inside a library you register one or more functions with redis.register_function, each with its own name and optional flags. That means you can version your server-side logic, ship a library called 'inventory_v2', and call individual functions by intent — FCALL inventory_v2.reserve 2 item:42 item:43 3 — instead of an opaque script body. Keys are still declared explicitly (the numkeys argument) so that Redis Cluster can check that all keys hash to the same slot before execution; violating that check fails fast rather than silently reading the wrong node.

There are also semantic differences from EVAL worth knowing. Functions run in a read-only or read-write mode that you can declare per function, and a function marked 'no-writes' can be executed on a read-only replica, which is something plain EVAL cannot promise. Functions also get a stricter, more predictable isolation: they cannot create new keys with nondeterministic names unless the effect is deterministic, and Redis enforces that the function only touches the keys it declared. These constraints exist so that replication and AOF replay stay correct — a function that wrote to a random key would diverge between primary and replica.

Operationally, think of a library as a small deployment artifact. You manage it with FUNCTION LIST (see what is loaded), FUNCTION DUMP (serialize a library for backup or transfer), FUNCTION RESTORE (load it elsewhere), and FUNCTION DELETE. Because the library is part of the dataset, a restore of an RDB into a fresh server brings the functions with it — which is convenient but also a security consideration: loading a snapshot from an untrusted source also loads executable server-side code. Treat FUNCTION LOAD with the same care you would treat deploying application code.

When should you reach for Functions over Lua scripts? If the logic is stable, called from many services, and you want a single source of truth that survives restarts and is versioned alongside your data, Functions are the better fit. If the logic is a one-off, generated per request, or must vary its behavior based on input in a way that changes the code itself, EVAL with EVALSHA and a warm script cache remains simpler. In both cases the atomicity guarantee is the same: the whole function runs without interleaving other commands.

## 中文

Redis 的 Lua 腳本有一個眾所周知的弱點：腳本原文每次 EVAL 都要隨請求傳送，而腳本快取是易失的——重啟、故障轉移到副本、或執行 SCRIPT FLUSH 都會清空它，下一次 EVAL 就必須重傳原始碼。Redis 7.0 引入的 Redis Functions 正是為了解決這個問題：它把程式碼本身變成資料集中具名且持久化的一部分。你用 FUNCTION LOAD 載入一次程式庫，給它一個名字和一個引擎（目前是 'LUA'），之後就用 FCALL <function> <numkeys> [keys...] [args...] 呼叫，其中屬於某個程式庫的函式寫成 <libname>.<functionname>。由於程式庫會被複製到副本並寫入 AOF/RDB，它能跨越重啟與故障轉移存活下來，客戶端不需重送任何東西。

第二個好處是命名與結構。在程式庫內，你用 redis.register_function 註冊一個或多個函式，每個都有自己的名字和可選旗標。這意味著你可以為伺服器端邏輯做版本管理，出一個叫 'inventory_v2' 的程式庫，然後按意圖呼叫個別函式——FCALL inventory_v2.reserve 2 item:42 item:43 3——而不是一段不透明的腳本內容。鍵仍然要明確宣告（numkeys 參數），好讓 Redis Cluster 在執行前檢查所有鍵是否落在同一個雜湊槽；違反這個檢查會快速失敗，而不是默默讀到錯誤的節點。

還有一些與 EVAL 不同的語意值得知道。函式可以按函式宣告以唯讀或讀寫模式執行，而被標記為 'no-writes' 的函式可以在唯讀副本上執行，這是單純 EVAL 無法保證的。函式也有更嚴格、更可預測的隔離：除非效果是確定性的，否則它不能建立名稱不確定的新鍵，而且 Redis 會強制函式只碰它宣告過的鍵。這些限制的存在是為了讓複製與 AOF 重放保持正確——一個寫入隨機鍵的函式會讓主節點與副本產生分歧。

在營運層面，把程式庫想成一個小型部署產物。你用 FUNCTION LIST（看載入了什麼）、FUNCTION DUMP（序列化程式庫以便備份或傳輸）、FUNCTION RESTORE（在別處載入）、以及 FUNCTION DELETE 來管理它。因為程式庫是資料集的一部分，把 RDB 還原到全新伺服器時，函式也會一起被帶過去——這很方便，但也是個安全考量：載入來自不可信來源的快照，等於也載入了可執行的伺服器端程式碼。請用對待部署應用程式碼的同等的謹慎來對待 FUNCTION LOAD。

什麼時候該用 Functions 而不是 Lua 腳本？如果邏輯穩定、被許多服務呼叫，而且你想要一個能跨越重啟、與資料一起做版本管理的單一真相來源，Functions 是更好的選擇。如果邏輯是一次性的、每次請求才產生、或必須依輸入改變行為到連程式碼本身都會變，那麼搭配已預熱腳本快取的 EVAL 加 EVALSHA 仍然比較簡單。兩種情況下原子性保證都一樣：整個函式執行期間不會插入其他命令。

## Key Takeaway

Redis Functions make server-side logic a persisted, named, versioned part of the dataset, so it survives restarts and failovers and can be called by intent with FCALL instead of resending script text.

## Related Concepts
- Lua Scripting: Atomic Multi-Step Operations
- Persistence: RDB Snapshots vs AOF, and Replication

## Diagram
```mermaid
flowchart TD
    A[Client writes library] --> B[FUNCTION LOAD libname LUA]
    B --> C[Library persisted in dataset]
    C --> D[Replicated to replicas]
    C --> E[Written to AOF and RDB]
    D --> F[Survives restart and failover]
    E --> F
    F --> G[FCALL function numkeys keys args]
    G --> H[Redis checks keys same slot and declared]
```
