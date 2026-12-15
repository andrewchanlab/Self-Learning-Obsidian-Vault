---
title: "2026-12-15 - Meilisearch - Learning Point 153"
tags:
  - learning
  - meilisearch
created: 2026-12-15
---

# The Merge Policy: How Repeated Writes Become One Index

## English

When you write a document, Meilisearch does not rewrite the whole index in place. It stores its inverted indexes in LMDB — Lightning Memory-Mapped Database, an embedded transactional key-value store — rather than in an LSM-tree of append-only segments that get merged in the background. Indexing work is queued as tasks and auto-batched; a single writer applies chunked deltas to LMDB inside one write transaction, and searches keep running concurrently against the same store. Meilisearch deliberately avoids the LSM design because its higher write amplification, especially under parallel writes, is exactly what they wanted to avoid.

Deletion is where the storage engine shows its hand. When you delete documents from a Meilisearch index, disk usage often stays the same, because LMDB marks the freed space internally as reusable but does not hand it back to the operating system — and because there are no periodic compaction operations to rewrite anything. That is a deliberate design choice for performance, not an oversight, and it means a disk-usage alarm after a large delete is expected rather than a bug.

Two practical consequences follow. First, batch size matters more than you might think: Meilisearch auto-batches queued indexing tasks, so grouping writes into batches of hundreds or thousands reduces per-request overhead and keeps the task queue short. Second, indexing runs concurrently with search in the same process, so a heavy import competes for CPU and disk I/O — which is why an import job can make queries feel slower even though no query settings changed. Steady, moderate ingestion is usually gentler than a huge burst followed by silence.

There is also a correctness angle. A document's identity is its primary key: re-adding a document whose primary key already exists updates that document rather than adding a second one, so the later write wins. If your identifiers are unstable — for example, a hash of mutable content — you will accumulate near-duplicate documents instead of replacing them. Stable identifiers are therefore not just an API convention; they are what lets the storage engine keep the index small and the results deduplicated.

## 中文

當你寫入一份檔案，Meilisearch 並不會原地重寫整個索引。它的倒排索引存放在 LMDB（Lightning Memory-Mapped Database，一個內嵌式交易型鍵值儲存）之中，而不是像日誌結構合併樹（LSM-tree）那樣由追加式段組成、於背景合併。索引工作會排成任務佇列並自動批次處理；單一寫入執行緒在一次寫入交易內，把分塊的增量套用到 LMDB，而搜尋則同時針對同一個儲存繼續運作。Meilisearch 刻意避開 LSM 設計，正因為它在平行寫入下較高的寫入放大，恰巧是他們要避免的東西。

刪除最能看出這個儲存引擎的取態。當你從 Meilisearch 索引刪除文件，磁碟用量通常不會下降，因為 LMDB 只是把釋出的空間在內部標記為可重用，並沒有交還給作業系統——而且根本沒有定期壓實（compaction）作業去重寫任何東西。這是為效能而作的刻意設計，而不是疏漏，所以在大量刪除之後看到磁碟用量告警，是預期之內而非 bug。

由此得出兩個實務後果。第一，批次大小比你想像中更重要：Meilisearch 會把排隊的索引任務自動批次處理，因此把寫入分成數百或數千份一批，可以減少逐個請求的開銷、令任務佇列保持短。第二，索引與搜尋在同一個行程內並行，所以一次沉重的匯入會與搜尋爭奪 CPU 與磁碟 I/O——這就是為什麼一個匯入工作會讓查詢感覺變慢，即使你完全沒有改動查詢設定。穩定而適度的寫入，通常比「一次巨大爆發之後長時間靜默」溫和得多。

還有一個正確性層面。文件的身份就是它的主鍵（primary key）：重新加入一份主鍵已存在的文件，是更新那份文件，而不是新增第二份，所以後寫者勝。若你的識別碼不穩定——例如用可變內容的雜湊值——你將累積出近乎重複的檔案而非取代它們，合併也就無從收攏。因此，穩定的識別碼不只是 API 慣例，它正是儲存引擎得以保持索引精簡、結果不重複的根本原因。

## Key Takeaway

Meilisearch stores its inverted index in LMDB and auto-batches queued indexing tasks, so stable primary keys and sensible batch sizes are what keep both disk usage and query latency under control.

## Related Concepts
- The Indexing Pipeline
- Soft Deletion, Compaction, and Why Your Disk Does Not Shrink After a Delete

## Diagram
```mermaid
flowchart TD
    A[Write document] --> B[Append small segment]
    B --> C[Background merge]
    C --> D[Read several segments]
    D --> E[Resolve newer version by primary key]
    E --> F[Drop superseded entries]
    F --> G[Write one fresh segment]
    G --> H[Unlink old files]
```
