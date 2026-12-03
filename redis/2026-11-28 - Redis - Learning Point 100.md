---
title: "2026-11-28 - Redis - Learning Point 100"
tags:
  - learning
  - redis
created: 2026-11-28
---

# Read-Modify-Write Without a Transaction: The GETSET Family and Optimistic Patterns

## English

A huge fraction of real Redis usage is read-modify-write: fetch a counter, add something, store it back. Redis gives you atomic single commands for the common cases — INCR, HINCRBY, ZINCRBY, APPEND, SETRANGE — and those are always preferable because they execute as one indivisible step inside the single-threaded event loop. But the moment your update depends on the old value in a way no built-in command covers, you are writing a read-modify-write across two round trips, and another client can interleave between them. Understanding exactly which commands are atomic, and what to do when none of them fit, is a core Redis skill.

The classic gap is compare-and-set on an arbitrary value: set the key to X only if it currently equals Y. Redis has no general CAS command, but it has WATCH, which makes a MULTI/EXEC block fail if a watched key changed. The pattern is: WATCH the key, GET it, decide in application code, then MULTI, SET, EXEC. If another client touched the key in between, EXEC returns nil and you retry. This is optimistic concurrency control — you assume no conflict, and pay a retry when you are wrong. It is cheap under low contention and can livelock under high contention, so it suits keys that are usually quiet.

For the specific pattern of "read the old value and write a new one in one step", Redis offers commands that return the previous value: GETSET (now deprecated in favour of SET with the GET option), GETDEL, and GETEX. `SET key newval GET` returns the old value and stores the new one atomically. `GETDEL` returns the value and deletes the key in one step — the correct way to consume a one-time token. `GETEX` reads and simultaneously adjusts the TTL. These exist precisely because the naive GET-then-SET pair is racy, and they are worth memorising: reaching for them removes a whole class of bug.

When the logic is genuinely multi-step — check a flag, then conditionally update two keys — the options narrow to three. A Lua script or a Redis Function runs server-side as one atomic unit, which is the most flexible answer and the one to reach for when the logic is stable. A MULTI/EXEC transaction batches commands but cannot branch on results, since commands are queued and executed together with no chance to inspect intermediate values. WATCH plus MULTI/EXEC gives you branching with conflict detection. The rule of thumb: if you can express it as one command, do; if you need branching and the logic is fixed, use a script; if you need branching and the logic changes often, use WATCH.

One more subtlety: atomicity is not isolation from errors. If a Lua script raises an error halfway through, earlier writes in that script are not rolled back — Redis scripts are atomic with respect to other clients but do not undo partial work. Design scripts so they validate all inputs before writing anything, and keep them short, since a slow script blocks every other client on that shard for its whole duration.

## 中文

真實的 Redis 用途中，很大一部分是讀取—修改—寫回：取出計數器、加點東西、存回去。對於常見情況，Redis 提供原子單指令——INCR、HINCRBY、ZINCRBY、APPEND、SETRANGE——這些永遠較可取，因為它們在單執行緒事件迴圈內以一個不可分割的步驟執行。但一旦你的更新依賴舊值，而沒有內建指令涵蓋這種依賴，你就是在兩次往返之間做讀取—修改—寫回，另一個客戶端可以在中間插入。清楚知道哪些指令是原子的、以及沒有指令合用時怎麼辦，是核心的 Redis 技能。

經典缺口是對任意值做比較並設定：只有當鍵目前等於 Y 時才設成 X。Redis 沒有通用的 CAS 指令，但有 WATCH，它令 MULTI/EXEC 區塊在被監視的鍵有變動時失敗。模式是：WATCH 該鍵、GET 它、在應用程式碼中判斷，然後 MULTI、SET、EXEC。若期間有另一個客戶端碰過該鍵，EXEC 回傳 nil，你就重試。這是樂觀並發控制——假設沒有衝突，猜錯時付一次重試。低競爭下便宜，高競爭下可能活鎖，所以適合通常安靜的鍵。

針對「一步內讀舊值並寫新值」這個特定模式，Redis 有會回傳舊值的指令：GETSET（現已被 SET 的 GET 選項取代）、GETDEL、GETEX。`SET key newval GET` 會原子地回傳舊值並存入新值。`GETDEL` 一步回傳值並刪除鍵——這是消費一次性 token 的正確方式。`GETEX` 讀取並同時調整 TTL。這些指令之所以存在，正因為天真的 GET 再 SET 組合是有競爭風險的，值得記住：改用它們就消除了一整類 bug。

當邏輯真正是多步驟——檢查旗標、再按條件更新兩個鍵——選項收窄到三個。Lua 腳本或 Redis Function 在伺服器端以一個原子單元執行，是最靈活的答案，也是邏輯穩定時該選的。MULTI/EXEC 事務批次處理指令，但無法依結果分支，因為指令是排隊後一起執行，沒有機會檢視中間值。WATCH 加 MULTI/EXEC 給你帶衝突偵測的分支能力。經驗法則：能表達成一條指令就做；需要分支而邏輯固定就用腳本；需要分支而邏輯常變就用 WATCH。

還有一個微妙之處：原子性不等於對錯誤的隔離。若 Lua 腳本中途拋錯，該腳本中先前的寫入不會回滾——Redis 腳本對其他客戶端而言是原子的，但不會撤銷部分工作。設計腳本時應先驗證所有輸入再寫入任何東西，並保持簡短，因為慢腳本會在其整個執行期間阻塞該分片上的所有其他客戶端。

## Key Takeaway

Prefer single atomic commands; when logic branches, choose between a server-side script (atomic, no rollback) and WATCH plus MULTI/EXEC (optimistic, retry on conflict).

## Related Concepts
- MULTI/EXEC transactions
- Lua scripting

## Diagram
```mermaid
flowchart TD
    A[Client read modify write] --> B{Update fits atomic command}
    B -->|Yes| C[Use INCR HINCRBY APPEND]
    B -->|No| D{Need compare and set}
    D -->|Yes| E[WATCH key GET decide MULTI SET EXEC]
    E --> F{EXEC returns nil}
    F -->|Yes| E
    F -->|No| G[Done]
    D -->|No| H[Use SET GET or GETDEL or GETEX]
    C --> G
    H --> G
```
