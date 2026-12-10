---
title: "2026-12-07 - Elasticsearch - Learning Point 130"
tags:
  - learning
  - elasticsearch
created: 2026-12-07
---

# Indexing Rate vs Search Rate: The Contention You Cannot See in Dashboards

## English

Elasticsearch runs indexing and search on the same nodes, competing for the same CPU cores, the same page cache, and the same disk. When indexing throughput rises, search latency rises too — not because the query got slower, but because it is now waiting in line. The thread pools are separate (`write` and `search`), but the underlying resources are not. This is why a cluster that performs beautifully during a quiet morning can feel sluggish during a nightly bulk import, even though nothing in the query changed.

The mechanism is partly CPU scheduling and partly cache pressure. Lucene relies heavily on the operating system's page cache to serve segment reads without hitting disk. A heavy indexing job constantly writes new segments and causes merges, which evict useful search segments from the page cache. The next query then has to read from disk, and latency jumps by an order of magnitude. You can see this in `_nodes/stats` under `indices.search.query_time_in_millis` climbing while `indices.indexing.index_time_in_millis` is also high — the two rise together during contention.

There are a few practical responses. The first is to schedule heavy bulk loads outside peak search hours, which sounds obvious but is often forgotten when a pipeline is built. The second is to route indexing and search to different node roles: dedicated ingest or data-hot nodes for writes, dedicated coordinating nodes for reads, so that a search request does not queue behind a bulk request on the same thread pool. The third is to reduce the cost of indexing itself — lower refresh frequency, larger bulk batches, fewer fields — so that the write side consumes less of the shared resources.

A subtler point is that search and indexing contend differently at different timescales. Search is bursty: a single query might take 200 ms of CPU and then release it. Indexing is sustained: a bulk request holds CPU and I/O for seconds. So a cluster can look idle in a one-minute average while individual searches are queuing behind a bulk request that happens to land in the same second. Per-second metrics, or the slow log, reveal this where averages hide it.

Finally, remember that the coordinator node is shared too. Every search request and every bulk request passes through a coordinating node that fans out to shards and merges results. If that node is also doing indexing work, its merge-and-reduce step competes with indexing threads. Separating coordinating nodes from data nodes is one of the simplest ways to keep read latency predictable when write volume is unpredictable.

## 中文

Elasticsearch 將索引同搜尋放喺同一批節點上面跑，兩者爭奪同一批 CPU 核心、同一個 page cache、同一塊磁碟。當索引吞吐量上升，搜尋延遲亦會跟住上升——唔係因為查詢本身變慢，而係因為佢而家要排隊。執行緒池係分開嘅（`write` 同 `search`），但底層資源唔係。呢個就解釋咗點解一個喺寧靜早上表現出色嘅叢集，喺夜間大量匯入期間會覺得窒，即使查詢完全冇改過。

機制一部分係 CPU 排程，一部分係快取壓力。Lucene 極度依賴作業系統嘅 page cache 去服務 segment 讀取，唔使掂磁碟。一個重型索引任務不斷寫新 segment 又引發合併，就會將有用嘅搜尋 segment 擠出 page cache。下一個查詢就要由磁碟讀，延遲即刻跳一個數量級。你可以在 `_nodes/stats` 睇到 `indices.search.query_time_in_millis` 上升，同時 `indices.indexing.index_time_in_millis` 亦高——喺爭奪期間，兩者會一齊升。

應對方法有幾個。第一係將重型 bulk 匯入安排喺搜尋高峰以外嘅時段，聽落好明顯，但建立管道時經常被遺忘。第二係將索引同搜尋分派去唔同角色嘅節點：用專責 ingest 或者 data-hot 節點處理寫入，用專責 coordinating 節點處理讀取，咁一個搜尋請求就唔會喺同一個執行緒池度排喺一個 bulk 請求後面。第三係降低索引本身嘅成本——降低 refresh 頻率、加大 bulk 批次、減少欄位——令寫入面消耗少啲共享資源。

更微妙嘅一點係，搜尋同索引喺唔同時間尺度上爭奪嘅方式唔同。搜尋係突發式：一個查詢可能用 200 毫秒 CPU 然後就放返出嚟。索引係持續式：一個 bulk 請求會佔住 CPU 同 I/O 幾秒。所以一個叢集喺一分鐘平均值睇落好似好閒，但個別搜尋其實喺度排隊等一個啱啱同一秒落地嘅 bulk 請求。每秒級嘅指標，或者 slow log，就會喺平均值掩蓋嘅地方揭示出嚟。

最後要記住，協調節點都係共享嘅。每個搜尋請求同每個 bulk 請求都要經過一個協調節點，由佢分發去分片再合併結果。如果嗰個節點同時做緊索引工作，佢嘅合併同歸約步驟就會同索引執行緒爭。將協調節點同資料節點分開，係喺寫入量難以預測時保持讀取延遲穩定最簡單嘅方法之一。

## Key Takeaway

Indexing and search share the same CPU, page cache, and disk on every node, so rising write volume silently raises search latency even when queries are unchanged.

## Related Concepts
- The search thread pool and concurrency limits
- Hot-warm-cold architecture and node roles

## Diagram
```mermaid
flowchart TD
    A[Bulk Indexing Load] --> B[New Segments and Merges]
    B --> C[Page Cache Eviction]
    B --> D[CPU and Disk Contention]
    C --> E[Search Reads Hit Disk]
    D --> F[Search Waits in Line]
    E --> G[Search Latency Rises]
    F --> G
    G --> H[Schedule Loads or Split Roles]
```
