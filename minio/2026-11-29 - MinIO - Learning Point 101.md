---
title: "2026-11-29 - MinIO - Learning Point 101"
tags:
  - learning
  - minio
created: 2026-11-29
---

# The Object Store as a Source of Truth for Machine Learning and Analytics

## English

Object storage has quietly become the substrate for analytics and machine learning, and MinIO is often the on-premises answer to 'where does the data lake live?'. The reason is structural: object stores are cheap per byte, scale by adding drives rather than replacing machines, and — crucially — speak a protocol that every analytics engine already understands. Spark, Trino, Flink, PyTorch data loaders, and DuckDB all have S3 clients. Point them at a MinIO endpoint with an access key and a secret key, and they read Parquet, ORC, or Arrow files as if they were on S3. No proprietary connector, no agent to install on each node.

The dominant file format for this workload is Parquet, a columnar format: values for the same column are stored together, so a query that reads three columns out of two hundred touches only the bytes for those three. Columnar layouts pair naturally with object storage because they turn 'scan the whole file' into 'scan the relevant byte ranges', and object stores serve byte ranges efficiently via HTTP Range requests. A query engine issues a HEAD to learn the file size, then a series of ranged GETs to fetch only the column chunks it needs. The object store does not need to understand Parquet at all; it just serves slices.

Partitioning is the other half of the trick. A table laid out as `s3://lake/events/year=2024/month=03/day=15/part-0001.parquet` lets the query engine skip entire prefixes by listing them, because the partition values are encoded in the key path. This is where the earlier lesson about keys being strings, not directories, becomes practical: the engine is not walking a filesystem, it is doing a prefix listing and pruning. Get the partition scheme wrong — too many tiny partitions, or partition keys with high cardinality — and you get the classic 'small files problem', where listing and opening thousands of tiny objects costs more than reading the data inside them.

For machine learning, the pattern shifts slightly. Training jobs want to stream large shards of examples at high throughput, often from many workers at once. Object storage handles this well because reads are independent and parallel — there is no lock, no shared file pointer. But there are traps. Random access into a single huge object is expensive compared to sequential streaming, so datasets are usually sharded into many medium-sized files rather than one enormous one. And because object stores are eventually consistent in listing (though MinIO provides read-after-write for new objects), a training job that writes checkpoints and immediately lists them may not see the newest one on every path — so checkpoint readers should be told the exact key, not left to discover it by listing.

Operationally, the analytics workload has a distinctive shape that informs how you run MinIO. Reads vastly outnumber writes, they are large and sequential, and they come in bursts when a query starts. That argues for generous read bandwidth, fast drives, and enough erasure-set parallelism to saturate them. It also argues for lifecycle rules that expire intermediate query output after a day, because analytics jobs generate enormous amounts of temporary data that nobody ever reads again. The object store is not just storage here; it is the shared bus between compute engines that do not otherwise know about each other. Designing the bucket layout, the partitioning, and the lifecycle policy is, in effect, designing the interface between all of them.

## 中文

物件儲存悄然成為分析和機器學習的基底，而 MinIO 往往是「資料湖住在哪裡？」的本地部署答案。原因在結構上：物件儲存每位元組便宜，靠加硬碟而非換機器來擴充套件，而且——關鍵地——講一種每個分析引擎都已經懂的協議。Spark、Trino、Flink、PyTorch 資料載入器、DuckDB 都有 S3 客戶端。用存取金鑰和秘密金鑰把它們指向 MinIO 端點，它們就像讀 S3 一樣讀 Parquet、ORC 或 Arrow 檔案。沒有專有聯結器，沒有要在每個節點安裝的代理。

這個工作負載的主流檔案格式是 Parquet，一種列式格式：同一欄的值存在一起，所以一個只讀兩百欄中三欄的查詢只觸及那三欄的位元組。列式佈局與物件儲存天然配對，因為它們把「掃描整個檔案」變成「掃描相關位元組範圍」，而物件儲存透過 HTTP Range 請求高效地提供位元組範圍。查詢引擎發出 HEAD 得知檔案大小，然後一系列 ranged GET 只取它需要的欄塊。物件儲存完全不需要懂 Parquet；它只是提供切片。

分割槽是戲法的另一半。一張按 `s3://lake/events/year=2024/month=03/day=15/part-0001.parquet` 佈局的表，讓查詢引擎透過列出字首來跳過整個字首，因為分割槽值編碼在鍵路徑中。這正是之前關於鍵是字串而非目錄的教訓變得實用的地方：引擎不是在走檔案系統，它是在做字首列出和剪枝。分割槽方案搞錯——太多細小分割槽，或分割槽鍵基數太高——你就得到經典的「小檔案問題」，列出和開啟數千個細小物件的成本超過讀取裡面的資料。

對機器學習而言，模式略有轉變。訓練工作要以高吞吐量串流大型樣本分片，通常同時來自許多工作行程。物件儲存處理得好，因為讀取是獨立且並行的——沒有鎖，沒有共享檔案指標。但有陷阱。在單一巨大物件內隨機存取比順序串流昂貴，所以資料集通常分片成許多中等大小的檔案而非一個龐然大物。而且因為物件儲存在列出上是最終一致的（儘管 MinIO 對新物件提供讀後寫一致性），一個寫入檢查點後立即列出的訓練工作，可能不是每條路徑都看到最新的那個——所以檢查點讀取器應該被告知確切的鍵，而不是靠列出發現。

在運維上，分析工作負載有一種獨特的形狀，影響你如何執行 MinIO。讀取遠多於寫入，它們大而順序，並在查詢開始時成簇湧來。這主張慷慨的讀取頻寬、快速硬碟，以及足夠的糾刪集並行度來飽和它們。它也主張用生命週期規則在一天後過期中間查詢輸出，因為分析工作產生大量沒有人再讀的臨時資料。這裡的物件儲存不只是儲存；它是彼此原本不認識的計算引擎之間的共享匯流排。設計 bucket 佈局、分割槽和生命週期策略，實際上就是在設計它們所有人的介面。

## Key Takeaway

MinIO is often the on-premises data lake: columnar formats plus prefix-based partitioning turn object storage into an efficient query substrate, and the bucket layout you choose becomes the interface between every engine that reads it.

## Related Concepts
- Parquet columnar format
- Data lake partitioning

## Diagram
```mermaid
flowchart TD
    A[Analytics Engine] --> B[HEAD Request]
    B --> C[Object Store MinIO]
    C --> D[File Size]
    A --> E[Range GET Requests]
    E --> C
    C --> F[Column Chunks]
    A --> G[Prefix Listing]
    G --> C
    C --> H[Partition Pruning]
```
