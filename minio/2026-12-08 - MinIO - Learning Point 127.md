---
title: "2026-12-08 - MinIO - Learning Point 127"
tags:
  - learning
  - minio
created: 2026-12-08
---

# Compaction and Small Objects: Why a Million Tiny Files Is a Design Smell

## English

Object storage charges you for requests as well as bytes, and small objects are where that bill quietly explodes. Every PUT is a full request: connection, SigV4 signature, metadata write, erasure-coded shard writes across the erasure set, and a catalogue update in .minio.sys. Every GET is another full request with a metadata lookup and a shard read. A 4 KB object and a 4 GB object cost roughly the same in request overhead, so a workload that writes a million 4 KB files pays a million times the fixed cost for the same total bytes. This is the same reason file systems hate tiny files: the metadata and per-operation overhead dwarfs the payload.

There is also a durability cost. Each object occupies at least one erasure-coded stripe across the data and parity drives, and each object has its own metadata record. With millions of tiny objects, the metadata layer grows large and the scanner and healer have more work to do per unit of stored data. Backups and mirrors also slow down because they enumerate objects one by one. None of this is a bug; it is the natural consequence of an API whose unit of work is the whole object.

The standard remedy is compaction: batch small records into larger container objects (often called log-structured or LSM-style packing, or simply a "pack file"). Write a container of, say, 64 MB holding many small records, plus an index that maps record keys to (container, offset, length). Readers fetch the index, then issue a range read for the record they want. This converts N tiny objects into one object plus N index entries, and it turns N requests into one request per container plus one range read per record. The index itself can live in the object store as another object, or in a small database if you need fast point lookups.

The trade-off is that compaction introduces its own lifecycle. Containers become stale as records are updated or deleted, so you need a compaction job that rewrites containers and a garbage-collection step that deletes the old ones once no index points at them. This is exactly the machinery that systems like Parquet-based lakehouses, Kafka's log segments, and LSM-tree databases already run; you are essentially building a tiny storage engine on top of the object store. The object store gives you durability and cheap capacity; your compaction layer gives you reasonable request economics.

When should you not compact? If your objects are already large (videos, disk images, model checkpoints, database backups), the fixed cost is negligible and compaction just adds complexity. If your access pattern is whole-object reads (download the file, process it, discard it), packing gains you nothing. The signal to compact is a workload where the median object is small relative to the request cost and where many objects are read or written together — logs, telemetry, small JSON documents, image thumbnails, per-event records. In those cases, the honest design is to store fewer, larger objects and let an index do the work that a directory tree would do in a file system.

## 中文

物件儲存不只按位元組收費，也按請求收費，而小物件正是這筆帳悄悄爆炸的地方。每一次 PUT 都是一個完整請求：連線、SigV4 簽名、後設資料寫入、在 erasure set 上做糾刪碼 shard 寫入，以及在 .minio.sys 裡更新目錄。每一次 GET 也是另一個完整請求，包含後設資料查詢和 shard 讀取。一個 4 KB 的物件和一個 4 GB 的物件，在請求開銷上幾乎一樣貴，所以一個寫入一百萬個 4 KB 檔案的工作負載，等於為同樣的總位元組數付了一百萬倍的固定成本。這跟檔案系統討厭小檔案是同一個道理：後設資料和每次操作的開銷遠遠大於載荷本身。

耐久性也有成本。每個物件至少要在資料碟和同位碟上佔用一個糾刪碼 stripe，而且每個物件都有自己的後設資料記錄。當小物件有幾百萬個時，後設資料層會變得很龐大，掃描器和修復器每單位儲存資料要做的工作也更多。備份和映象也會變慢，因為它們要一個一個列舉物件。這些都不是 bug，而是「工作單位是整個物件」的 API 所帶來的自然結果。

標準的補救方法是壓實（compaction）：把小記錄批次打包進更大的容器物件（常被稱為 log-structured 或 LSM 式打包，或者乾脆叫 pack file）。寫一個比如 64 MB 的容器，裡面裝很多小記錄，再加上一個把記錄 key 對應到（容器、offset、length）的索引。讀取時先抓索引，再對想要的記錄發出 range 讀取。這把 N 個小物件變成一個物件加 N 個索引專案，也把 N 次請求變成每個容器一次請求加每筆記錄一次 range 讀取。索引本身可以當成另一個物件放在物件儲存裡，或者放進一個小資料庫，如果你需要快速點查詢。

取捨在於壓實會引入自己的生命週期。容器會因為記錄被更新或刪除而變舊，所以你需要一個壓實工作去重寫容器，以及一個垃圾回收步驟，在沒有索引指向它們之後刪掉舊容器。這正是 Parquet 為基礎的 lakehouse、Kafka 的 log segment 和 LSM-tree 資料庫已經在跑的機制；你基本上是在物件儲存之上建一個小型儲存引擎。物件儲存給你耐久性和便宜容量；你的壓實層給你合理的請求經濟學。

什麼時候不該壓實？如果你的物件本來就很大（影片、磁碟映像、模型 checkpoint、資料庫備份），固定成本微不足道，壓實只是增加複雜度。如果你的存取模式是整物件讀取（下載檔案、處理、丟掉），打包對你毫無好處。該壓實的訊號是：中位數物件相對於請求成本很小，而且很多物件會一起被讀或寫——日誌、遙測、小 JSON 檔案、圖片縮圖、逐事件記錄。在這些情況下，誠實的設計是儲存更少但更大的物件，讓索引去做檔案系統裡目錄樹會做的工作。

## Key Takeaway

When the median object is tiny, batch records into large container objects with an index — the object store's per-request cost, not its per-byte cost, is what dominates.

## Related Concepts
- Log-structured packing
- Request-cost economics

## Diagram
```mermaid
flowchart TD
    A[Many Small Records] --> B[Batch Into Container]
    B --> C[Write 64MB Pack Object]
    B --> D[Build Index]
    C --> E[One PUT Per Container]
    D --> F[Index Object]
    E --> G[Reader Fetches Index]
    F --> G
    G --> H[Range Read Per Record]
```
