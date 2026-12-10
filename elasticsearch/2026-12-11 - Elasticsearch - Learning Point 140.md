---
title: "2026-12-11 - Elasticsearch - Learning Point 140"
tags:
  - learning
  - elasticsearch
created: 2026-12-11
---

# Indexing Buffers and Segments: Where Your Document Actually Waits

## English

When you send a document to Elasticsearch, it does not go straight to disk. It first lands in an in-memory indexing buffer, which accumulates new documents and their inverted index structures until a threshold is reached. That threshold is governed by `indices.memory.index_buffer_size` (a percentage of heap, defaulting to around 10%), shared across all active shards on the node. Once the buffer fills, Elasticsearch flushes its contents into a new Lucene segment. This is why indexing is fast in bursts: you are writing to RAM first, and the expensive work of building a durable segment happens in batches rather than per document.

A segment is an immutable unit. Once written, a segment's files never change; documents in it are never edited in place. Instead, a document update marks the old version as deleted (a bit in a `.liv` file) and writes the new version into the buffer, eventually a new segment. This is the same immutability rule that makes Lucene's inverted indexes so compressible and cache-friendly — but it also means deleted documents keep occupying space until a merge rewrites the segments that contain them. That is why `_forcemerge` exists, and why calling it too often on a live index is a bad idea.

Refresh is the step that makes buffered documents visible to search. A refresh takes the in-memory buffer, writes a new segment to the filesystem cache, and opens a new searcher so queries can see it. It does not guarantee durability — the files are in the OS cache, not necessarily flushed to disk. Durability comes from the translog, an append-only write-ahead log. Every indexing operation is written to the translog before it is acknowledged, so a crash can replay the translog to recover anything that was in memory but not yet in a segment. A flush (not a refresh) is what commits the translog and forces an fsync.

Merging is the background process that keeps the segment count from exploding. Lucene's tiered merge policy groups segments of similar size and merges them into larger ones, discarding deleted documents along the way. Merges are I/O-heavy and CPU-heavy, which is why aggressive indexing and aggressive merging can fight each other. If you index a huge batch and then immediately force a merge, you pay for both the write and the rewrite. Understanding this pipeline — buffer, refresh, segment, translog, merge — is what lets you reason about why a freshly indexed document might not appear in search for a second, or why disk usage keeps growing even when your document count is flat.

## 中文

當你送出一份檔案到 Elasticsearch，它不會直接寫入磁碟。檔案首先進入記憶體中的索引緩衝區（indexing buffer），連同它的倒排索引結構一起累積，直到觸及某個門檻。這個門檻由 `indices.memory.index_buffer_size` 控制（佔堆積記憶體的百分比，預設約 10%），由節點上所有活躍分片共用。緩衝區滿了之後，Elasticsearch 會把內容刷成一個新的 Lucene segment（段）。這就是為何索引在批次處理時特別快：你先寫入 RAM，而建立持久 segment 這種昂貴的工作是分批進行，而不是逐份檔案做。

Segment 是不可變的單位。一旦寫入，segment 的檔案就不再改變；裡面的檔案永遠不會被原地編輯。相反地，更新一份檔案會把舊版本標記為已刪除（在 `.liv` 檔案裡的一個位元），再把新版本寫進緩衝區，最終成為新的 segment。這條不可變規則正是 Lucene 倒排索引如此容易壓縮、對快取如此友善的原因——但它也意味著已刪除的檔案會一直佔用空間，直到合併（merge）重寫了包含它們的 segment。這就是 `_forcemerge` 存在的原因，也是為何在活躍索引上頻繁呼叫它是個壞主意。

Refresh 是讓緩衝中的檔案對搜尋可見的步驟。一次 refresh 會把記憶體緩衝區寫成新 segment 到檔案系統快取，並開啟新的 searcher 讓查詢能看到它。它不保證永續性——檔案在作業系統快取中，未必已刷到磁碟。永續性來自 translog，一個只追加的預寫日誌（write-ahead log）。每個索引操作在被確認之前都會先寫入 translog，所以當機後可以重放 translog 來復原那些還在記憶體、尚未進入 segment 的資料。Flush（不是 refresh）才是提交 translog 並強制 fsync 的動作。

合併是防止 segment 數量爆炸的背景程式。Lucene 的分層合併策略（tiered merge policy）會把大小相近的 segment 分組合併成更大的，順便丟棄已刪除的檔案。合併既吃 I/O 又吃 CPU，所以激進的索引與激進的合併會互相打架。如果你索引了一大批資料，然後立刻強制合併，你等於付了兩次代價：一次寫入，一次重寫。理解這條管線——緩衝區、refresh、segment、translog、合併——才能讓你推理出為何剛索引的檔案可能一秒內搜不到，或為何檔案數沒變、磁碟用量卻持續成長。

## Key Takeaway

A document lives in four places before it is truly durable — buffer, translog, segment, and merged segment — and each stage has its own visibility and cost.

## Related Concepts
- Translog and Durability
- Segment Merging Policy

## Diagram
```mermaid
flowchart TD
    A[Document Index Request] --> B[Translog Append]
    B --> C[In Memory Index Buffer]
    C --> D{Buffer Threshold Reached}
    D -->|No| C
    D -->|Yes| E[New Lucene Segment]
    E --> F[Filesystem Cache]
    F --> G[Refresh Opens Searcher]
    E --> H[Immutable Segment Merge Later]
    G --> I[Document Searchable]
```
