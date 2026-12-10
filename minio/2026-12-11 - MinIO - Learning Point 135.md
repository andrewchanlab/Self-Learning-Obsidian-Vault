---
title: "2026-12-11 - MinIO - Learning Point 135"
tags:
  - learning
  - minio
created: 2026-12-11
---

# The Object Store as a Shared Nothing Cache: Why MinIO Is a Bad Fit for Small Hot Files

## English

Object storage is often described as a place to put bytes you do not want to think about again. That framing hides an important truth: MinIO's performance profile is dominated by per-request overhead, not by raw throughput. Every GET or PUT is an HTTP request that must be authenticated with SigV4, routed to an erasure set, checked against policy, and logged. For a 4 GB object, that overhead is noise. For a 4 KB object requested a thousand times per second, the overhead is the whole cost. This is why object stores and CDNs are natural partners: the CDN absorbs the hot small reads, and MinIO serves the cold large ones. If you try to use MinIO as a session store or a thumbnail cache without a fronting layer, the request rate, not the byte rate, becomes your bottleneck.

The underlying reason is that MinIO spreads each object across an erasure set, so even a tiny object occupies a full stripe worth of metadata and checksum bookkeeping. A 1 KB object still needs a directory entry, a metadata file, and a checksum record per shard. Multiply that by millions of small objects and you spend more disk on bookkeeping than on payload. This is the same reason AWS S3 charges per request and why S3 users are warned against storing millions of tiny files. The access pattern, not the object size alone, decides whether an object store is the right tool.

A practical rule: if your workload has a working set that fits in RAM or on local SSD and is read more than a few times per minute, it belongs in a cache or a database, not in MinIO. Use MinIO as the durable backing store and put Redis, Varnish, or a CDN in front. The cache holds the hot 1% and MinIO holds the cold 99%. This is the classic two-tier design, and it exists precisely because object stores are optimized for durability and scale, not for request rate.

There is a subtler trap: developers often reach for MinIO because it is easy to run locally and behaves like S3, then discover in production that their request pattern is wrong for any object store. The local MinIO instance on a laptop with one drive is forgiving; a distributed cluster with parity is not. Testing against MinIO is valuable, but testing the right access pattern matters more than testing the right API. If your design would be expensive on AWS S3, it will be expensive on MinIO too.

The takeaway is not that MinIO is slow. It is that MinIO is fast at the thing it was built for: durable, large, relatively infrequent reads and writes. Small hot files are a different problem with different tools. Knowing which problem you actually have is the difference between a smooth deployment and a mystery latency incident.

## 中文

物件儲存經常被描述成「放進去就不再管」的地方。這種說法掩蓋了一個重要事實：MinIO 的效能特徵主要由每個請求的固定開銷決定，而不是原始吞吐量。每一次 GET 或 PUT 都是一個 HTTP 請求，必須經過 SigV4 認證、路由到某個糾刪集（erasure set）、檢查策略，並寫入日誌。對於一個 4 GB 的物件，這些開銷只是噪音；但對於一個 4 KB 的物件、每秒被請求一千次，這些開銷就是全部成本。這就是物件儲存與 CDN 天生一對的原因：CDN 吸收熱門的小讀取，MinIO 服務冷門的大讀取。如果你試圖在沒有前置層的情況下把 MinIO 當成 session store 或縮圖快取，瓶頸會是請求速率，而不是位元組速率。

根本原因是 MinIO 會把每個物件分散到一個糾刪集上，所以即使是很小的物件，也要佔用一整條 stripe 份量的後設資料與校驗和簿記。一個 1 KB 的物件仍然需要目錄項、後設資料檔案，以及每個 shard 的校驗和記錄。把這個乘以數百萬個小物件，你在簿記上花的磁碟空間會比在實際資料上還多。這也正是 AWS S3 按請求收費、並且警告使用者不要儲存數百萬個小檔案的原因。決定物件儲存是否合適的，是存取模式，而不只是物件大小。

一條實用規則：如果你的工作集（working set）能放進 RAM 或本地 SSD，而且每分鐘被讀取超過幾次，它應該放在快取或資料庫裡，而不是 MinIO。把 MinIO 當作持久的後端儲存，前面放 Redis、Varnish 或 CDN。快取持有熱門的 1%，MinIO 持有冷門的 99%。這就是經典的兩層設計，它存在的理由正是因為物件儲存為耐久性與規模而最佳化，而不是為請求速率而最佳化。

還有一個更微妙的陷阱：開發者常常因為 MinIO 容易在本機跑、行為又像 S3 而選用它，然後在生產環境才發現自己的請求模式對任何物件儲存都不合適。筆記本上單顆硬碟的本地 MinIO 很寬容；帶有同位檢查（parity）的分散式叢集則不然。用 MinIO 做測試很有價值，但測試正確的存取模式比測試正確的 API 更重要。如果你的設計在 AWS S3 上會很貴，那麼在 MinIO 上也會很貴。

結論不是 MinIO 慢，而是 MinIO 在它被建造的目的上很快：耐久、大型、相對不頻繁的讀寫。小型熱門檔案是另一個問題，需要另一套工具。搞清楚你真正面對的是哪個問題，就是順暢部署與莫名延遲事故之間的差別。

## Key Takeaway

Object stores are optimized for durable, large, infrequent access; small hot files belong in a cache in front of MinIO, not inside it.

## Related Concepts
- Request-rate versus throughput bottlenecks
- Two-tier caching architecture

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[HTTP Request]
    B --> C[SigV4 Auth]
    C --> D[Policy Check]
    D --> E[Route to Erasure Set]
    E --> F[Metadata and Checksum Bookkeeping]
    F --> G[Response]
    A --> H[Fronting Cache]
    H --> A
```
