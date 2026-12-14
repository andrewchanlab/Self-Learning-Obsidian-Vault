---
title: "2026-12-14 - MinIO - Learning Point 145"
tags:
  - learning
  - minio
created: 2026-12-14
---

# Object Storage and the Cost of a Small File: Why Request Count Is a Budget Line

## English

Object storage pricing and performance both have two axes, and most people only watch one. The obvious axis is bytes stored: gigabytes per month. The sneaky axis is requests: every GET, PUT, HEAD, LIST, and DELETE is a discrete operation with its own cost in CPU, network round trips, and — on public clouds — actual money. MinIO itself does not bill you, but the same physics apply to your own hardware: a workload of a million 4 KB objects exercises the request path a million times, while the same total bytes in one 4 GB object exercises it once.

Why does a small object cost so much more than its bytes suggest? Each PUT is a full transaction: signature verification, policy evaluation, a metadata write, erasure-coded shard writes across drives, and a response. Each GET is a metadata lookup, shard reads, and a stream. The fixed overhead per request — tens of microseconds to milliseconds depending on hardware — dominates when the payload is tiny. A drive that can stream 200 MB/s might still only sustain a few thousand small-object operations per second, because the bottleneck is IOPS and metadata, not bandwidth.

The second-order effect is even nastier: many small objects inflate the metadata layer. MinIO keeps per-object metadata (size, ETag, checksums, user metadata, version stacks) that must be read and written on every operation. A bucket with a hundred million tiny objects has a metadata footprint that competes with the data itself for cache and IOPS. Listing such a bucket becomes slow because a LIST returns up to a thousand keys per page and each page is a metadata scan.

So what do you do? The first move is to batch: concatenate many small records into larger objects (say 64–256 MB), and keep an index that maps record ranges to byte offsets so readers can use range requests to fetch individual records. This is exactly what columnar formats like Parquet do internally, and what log-shipping pipelines do when they roll files by size rather than by event. The second move is to separate the hot small-object workload from the cold bulk workload into different buckets, so you can tune lifecycle rules, quotas, and monitoring independently.

The third move is to measure the right thing. Dashboards that show only bytes used will happily let you build a system that stores 50 GB but issues 50 million requests a day. Track requests per second by method, average object size, and the ratio of LIST to GET calls. If LIST dominates, you probably have a polling consumer that should be using notifications, or a directory-style traversal that should be a single prefix scan with pagination. The bill — whether in dollars or in your own cluster's capacity — follows the request count as much as the byte count.

## 中文

物件儲存的成本與效能都有兩條軸線，而大多數人只盯著其中一條。明顯的那條是儲存的位元組數：每月幾 GB。狡猾的那條是請求數：每個 GET、PUT、HEAD、LIST、DELETE 都是一次離散操作，各自消耗 CPU、網路往返，而在公有雲上還消耗真金白銀。MinIO 本身不向你收費，但同樣的物理規律適用於你自己的硬體：一百萬個 4 KB 物件的工作負載會走一百萬次請求路徑，而同樣總位元組數放在一個 4 GB 物件裡只走一次。

為什麼小物件的成本遠高於它的位元組數所暗示的？每個 PUT 都是一次完整交易：簽章驗證、策略評估、元數據寫入、跨磁碟的糾刪碼分片寫入，以及回應。每個 GET 則是元數據查找、分片讀取與串流。當載荷很小時，每次請求的固定開銷——依硬體從數十微秒到數毫秒——就佔了主導。一顆能串流 200 MB/s 的磁碟，可能每秒只能撐幾千次小物件操作，因為瓶頸是 IOPS 與元數據，不是頻寬。

二階效應更麻煩：大量小物件會膨脹元數據層。MinIO 為每個物件保存元數據（大小、ETag、校驗和、使用者元數據、版本堆疊），每次操作都要讀寫。一個擁有一億個小物件的 bucket，其元數據足跡會與資料本身爭奪快取與 IOPS。列舉這樣的 bucket 會變慢，因為一次 LIST 每頁最多回傳一千個鍵，而每頁都是一次元數據掃描。

那該怎麼辦？第一步是批次化：把許多小紀錄串成較大的物件（例如 64–256 MB），並維護一個索引把紀錄範圍對應到位元組偏移，讓讀者能用範圍請求取出個別紀錄。這正是 Parquet 這類柱狀格式在內部做的事，也是日誌運送管線按大小而非按事件滾動檔案的原因。第二步是把熱的小物件工作負載與冷的批量工作負載分到不同 bucket，好讓你獨立調整生命週期規則、配額與監控。

第三步是量對東西。只顯示已用位元組數的儀表板，會讓你愉快地建出一個只存 50 GB、卻每天發出五千萬次請求的系統。要追蹤按方法分組的每秒請求數、平均物件大小，以及 LIST 對 GET 的比例。如果 LIST 佔主導，你大概有一個本該改用通知的輪詢消費者，或一個本該用單次前綴掃描加分頁的目錄式遍歷。帳單——不論是美元還是你自己叢集的容量——跟隨請求數的程度不亞於位元組數。

## Key Takeaway

Small objects are expensive because every operation pays a fixed transaction cost — batch your records, watch request counts per method, and treat LIST as a budget line.

## Related Concepts
- IOPS vs. throughput
- Range requests

## Diagram
```mermaid
flowchart TD
    A[Small Objects Workload] --> B[Many Discrete Requests]
    B --> C[Fixed Per Request Overhead]
    C --> D[Signature Policy Metadata Shard Write]
    D --> E[IOPS and Metadata Bottleneck]
    E --> F[Inflated Metadata Layer]
    F --> G[Slow LIST and Cache Pressure]
    G --> H[Batch Into Large Objects With Range Index]
```
