---
title: "2026-11-29 - Meilisearch - Learning Point 108"
tags:
  - learning
  - meilisearch
created: 2026-11-29
---

# The Search Engine's Own Memory: Caches, Warm-Up, and the Cost of a Cold Start

## English

A freshly started Meilisearch instance and one that has been serving traffic for an hour feel like different products. The reason is not that the engine changes — it is that the operating system's page cache and the engine's internal structures fill up with the data that queries actually touch. Meilisearch stores its index in LMDB, a memory-mapped key-value store. Memory mapping means the index file is mapped into the process's address space, and reads become ordinary memory accesses that the kernel serves from RAM when the relevant pages are resident. On a cold start, those pages are on disk, so the first queries pay disk-read latency. After a few minutes of real traffic, the hot pages — the term dictionary, the posting lists for common words — are cached, and lookups become microsecond-scale memory reads.

This is why benchmarks run on a freshly booted machine can look dramatically worse than production numbers, and why a benchmark that runs the same query a thousand times in a loop can look dramatically better. Neither is lying; they are measuring different states of the cache. If you want a number that reflects reality, warm the instance with a representative sample of real queries first, then measure. And if you are comparing two engines, make sure both are equally warm, or you are comparing cache states rather than engines.

There is a second layer of caching above the page cache: the engine's own internal caches for things like prefix lookups and frequently requested posting lists. These are bounded, and they can be evicted under memory pressure. This is one reason memory budgeting matters so much — not just for holding the index, but for holding the working set that makes queries fast. An instance sized to exactly fit the index on disk will thrash, because the OS needs room for hot pages plus the rest of the system.

Warm-up is therefore a legitimate operational practice, not a hack. After a deploy, a restart, or a snapshot restore, you can issue a handful of representative queries against each index to pull the hot pages into memory before real users arrive. The same logic applies after a large reindex: the new index is cold even though the old one was hot, so a blue-green cutover that swaps indexes instantly can produce a brief latency spike unless you warm the new index first.

Finally, remember that writes disturb the cache too. A large batch import pushes new pages through memory and can evict the hot ones, which is why search latency sometimes degrades during heavy indexing even though the two processes are separate. The mental model to keep: Meilisearch's speed is partly a property of the engine and partly a property of the machine's memory state, and only the first half is guaranteed.

## 中文

一個剛啟動的 Meilisearch 例項，與一個已經服務了一小時的例項，用起來像是兩種不同的產品。原因不是引擎變了，而是作業系統的頁快取（page cache）與引擎的內部結構，已經填滿了查詢真正會碰到的資料。Meilisearch 把索引存放在 LMDB 這個記憶體對映（memory-mapped）的鍵值儲存中。記憶體對映的意思是，索引檔案被對映到行程的位址空間，讀取就變成普通的記憶體存取，當相關頁面駐留在 RAM 時由核心直接服務。冷啟動時這些頁面還躺在磁碟上，所以最初的幾次查詢要付磁碟讀取延遲；經過幾分鐘真實流量後，熱頁面——詞典、常見詞的倒排列表（posting list）——已被快取，查詢就變成微秒級的記憶體讀取。

這就是為何在剛開機的機器上跑的基準測試，數字可能比生產環境難看得多；也是為何把同一個查詢迴圈跑一千次的基準測試，數字可能好看得多。兩者都沒有說謊，它們只是量測了快取的不同狀態。若你想要反映現實的數字，先用一批有代表性的真實查詢把例項預熱，再開始量測。若你在比較兩個引擎，務必讓兩者處於同樣的預熱程度，否則你比較的是快取狀態，而不是引擎。

頁快取之上還有第二層：引擎自己針對字首查詢、常用倒排列表等物件的內部快取。這些快取有上限，在記憶體壓力下會被驅逐。這也是記憶體預算如此重要的原因之一——不只是為了裝下索引，更是為了裝下讓查詢變快的工作集（working set）。若例項的記憶體剛好只夠裝下磁碟上的索引，它會不斷顛簸（thrash），因為作業系統還需要空間放熱頁面與系統本身。

因此，預熱是正當的維運做法，不是取巧。部署、重啟或從快照還原之後，你可以對每個索引送出少量具代表性的查詢，在真實使用者到來之前把熱頁面拉進記憶體。同樣的邏輯適用於大規模重建索引之後：新索引是冷的，即使舊索引是熱的，所以若藍綠切換（blue-green cutover）瞬間換掉索引，卻沒有先預熱新索引，就可能出現短暫的延遲尖峰。

最後，別忘了寫入也會擾動快取。大批次匯入會把新頁面推過記憶體，可能驅逐熱頁面，這就是為何在大量索引期間搜尋延遲有時會變差，即使兩個行程是分開的。要記住的心智模型是：Meilisearch 的速度一部分是引擎的性質，一部分是機器記憶體狀態的性質，而只有前半部分是有保證的。

## Key Takeaway

Meilisearch's perceived speed depends heavily on cache warmth, so benchmark and deploy with warm-up in mind rather than trusting cold-start numbers.

## Related Concepts
- LMDB memory mapping
- Page cache and working set

## Diagram
```mermaid
flowchart TD
    A[Fresh Meilisearch Start] --> B[Index File On Disk]
    B --> C[LMDB Memory Mapping]
    C --> D[Cold Page Cache]
    D --> E[First Queries Pay Disk Latency]
    E --> F[Traffic Warms Hot Pages]
    F --> G[Term Dictionary And Posting Lists Cached]
    G --> H[Microsecond Memory Reads]
```
