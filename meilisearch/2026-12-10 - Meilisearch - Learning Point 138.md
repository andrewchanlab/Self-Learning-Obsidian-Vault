---
title: "2026-12-10 - Meilisearch - Learning Point 138"
tags:
  - learning
  - meilisearch
created: 2026-12-10
---

# The Indexing Budget: Why Writes and Searches Fight Over the Same Machine

## English

A single Meilisearch process serves two very different workloads from the same pool of resources: the HTTP server answering search queries, and the indexing engine consuming queued writes. They are not isolated from each other. When a large batch of documents is being indexed, the engine is doing CPU-intensive tokenisation, building inverted index structures, and writing to LMDB — the memory-mapped key-value store that holds the index. That work competes with search for CPU cores, for disk I/O, and for the operating system's page cache. The most visible symptom is a spike in search latency precisely when a bulk import is running, even though nothing about the queries themselves changed. This is the contention you cannot see in the API: every individual search response looks normal, but p99 latency quietly climbs. A second effect is memory pressure. LMDB relies on the OS page cache to keep hot index pages in RAM; when indexing writes new pages, they evict older ones, so the first searches after a big import may be slower simply because the working set has to be re-read from disk. This is a form of cold start triggered by your own writes. Practical mitigations fall into three buckets. First, schedule: run large imports during low-traffic windows rather than in the middle of the day. Second, throttle: submit documents in smaller batches with pauses between them, so indexing never monopolises the machine for a long uninterrupted stretch. Third, isolate: if your workload is heavy on both sides, consider running indexing against a separate instance and swapping indexes, or sizing the machine so there is headroom for both. The mental model to keep is a budget: every write spends CPU and I/O that search could have used, and every search spends page-cache warmth that indexing could have used. Understanding this budget turns mysterious latency spikes into predictable, plannable events.

## 中文

同一個 Meilisearch 行程要從同一池資源裡，服務兩種截然不同的工作負載：處理搜尋查詢的 HTTP 伺服器，以及消化佇列中寫入的索引引擎。兩者並不互相隔離。當一大批檔案正在被索引時，引擎正在做吃 CPU 的分詞、建立倒排索引結構，並寫入 LMDB——那個用來存放索引、以記憶體對映方式存取的鍵值儲存。這些工作會跟搜尋搶 CPU 核心、搶磁碟 I/O，也搶作業系統的頁快取（page cache）。最明顯的症狀，就是在大批匯入正在跑的時候，搜尋延遲突然飆高，即使查詢本身完全沒變。這就是你在 API 上看不到的資源爭用：每一筆搜尋回應看起來都正常，但 p99 延遲悄悄往上爬。第二個效應是記憶體壓力。LMDB 依賴作業系統的頁快取，把熱門的索引頁留在 RAM 裡；當索引寫入新頁時，會把舊頁擠出去，所以大批匯入之後的最初幾次搜尋可能比較慢，純粹是因為工作集要重新從磁碟讀回來。這是一種由你自己的寫入所觸發的冷啟動。實務上的緩解方法大致分三類。第一是排程：把大型匯入安排在低流量時段，而不是在白天正中間跑。第二是限流：把檔案拆成較小的批次送出，批次之間留點停頓，讓索引不會長時間不間斷地獨佔整臺機器。第三是隔離：如果你的負載兩邊都很重，可以考慮對另一個例項做索引再交換索引，或者把機器規格開大一點，讓兩邊都有餘裕。要記住的心智模型是一個預算：每一次寫入都花掉搜尋本來可以用的 CPU 與 I/O，而每一次搜尋都花掉索引本來可以用的頁快取熱度。理解這個預算，就能把莫名其妙的延遲尖峰，變成可預測、可規劃的事件。

## Key Takeaway

Indexing and searching share the same CPU, disk, and page cache, so plan bulk writes as a scheduled, throttled activity rather than something that runs invisibly alongside live traffic.

## Related Concepts
- Indexing Competes With Searching: CPU, Disk, and the Contention You Cannot See in the API
- Memory Budgeting: How Meilisearch Uses RAM and Why It Matters

## Diagram
```mermaid
flowchart TD
    A[Bulk Write Batch] --> B[Indexing Engine]
    B --> C[CPU Tokenisation]
    B --> D[LMDB Page Writes]
    C --> E[CPU Contention]
    D --> F[Page Cache Eviction]
    E --> G[Search Latency Spike]
    F --> G
    G --> H[Throttle Schedule Isolate]
```
