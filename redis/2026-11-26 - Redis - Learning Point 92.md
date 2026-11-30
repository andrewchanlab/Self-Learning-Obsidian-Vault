---
title: "2026-11-26 - Redis - Learning Point 92"
tags:
  - learning
  - redis
created: 2026-11-26
---

# The Shared-Nothing Thread Model: Where Threads Actually Appear in Redis

## English

It is common to say Redis is single-threaded, and for the command execution path that is accurate: one thread reads from the event loop, parses a command, executes it against the dataset, and writes the reply. Because of this, commands execute one at a time and no locks are needed around the data structures. But Redis is not literally a one-thread process. Several background threads exist, each with a narrow job, and understanding them explains a lot of surprising behaviour in production.

Background saving and AOF rewriting use `fork()` to create a child process, not a thread, so the parent keeps serving while the child writes a snapshot to disk. The cost is copy-on-write page table work and, under heavy write load, extra memory as pages are duplicated. Separately, Redis can use I/O threads (configured with `io-threads`) to parallelise the writing of replies to clients; to parallelise reading requests as well you must additionally set `io-threads-do-reads yes`. Command execution itself stays serialised either way, while command execution itself stays serialised. This is why a workload that is mostly network-bound can benefit from `io-threads 4` while a workload dominated by a single heavy command does not.

Lazy freeing is another place threads appear. When you `UNLINK` a key, or when an eviction frees a large object, or when a big hash is replaced by `DEL` under certain configurations, Redis can hand the actual deallocation to a background thread (`lazyfree-lazy-eviction`, `lazyfree-lazy-expire`, `lazyfree-lazy-server-del`, `lazyfree-lazy-user-del`, `lazyfree-lazy-user-flush` and `replica-lazy-flush`, `lazyfree-lazy-eviction`, `lazyfree-lazy-expire`, `lazyfree-lazy-server-del`, `lazyfree-lazy-user-del`, `lazyfree-lazy-user-flush`). The key is removed from the keyspace immediately, so the client sees the delete complete, but the memory is reclaimed off the main thread. This is the mechanism that keeps `UNLINK` from stalling the event loop on a multi-million-field hash.

Replication and cluster bus traffic have their own threads and sockets. A replica maintains a connection to its primary and applies the replication stream, and in cluster mode nodes gossip over the cluster bus. These are not the command execution thread, but they share the same process and can compete for CPU and memory bandwidth. This is why a busy replica can show high CPU even when it serves few client reads, and why the cluster bus can become a bottleneck in large clusters with many nodes.

The practical lesson is to think of Redis as one serialised data plane plus several narrow background planes. If a latency spike coincides with a fork, suspect the snapshot. If it coincides with a large delete, suspect lazy freeing not being enabled. If throughput scales with `io-threads` but not with more application threads, the bottleneck was the network path, not the data path. And if a replica lags while its CPU is pegged, the main thread is applying the replication stream and fanning it out; Redis has no separate replication thread — the work that runs in the background (RDB/AOF transfer) is the fork-based transfer, not the stream application, not your queries.

## 中文

好多人會話 Redis 係單執行緒，對於命令執行路徑嚟講呢個講法係準確嘅：一條執行緒由 event loop 讀取、解析一條命令、對住個資料集執行佢，然後寫返個回覆。因為咁，命令係逐條逐條執行，資料結構周圍唔需要任何鎖。但係 Redis 實際上唔係字面上一個執行緒嘅 process。有幾個背景執行緒存在，每個都有好窄嘅工作，明白佢哋就解釋到生產環境入面好多令人意外嘅行為。

背景儲存同 AOF 重寫用 `fork()` 去建立一個子 process，唔係執行緒，所以父 process 喺個仔寫快照落磁碟嗰陣繼續提供服務。代價係 copy-on-write 嘅 page table 工作，同埋喺寫入負載重嗰陣，因為啲 page 被複製而多咗嘅記憶體。另外，Redis 可以用 I/O 執行緒（用 `io-threads` 配置）去喺多個核心上面並行寫回覆；如果想連讀取客戶端請求都並行化，就仲要加 `io-threads-do-reads yes`。命令執行本身無論點樣都仍然係序列化嘅。呢個就係點解一個主要係網路瓶頸嘅工作負載可以受惠於 `io-threads 4`，而一個由單一條重命令主導嘅工作負載就唔會。

Lazy freeing 係執行緒出現嘅另一個地方。當你 `UNLINK` 一個 key，或者當 eviction 釋放一個大物件，或者喺某啲配置下一個大 hash 被 `DEL` 取代，Redis 可以將真正嘅釋放交畀一個背景執行緒（`lazyfree-lazy-eviction`、`lazyfree-lazy-expire`、`lazyfree-lazy-server-del`、`lazyfree-lazy-user-del`、`lazyfree-lazy-user-flush` 同 `replica-lazy-flush`）。個 key 會即刻由 keyspace 移除，所以客戶端見到刪除完成，但記憶體係喺主執行緒以外回收嘅。呢個就係令 `UNLINK` 唔會喺一個幾百萬欄位嘅 hash 上面卡住 event loop 嘅機制。

Replication 同 cluster bus 流量有自己嘅執行緒同 socket。一個 replica 維持一條去佢 primary 嘅連線並且套用 replication stream，而喺 cluster 模式入面節點會經 cluster bus 互相 gossip。呢啲唔係命令執行執行緒，但佢哋共享同一個 process，可以爭 CPU 同記憶體頻寬。呢個就係點解一個好忙嘅 replica 即使只服務好少客戶端讀取都可以顯示高 CPU，亦都係點解喺有好多節點嘅大型 cluster 入面 cluster bus 可以變成瓶頸。

實際嘅教訓係要將 Redis 諗成一個序列化嘅 data plane 加幾個窄嘅背景 plane。如果一個延遲尖峰同 fork 同時發生，就懷疑係快照。如果佢同一個大型刪除同時發生，就懷疑係冇開 lazy freeing。如果吞吐量隨 `io-threads` 擴充套件但唔隨更多應用執行緒擴充套件，咁瓶頸就係網路路徑，唔係資料路徑。而如果一個 replica 落後而佢個 CPU 爆曬，咁做緊嘢嘅係主執行緒喺套用同 fan out 個 replication stream——Redis 冇一條獨立嘅 replication thread；真正喺背景行嘅（基於 fork 嘅 RDB／AOF 傳輸）係傳輸，而唔係 stream 嘅套用。

## Key Takeaway

Redis serialises command execution but still uses background threads and forked processes for I/O, lazy freeing, replication, and cluster gossip — knowing which plane is busy tells you where a latency spike comes from.

## Related Concepts
- Single-Threaded Execution: Why One Core Is Both a Feature and a Trap
- UNLINK and the Lazy Free Threads: Deleting Big Keys Without Stalling the Event Loop

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Main Thread Event Loop]
    B --> C[Parse and Execute Command]
    C --> D[Reply Written to Client]
    D --> E[io threads Parallel Read and Write]
    B --> F[fork Child Process for RDB and AOF]
    B --> G[lazyfree Background Thread]
    G --> H[Memory Reclaimed Off Main Thread]
```
