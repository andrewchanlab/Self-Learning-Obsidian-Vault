---
title: "2026-11-28 - MinIO - Learning Point 106"
tags:
  - learning
  - minio
created: 2026-11-28
---

# Server-Side Copy and the Metadata Rewrite: What Actually Moves

## English

When you copy an object within MinIO using the S3 CopyObject API, the bytes usually do not travel through your client. The server reads from the source, writes to the destination, and the client only sends a small XML request with the source location in the x-amz-copy-source header. This is called server-side copy, and it is the reason renaming or reorganising millions of objects is practical: the network cost is between the client and the server, not the full payload. For large objects, the multipart copy variant (UploadPartCopy) lets you copy a byte range from a source object into a part of a new object, which is how you can, for example, extract a slice of a huge file into a new object without downloading it.

A very useful trick is the metadata-only copy. If you issue a CopyObject where the source and destination are the same key and you supply a new x-amz-metadata-directive: REPLACE with updated metadata, MinIO will not rewrite the object data. It updates the metadata record instead. This matters because S3 metadata is immutable once written: you cannot PATCH an object's Content-Type or user metadata in place. The only way to change it is to copy the object onto itself with the REPLACE directive. This is also how you change a storage class field or fix a wrong Content-Type after an upload.

But there is a catch: CopyObject has a size limit. AWS S3 requires multipart copy for objects larger than 5 GiB, and MinIO follows similar constraints. For very large objects, a metadata-only copy is still a copy and may be subject to those limits, so check your version's behaviour before relying on it for a 5 TiB object. Also, the copy is atomic from the client's perspective: the destination either exists with the new data or does not, but the source is unaffected unless you explicitly delete it. There is no rename operation in S3, so a "move" is always copy-then-delete, with a window where both copies exist.

Server-side copy interacts with versioning and object lock in ways that surprise people. If the bucket is versioned, a copy creates a new version at the destination and the source's current version remains. If the destination has object lock enabled, the new version inherits the lock configuration of the bucket, which may make it immutable. If the source is locked, copying it is allowed (reading is allowed), but you cannot delete the source until the lock expires. This is exactly how a WORM archive is supposed to behave: you can duplicate records for analysis, but the original cannot be removed.

Operationally, server-side copy is a load on the cluster, not on the client. A large copy job will consume disk I/O and CPU for checksums on the servers, and it can compete with foreground traffic. If you are migrating terabytes of data between buckets, schedule it during quiet periods or throttle it with mc's rate limiting. And remember that a copy does not preserve the source's ETag if the destination is encrypted differently or if the copy rewrites metadata; the ETag is a hash of the content plus, in some cases, encryption parameters, so it can change even when the bytes are identical.

## 中文

當你在 MinIO 內使用 S3 CopyObject API 複製物件時，位元組通常不會經過你的客戶端。伺服器從源讀取、寫入目標，客戶端只傳送一個小型 XML 請求，並在 x-amz-copy-source 標頭中指明源位置。這稱為伺服器端複製（server-side copy），也是重新命名或重組數百萬個物件之所以可行的原因：網路成本在客戶端與伺服器之間，而不是完整載荷。對於大物件，分片複製變體（UploadPartCopy）讓你把源物件的一個位元組範圍複製到新物件的某個分片，這就是無需下載即可從巨大檔案中抽取一段到新物件的方法。

一個非常有用的技巧是僅後設資料複製（metadata-only copy）。如果你發出一個 CopyObject，源和目標是同一個鍵，並提供新的 x-amz-metadata-directive: REPLACE 及更新後的後設資料，MinIO 不會重寫物件資料，而是更新後設資料記錄。這很重要，因為 S3 後設資料一旦寫入便不可變：你無法就地 PATCH 物件的 Content-Type 或自訂後設資料。改變它的唯一方法是帶 REPLACE 指令把物件複製到自身。這也是上傳後更改儲存類欄位或修正錯誤 Content-Type 的方法。

但有個陷阱：CopyObject 有大小限制。AWS S3 要求大於 5 GiB 的物件使用分片複製，MinIO 遵循類似約束。對於超大物件，僅後設資料複製仍是一次複製，可能受這些限制約束，因此在對 5 TiB 物件依賴它之前，請確認你所用版本的行為。此外，從客戶端角度看複製是原子的：目標要麼以新資料存在，要麼不存在，但源不受影響，除非你顯式刪除。S3 沒有重新命名操作，所以「移動」永遠是先複製後刪除，中間存在兩份副本並存的視窗。

伺服器端複製與版本控制和物件鎖的互動常令人意外。如果桶啟用了版本控制，複製會在目標建立新版本，源的當前版本保留。如果目標啟用了物件鎖，新版本會繼承桶的鎖配置，可能使其不可變。如果源被鎖定，複製它是允許的（讀取允許），但在鎖過期前你不能刪除源。這正是 WORM 歸檔應有的行為：你可以為分析而複製記錄，但原件無法移除。

在運維層面，伺服器端複製是叢集的負載，而非客戶端的。大量複製任務會消耗磁碟 I/O 和伺服器上的校驗和 CPU，並可能與前臺流量競爭。如果你在桶之間遷移 TB 級資料，安排在低峰時段或用 mc 的速率限制節流。還要記住，如果目標以不同方式加密，或複製重寫了後設資料，複製不會保留源的 ETag；ETag 是內容的雜湊加上（某些情況下）加密引數，所以即使位元組完全相同，它也可能改變。

## Key Takeaway

CopyObject moves bytes server-side, and copying an object onto itself with REPLACE is the only way to change immutable metadata.

## Related Concepts
- Metadata-Only Copy and Server-Side Copy: Moving Objects Without Moving Bytes
- Object Versioning as a Stack of Pointers: How MinIO Keeps Every Version

## Diagram
```mermaid
flowchart TD
    A[Client sends CopyObject request] --> B[Server reads source object]
    B --> C[Server writes destination object]
    C --> D[Client receives result]
    A --> E[Metadata directive REPLACE]
    E --> F[Same key source and destination]
    F --> G[Server updates metadata record]
    G --> H[No object data rewritten]
```
