---
title: "2026-12-07 - Elasticsearch - Learning Point 128"
tags:
  - learning
  - elasticsearch
created: 2026-12-07
---

# Indexing Rate Limiting and Merge Throttling: The Brakes You Never Noticed

## English

Elasticsearch looks like it accepts writes at whatever speed you push them, but underneath there are several throttles that decide how fast a shard is really allowed to absorb documents. The first is the indexing pressure mechanism: when the sum of memory held by in-flight indexing requests (measured as bytes reserved on the coordinating and primary shards) crosses a soft limit, new indexing requests are delayed rather than rejected. If the pressure keeps climbing toward a hard limit, requests fail with an `EsRejectedExecutionException`. This is not a bug — it is the cluster telling you that segments are being created faster than they can be merged away.

The second brake is merge throttling. Every refresh produces a new small Lucene segment, and background merges combine those segments into larger ones. Merges are I/O-heavy and compete with search and indexing for disk bandwidth. Elasticsearch measures how many merges are currently outstanding relative to the number of indexing threads and, when the ratio is too high, it blocks new indexing threads until merges catch up. You can see this in `_nodes/stats` under `indices.merges.total_throttled_time_in_millis` — a number that grows quietly when your write pipeline is outrunning the disk.

The practical consequence is that a bulk indexing job which looks slow is often not slow because of CPU or network: it is slow because the merge scheduler is deliberately pacing it. Increasing bulk size or thread count can make things worse, not better, because more concurrent segments means more merge pressure. The fix is usually to lower the refresh interval during a bulk load (for example, set `index.refresh_interval` to `-1` or a large duration, then refresh manually at the end) so fewer tiny segments are produced in the first place.

You can also see the throttle indirectly via the `_cat/thread_pool` API, which shows `queue` and `rejected` counts per pool. A growing `write` queue with rising rejections is the signature of a cluster that has hit its own internal pacing limits. The right response is to reduce concurrency, batch more carefully, or add nodes — not to assume the cluster is broken.

Finally, remember that these limits are per-node and per-shard, so a cluster with many small shards will throttle differently from one with a few large shards. If you size shards too small, each shard has its own merge pipeline and its own pressure accounting, which multiplies overhead. The throttles are a design feature: they exist so that a burst of writes degrades gracefully instead of collapsing the node.

## 中文

Elasticsearch 表面上好似幾快都收得落，但底層其實有幾道閘，決定一個分片真正可以幾快吸收文件。第一道係索引壓力（indexing pressure）機制：當進行中嘅索引入口佔用嘅記憶體（以協調節點同主分片上預留嘅位元組計算）超過軟上限，新嘅索引請求會被延遲而唔係直接拒絕。如果壓力繼續升向硬上限，請求就會以 `EsRejectedExecutionException` 失敗。呢個唔係 bug，而係叢集喺度話你知：新 segment 產生嘅速度快過佢哋被合併走嘅速度。

第二道閘係合併節流（merge throttling）。每次 refresh 都會產生一個細細嘅 Lucene segment，而背景合併就負責將呢啲 segment 砌成大嘅。合併係 I/O 密集嘅工作，會同搜尋同索引爭奪磁碟頻寬。Elasticsearch 會量度目前有幾多個合併未完成，相對於索引執行緒嘅數目，一旦比例太高，佢就會暫停新嘅索引執行緒，等合併追返上嚟。你可以在 `_nodes/stats` 嘅 `indices.merges.total_throttled_time_in_millis` 睇到——當你嘅寫入管道跑得快過磁碟，呢個數字就會靜靜雞咁升。

實際後果係：一個 bulk 索引任務睇落好慢，好多時唔係因為 CPU 或者網絡，而係因為合併排程器刻意喺度調節佢。加大 bulk size 或者執行緒數目可能令情況更差，因為更多並行 segment 等於更大嘅合併壓力。正確做法通常係喺大量匯入期間調低 refresh interval（例如將 `index.refresh_interval` 設做 `-1` 或者一個好長嘅時段，最後再手動 refresh），咁樣一開始就唔會產生咁多細 segment。

你亦可以透過 `_cat/thread_pool` API 間接睇到節流情況，佢會顯示每個執行緒池嘅 `queue` 同 `rejected` 數目。`write` 佇列越嚟越長、拒絕數目上升，就係叢集撞到自己內部節奏上限嘅特徵。正確嘅反應係減少並行、更小心咁分批，或者加節點——而唔係假設叢集壞咗。

最後要記住，呢啲限制係按節點、按分片計嘅，所以一個有好多細分片嘅叢集，同一個有幾個大分片嘅叢集，節流表現會唔同。如果分片切得太細，每個分片都有自己嘅合併管道同自己嘅壓力計算，開銷就會倍增。呢啲閘係設計出嚟嘅：佢哋存在嘅目的，係令突發寫入可以優雅咁降級，而唔係令節點直接崩潰。

## Key Takeaway

Elasticsearch has built-in indexing pressure and merge throttling that deliberately slow writes down to protect the node, so a slow bulk load is often the cluster pacing itself rather than a fault.

## Related Concepts
- Indexing pressure and circuit breakers
- Merge throttling and refresh interval

## Diagram
```mermaid
flowchart TD
    A[Bulk indexing requests] --> B[In flight memory pressure]
    B --> C{Soft limit crossed}
    C -->|Yes| D[Delay new requests]
    C -->|No| E[Accept writes]
    D --> F[Segments created by refresh]
    E --> F
    F --> G[Background merges]
    G --> H{Merge ratio high}
    H -->|Yes| I[Block indexing threads]
    H -->|No| J[Writes proceed]
```
