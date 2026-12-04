---
title: "2026-12-05 - Redis - Learning Point 119"
tags:
  - learning
  - redis
created: 2026-12-05
---

# The Read-Modify-Write Trap: Why INCR Is Safe but GET-Then-SET Is Not

## English

A common misconception is that Redis being single-threaded makes every operation safe from race conditions. It makes each individual command atomic, but it does not make a sequence of commands atomic. The classic trap is read-modify-write: a client does GET counter, computes a new value in application code, then SET counter new_value. Between the GET and the SET, another client can do the same thing, and one update is silently lost. This is not a Redis bug — it is the same lost-update problem you would have in any database without a transaction or a conditional write.

The safe alternative is to push the arithmetic into the server. INCR, DECR, INCRBY, and INCRBYFLOAT are atomic: the read, the add, and the write happen as one indivisible step inside the single-threaded event loop. This is why counters, rate limiters, and sequence generators built on INCR are correct without any locking. The same principle applies to other data structures: HSETNX only sets a hash field if it does not already exist; SET with the NX flag only sets a key if it is absent; ZADD with the NX flag only adds a member if it is not already present. Each of these collapses a read-modify-write into one command.

When no single command expresses the operation, there are three general strategies. The first is optimistic locking with WATCH: you WATCH the key, read it, compute, then MULTI/EXEC; if anything changed the key in between, the transaction aborts and you retry. This works well under low contention but can livelock under high contention because many clients keep retrying. The second is a Lua script, which runs atomically on the server and can express arbitrary logic; this is the standard solution for complex atomic operations like compare-and-swap or conditional multi-key updates. The third is to restructure the data model so that a single command suffices — for example, using a sorted set score with ZINCRBY instead of reading and writing a plain counter.

There is a subtlety with WATCH worth understanding: it is not a lock. It does not block other clients; it only causes your EXEC to fail if the watched key was modified. This is optimistic concurrency control, and it is the right tool when conflicts are rare. Under heavy contention, the retry loop wastes work and can degrade throughput. Lua scripts avoid the retry entirely by holding the event loop for the duration of the script, which is why scripts must be short and must not perform blocking operations.

A related trap is check-then-act across keys: checking whether a key exists and then acting on it, where another client can delete or create the key in between. The fix is the same family of tools — SET NX, HSETNX, or a Lua script that performs the check and the action together. The general rule is: if the correctness of your operation depends on the value you read, and another client could change that value before you write, then you need a single atomic command, a transaction with WATCH, or a script. Anything else is a race waiting to happen.

## 中文

一個常見的誤解是：Redis 是單執行緒，所以每個操作都不會有競爭條件（race condition）。它讓「每一條命令」具備原子性，但並不讓「一連串命令」具備原子性。經典陷阱就是讀取—修改—寫入（read-modify-write）：客戶端先 GET counter，在應用程式碼裡算出新值，再 SET counter new_value。在 GET 與 SET 之間，另一個客戶端可能做一樣的事，於是其中一次更新悄悄消失了。這不是 Redis 的 bug——這跟任何沒有交易或條件寫入的資料庫一樣，都是遺失更新（lost update）問題。

安全的替代做法是把運算推回伺服器端。INCR、DECR、INCRBY、INCRBYFLOAT 都是原子的：讀取、相加、寫入在單執行緒事件迴圈裡作為一個不可分割的步驟完成。這就是為什麼用 INCR 做的計數器、限流器、序號產生器不需要任何鎖就正確。同樣原則適用於其他資料結構：HSETNX 只在雜湊欄位不存在時才設定；帶 NX 旗標的 SET 只在鍵不存在時才設定；帶 NX 旗標的 ZADD 只在成員不存在時才加入。每一個都把讀取—修改—寫入壓縮成單一命令。

當沒有任何單一命令能表達這個操作時，有三種通用策略。第一種是用 WATCH 做樂觀鎖：先 WATCH 該鍵、讀取、計算，然後 MULTI/EXEC；如果中間有別人改過該鍵，交易就中止、你重試。這在低競爭時很好用，但在高競爭下可能活鎖（livelock），因為大量客戶端不停重試。第二種是 Lua 腳本，它在伺服器上原子執行，能表達任意邏輯；這是複雜原子操作（例如 compare-and-swap 或多鍵條件更新）的標準解法。第三種是重構資料模型，讓單一命令就足夠——例如用排序集合的分數搭配 ZINCRBY，而不是讀寫一個普通計數器。

WATCH 有一個微妙之處值得理解：它不是鎖。它不會阻擋其他客戶端；它只是在你 WATCH 的鍵被修改時讓你的 EXEC 失敗。這是樂觀並行控制（optimistic concurrency control），在衝突罕見時是對的工具。在激烈競爭下，重試迴圈會浪費工作、拉低吞吐量。Lua 腳本則完全避開重試，代價是在腳本執行期間佔住事件迴圈，這就是為什麼腳本必須簡短、且不得執行阻塞操作。

另一個相關陷阱是跨鍵的「先檢查再動作」：先檢查某鍵是否存在、再據此行動，而另一個客戶端可能在中間刪除或建立該鍵。解法是同一組工具——SET NX、HSETNX，或一個把檢查與動作合在一起的 Lua 腳本。通則是：如果你的操作正確性取決於你讀到的值，而另一個客戶端可能在你寫入前改掉它，那你就需要單一原子命令、帶 WATCH 的交易，或腳本。其他任何做法都只是在等競爭條件發生。

## Key Takeaway

Single-threaded execution makes each command atomic but not a sequence of commands, so replace read-modify-write with atomic commands, WATCH transactions, or Lua scripts.

## Related Concepts
- WATCH and optimistic locking
- Lua scripting

## Diagram
```mermaid
flowchart TD
    A[Client GET counter] --> B[Compute new value in app]
    B --> C[Client SET counter]
    C --> D[Another client GET and SET in between]
    D --> E[Lost update]
    A --> F[Use INCR instead]
    F --> G[Server does read add write atomically]
    G --> H[No lost update]
```
