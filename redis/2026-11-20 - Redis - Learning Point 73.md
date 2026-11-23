---
title: "2026-11-20 - Redis - Learning Point 73"
tags:
  - learning
  - redis
created: 2026-11-20
---

# Why Deleting a Big Key Is Not Instant: Freeing, Forking, and the Cost of Reclaim

## English

In a language with manual memory management, freeing a large object is a single call. In Redis, deleting a key that holds a million elements is a different story. The key itself is removed from the keyspace dictionary immediately, but the value — a hash with a million fields, a sorted set with a million members, a list with a million nodes — must have each of its allocations returned to the allocator. That walk can take a noticeable amount of time on a single thread, and during that walk no other command is served. This is the origin of the classic warning that DEL on a huge key can stall the server.

The mitigation is to defer the freeing work. The UNLINK command removes the key from the keyspace synchronously but hands the value to a background job that frees it incrementally on a separate thread. From the client's perspective UNLINK returns quickly; from the server's perspective the memory is reclaimed slightly later, off the main event loop. This is why the lazy-free configuration options exist: you can make DEL itself behave lazily, or restrict lazy freeing to specific paths such as eviction and expiration. The trade-off is that memory is not returned instantly, so a burst of lazy frees can briefly inflate reported memory usage.

There is a subtler cost that has nothing to do with freeing: forking. When Redis takes an RDB snapshot or performs a full resynchronization with a replica, it forks. The child gets a copy-on-write view of the parent's memory. Every page the parent writes to afterward must be duplicated, because the child's view must remain consistent with the moment of the fork. If you delete a million-element hash during a snapshot, the pages touched by that deletion get copied — so a deletion can paradoxically increase memory usage while a fork is active. The same applies to any write-heavy workload during snapshotting, but big deletions concentrate the effect.

A related trap is the automatic expiration of large keys. When a key with a TTL expires and it happens to be huge, the active expiration cycle can spend an unusual amount of time reclaiming it. Redis mitigates this with lazy-free settings for expiration, but the underlying point stands: a TTL is not a promise that the key disappears at zero cost. If you store large aggregates, prefer to design them so they can be removed in pieces — for example by sharding a big hash across several keys, or by using a structure whose elements can be deleted individually before the container itself goes away.

Practical guidance: treat any key whose element count is in the hundreds of thousands or more as a special case. Use UNLINK rather than DEL when removing it. Watch the slowlog and latency metrics around snapshot times. And when you see memory rise during a fork, remember that copy-on-write means the parent's writes, including deletions, cost extra pages until the child exits.

## 中文

在一個有手動記憶體管理的語言裡，釋放一個大型物件只是一次呼叫。在 Redis 裡，刪除一個擁有一百萬個元素的鍵則是另一回事。鍵本身會立即從鍵空間字典中移除，但它的值——一個有一百萬個欄位的 hash、一個有一百萬個成員的 sorted set、一個有一百萬個節點的 list——必須把它每一個配置都交還給配置器。這個走訪在單執行緒上可以花上可觀的時間，而在走訪期間不會服務任何其他命令。這就是「對巨大鍵執行 DEL 會令伺服器停頓」這個經典警告的來源。

對策是把釋放工作延後。UNLINK 命令會同步地把鍵從鍵空間移除，但把值交給背景工作，在另一個執行緒上逐步釋放。從客戶端角度看，UNLINK 很快返回；從伺服器角度看，記憶體稍後才在主事件迴圈之外被回收。這就是 lazy-free 相關設定存在的理由：你可以讓 DEL 本身變成延遲釋放，或把延遲釋放限制在某些路徑，例如淘汰與過期。代價是記憶體不會即時歸還，所以一連串延遲釋放可以短暫推高回報的記憶體用量。

還有一個與釋放無關、但更微妙的成本：fork。當 Redis 拍 RDB 快照或與複本做完整重新同步時，它會 fork。子行程得到父行程記憶體的 copy-on-write 視圖。父行程之後寫入的每一頁都必須被複製，因為子行程的視圖必須與 fork 那一刻保持一致。如果你在快照期間刪除一個一百萬元素的 hash，那次刪除所觸及的頁就會被複製——所以刪除反而可能在 fork 活躍期間令記憶體用量上升。任何寫入密集的工作負載在快照期間都適用同一道理，但大型刪除會集中這個效應。

另一個相關陷阱是大鍵的自動過期。當一個帶 TTL 的鍵過期而它剛好很大，主動過期週期可能會花異常多的時間去回收它。Redis 透過為過期設置延遲釋放設定來緩解，但根本重點仍然成立：TTL 不是「鍵會零成本消失」的承諾。如果你儲存大型聚合，最好設計成可以分塊移除——例如把一個大 hash 分片到多個鍵，或使用一種可以先逐個刪除元素、再讓容器本身消失的結構。

實務建議：把任何元素數量達數十萬或以上的鍵視為特殊情況。移除時用 UNLINK 而非 DEL。在快照時段留意 slowlog 與延遲指標。當你看到 fork 期間記憶體上升，記住 copy-on-write 意味著父行程的寫入（包括刪除）在子行程結束前都要額外付出分頁。

## Key Takeaway

Deleting or expiring a very large key costs real time and memory, and during a fork that cost is amplified by copy-on-write, so use UNLINK and shard big aggregates.

## Related Concepts
- UNLINK and lazy free threads
- Copy-on-write during RDB snapshotting

## Diagram
```mermaid
flowchart TD
    A[Client sends DEL] --> B[Key removed from keyspace]
    B --> C[Value walk frees each allocation]
    C --> D[Main thread blocked]
    D --> E[Server stalls]
    A --> F[Client sends UNLINK]
    F --> G[Background thread frees value]
    G --> H[Memory reclaimed later]
```
