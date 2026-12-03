---
title: "2026-11-30 - MinIO - Learning Point 104"
tags:
  - learning
  - minio
created: 2026-11-30
---

# The Object Store as a Lakehouse Foundation: Why S3 Semantics Fit Analytics

## English

Object storage became the default home for analytics data not by accident but because its semantics fit the workload. An analytics job reads a large file once, sequentially, and rarely modifies it. It does not need POSIX rename, it does not need file locks, and it does not need a directory tree that can be walked cheaply. What it does need is cheap capacity, high sequential throughput, and a flat namespace where a key like warehouse/events/date=2024-01-01/part-0001.parquet is just a string. MinIO, being S3-compatible, inherits these properties and lets a team run the same code against a local cluster that they would run against a cloud bucket.

The key insight is that object stores are append-friendly and rewrite-hostile. Overwriting a single byte in the middle of a 2 GB Parquet file is not a thing; you rewrite the whole object. This is why analytics formats evolved to be immutable: Parquet files are written once and never edited, and table formats like Delta Lake, Apache Iceberg, and Apache Hudi layer a transaction log on top of immutable data files. The log records which files constitute the current table state, and a commit is just a new log entry plus new files. That pattern maps cleanly onto object storage because every commit is a fresh PUT of a small metadata file, and readers follow pointers rather than scanning directories. MinIO's strong read-after-write consistency for new objects is what makes this safe: a reader that sees a committed log entry can trust that the data files it references are actually readable.

The listing operation is the weak point, and it is worth understanding why. Listing a prefix is a metadata operation that must enumerate keys in order; on a large bucket it is slow and expensive compared to a point GET. This is precisely why table formats avoid listing. They do not ask "what files are in this partition?" — they read the log and get an explicit list. A naive pipeline that discovers input by listing a prefix will work fine at small scale and become a bottleneck at large scale, not because MinIO is broken but because listing is a fundamentally different operation from reading. The lesson is to write manifests and logs, not to depend on enumeration.

Range requests are the other half of the story. A query engine reading a Parquet file often wants only the footer (which holds the schema and row-group offsets) and then specific column chunks. It issues an HTTP GET with a Range header, and MinIO returns just those bytes. This is why columnar formats and object storage pair so well: you can read a few megabytes out of a multi-gigabyte object without transferring the rest. The server-side cost is a shard read plus a slice, not a full object transfer, and the client-side cost is a small response. Multiply that across thousands of concurrent readers and the design pays for itself.

Finally, there is the question of where compute lives. In a lakehouse, compute is separate from storage: a query engine or Spark cluster reads from MinIO over the network, and the storage cluster scales independently of the compute cluster. That separation is the whole point — you can add drives without adding CPUs, and you can spin up ephemeral compute without copying data. The trade-off is that the network becomes the bottleneck, and latency to first byte matters more than raw bandwidth for many small metadata reads. This is why co-locating compute and storage in the same rack or datacenter, and why caching layers in front of the object store, are common patterns rather than exotic optimizations.

## 中文

物件儲存之所以成為分析資料的預設歸宿，並非偶然，而是因為它的語意契合這類工作負載。分析工作讀取一個大檔案一次，循序讀取，而且很少修改。它不需要 POSIX 重新命名，不需要檔案鎖，也不需要一個能便宜走訪的目錄樹。它真正需要的是便宜的容量、高的循序吞吐量，以及一個扁平命名空間，讓像 warehouse/events/date=2024-01-01/part-0001.parquet 這樣的 key 就只是一串字串。MinIO 因為與 S3 相容，繼承了這些性質，讓團隊可以在本機叢集上跑與雲端 bucket 相同的程式碼。

關鍵洞見是：物件儲存對附加友善，對改寫不友善。要覆寫一個 2 GB Parquet 檔案中間的單一位元組是辦不到的；你得重寫整個物件。這就是為什麼分析格式演化成不可變的：Parquet 檔案寫一次就永不編輯，而 Delta Lake、Apache Iceberg、Apache Hudi 這類表格式則在不可變資料檔案之上疊一層交易日誌。日誌記錄哪些檔案構成當前表狀態，而一次提交就只是一筆新日誌項目加上新檔案。這個模式乾淨地對應到物件儲存，因為每次提交都是對一個小中繼資料檔案的全新 PUT，而讀者跟著指標走，而不是掃描目錄。MinIO 對新物件的強讀後寫一致性，正是讓這件事安全的原因：看到已提交日誌項目的讀者，可以信任它引用的資料檔案真的可讀。

列表操作是弱點，值得理解為什麼。列出一個前綴是必須按序列舉 key 的中繼資料操作；在大 bucket 上，它比起點對點 GET 又慢又貴。這正是表格式避開列表的原因。它們不問「這個分區裡有哪些檔案？」— 它們讀日誌，拿到一份明確清單。一個靠列出前綴來發現輸入的樸素管線，在小規模時運作良好，在大規模時變成瓶頸，不是因為 MinIO 壞了，而是因為列表與讀取是根本不同的操作。教訓是：寫 manifest 與日誌，不要依賴列舉。

範圍請求是故事的另一半。讀取 Parquet 檔案的查詢引擎，常常只要 footer（存放 schema 與 row-group 位移）然後要特定欄位區塊。它發出帶 Range 標頭的 HTTP GET，MinIO 只回傳那些位元組。這就是為什麼欄式格式與物件儲存如此相配：你可以從多 GB 的物件中讀取幾 MB，而不必傳輸其餘部分。伺服器端的成本是一次分片讀取加一次切片，而不是完整物件傳輸；客戶端成本則是一個小的回應。把這乘以數千個並行讀者，這個設計就回本了。

最後，還有運算住在哪裡的問題。在 lakehouse 中，運算與儲存分離：查詢引擎或 Spark 叢集透過網路從 MinIO 讀取，而儲存叢集獨立於運算叢集擴展。這種分離正是重點 — 你可以加硬碟而不加 CPU，也可以開出短命的運算而不必複製資料。代價是網路成為瓶頸，而對許多小型中繼資料讀取而言，首位元組延遲比原始頻寬更重要。這就是為什麼把運算與儲存共置在同一機架或資料中心，以及在物件儲存前面加快取層，是常見模式而非奇特的優化。

## Key Takeaway

Object stores fit analytics because immutable files plus a small commit log avoid listing, and range requests let query engines read just the columns they need — so design pipelines around manifests, not prefix enumeration.

## Related Concepts
- Object Storage as a Source of Truth for Machine Learning and Analytics
- Range Requests and Partial Reads: Getting One Slice of a Huge Object

## Diagram
```mermaid
flowchart TD
    A[Analytics Job] --> B[Read Large File Once]
    B --> C[Object Store Flat Keys]
    C --> D[Cheap Capacity High Throughput]
    D --> E[Immutable Parquet Files]
    E --> F[Table Format Transaction Log]
    F --> G[Commit Is New Log PUT]
    G --> H[Read After Write Consistency]
    H --> E
```
