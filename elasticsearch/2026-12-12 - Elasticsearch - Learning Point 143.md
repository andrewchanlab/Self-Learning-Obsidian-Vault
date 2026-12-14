---
title: "2026-12-12 - Elasticsearch - Learning Point 143"
tags:
  - learning
  - elasticsearch
created: 2026-12-12
---

# The Shard Request Cache: What It Remembers and What It Refuses To

## English

Every search request in Elasticsearch is fanned out to one shard copy per shard, and each of those shards keeps a small cache called the shard request cache. Its job is narrow but valuable: it stores the full response of a search request — the hits, the aggregations, the suggestions — keyed by the serialized request body plus the shard it was run against. If the exact same request arrives again and nothing has changed on that shard, the coordinating node can skip the query entirely and reuse the cached bytes. This is why dashboards that refresh on a timer, or a query that a thousand users fire identically, can be dramatically cheaper than the first one. The cache is disabled by default for requests that return hits, because those responses can be large; it is enabled by default for requests with `size: 0`, which is the classic aggregation-only analytics query.

The word 'exact' matters enormously. The cache key includes the whole request body, so changing even a single character — a different `from`, an extra space in a filter, a different `track_total_hits` value — produces a different key and a miss. This is why hand-built query strings that embed timestamps or random tie-breakers silently destroy cache hit rates. It is also why the cache is not a general-purpose answer cache: it does not understand that two syntactically different queries are semantically equivalent.

The invalidation rule is the part people forget. The cache is invalidated whenever the shard's underlying index changes — a refresh that makes new documents visible, a merge that rewrites segments, a delete. In a write-heavy index that refreshes every second, the request cache may be almost useless because it is wiped before it can be reused. In a read-heavy, slowly-changing index — a product catalogue, a reference dataset — it can be one of the highest-leverage optimisations available. The practical lesson is to match your refresh interval and your query patterns to the cache's lifetime, not to hope the cache saves you from a bad design.

You can inspect the cache through the nodes stats API under the `indices.request_cache` section, which reports `hit_count`, `miss_count`, `evictions`, and `memory_size_in_bytes`. A high eviction count with a low hit rate suggests the cache is too small or the working set of distinct queries is too large. A high miss count with stable queries suggests something is invalidating the cache — usually refreshes. The cache also lives on the heap, so it competes with field data and segment memory; it is not free.

Finally, the cache is per-shard and per-node, not cluster-wide. If a request is routed to a different replica copy (because of a node restart, a rebalance, or adaptive replica selection), it will miss even if the primary served the same request moments ago. This is one reason why deterministic routing and stable cluster topology improve cache behaviour: the same query hitting the same shard copy is what makes the cache work at all.

## 中文

在 Elasticsearch 中，每個搜尋請求都會被分發到每個分片的一份副本，而每個分片都有一個小型快取，稱為分片請求快取（shard request cache）。它的職責狹窄但珍貴：它以序列化後的請求主體加上所執行的分片作為鍵，儲存搜尋請求的完整回應——包括命中結果、聚合、建議。如果完全相同的請求再次到來，而該分片上沒有任何變動，協調節點就可以完全跳過查詢，直接重用快取位元組。這就是為何定時刷新的儀表板，或一千個使用者發出完全相同查詢時，成本可以遠低於第一次。對於會回傳命中結果的請求，此快取預設關閉，因為那些回應可能很大；對於 `size: 0` 的請求（典型的純聚合分析查詢），則預設開啟。

「完全相同」這個詞至關重要。快取鍵包含整個請求主體，所以只要改動一個字元——不同的 `from`、篩選條件中多一個空格、不同的 `track_total_hits` 值——就會產生不同的鍵而快取未命中。這就是為何手工建構、嵌入時間戳或隨機打破平局值的查詢字串，會悄悄破壞快取命中率。這也是為何此快取不是通用答案快取：它不理解兩個語法不同的查詢在語意上等價。

失效規則是人們最常忘記的部分。每當分片的底層索引變更——刷新讓新文件可見、合併重寫段、刪除——快取就會失效。在每秒刷新一次的寫入密集索引中，請求快取可能幾乎無用，因為它還來不及被重用就被清空。在讀取密集、變更緩慢的索引中——產品目錄、參考資料集——它可能是最高槓桿的優化之一。實際教訓是讓你的刷新間隔與查詢模式配合快取的存活時間，而不是指望快取來拯救糟糕的設計。

你可以透過節點統計 API 的 `indices.request_cache` 區段檢視快取，它會報告 `hit_count`、`miss_count`、`evictions` 和 `memory_size_in_bytes`。淘汰次數高而命中率低，表示快取太小或不同查詢的工作集太大。未命中次數高而查詢穩定，表示有東西在讓快取失效——通常是刷新。快取也佔用堆積記憶體，與 field data 和段記憶體競爭；它不是免費的。

最後，快取是每分片、每節點的，而非叢集範圍。如果請求被路由到不同的副本（因為節點重啟、重新平衡或自適應副本選擇），即使主分片片刻前才處理過相同請求，它也會未命中。這就是為何確定性路由和穩定的叢集拓撲能改善快取行為：讓相同查詢命中相同的分片副本，才是快取能運作的關鍵。

## Key Takeaway

The shard request cache only pays off when identical queries hit the same shard copy on an index that changes slowly enough for the cached bytes to survive.

## Related Concepts
- Shard-level caching
- Refresh interval

## Diagram
```mermaid
flowchart TD
    A[Search Request Arrives] --> B[Coordinating Node Fans Out]
    B --> C[Shard Copy Receives Request]
    C --> D[Build Cache Key From Body And Shard]
    D --> E{Key In Request Cache}
    E -->|Hit| F[Reuse Cached Response Bytes]
    E -->|Miss| G[Run Query On Shard]
    G --> H[Store Response In Cache]
    H --> F
    F --> I[Return Hits And Aggregations]
```
