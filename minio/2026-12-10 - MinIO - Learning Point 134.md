---
title: "2026-12-10 - MinIO - Learning Point 134"
tags:
  - learning
  - minio
created: 2026-12-10
---

# Reading MinIO's On-Disk Layout Backwards: From a Key to a Path on a Drive

## English

It is easy to think of object storage as magic: you PUT a key, bytes appear somewhere, and later a GET brings them back. The on-disk layout is the part that makes the magic concrete, and reading it backwards — starting from the key you chose and ending at the file on a drive — is one of the most useful mental exercises you can do. MinIO does not store objects as a single file named after the key. It stores them in a per-bucket, per-object directory tree under the data directory, with the object's bytes split into erasure-coded shards and a metadata file alongside. The exact directory naming is an internal detail that has changed across versions, but the shape is stable: a bucket directory, an object-key-derived path, and inside it the parts and metadata that together reconstruct the object.

The first surprise is that the key is not the path. If you PUT an object with key photos/2024/cat.jpg, MinIO does not create photos/2024/cat.jpg on disk. The key is a string that gets hashed or encoded into a directory name, because the key can contain characters that are illegal in file names, can be arbitrarily long, and can collide with the reserved metadata directory. This is the same reason object stores do not have real directories: the key is a label, and the filesystem is an implementation detail. If you list the data directory on a drive, you will see directories whose names do not look like your keys, and that is expected.

The second surprise is that one object is many files. Because of erasure coding, the bytes of an object are split into data shards and parity shards, and each shard lives on a different drive in the erasure set. A 100 MB object stored with 4 data and 2 parity shards becomes 6 shards of roughly 25 MB each, spread across 6 drives. The metadata file records the shard layout, the checksums, the content type, the user metadata, and the version identifier, so that a later GET can find the shards, verify them, and reconstruct the original bytes even if some drives are missing. This is why you cannot simply copy one drive's contents to another machine and expect the object to work: you need the whole erasure set, or enough of it to reconstruct.

The third surprise is that the metadata layer is not a database. MinIO does not keep a central catalogue of where every object lives; it derives the location from the bucket name and the key, and it keeps the per-object metadata next to the shards. This is what makes MinIO scale without a separate database, and it is also why operations like listing a prefix involve walking the namespace rather than querying an index. The trade-off is deliberate: no database to fail, no database to back up, no database to become a bottleneck, at the cost of listing being a scan rather than a lookup.

Reading the layout backwards is useful because it turns vague operational questions into concrete ones. 'Why is this object slow to read?' becomes 'are its shards on drives that are busy?'. 'Why did this object disappear?' becomes 'is the metadata file present and are enough shards intact?'. 'Why is listing this prefix slow?' becomes 'how many directories does the scanner have to walk?'. You do not need to memorise the exact directory names to benefit from this model; you only need to remember that the key is a label, the object is a set of shards, and the metadata lives beside them. That model explains most of MinIO's behaviour under load and failure.

## 中文

很容易把物件儲存想成魔法：你 PUT 一個鍵，位元組就出現在某處，之後 GET 又把它們帶回來。磁碟上的佈局正是讓魔法變得具體的部分，而把它反過來讀——從你選的鍵開始，走到磁碟上的檔案——是你所能做的最有用的心智練習之一。MinIO 不會把物件存成一個以鍵命名的單一檔案。它把物件存在資料目錄下、按 bucket 與物件分層的目錄樹裡，物件的位元組被切成糾刪碼分片（erasure-coded shards），旁邊還有一個後設資料檔。確切的目錄命名是內部細節，跨版本有變動，但形狀是穩定的：一個 bucket 目錄、一條由物件鍵衍生的路徑，裡面則是能一起重建該物件的分片與後設資料。

第一個意外是鍵不是路徑。如果你 PUT 一個鍵為 photos/2024/cat.jpg 的物件，MinIO 不會在磁碟上建立 photos/2024/cat.jpg。鍵是一串字元，會被雜湊或編碼成目錄名稱，因為鍵可能含有檔名不合法的字元、可能任意長、也可能與保留的後設資料目錄撞名。這也是物件儲存沒有真正目錄的同一個原因：鍵是標籤，檔案系統是實作細節。如果你在磁碟上列出資料目錄，你會看到名字看起來不像你的鍵的目錄，這是預期中的事。

第二個意外是一個物件是很多檔案。因為糾刪碼的關係，物件的位元組被切成資料分片與同位分片，每個分片住在糾刪集（erasure set）裡不同的磁碟上。一個 100 MB 的物件以 4 個資料分片加 2 個同位分片儲存，就會變成 6 個各約 25 MB 的分片，散落在 6 顆磁碟上。後設資料檔記錄了分片佈局、校驗和、內容型別、使用者後設資料與版本識別碼，讓之後的 GET 能找到分片、驗證它們，並在部分磁碟缺失時仍重建出原始位元組。這就是為什麼你不能直接把一顆磁碟的內容複製到另一臺機器就期望物件能用：你需要整個糾刪集，或至少足夠重建的部分。

第三個意外是後設資料層不是資料庫。MinIO 不維護一個「每個物件在哪裡」的中央目錄；它從 bucket 名稱與鍵推匯出位置，並把每個物件的後設資料放在分片旁邊。這正是 MinIO 能不用獨立資料庫就擴充套件的原因，也是為什麼列舉某個字首這種操作是走訪名稱空間，而不是查詢索引。這個取捨是刻意的：沒有資料庫會壞、沒有資料庫要備份、沒有資料庫會變成瓶頸，代價是列舉是掃描而不是查詢。

把佈局反過來讀很有用，因為它把模糊的運維問題變成具體的問題。「為什麼這個物件讀取很慢？」變成「它的分片是不是在忙碌的磁碟上？」。「為什麼這個物件不見了？」變成「後設資料檔還在嗎？分片夠不夠完整？」。「為什麼列舉這個字首很慢？」變成「掃描器要走過多少個目錄？」。你不需要背下確切的目錄名稱才能從這個模型獲益；你只需要記得：鍵是標籤，物件是一組分片，後設資料就住在它們旁邊。這個模型能解釋 MinIO 在負載與故障下的大部分行為。

## Key Takeaway

The key is a label, the object is a set of erasure-coded shards, and the metadata lives beside them — that three-part model explains most of MinIO's behaviour under load and failure.

## Related Concepts
- MinIO's On-Disk Layout
- The Data Path: How a PUT Request Becomes Bytes on Disk

## Diagram
```mermaid
flowchart TD
    A[Client PUT key] --> B[Key hashed or encoded]
    B --> C[Bucket directory on drive]
    C --> D[Object key derived path]
    D --> E[Erasure coding split]
    E --> F[Data shards]
    E --> G[Parity shards]
    F --> H[Metadata file]
    G --> H
```
