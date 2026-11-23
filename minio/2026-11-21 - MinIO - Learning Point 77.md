---
title: "2026-11-21 - MinIO - Learning Point 77"
tags:
  - learning
  - minio
created: 2026-11-21
---

# Eventual Consistency Is Not the Problem — Listing Is the Surprise

## English

Object stores are often described as eventually consistent, but MinIO (like modern S3) provides strong read-after-write consistency for individual objects: once a PUT returns success, a subsequent GET of that same key returns the new data. Where surprises still live is in listing. A `ListObjectsV2` call walks the namespace and returns keys in lexicographic order, paginated by a continuation token. It is not a snapshot. If objects are being created or deleted while you list, you may see a key appear twice across pages, or miss one entirely, depending on how the server's underlying iteration handles concurrent modifications. This is not a bug; it is the nature of iterating a mutable namespace without taking a global lock.

The practical consequence is that 'list everything and then process it' is a fragile pattern. A backup script that lists a bucket, downloads each key, and then deletes it can silently skip objects that were added mid-scan. A cleaner approach is to use a manifest: write a listing to a file, then process it, and only trust the manifest. Alternatively, use a prefix-based scheme where new objects go under a timestamped prefix, so the set of prefixes to scan is bounded and stable.

A second subtlety is the delimiter. `ListObjectsV2` with `delimiter=/` mimics a directory listing by returning `CommonPrefixes` — the pseudo-folders — and only objects directly under the current prefix. Without a delimiter, you get every key under the prefix, flat. Many client libraries default to one or the other, which is why `mc ls` and a raw SDK call can return different-looking results for the same bucket. The underlying data is identical; only the aggregation differs.

Pagination itself is worth understanding. `ListObjectsV2` returns up to 1,000 keys per page and a `NextContinuationToken` if more remain. The token is opaque; do not parse it. Always loop until it is absent. A common bug is assuming a single call returns everything, which works in tests with ten objects and silently truncates in production with a million. Also note that `ListObjectVersions` has its own pagination with `KeyMarker` and `VersionIdMarker`, and mixing the two APIs will confuse you.

Finally, performance. Listing is a metadata operation that touches the `.minio.sys` catalogue, not the data drives. A million-key bucket listed naively can be slow because each page requires walking the index. If you find yourself listing frequently, you probably want an external index (a database, a manifest file, or an event stream from bucket notifications) rather than re-deriving the namespace each time. The bucket is the source of truth, but it is not a query engine.

## 中文

對象存儲常被描述為最終一致，但 MinIO（如同現代 S3）對個別對象提供強讀後寫一致性：一旦 PUT 回傳成功，隨後對同一 key 的 GET 就會回傳新資料。真正令人意外的地方仍在列表。`ListObjectsV2` 呼叫會走訪命名空間，按字典序回傳 key，並以 continuation token 分頁。它不是快照。若在列表期間有對象被建立或刪除，你可能會跨頁看到同一個 key 出現兩次，或完全漏掉一個，取決於伺服器底層迭代如何處理並行修改。這不是 bug，而是在不取得全域鎖的情況下迭代可變命名空間的本質。

實際後果是「先列出全部再處理」是脆弱的模式。一個備份腳本若列出 bucket、下載每個 key、然後刪除它，可能會在掃描途中悄悄跳過新加入的對象。更乾淨的做法是使用清單（manifest）：把列表寫入檔案、再處理它，只信任這份清單。或者採用前綴方案，讓新對象落在帶時間戳的前綴下，這樣要掃描的前綴集合就是有界且穩定的。

第二個微妙之處是分隔符。帶 `delimiter=/` 的 `ListObjectsV2` 會回傳 `CommonPrefixes`——偽資料夾——並且只回傳當前前綴下的直接對象，藉此模擬目錄列表。沒有分隔符時，你會得到該前綴下所有 key，扁平呈現。許多客戶端程式庫預設採用其中一種，這就是為何 `mc ls` 與原始 SDK 呼叫對同一個 bucket 會回傳看起來不同的結果。底層資料完全相同，只是聚合方式不同。

分頁本身值得理解。`ListObjectsV2` 每頁最多回傳 1,000 個 key，若還有更多則附上 `NextContinuationToken`。這個 token 是不透明的，不要解析它。永遠迴圈直到它不存在為止。常見的 bug 是假設單次呼叫就回傳全部，這在只有十個對象的測試中可行，在生產環境有百萬對象時卻會悄悄截斷。另外注意 `ListObjectVersions` 有自己的分頁，使用 `KeyMarker` 與 `VersionIdMarker`，混用兩個 API 會讓你困惑。

最後是效能。列表是元資料操作，觸及 `.minio.sys` 目錄，而非資料磁碟。一個百萬 key 的 bucket 若天真地列表可能很慢，因為每頁都需要走訪索引。若你發現自己頻繁列表，你大概需要一個外部索引（資料庫、清單檔，或來自 bucket 通知的事件流），而不是每次重新推導命名空間。bucket 是事實來源，但它不是查詢引擎。

## Key Takeaway

Read-after-write is strongly consistent per object, but listing is a paginated walk over a mutable namespace — treat it as a scan, not a snapshot, and build manifests or external indexes when you need stable enumeration.

## Related Concepts
- Consistency, Listing, and Pagination: Why Object Stores Are Not File Systems
- The Consistency Model: Read-After-Write and the Limits of Listing

## Diagram
```mermaid
flowchart TD
    A[PUT returns success] --> B[GET same key returns new data]
    A --> C[ListObjectsV2 walks namespace]
    C --> D[Lexicographic order paginated by continuation token]
    D --> E[Not a snapshot of mutable namespace]
    E --> F[Key may appear twice or be missed]
    F --> G[List then process is fragile]
    G --> H[Use manifest or timestamped prefixes]
```
