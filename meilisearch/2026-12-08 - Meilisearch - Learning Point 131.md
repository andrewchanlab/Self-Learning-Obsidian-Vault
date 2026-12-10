---
title: "2026-12-08 - Meilisearch - Learning Point 131"
tags:
  - learning
  - meilisearch
created: 2026-12-08
---

# The First Query Is Slow: Cold Start, Warm Caches, and What Actually Gets Cached

## English

A freshly started Meilisearch instance can answer the same query noticeably slower than one that has been serving traffic for a while. This is the cold-start effect, and understanding it prevents you from panicking when a benchmark run right after boot looks bad. The main reason is the operating system's page cache. Meilisearch stores its data in LMDB, a memory-mapped key-value store. When the process starts, the index is not copied into RAM; instead, the OS maps the database file into the process's address space and serves reads from disk on demand. The first read of a given page triggers a real disk I/O; subsequent reads of the same page hit the page cache and are orders of magnitude faster. So a cold instance gradually warms up as it touches the parts of the index that queries actually need.

There is a second layer inside the engine itself. Meilisearch keeps in-memory structures for the inverted index and for ranking; those are built or loaded as searches touch different terms. A query for a common word that hits thousands of documents pulls a different set of pages than a query for a rare term. This means warm-up is not a single switch — it is workload-shaped. A query that was fast yesterday may be slow today if it touches a term nobody has searched for recently and the OS has since evicted those pages to make room for other files.

The practical implication is that you should never measure latency on a freshly booted instance and treat it as representative. Production benchmarks should either run a representative warm-up query set first, or report both cold and warm numbers separately. When you scale horizontally or restart a node, expect a brief window where p99 latency is worse than steady state. If your traffic is spiky, you can proactively warm the instance by replaying a sample of your most common queries after boot, before you send real user traffic to it.

Memory pressure changes the picture too. If the host is under memory pressure, the kernel may evict pages that Meilisearch was relying on, and latency degrades even though nothing in the engine changed. This is why memory budgeting matters: the OS page cache and the process's own allocations compete for the same RAM. A machine that is technically big enough but also running other memory-hungry services will show erratic latency because the cache keeps getting thrashed.

The takeaway is that latency is a property of the system in a particular state, not a constant. Treat cold start as a first-class operational concern: warm your instances, measure warm and cold separately, and keep enough free memory that the page cache can do its job.

## 中文

一個剛啟動的 Meilisearch 例項，回應同一個查詢的速度可能明顯慢過一個已經服務了一段時間的例項。這就是冷啟動效應（cold start），理解它可以避免你在開機後立即跑基準測試、看到難看的數字就慌張。主因是作業系統的頁快取（page cache）。Meilisearch 把資料存在 LMDB 這個記憶體對映（memory-mapped）的鍵值儲存裡。程式啟動時，索引不會被複製進 RAM；作業系統只是把資料庫檔案對映到程式的位址空間，讀取時才按需要從磁碟取。某個頁面第一次被讀取會觸發真正的磁碟 I/O；之後再讀同一個頁面就命中頁快取，快上幾個數量級。所以冷例項會隨著查詢觸及索引中真正需要的部分而慢慢暖起來。

引擎內部還有第二層。Meilisearch 會為倒排索引和排名保留記憶體結構，這些結構隨著搜尋觸及不同詞項而被建立或載入。搜尋一個命中數千份檔案的常見詞，與搜尋一個罕見詞，拉取的頁面集合完全不同。這意味著暖機不是一個開關，而是由工作負載塑造的。昨天很快的查詢，今天可能變慢，因為它觸及的詞最近無人搜尋，而作業系統已把那些頁面逐出，騰出空間給其他檔案。

實際含義是：永遠不要在剛開機的例項上量度延遲並當作代表性數字。生產基準測試應該先跑一組具代表性的預熱查詢，或者分開報告冷、暖兩組數字。當你水平擴充套件或重啟節點時，預期會有一段短暫時間 p99 延遲比穩定狀態差。若流量有尖峰，你可以在開機後主動重播最常見查詢的樣本，先把例項暖好，才把真實使用者流量送過去。

記憶體壓力也會改變局面。若主機處於記憶體壓力之下，核心可能逐出 Meilisearch 依賴的頁面，延遲就會變差，即使引擎內部什麼都沒改。這就是為何記憶體預算很重要：作業系統頁快取與程式自身的配置爭奪同一份 RAM。一部機器技術上夠大，但同時跑著其他吃記憶體的服務，延遲就會忽高忽低，因為快取不斷被沖刷。

要點是：延遲是系統在某個狀態下的屬性，不是常數。把冷啟動當作正經的營運問題：為例項預熱、分開量度冷暖、並保留足夠的閒置記憶體讓頁快取發揮作用。

## Key Takeaway

Latency depends on whether the OS page cache and the engine's in-memory structures are warm, so measure cold and warm separately and warm instances before sending real traffic.

## Related Concepts
- LMDB memory mapping
- Operating system page cache

## Diagram
```mermaid
flowchart TD
    A[Process starts] --> B[LMDB file mapped]
    B --> C[Query arrives]
    C --> D[Page read from disk]
    D --> E[Page cached in RAM]
    E --> F[Later queries fast]
    C --> G[Inverted index loaded]
    G --> E
    H[Eviction pressure] --> D
```
