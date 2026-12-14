---
title: "2026-12-13 - Elasticsearch - Learning Point 148"
tags:
  - learning
  - elasticsearch
created: 2026-12-13
---

# Why Your Index Grows Faster Than Your Data: Deleted Documents and Segment Merging

## English

You delete half your documents and the index size barely moves. You update every document once and the index doubles. This is not a bug — it is the direct consequence of how Elasticsearch stores data in immutable segments. Understanding this saves you from panicked reindexing and unnecessary disk upgrades.

When you index a document, it goes into a new in-memory segment that is eventually flushed to disk as an immutable segment file. When you delete a document, Elasticsearch does not rewrite the segment; it writes a `.del` file listing the deleted document IDs. The segment still occupies the same disk space. When you update a document, the old version is marked deleted and a new version is written into a new segment. So every update is really a delete plus an insert. Over time, segments accumulate deleted documents that still consume disk.

Segment merging is the cleanup mechanism. A background process periodically merges smaller segments into larger ones, physically dropping deleted documents in the process. After a merge, the `.del` files and their corresponding document data are gone, and the index shrinks. But merging is expensive — it reads and rewrites large files — so Elasticsearch throttles it and only merges when it makes sense. The result: between merges, disk usage can be significantly higher than the live document count suggests.

You can see the gap directly. The `_cat/indices` API shows `docs.count` (live documents) and `store.size` (disk bytes). The `_stats` API goes further with `segments.count`, `segments.deleted`, and `segments.memory`. A high ratio of deleted to live documents — say, `segments.deleted` approaching `docs.count` — is the signal that a force merge would reclaim space. `POST my-index/_forcemerge?max_num_segments=1` rewrites the index into a single segment per shard, dropping all deleted documents. It is expensive and should be run during low traffic, never on active write indices.

For time-series data, the pattern is different: instead of force merging, you delete whole indices behind an alias, or use ILM to roll over and delete old indices. Deleting an entire index is nearly free — the shard files are simply removed. That is why the guidance for logs is "delete by index, not by document." The lesson: understand what your disk is actually holding. Live documents, deleted documents, and merge overhead are three different numbers, and only one of them is your data.

## 中文

你刪掉一半文件，索引大小幾乎沒變。你把每份文件更新一次，索引就變成兩倍。這不是 bug——而是 Elasticsearch 以不可變 segment 儲存資料的直接後果。理解這一點，能讓你免於慌張重建索引與不必要的磁碟升級。

當你索引一份文件，它會進入一個新的記憶體內 segment，最終刷到磁碟成為不可變的 segment 檔案。當你刪除一份文件，Elasticsearch 不會重寫 segment；它寫一個 `.del` 檔，列出被刪除的文件 ID。segment 仍佔用相同磁碟空間。當你更新一份文件，舊版本被標記為已刪除，新版本寫入新 segment。所以每次更新其實都是刪除加插入。久而久之，segment 會累積仍佔用磁碟的已刪除文件。

segment 合併就是清理機制。背景程序會定期把較小的 segment 合併成較大的，過程中實際丟棄已刪除的文件。合併之後，`.del` 檔與其對應的文件資料就消失了，索引也會縮小。但合併很貴——它要讀寫大型檔案——所以 Elasticsearch 會節流，只在合理時才合併。結果就是：在兩次合併之間，磁碟用量可能遠高於存活文件數所暗示的量。

你可以直接看到這個落差。`_cat/indices` API 顯示 `docs.count`（存活文件）與 `store.size`（磁碟位元組）。`_stats` API 更進一步提供 `segments.count`、`segments.deleted` 與 `segments.memory`。已刪除對存活文件的高比率——比如 `segments.deleted` 接近 `docs.count`——就是該做 force merge 回收空間的訊號。`POST my-index/_forcemerge?max_num_segments=1` 會把索引重寫成每個分片單一 segment，丟棄所有已刪除文件。它很貴，應在低流量時執行，絕不要對活躍寫入的索引用。

對時序資料，模式不同：與其 force merge，你透過別名刪除整個索引，或用 ILM 滾動並刪除舊索引。刪除整個索引幾乎免費——分片檔案直接移除。這就是為什麼日誌的指導原則是「按索引刪除，而非按文件刪除」。教訓是：了解你的磁碟實際裝了什麼。存活文件、已刪除文件與合併開銷是三個不同數字，而只有其中一個是你的資料。

## Key Takeaway

Deletes and updates leave dead documents in immutable segments until a merge reclaims them — watch `segments.deleted` versus `docs.count`, and prefer deleting whole indices for time-series data.

## Related Concepts
- Document updates are deletes and inserts
- Force merge

## Diagram
```mermaid
flowchart TD
    A[Index Document] --> B[New In Memory Segment]
    B --> C[Flush To Immutable Segment]
    C --> D[Delete Writes Del File]
    D --> E[Update Is Delete Plus Insert]
    E --> F[Deleted Docs Accumulate On Disk]
    F --> G[Background Segment Merging]
    G --> H[Space Reclaimed Index Shrinks]
    G --> F
```
