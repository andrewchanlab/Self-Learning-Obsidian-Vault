---
title: "2026-11-20 - MinIO - Learning Point 74"
tags:
  - learning
  - minio
created: 2026-11-20
---

# Sizing the Cluster for Real Workloads: Throughput, Drive Counts, and the Bottlenecks That Surprise You

## English

People often size object storage by capacity alone — 'we have 100 TB of data, so buy 100 TB of disks' — and then are surprised when the cluster performs badly. The reason is that MinIO's performance is governed by parallelism across drives and across erasure sets, not by the size of any single disk. A single large disk gives you capacity and one spindle's worth of throughput; many smaller disks give you the same capacity and many spindles' worth of throughput, because reads and writes are spread across them. This is the same intuition as RAID: the array is faster than any member. When you plan, think in terms of how many drives will be reading or writing concurrently for a typical object, because that number bounds your aggregate bandwidth.

The second sizing axis is the erasure set. MinIO groups drives into sets, and each object is split into data and parity shards within a set. The parity you choose (how many shards can be lost) directly trades capacity for durability and also affects write cost, because every write must place shards across enough drives to satisfy the write quorum. A higher parity setting means more drives must acknowledge each write, which can reduce write throughput and increase the number of drives you must buy to reach a given usable capacity. There is no universally correct number; the right answer depends on whether you are optimising for usable capacity, for tolerance of simultaneous drive failures, or for write speed, and you cannot maximise all three at once.

The third axis, and the one most often forgotten, is the network and the client. Object storage is accessed over HTTP, and every byte crosses the network twice in the simple case: once from the client to the server, and once from the server to the drives (or across nodes, if the shards land on a different machine). A cluster with enormous disk bandwidth behind a 1 GbE link will be limited by the link, not the disks. Similarly, small-object workloads are dominated by request rate and metadata operations rather than raw bandwidth — a million tiny objects per hour stresses the cluster very differently from a hundred large video files, even at identical total bytes. Sizing conversations that only mention terabytes are missing the two dimensions that usually determine whether the system feels fast.

There is also a practical asymmetry between reads and writes under failure. When drives fail, MinIO can still serve reads by reconstructing missing shards from parity, but that reconstruction consumes CPU and network on the surviving drives, so performance degrades gracefully rather than falling off a cliff — provided you have enough surviving shards to meet quorum. If too many drives in a set are down at once, writes may be refused outright because the write quorum cannot be met. This is why capacity planning and failure planning are the same conversation: the number of drives you can lose and keep writing is a design decision, not an accident of what you happened to buy.

Finally, remember that sizing is iterative and empirical. Vendor-neutral benchmarks and back-of-envelope arithmetic get you into the right order of magnitude, but the only way to know how your workload behaves is to measure it: replay a realistic mix of object sizes and request rates against a test cluster and watch throughput, latency, and CPU. Build in headroom for growth and for degraded-mode operation, and revisit the numbers when the workload changes. A cluster sized for last year's workload is a cluster that will feel slow this year.

## 中文

人們常常只按容量來規劃物件儲存 —— 「我們有 100 TB 資料，那就買 100 TB 磁碟」—— 然後在叢集效能很差時大吃一驚。原因是 MinIO 的效能取決於跨磁碟、跨 erasure set 的平行度，而不是任何單一磁碟的大小。一顆大磁碟給你容量和一根軸的吞吐量；許多小磁碟給你同樣的容量和許多根軸的吞吐量，因為讀寫會分散到它們身上。這和 RAID 的直覺一樣：陣列比任何成員都快。規劃時，要想「一個典型物件會同時在幾顆磁碟上讀寫」，因為那個數字界定了你的總頻寬。

第二個規劃軸是 erasure set。MinIO 把磁碟分組成 set，每個物件在一個 set 內被切成資料分片與校驗分片。你選的校驗比例（能承受幾片遺失）直接拿容量換耐用度，也影響寫入成本，因為每次寫入都必須把分片放到足夠多的磁碟上以滿足寫入 quorum。校驗比例越高，每次寫入要更多磁碟確認，可能降低寫吞吐，也提高達到某個可用容量所需的磁碟數。沒有放諸四海皆準的數字；正確答案取決於你最佳化的是可用容量、同時壞碟的容忍度、還是寫入速度 —— 三者無法同時最大化。

第三個軸、也是最常被遺忘的，是網路與客戶端。物件儲存透過 HTTP 存取，在最簡單的情況下每個位元組要過網路兩次：一次從客戶端到伺服器，一次從伺服器到磁碟（如果分片落在別臺機器，還要跨節點）。一個磁碟頻寬驚人、卻接在 1 GbE 鏈路後面的叢集，瓶頸會是鏈路而不是磁碟。同樣地，小物件工作負載由請求速率與中介資料操作主導，而非原始頻寬 —— 每小時一百萬個小物件對叢集的壓力，和一百個大影片檔截然不同，即使總位元組數相同。只談 TB 數的容量討論，漏掉了通常真正決定「快不快」的兩個維度。

還有一個實務上的不對稱：故障下的讀與寫。磁碟壞掉時，MinIO 仍可從校驗分片重建遺失分片來服務讀取，但重建會消耗存活磁碟的 CPU 與網路，所以效能是優雅降級而非斷崖式下跌 —— 前提是存活分片仍足以滿足 quorum。如果一個 set 裡同時壞掉太多磁碟，寫入可能直接被拒絕，因為寫 quorum 無法滿足。這就是為什麼容量規劃與故障規劃其實是同一場對話：你能壞幾顆碟還繼續寫，是設計決定，而不是「剛好買了什麼」的意外。

最後，記住規劃是迭代且實證的。中立基準測試和紙上算術能把你帶進正確的數量級，但唯一能知道你的工作負載實際行為的方法，是量測：在測試叢集上重播真實的物件大小與請求速率組合，觀察吞吐、延遲與 CPU。為成長和降級模式留餘裕，並在工作負載改變時重新檢視數字。按去年工作負載規劃的叢集，就是今年會覺得慢的叢集。

## Key Takeaway

Size MinIO across three axes — drive parallelism, erasure parity, and network/request-rate — because capacity in terabytes alone predicts neither speed nor failure tolerance.

## Related Concepts
- Erasure set parity
- Write quorum

## Diagram
```mermaid
flowchart TD
    A[Workload Capacity TB] --> B[Drive Count]
    A --> C[Drive Size]
    B --> D[Parallel Spindles]
    C --> E[Single Spindle Throughput]
    D --> F[Aggregate Bandwidth]
    E --> F
    F --> G[Erasure Set Parity]
    G --> H[Write Quorum Cost]
    H --> I[Network and Client Bottleneck]
```
