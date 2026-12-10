---
title: "2026-12-08 - MinIO - Learning Point 126"
tags:
  - learning
  - minio
created: 2026-12-08
---

# The Object Store as a Training-Data Pipeline: Shuffling, Sampling, and Prefetching Over HTTP

## English

Machine-learning training pipelines read the same dataset many times, in a different random order each epoch, and object storage is a terrible fit for naive random access. A dataset of a million small files means a million HTTP round trips per epoch, each with connection setup, SigV4 signing, and metadata lookup. The trick practitioners use is to stop treating the object store as a file system and start treating it as a bulk byte source: pack the dataset into a small number of large shard files (often hundreds of megabytes to a few gigabytes each), build an index that maps record ranges to byte offsets, and then use HTTP Range requests to pull only the slices you need. Because MinIO serves range reads from erasure-coded shards without downloading the whole object, a training worker can fetch a random batch with one request whose cost scales with the batch size, not the shard size.

The second half of the problem is prefetching. Object storage has high per-request latency (tens of milliseconds even on a fast LAN) compared with local disk, so a training loop that waits for each batch will starve the GPU. The standard pattern is a background loader that keeps N batches queued ahead of the consumer, issuing range reads in parallel with training. Parallelism matters here because a single TCP connection to MinIO will not saturate a fast NIC; you need several concurrent requests per worker, and you need them spread across different objects so they do not all contend for the same erasure set.

Shuffling is the subtle part. If you shuffle at the record level, you destroy locality and every batch becomes a scatter of random range reads. If you shuffle only at the shard level, you get good locality but poor statistical mixing because records within a shard are correlated. A common compromise is two-level shuffling: shuffle the shard order each epoch, and shuffle a buffer of records within each shard before emitting. This preserves large sequential reads while still giving the model a reasonably random sample.

Caching is the third lever. Because the same shards are read every epoch, a local cache (even a modest one on NVMe) can absorb most of the traffic after the first pass, turning the object store into a cold-start source rather than a per-epoch dependency. The cache key is usually the object's ETag or checksum, which MinIO returns cheaply on a HEAD, so a worker can validate its cache without re-downloading. This is also why content-addressable naming — putting a hash in the key — pays off: a changed dataset produces a new key, and stale cache entries simply stop being requested.

Finally, think about what the object store is not doing. It is not providing POSIX semantics, so anything that opens a file, seeks, and reads a few bytes will be slow and chatty. It is not providing a queue, so you cannot ask it to hand out batches to workers in a coordinated way; that coordination lives in your loader or in a separate index service. And it is not providing compute locality, so the network between your workers and the cluster is a real budget line. Design the shard size so that one range read roughly equals one batch, and the rest of the pipeline falls into place.

## 中文

機器學習的訓練流程會把同一份資料集讀很多次，而且每個 epoch 的隨機順序都不同，而對象存儲對於天真的隨機存取來說是非常差的選擇。一個有一百萬個小檔案的資料集，代表每個 epoch 要發出一百萬次 HTTP 往返，每一次都包含連線建立、SigV4 簽名和元數據查詢。實務上的做法是：不要再把對象存儲當成檔案系統，而是把它當成大量位元組的來源——把資料集打包成少數幾個大型 shard 檔（通常是數百 MB 到幾 GB），建立一個把記錄範圍對應到 byte offset 的索引，然後用 HTTP Range 請求只抓你需要的那幾段。因為 MinIO 會直接從糾刪碼 shard 提供 range 讀取，不必下載整個對象，所以一個訓練 worker 可以用一次請求取得隨機的一批資料，成本取決於 batch 大小，而不是 shard 大小。

問題的另一半是預取（prefetching）。對象存儲的單次請求延遲很高（即使在快速的內網上也要數十毫秒），跟本地磁碟相比差很遠，所以如果訓練迴圈要等每一批資料到手才繼續，GPU 就會閒置。標準做法是用一個背景 loader，讓它永遠比消費者領先 N 批，並且在訓練進行的同時並行發出 range 讀取。這裡的並行很重要，因為單一條連到 MinIO 的 TCP 連線無法塞滿高速網卡；每個 worker 需要好幾條並行請求，而且這些請求要分散在不同的對象上，才不會全部擠在同一個 erasure set 上互相競爭。

洗牌（shuffling）是最微妙的部分。如果你在記錄層級洗牌，就會破壞局部性，每一批都變成散落各處的隨機 range 讀取。如果你只在 shard 層級洗牌，局部性很好，但統計上的混合很差，因為同一個 shard 內的記錄彼此相關。常見的折衷是兩層洗牌：每個 epoch 打亂 shard 的順序，並在輸出前先打亂每個 shard 內一個緩衝區中的記錄。這樣既保留大段連續讀取，又讓模型看到相當隨機的樣本。

快取是第三個槓桿。因為每個 epoch 都讀同一批 shard，一個本地快取（即使只是 NVMe 上 modest 的容量）就能在第一次讀取之後吸收大部分流量，讓對象存儲變成冷啟動來源，而不是每個 epoch 都要依賴的對象。快取的 key 通常是對象的 ETag 或 checksum，MinIO 在 HEAD 時會便宜地回傳，所以 worker 可以不必重新下載就驗證自己的快取。這也是為什麼內容可定址的命名方式——把 hash 放進 key——很值得：資料集一變就產生新的 key，過期的快取項目自然就沒有人再請求。

最後，想一想對象存儲「沒有」在做什麼。它沒有提供 POSIX 語意，所以任何「開啟檔案、seek、讀幾個 byte」的操作都會又慢又吵。它沒有提供佇列，所以你無法要求它用協調好的方式把 batch 發給各個 worker；那個協調工作落在你的 loader 或一個獨立的索引服務上。它也沒有提供運算本地性，所以 worker 與叢集之間的網路是一條實實在在的預算線。把 shard 大小設計成一次 range 讀取大約等於一個 batch，整條流程就會自然順起來。

## Key Takeaway

Training pipelines should treat object storage as a bulk byte source with range reads, two-level shuffling, and a content-addressed local cache — not as a file system to open and seek in.

## Related Concepts
- HTTP Range requests
- Erasure-coded shard reads

## Diagram
```mermaid
flowchart TD
    A[Dataset Records] --> B[Pack Into Large Shards]
    B --> C[Build Byte Offset Index]
    C --> D[Shuffle At Shard Level]
    D --> E[Background Prefetch Loader]
    E --> F[Parallel Range Requests To MinIO]
    F --> G[Erasure Coded Shard Read]
    G --> H[Training Batch Ready]
```
