---
title: "2026-12-06 - Meilisearch - Learning Point 126"
tags:
  - learning
  - meilisearch
created: 2026-12-06
---

# The Soft-Delete Lifecycle: Why Deleting Documents Does Not Shrink Your Disk

## English

When you call the delete-documents endpoint, Meilisearch does not immediately erase bytes from disk. It records a deletion in the task queue, the task is processed asynchronously, and the engine marks the affected documents as removed from the searchable structures. From the user's perspective the documents vanish instantly — they stop appearing in results, stats drop, and a subsequent search will not find them. From the storage engine's perspective, the underlying key-value store (LMDB) still holds pages that once contained those entries. LMDB is a copy-on-write, memory-mapped B-tree store: it never overwrites a page in place, and it reclaims space only through a process that reuses freed pages for new writes. Until enough new data arrives to reuse those pages, the file on disk stays large.

This is the same phenomenon you see in many databases and is often called "soft deletion" at the storage layer. The logical record is gone; the physical space is a candidate for reuse. That distinction matters operationally in three ways. First, disk usage after a big delete will look wrong if you expect it to drop immediately — it may not drop at all, and that is not a bug. Second, if you delete and re-add the same corpus repeatedly, you are churning pages; the file may grow to a high-water mark and stay there. Third, memory-mapped files mean the operating system's page cache is doing a lot of the work, so a large file with mostly dead pages can still consume page cache that you would rather spend on live data.

Meilisearch exposes a compaction-oriented operation through the task queue: when you delete documents or an index, the engine schedules work that eventually compacts the underlying store. The practical guidance is to let those tasks complete and to avoid measuring disk usage mid-flight. If you truly need to reclaim space, the reliable lever is a dump-and-reimport into a fresh instance, or deleting the index entirely and recreating it — both of which produce a new, compact store rather than trying to squeeze the old one. Snapshots and dumps are the supported way to move to a smaller footprint without hand-editing files.

There is a deeper lesson here about expectations. A search engine is not a filesystem; "delete" means "remove from the index and stop returning it," not "shred the disk blocks." If your compliance story requires physical erasure, you need to think in terms of rebuilding the index from a source of truth that no longer contains the data, not in terms of a delete call. Many teams discover this only after an audit asks the question.

So when you delete a million documents and `du` shows the same number, do not panic and do not start deleting files by hand. Check the task status, let compaction run, and if you need the space back today, rebuild. Treat disk size as a high-water mark that tracks your peak corpus, not your current one.

## 中文

當你呼叫刪除檔案端點時，Meilisearch 不會立刻從磁碟抹除位元組。它在任務佇列中記錄一筆刪除，任務被非同步處理，引擎把受影響的檔案標記為從可搜尋結構中移除。從使用者的角度看，檔案瞬間消失——它們不再出現在結果中、統計數字下降、後續搜尋也找不到它們。但從儲存引擎的角度看，底層的鍵值儲存（LMDB）仍然持有曾經裝著那些條目的頁面。LMDB 是寫時複製（copy-on-write）、記憶體對映的 B 樹儲存：它從不就地覆寫頁面，只透過一個把釋放頁面重複利用於新寫入的過程來回收空間。在足夠的新資料到來、重用那些頁面之前，磁碟上的檔案會一直很大。

這現象在許多資料庫中都看得到，在儲存層常被稱為「軟刪除」。邏輯記錄已經不見；實體空間只是「可被重用」的候選。這個區別在維運上有三層意義。第一，大幅刪除之後，如果你期待磁碟用量立刻下降，你會覺得數字不對——它可能完全不降，而那不是 bug。第二，如果你反覆刪除又重建同一批語料，你是在翻攪頁面；檔案可能漲到一個高水位就停在那裡。第三，記憶體對映檔案意味著作業系統的頁快取在做大量工作，所以一個充滿死頁面的大檔案仍可能佔用你更想留給活資料的頁快取。

Meilisearch 透過任務佇列提供一個偏向壓實（compaction）的操作：當你刪除檔案或索引時，引擎會排程最終壓實底層儲存的工作。實務建議是讓那些任務完成，不要在任務進行中量測磁碟用量。如果你真的需要回收空間，可靠的槓桿是把資料 dump 出來、重新匯入一個全新的例項，或整個刪掉索引再重建——兩者都會產生一個新的、緊實的儲存，而不是試圖擠壓舊的。快照與 dump 是官方支援的途徑，讓你能在不用手動改檔案的情況下搬到更小的足跡。

這裡有更深的期望管理課題。搜尋引擎不是檔案系統；「刪除」的意思是「從索引移除、不再回傳」，不是「銷毀磁碟區塊」。如果你的合規故事要求實體抹除，你必須以「從已不含該資料的真相來源重建索引」來思考，而不是以一個刪除呼叫來思考。很多團隊是在稽核提出這個問題之後才發現這件事。

所以當你刪了一百萬份檔案而 `du` 顯示一樣的數字時，不要慌，也不要開始手動刪檔案。檢查任務狀態、讓壓實執行，如果你今天就要把空間拿回來，就重建。把磁碟大小當成追蹤你語料高峰的高水位，而不是目前的水位。

## Key Takeaway

Deleting documents removes them from search immediately but not from disk; LMDB reuses pages lazily, so reclaiming space means rebuilding or dump-and-reimport, not expecting the file to shrink.

## Related Concepts
- LMDB and memory mapping
- Dumps versus snapshots

## Diagram
```mermaid
flowchart TD
    A[Delete Documents Request] --> B[Task Queued]
    B --> C[Task Processed Asynchronously]
    C --> D[Documents Marked Removed]
    D --> E[Search Results Exclude Documents]
    D --> F[LMDB Pages Still Hold Old Entries]
    F --> G[Copy On Write Reuses Freed Pages]
    G --> H[Disk File Shrinks Only After Compaction]
```
