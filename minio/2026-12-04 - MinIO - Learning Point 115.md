---
title: "2026-12-04 - MinIO - Learning Point 115"
tags:
  - learning
  - minio
created: 2026-12-04
---

# Object Storage and the Database: Choosing What Lives Where

## English

A common architectural question is whether a piece of data belongs in MinIO or in a relational database. The answer usually is not "either/or" but "which part goes where". Object storage is optimized for large, immutable blobs accessed by key; a relational database is optimized for small, mutable rows accessed by query. Mixing them up is the source of many slow systems.

Imagine a photo-sharing application. The image bytes — often several megabytes each — belong in MinIO. The metadata about the image (owner, upload time, caption, tags, visibility) belongs in Postgres, because you want to query it: "show me all public photos tagged 'sunset' uploaded last week". If you tried to store the image bytes in Postgres, you would bloat the database, slow down backups, and fight the row-size limits. If you tried to store the metadata as object tags in MinIO, you would find that listing by tag is not supported — you can only list by prefix. Object stores do not have a query language.

The bridge between the two is the object key. The database row holds a reference like `s3://photos/2024/03/01/abc123.jpg`, and the application uses that key to fetch the bytes when needed. This pattern is sometimes called "metadata in the database, bytes in the blob store". The key must be stable — if you rename the object, every database row that references it breaks. That is why teams often use opaque UUIDs or content hashes as keys and keep human-readable names in the database.

There is a subtle consistency question here. The database and the object store are two separate systems with no shared transaction. If you write the object first and then the database row fails, you have an orphaned object — harmless but wasteful, and it needs a cleanup job. If you write the database row first and the object write fails, you have a dangling reference — much worse, because readers will get a 404. The usual fix is to write the object first, then the row, and run a periodic reconciliation that deletes objects with no matching row. This is the same "write-ahead then commit" discipline that databases use internally, applied across two systems.

A related pattern is to use the database as an index over the object store. For analytics workloads, you might dump parquet files into MinIO and keep a small table in Postgres that says which files cover which date range. A query planner reads the table, computes which files it needs, and fetches only those. This is essentially what table formats like Iceberg and Delta Lake do, and it is why object stores became the foundation of the modern lakehouse. The lesson is the same: the object store holds the bytes, the database holds the map.

## 中文

一個常見的架構問題是：某份數據應該放在 MinIO 還是關聯式資料庫？答案通常不是「二選一」，而是「哪一部分放哪裡」。對象存儲為大型、不可變、按 key 存取的 blob 而優化；關聯式資料庫則為小型、可變、按查詢存取的行而優化。把兩者搞混，是許多緩慢系統的根源。

想像一個相片分享應用。圖片位元組——每張往往幾 MB——應該放在 MinIO。關於圖片的元數據（擁有者、上傳時間、說明、標籤、可見性）應該放在 Postgres，因為你想查詢它：「顯示上週上傳、標記為 'sunset' 的所有公開相片」。如果你試圖把圖片位元組存進 Postgres，你會令資料庫膨脹、拖慢備份，並與行大小限制搏鬥。如果你試圖把元數據存成 MinIO 的對象標籤，你會發現按標籤列出並不支援——你只能按前綴列出。對象存儲沒有查詢語言。

兩者之間的橋樑就是對象 key。資料庫的一行持有類似 `s3://photos/2024/03/01/abc123.jpg` 的引用，應用程式需要時便用該 key 取得位元組。這個模式有時被稱為「元數據在資料庫，位元組在 blob 存儲」。key 必須穩定——如果你重新命名對象，每一行引用它的資料庫記錄都會失效。這就是為什麼團隊常用不透明的 UUID 或內容雜湊作為 key，並把人類可讀的名稱留在資料庫。

這裡有一個微妙的ㄧ致性問題。資料庫和對象存儲是兩個獨立系統，沒有共享交易。如果你先寫對象、然後資料庫寫入失敗，你會有一個孤兒對象——無害但浪費，需要清理任務。如果你先寫資料庫行、然後對象寫入失敗，你會有一個懸空引用——糟糕得多，因為讀者會得到 404。常見的修正方法是先寫對象、再寫行，並定期執行對賬，刪除沒有對應行的對象。這與資料庫內部使用的「先寫日誌再提交」紀律相同，只是跨越兩個系統。

一個相關模式是把資料庫當作對象存儲之上的索引。對於分析型工作負載，你可能把 parquet 檔案傾倒進 MinIO，並在 Postgres 保留一張小表，說明哪些檔案覆蓋哪個日期範圍。查詢規劃器讀取該表、計算需要哪些檔案，然後只取那些。這基本上就是 Iceberg 和 Delta Lake 等表格式所做的事，也是對象存儲成為現代 lakehouse 基礎的原因。教訓相同：對象存儲持有位元組，資料庫持有地圖。

## Key Takeaway

Put large immutable bytes in MinIO and small queryable metadata in a relational database, link them with a stable key, and reconcile orphans rather than pretending the two systems share a transaction.

## Related Concepts
- Metadata in the database
- Lakehouse table formats

## Diagram
```mermaid
flowchart TD
    A[Photo upload] --> B[Write bytes to MinIO]
    B --> C[Store key and metadata in Postgres]
    C --> D[Application queries metadata]
    D --> E[Get object key from row]
    E --> F[Fetch bytes from MinIO by key]
    C --> G[Cleanup job for orphans]
```
