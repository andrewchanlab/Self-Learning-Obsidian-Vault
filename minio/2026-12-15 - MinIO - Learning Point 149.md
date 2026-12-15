---
title: "2026-12-15 - MinIO - Learning Point 149"
tags:
  - learning
  - minio
created: 2026-12-15
---

# The Byte-Range Budget: Planning Capacity, Bandwidth, and Request Rates Together

## English

Capacity planning for an object store is usually framed as "how many terabytes do we need", and that is the least interesting question. Three resources get consumed simultaneously by every workload: raw disk capacity, network bandwidth in both directions, and request rate. A cluster can be perfectly sized on disk and still fall over because a nightly job issues a million small HEAD requests, or because a restore pulls 40 TB across a 10 GbE link in a way that saturates the switch for everyone else.

Start with capacity and the durability tax. Erasure coding stores parity shards alongside data shards, so usable capacity is less than raw capacity by a ratio that depends on your parity setting — a set with more parity survives more drive failures but stores fewer usable bytes. On top of that, you need headroom: object stores generally want free space because writes, healing, and background compaction all need room to work, and a completely full filesystem degrades badly rather than failing cleanly. Versioning multiplies this further, since every overwrite keeps the old version until a lifecycle rule expires it, and delete markers accumulate. The honest calculation runs the other way for versioning: because every overwrite keeps the old version, stored bytes grow *multiplicatively* with retention. So you need raw bytes = logical bytes × retention factor ÷ (usable ratio × (1 − headroom fraction)).

Bandwidth is the second axis, and it is asymmetric in ways that bite. Ingest (PUT) and egress (GET) compete for the same NICs and the same switch ports, and erasure coding makes reads more expensive than they look: reconstructing a missing shard means fetching several surviving shards and doing the maths, so a degraded read costs multiple times the bandwidth of a healthy one. Healing after a drive failure is a bandwidth event too — it reads surviving shards and writes rebuilt ones, and it does not pause politely while your production traffic runs. Plan for the degraded case, not the happy case, and remember that a client retrying a timed-out large upload consumes bandwidth twice.

Request rate is the third axis and the most commonly underestimated. Every request has fixed overhead — connection setup, TLS handshake, signature verification, metadata lookup — so a workload of millions of 4 KB objects is dominated by per-request cost rather than by bytes. Batching small objects into larger ones (a common pattern: write a tar or parquet file instead of a thousand JSON files) reduces request count by orders of magnitude and usually improves both latency and cost. Conversely, huge objects stress a different path: multipart uploads create many part objects and a final assembly step, so a 5 TB upload is thousands of requests, not one. Measure your actual request mix with the server's metrics before sizing, and treat the three budgets — bytes, bits per second, and requests per second — as a single joint constraint rather than three separate ones.

## 中文

物件儲存的容量規劃通常被表述為「我們需要多少 TB」，但那其實是最不有趣的問題。每個工作負載都同時消耗三種資源：原始磁碟容量、雙向網路頻寬，以及請求速率。一個叢集可能在磁碟上規劃得完美，卻因為夜間批次作業發出上百萬個小型 HEAD 請求而崩潰，或者因為一次還原要在 10 GbE 鏈路上拉取 40 TB，把交換器頻寬吃光而拖累所有人。

先從容量與耐用性稅開始。糾刪碼會把同位（parity）分片與資料分片一起儲存，因此可用容量小於原始容量，比例取決於你的同位設定——同位較多的集合能承受更多磁碟故障，但可用位元組更少。除此之外還需要餘裕空間：物件儲存通常需要保留可用空間，因為寫入、修復（healing）與背景壓實都需要空間運作，而完全寫滿的檔案系統會嚴重劣化，而不是乾淨地失敗。版本控制會進一步放大這個問題，因為每次覆寫都保留舊版本，直到生命週期規則讓它過期，而刪除標記也會累積。講到版本控制，誠實的計算是反方向：因為每次覆寫都保留舊版本，實際佔用的位元組會隨保留倍數*成倍*增長。所以你需要的是：原始位元組 = 邏輯位元組 × 保留倍數 ÷（可用比例 ×（1 − 餘裕比例））。

頻寬是第二個軸，而且它的不對稱性會咬人。寫入（PUT）與讀出（GET）爭用同一批網絡卡與交換器埠，而糾刪碼讓讀取比表面看起來更昂貴：重建一個遺失的分片，意味著要取得數個存活分片並做運算，所以降級狀態下的一次讀取，頻寬成本是好狀態下的好幾倍。磁碟故障後的修復同樣是一次頻寬事件——它讀取存活分片、寫入重建分片，而且不會在生產流量執行時禮貌地暫停。請為降級情境規劃，而不是為順利情境規劃，並記得：一個逾時後重試大型上傳的使用者端，會消耗兩倍的頻寬。

請求速率是第三個軸，也是最常被低估的。每個請求都有固定開銷——連線建立、TLS 握手、簽章驗證、中繼資料查詢——因此一個由數百萬個 4 KB 物件組成的工作負載，是由每次請求的成本而非位元組數主導。把小物件合併成較大的物件（常見做法：寫一個 tar 或 parquet 檔，而不是一千個 JSON 檔）能把請求數降低幾個數量級，通常也同時改善延遲與成本。反過來，超大物件會壓迫另一條路徑：分段上傳會產生許多分段物件與一個最終組裝步驟，所以一次 5 TB 的上傳是數千個請求，而不是一個。在估算容量之前，先用伺服器的指標量測你實際的請求組成，並把這三項預算——位元組、每秒位元、每秒請求數——當成單一的聯合約束，而不是三個各自獨立的問題。

## Key Takeaway

Size a MinIO cluster against three coupled budgets — usable bytes after parity, headroom, and versioning; bidirectional bandwidth including degraded reads and healing; and request rate — rather than disk capacity alone.

## Related Concepts
- Capacity Planning and the Cost of Durability
- Object Storage and the Cost of a Small File

## Diagram
```mermaid
flowchart TD
    A[Workload Demand] --> B[Raw Disk Capacity]
    A --> C[Network Bandwidth]
    A --> D[Request Rate]
    B --> E[Erasure Parity Tax]
    B --> F[Headroom Reserve]
    B --> G[Version Retention Factor]
    E --> H[Usable Capacity Budget]
    F --> H
    G --> H
    C --> H
    D --> H
```
