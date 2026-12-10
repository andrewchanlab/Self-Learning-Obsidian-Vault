---
title: "2026-12-08 - Meilisearch - Learning Point 132"
tags:
  - learning
  - meilisearch
created: 2026-12-08
---

# Indexing Competes With Searching: CPU, Disk, and the Contention You Cannot See in the API

## English

Meilisearch's documentation describes indexing as asynchronous: you submit a document, get a task UID back, and poll until the task succeeds. What is easy to miss is that while a large indexing task is running, search quality of service can degrade. The engine does not pause the world to index; it processes writes in the background while continuing to serve reads. Both activities want the same resources — CPU cores, disk bandwidth, and the page cache — and the scheduler has to share them.

On the CPU side, indexing is genuinely expensive work: tokenising text, updating the inverted index, recomputing ranking data, and writing new pages into LMDB. A bulk import of hundreds of thousands of documents can saturate the cores the engine would otherwise use to answer queries. The visible symptom is not an error but a latency spike: p95 and p99 search times rise, especially for queries that need to scan many candidate documents. If you are also running the engine on a small container with few cores, this contention is more pronounced because there is less headroom to absorb the indexing burst.

Disk and page cache contend too. Indexing writes new pages, which evicts the pages that warm queries were relying on. So a heavy write burst can effectively re-cold the read path even though nothing about the queries changed. This is why a big backfill can make search feel sluggish for a while after the task reports success: the writes are done, but the cache needs time to warm back up as traffic resumes.

The operational lesson is to treat indexing as a workload you schedule rather than something you fire off whenever. Large imports are best done during low-traffic windows, or throttled by splitting them into batches with pauses in between so the engine can catch its breath. If you run a dedicated indexing path (for example, a separate process or a dedicated machine for writes), you isolate the contention entirely. Note that in a replicated deployment the replicas are *read* replicas: writes, settings changes and index creation must go to the leader, so you cannot simply point an importer at a replica. Even without that, simply being aware that a task completing does not mean the system is back to normal helps you set expectations and time your deploys.

A related subtlety: the engine's task queue processes tasks in order, and a very large task will block the tasks behind it. If you enqueue a huge reindex and then a settings change, the settings change waits. This is a feature — it keeps state deterministic — but it means a single oversized write can delay unrelated work. Monitoring task queue depth and task duration is how you notice this before users do.

The takeaway is that indexing and searching are not free of each other. Budget for the write path, schedule heavy writes away from peak traffic, and remember that a completed task is not the same as a recovered system.

## 中文

Meilisearch 的檔案把索引描述為非同步：你提交檔案、拿回一個任務 UID，然後輪詢直到任務成功。容易忽略的是，當一個大型索引任務正在執行時，搜尋的服務品質可能下降。引擎不會為了索引而暫停世界；它在背景處理寫入，同時繼續服務讀取。兩種活動爭奪同一批資源——CPU 核心、磁碟頻寬、頁快取——排程器必須共享它們。

在 CPU 方面，索引是真正昂貴的工作：把文字分詞、更新倒排索引、重算排名資料、把新頁面寫入 LMDB。一次數十萬份檔案的批次匯入，可以把引擎原本用來回答查詢的核心佔滿。可見的症狀不是錯誤，而是延遲尖峰：p95 和 p99 搜尋時間上升，尤其是需要掃描大量候選檔案的查詢。如果你還把引擎跑在核心數很少的小容器上，這種爭奪會更明顯，因為沒有足夠餘裕吸收索引的爆發。

磁碟與頁快取也會爭奪。索引寫入新頁面，會逐出暖查詢所依賴的頁面。所以一次大量寫入實際上可以令讀取路徑重新變冷，即使查詢本身什麼都沒改。這就是為何一次大型回填（backfill）可以在任務回報成功之後，仍令搜尋感覺遲緩一段時間：寫入完成了，但快取需要時間隨流量恢復而重新暖起來。

營運上的教訓是：把索引當作需要排程的工作負載，而不是隨時隨地想觸發就觸發。大型匯入最好在低流量時段進行，或者拆成批次、中間留停頓，讓引擎有喘息空間。若你有一條專屬的索引路徑（例如獨立程式或一台專責寫入的機器），你就完全隔離了這種爭奪。注意在副本部署中，副本是「讀」副本：寫入、設定變更與建立索引都必須送到 leader，因此你不能直接把匯入程式指向副本。即使沒有，單是意識到「任務完成不等於系統回復正常」，已能幫你設定期望、安排部署時機。

一個相關的微妙之處：引擎的任務佇列按順序處理任務，一個非常大的任務會阻塞後面的任務。如果你排入一個巨型重建索引，然後再排一個設定變更，設定變更要等。這是特性——它讓狀態保持確定——但意味著單一過大的寫入可以延誤無關的工作。監察任務佇列深度與任務時長，就是你比使用者更早察覺的方法。

要點是：索引與搜尋並非互不相干。為寫入路徑編預算、把大量寫入安排在遠離高峰的時間、並記住任務完成不等於系統已復原。

## Key Takeaway

Indexing and searching share CPU, disk, and page cache, so schedule heavy writes away from peak traffic and treat task completion as the start of recovery, not the end.

## Related Concepts
- Asynchronous task queue
- CPU and disk contention

## Diagram
```mermaid
flowchart TD
    A[Bulk Index Task] --> B[CPU Core Use]
    A --> C[Disk Write Load]
    A --> D[Page Cache Eviction]
    B --> E[Query CPU Starved]
    C --> F[Read IO Slower]
    D --> G[Warm Pages Lost]
    E --> H[Search Latency Spike]
    F --> H
    G --> H
```
