---
title: "2026-12-10 - Elasticsearch - Learning Point 139"
tags:
  - learning
  - elasticsearch
created: 2026-12-10
---

# Indexing Throughput vs Cluster Stability: Reading the Signals Before You Push Harder

## English

When an indexing pipeline is too slow, the instinct is to push harder: bigger bulk batches, more concurrent clients, a shorter refresh interval. Sometimes that works. Often it makes things worse, because Elasticsearch's write path has several feedback loops that are invisible in a simple throughput chart. Understanding these loops is what separates a team that tunes its cluster from one that keeps restarting nodes. The three main throttles are indexing pressure (a memory-based admission control that rejects or delays writes when the coordinating node's heap is under strain), the write thread pool queue (which fills up when shards cannot keep up), and merge throttling (which slows indexing when segment merges fall behind). Each one produces a different symptom, and each demands a different response.

Indexing pressure is the least visible. Since Elasticsearch 7.9, the coordinating node tracks the memory used by in-flight indexing requests across all shards, and when that exceeds a configured limit (by default a fraction of the heap), it starts rejecting new requests with a `es_rejected_execution_exception` or applying backpressure. If you see these rejections, adding more clients will not help — it will make it worse. The fix is to reduce concurrency, reduce bulk size, or add nodes. The signal is the rejection itself, and the correct response is to back off, not to retry immediately in a tight loop.

The write thread pool is a fixed-size pool per node (its size depends on the number of processors and whether you are on a coordinating-only node). When it is saturated, requests queue, and when the queue fills, requests are rejected. A saturated write pool usually means the shards cannot absorb writes fast enough — often because of slow disks, too many shards per node, or a mapping that forces expensive analysis. The fix is rarely "more threads"; it is usually fewer shards, faster storage, or a simpler analyzer. The `_nodes/stats` API exposes `thread_pool.write.queue` and `rejected`, and watching these over time tells you whether you are near the cliff.

Merge throttling is the counterintuitive one. Elasticsearch writes data as immutable segments; as segments accumulate, a background merge process combines them into larger ones. If merges fall behind, Elasticsearch throttles indexing to let them catch up, which shows up as a drop in indexing rate that looks mysterious if you do not know about merges. The `_nodes/stats` `indices.segments` and `indices.merges` sections show the merge rate and the throttled time. The fix is often to reduce the refresh frequency (each refresh creates a new segment), use larger bulk batches to amortize segment creation, or accept that a burst of writes will be followed by a merge-heavy period. Turning off refresh entirely during a bulk load and re-enabling it afterward is a classic pattern for exactly this reason.

The lesson is that indexing throughput is not a single dial. It is the interaction of admission control, thread pool capacity, disk speed, and merge behavior. Before you increase batch size or concurrency, look at which of these is actually the bottleneck. The cluster is usually telling you, in rejected counts, queue depths, and merge throttling times — you just have to read the signals. Pushing harder when the bottleneck is memory or merges is like pressing the accelerator when the engine is overheating.

## 中文

當索引管線太慢，直覺反應是加大力度：更大的 bulk 批次、更多並行客戶端、更短的 refresh 間隔。有時有效，但常常更糟，因為 Elasticsearch 的寫入路徑有好幾個回饋迴路，在單純的吞吐量圖表上看不見。搞懂這些迴路，就是會調校叢集的團隊跟不斷重啟節點的團隊之間的差別。三個主要的節流閥是：索引壓力（一種基於記憶體的准入控制，當協調節點的堆積記憶體吃緊時會拒絕或延遲寫入）、寫入執行緒池佇列（當分片跟不上時會塞滿）、以及合併節流（當區段合併落後時會拖慢索引）。每一個產生不同的症狀，也需要不同的應對。

索引壓力最不容易看見。從 Elasticsearch 7.9 起，協調節點會追蹤所有分片上進行中的索引請求所用的記憶體，當超過設定的上限（預設是堆積記憶體的一個比例），就開始以 `es_rejected_execution_exception` 拒絕新請求，或施加背壓。如果你看到這些拒絕，加更多客戶端不會有幫助——只會更糟。解法是降低並行、縮小 bulk 大小，或加節點。訊號就是拒絕本身，正確的反應是退讓，而不是在緊密迴圈裡立刻重試。

寫入執行緒池是每個節點固定大小的池（大小取決於處理器數，以及你是否是純協調節點）。當它飽和，請求會排隊，佇列滿了就拒絕。寫入池飽和通常代表分片無法夠快吸收寫入——常見原因是磁碟慢、每節點分片太多，或 mapping 逼出昂貴的分析。解法很少是「更多執行緒」；通常是更少分片、更快的儲存，或更簡單的分析器。`_nodes/stats` API 會暴露 `thread_pool.write.queue` 和 `rejected`，長期觀察這些就知道自己離懸崖多近。

合併節流最反直覺。Elasticsearch 把資料寫成不可變的區段；區段累積後，背景合併程式會把它們併成更大的。如果合併落後，Elasticsearch 會節流索引讓它追上，這會表現成索引速率下降，若你不知道合併這回事，看起來就很神秘。`_nodes/stats` 的 `indices.segments` 和 `indices.merges` 區段會顯示合併速率與被節流的時間。解法往往是降低 refresh 頻率（每次 refresh 都產生新區段）、用更大的 bulk 批次攤平區段建立成本，或接受一波寫入之後會跟著一段合併密集期。正因如此，大量載入時整個關掉 refresh、載完再開，是經典做法。

教訓是：索引吞吐量不是單一旋鈕。它是准入控制、執行緒池容量、磁碟速度與合併行為的互動作用。在你加大批次或並行之前，先看哪一個才是真正的瓶頸。叢集通常已經在告訴你——用拒絕次數、佇列深度、合併節流時間——你只要讀得懂訊號。當瓶頸是記憶體或合併時還猛踩油門，就像引擎過熱時還催加速。

## Key Takeaway

Indexing throughput is governed by admission control, thread pool queues, and merge throttling — diagnose which one is the bottleneck before adding more pressure.

## Related Concepts
- Indexing pressure and circuit breakers
- Merge throttling

## Diagram
```mermaid
flowchart TD
    A[Indexing pipeline slow] --> B[Push harder]
    B --> C[Indexing pressure]
    B --> D[Write thread pool queue]
    B --> E[Merge throttling]
    C --> F[Rejections and backpressure]
    D --> G[Queued then rejected writes]
    E --> H[Indexing slowed by merges]
    F --> I[Back off or add nodes]
    G --> I
    H --> I
```
