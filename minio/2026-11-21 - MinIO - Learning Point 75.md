---
title: "2026-11-21 - MinIO - Learning Point 75"
tags:
  - learning
  - minio
created: 2026-11-21
---

# The Delete Marker: How Deleting an Object Sometimes Does Not Delete Anything

## English

In an object store, a DELETE on a versioned bucket does not remove bytes. Instead, MinIO writes a tiny zero-byte object called a delete marker with the same key, and marks it as the current version. When a client later does a GET, the server sees the newest version is a delete marker and returns 404 NoSuchKey, exactly as if the object were gone. The old data still sits there, fully readable if you ask for a specific version ID. This is the crucial mental shift: deletion is a write. It costs an operation, it consumes a slot in the version history, and it can fail like any other write. It also means a bucket that looks empty in `mc ls` may contain terabytes of hidden versions.

Why design it this way? Because the alternative — actually erasing bytes on the first DELETE — would make an accidental `rm -rf` style mistake unrecoverable. Versioning turns destructive operations into reversible ones. A user who deletes a folder-like prefix by accident can simply remove the delete marker (`mc rm --version-id <id>` on the marker, or `mc undo` style workflows) and the previous version becomes current again. This is the same reason many teams enable versioning on every bucket by default, even when they do not intend to use versions explicitly.

The tricky part is that delete markers are invisible in normal listings. A `ListObjectsV2` call returns only current versions by default, so a bucket with 10,000 deleted keys looks empty but still holds 10,000 markers plus all their historical data. Storage accounting can surprise you: the console shows gigabytes used but the file browser shows nothing. To audit this, use `ListObjectVersions` (or `mc ls --versions`) which returns both versions and delete markers, and look for entries with `IsDeleteMarker: true`.

Lifecycle rules are the escape hatch. A common pattern is a two-stage lifecycle: first, expire noncurrent versions after N days (this deletes the actual old bytes), and second, expire the delete markers themselves once they are the only version left. Without the second rule, markers accumulate forever and each one costs a metadata lookup on every GET, slowly degrading listing performance and inflating the `.minio.sys` metadata footprint.

Finally, note that delete markers interact with replication and Object Lock. If bucket replication is enabled, deleting an object replicates the delete marker to the remote site, so you cannot use replication as an accidental undelete buffer unless you explicitly configure replica modification sync off. And in a bucket with Object Lock in compliance mode, the object cannot even have a delete marker applied until retention expires — the server returns AccessDenied, which is the whole point of WORM storage.

## 中文

在物件儲存中，對已啟用版本控制的 bucket 執行 DELETE 並不會真的刪除位元組。MinIO 反而會寫入一個稱為「刪除標記」（delete marker）的零位元組小物件，其 key 與原物件相同，並把它標記為當前版本。之後客戶端發出 GET 時，伺服器發現最新版本是刪除標記，便回傳 404 NoSuchKey，看起來就像物件真的不見了。舊資料其實還在，只要指定版本 ID 就能完整讀取。這是關鍵的心態轉變：刪除其實是一次寫入。它消耗一次操作、佔用版本歷史中的一個位置，而且跟任何寫入一樣可能失敗。也因為如此，在 `mc ls` 中看似空無一物的 bucket，可能藏著 TB 級的隱藏版本。

為何要這樣設計？因為另一種做法——第一次 DELETE 就真的抹除位元組——會讓誤操作（例如手滑的 `rm -rf`）無法挽回。版本控制把破壞性操作變成可逆操作。使用者不小心刪掉一個像資料夾的字首時，只要移除刪除標記（對標記執行 `mc rm --version-id <id>`，或採用類似 `mc undo` 的流程），上一個版本就會重新成為當前版本。這也是許多團隊預設在每個 bucket 啟用版本控制的原因，即使他們並不打算顯式使用版本。

麻煩之處在於刪除標記在一般列表中是不可見的。`ListObjectsV2` 預設只回傳當前版本，所以一個刪了 10,000 個 key 的 bucket 看起來是空的，實際上卻有 10,000 個標記加上所有歷史資料。儲存計量會讓人吃驚：主控臺顯示已用 GB，檔案瀏覽器卻空空如也。要稽核這種情況，請使用 `ListObjectVersions`（或 `mc ls --versions`），它會同時回傳版本與刪除標記，尋找 `IsDeleteMarker: true` 的專案即可。

生命週期規則就是逃生出口。常見做法是兩階段生命週期：第一階段在 N 天後讓非當前版本過期（這會真正刪除舊位元組），第二階段在刪除標記成為唯一版本後讓它過期。少了第二條規則，標記會永遠累積，每個標記都會讓每次 GET 多一次元資料查詢，逐漸拖慢列表效能，並膨脹 `.minio.sys` 的元資料足跡。

最後要注意刪除標記與複製、Object Lock 的互動。若啟用了 bucket 複製，刪除物件會把刪除標記複製到遠端站點，所以除非明確關閉 replica modification sync，否則不能把複製當成意外的「取消刪除」緩衝。而在合規模式的 Object Lock bucket 中，保留期到期前根本無法套用刪除標記——伺服器會回傳 AccessDenied，這正是 WORM 儲存的重點。

## Key Takeaway

In a versioned bucket a DELETE is a write of a delete marker, not an erase — so hidden versions and markers accumulate until lifecycle rules clean them up.

## Related Concepts
- Bucket Replication and Versioning
- Object Lock and Immutability: WORM Storage for Ransomware and Compliance

## Diagram
```mermaid
flowchart TD
    A[Client sends DELETE] --> B[MinIO writes delete marker]
    B --> C[Marker becomes current version]
    C --> D[Old data stays stored]
    D --> E[Client sends GET]
    E --> F[Newest is delete marker]
    F --> G[Server returns 404 NoSuchKey]
    G --> H[Remove marker to restore]
```
