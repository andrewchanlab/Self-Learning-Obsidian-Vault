---
title: "2026-12-08 - Elasticsearch - Learning Point 133"
tags:
  - learning
  - elasticsearch
created: 2026-12-08
---

# Reading `_cluster/health` in Context: Green Is Not the Same as Healthy

## English

`GET _cluster/health` returns a status of green, yellow, or red, and newcomers often treat green as an all-clear. It is not. Green means all primary and replica shards are allocated. Yellow means all primaries are allocated but at least one replica is not. Red means at least one primary shard is unassigned, so some data is not searchable at all. These three colours describe allocation, not health of the workload. A green cluster can still be slow, overloaded, or misconfigured; it just has every shard placed somewhere.

Yellow is the most misunderstood state. A single-node cluster is always yellow because Elasticsearch refuses to place a primary and its replica on the same node. That is expected and harmless for development. In production, yellow means a replica is missing, so you have reduced redundancy: if the node holding a primary fails, that shard's data is at risk until the primary is recovered. Yellow is a warning about durability, not a sign that queries will fail. Queries still work because the primary is present.

Red is more serious: one or more primary shards are unassigned, which means some documents are simply not reachable. Queries may return partial results, and writes to those shards will fail. The `_cluster/allocation/explain` API is the right next step: it tells you why a specific shard cannot be allocated, whether because of disk space (the low watermark), allocation filtering, node loss, or a corrupted index. Reading that explanation is far more useful than staring at the colour.

The health endpoint also returns counts that matter more than the colour in practice: `number_of_pending_tasks`, `active_shards_percent_as_number`, and `unassigned_shards`. A cluster with 99% shards active and 1% unassigned may be functionally fine if those unassigned shards are old indices you no longer query. Conversely, a green cluster with a growing `number_of_pending_tasks` is a cluster that is struggling to apply state changes and will likely degrade soon. The colour is a summary; the counts are the story.

The habit worth building is to read health alongside `_cat/shards`, `_cat/allocation`, and `_nodes/stats`. Health tells you whether shards are placed; `_cat/shards` tells you which; `_cat/allocation` tells you how disk is distributed; `_nodes/stats` tells you whether the nodes are actually keeping up. A green cluster where one node holds 80% of the shards and is running at 100% CPU is not healthy in any meaningful sense, even though the colour says otherwise.

## 中文

`GET _cluster/health` 會回傳 green、yellow 或 red 狀態，新手常把 green 當成一切正常。並不是。Green 表示所有主分片與副本分片都已分配。Yellow 表示所有主分片已分配，但至少有一個副本未分配。Red 表示至少有一個主分片未分配，代表有部分資料完全無法搜尋。這三種顏色描述的是分配狀態，不是工作負載的健康。一個 green 叢集仍可能很慢、過載或設定錯誤；它只是每個分片都放在某處而已。

Yellow 是最被誤解的狀態。單節點叢集永遠是 yellow，因為 Elasticsearch 拒絕把主分片與其副本放在同一節點。這在開發環境是預期且無害的。在生產環境，yellow 表示少了一個副本，冗餘度下降：若持有主分片的節點故障，該分片的資料在主分片復原前就有風險。Yellow 是關於持久性的警告，不是查詢會失敗的徵兆。查詢仍可運作，因為主分片還在。

Red 更嚴重：一個或多個主分片未分配，代表有些文件根本無法觸及。查詢可能回傳部分結果，對那些分片的寫入會失敗。下一步該做的是呼叫 `_cluster/allocation/explain` API：它會告訴你某個特定分片為何無法分配，是因為磁碟空間（low watermark）、分配過濾、節點遺失，還是索引損毀。讀那份解釋遠比盯著顏色有用。

健康端點也回傳一些在實務上比顏色更重要的計數：`number_of_pending_tasks`、`active_shards_percent_as_number`、`unassigned_shards`。一個 99% 分片啟用、1% 未分配的叢集，若那些未分配分片是你已不再查詢的舊索引，功能上可能完全沒問題。反過來，一個 green 但 `number_of_pending_tasks` 持續增加的叢集，是正在掙扎套用狀態變更、很可能即將退化的叢集。顏色是摘要；計數才是故事。

值得養成的習慣，是把健康狀態與 `_cat/shards`、`_cat/allocation`、`_nodes/stats` 一起讀。Health 告訴你分片有沒有放好；`_cat/shards` 告訴你是哪些；`_cat/allocation` 告訴你磁碟如何分布；`_nodes/stats` 告訴你節點是否真的跟得上。一個 green 叢集，若某節點持有 80% 的分片且 CPU 跑滿，在任何有意義的層面上都不健康，即使顏色說不是。

## Key Takeaway

Cluster health colours describe shard allocation, not workload health — pair them with `_cat/shards`, `_cat/allocation`, and `_nodes/stats` to see the real picture.

## Related Concepts
- Cluster Operations: Health, Allocation, and Failure Modes
- The _cat APIs

## Diagram
```mermaid
flowchart TD
    A[GET cluster health] --> B{Status color}
    B -->|Green| C[All shards allocated]
    B -->|Yellow| D[Replica unassigned]
    B -->|Red| E[Primary unassigned]
    C --> F[Still can be slow or overloaded]
    D --> G[Reduced durability queries still work]
    E --> H[Data unreachable writes fail]
    E --> I[Check allocation explain API]
```
