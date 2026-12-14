---
title: "2026-12-13 - Elasticsearch - Learning Point 146"
tags:
  - learning
  - elasticsearch
created: 2026-12-13
---

# Indexing Backpressure: What Happens When You Write Faster Than the Cluster Can Absorb

## English

Elasticsearch does not have a fixed write queue you can size. Instead, each shard has an indexing thread pool, and each node has indexing buffers. When writes arrive faster than the shard can turn them into segments, something has to give. Understanding where the pressure shows up — and which knob actually relieves it — is the difference between a cluster that degrades gracefully and one that falls over.

The first place to look is the thread pool queue. Every node runs an `write` thread pool whose size scales with CPU cores, and each thread has a bounded queue. When that queue fills, the coordinating node receives an `EsRejectedExecutionException` (HTTP 429). That is not a bug — it is the cluster telling you to slow down. Clients that retry blindly on 429 make things worse; clients that back off and reduce batch size recover.

Beyond the thread pool sits the indexing buffer, a heap region shared across all active shards on the node, controlled by `indices.memory.index_buffer_size` (default 10% of heap). When the buffer fills, Elasticsearch flushes segments to disk and starts a refresh. If your documents are large or your mapping has many indexed fields, the buffer fills faster and flushes become more frequent, which in turn produces more segments and more merge work. That is the second pressure point: merges. Merge throttling kicks in when too many merges are pending, and writes slow down because the disk is busy merging rather than accepting new segments.

The third pressure point is disk I/O itself. Segment flushes and merges both write to disk. On spinning disks or network-attached storage with modest throughput, the write path saturates before CPU does. Tools like `_nodes/stats` expose `indexing`, `merges`, and `thread_pool.write` metrics; watching `thread_pool.write.queue` grow while `merges.current` stays high tells you the bottleneck is merge-related, not CPU-related.

The practical levers are: reduce bulk request size so each request completes before the next arrives; increase `refresh_interval` on write-heavy indices (for example to `30s`) so fewer refreshes occur; use `index.translog.durability: async` only if you can tolerate losing the last few seconds on a crash; and add nodes or shards if the workload genuinely exceeds what the current topology can absorb. Backpressure is not a failure mode — it is the cluster asking for a smaller, slower stream.

A useful mental model: the cluster is a pipe with several narrowing sections — thread pool, buffer, merge, disk. Widening any one section only helps if that section is the one currently limiting flow. Measuring before tuning is the whole discipline.

## 中文

Elasticsearch 並沒有一個你可以任意設定大小的固定寫入佇列。相反，每個分片有索引執行緒池，每個節點有索引緩衝區。當寫入速度超過分片能轉成 segment 的速度時，總有某處要付出代價。理解壓力出現在哪裡、以及哪個旋鈕才真正能紓解它，就是叢集「優雅降級」與「直接倒下」之間的差別。

第一個要看的地方是執行緒池佇列。每個節點都跑一個 `write` 執行緒池，大小隨 CPU 核心數調整，每個執行緒有上限佇列。佇列滿了，協調節點就會收到 `EsRejectedExecutionException`（HTTP 429）。這不是 bug，而是叢集在叫你慢下來。盲目重試 429 的用戶端只會讓情況更糟；懂得退避並縮小批次大小的用戶端才能恢復。

執行緒池之後是索引緩衝區，那是節點上所有活躍分片共用的一塊堆積記憶體，由 `indices.memory.index_buffer_size` 控制（預設為堆積的 10%）。緩衝區滿了，Elasticsearch 就會把 segment 刷到磁碟並開始 refresh。若文件很大或 mapping 有很多索引欄位，緩衝區會更快填滿，flush 更頻繁，於是產生更多 segment 與更多合併工作。這就是第二個壓力點：合併（merge）。當待處理的合併太多，合併節流就會啟動，寫入變慢，因為磁碟忙著合併而非接收新 segment。

第三個壓力點是磁碟 I/O 本身。segment flush 與 merge 都要寫磁碟。在傳統硬碟或吞吐量有限的網路儲存上，寫入路徑會比 CPU 更早飽和。`_nodes/stats` 這類工具會揭露 `indexing`、`merges`、`thread_pool.write` 指標；觀察 `thread_pool.write.queue` 持續增長而 `merges.current` 居高不下，就告訴你瓶頸與合併有關，而非 CPU。

實務上的槓桿包括：縮小 bulk 請求大小，讓每個請求在下一個到達前完成；對寫入密集的索引調高 `refresh_interval`（例如 `30s`），減少 refresh 次數；只有在能接受當機時遺失最後幾秒資料的情況下，才用 `index.translog.durability: async`；若工作負載真的超過目前拓撲能吸收的量，就加節點或加分片。背壓不是失敗模式，而是叢集在請求更小、更慢的資料流。

一個好用的心智模型：叢集是一根有數個狹窄段落的管子——執行緒池、緩衝區、合併、磁碟。加寬任何一段，只有在該段正是目前限制流量時才有幫助。先量測再調校，就是這門學問的全部。

## Key Takeaway

Backpressure in Elasticsearch shows up as 429s, growing thread-pool queues, and merge pressure — measure which stage is limiting before widening anything.

## Related Concepts
- Indexing buffers and segments
- Merge throttling

## Diagram
```mermaid
flowchart TD
    A[Write Requests Arrive] --> B[Write Thread Pool]
    B --> C{Queue Full}
    C -->|Yes| D[429 Rejected Execution]
    C -->|No| E[Indexing Buffer]
    E --> F[Flush Segments]
    F --> G[Merge Work]
    G --> H[Disk IO Saturation]
    D --> A
```
