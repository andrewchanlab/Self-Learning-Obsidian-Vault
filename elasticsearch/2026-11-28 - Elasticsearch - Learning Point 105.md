---
title: "2026-11-28 - Elasticsearch - Learning Point 105"
tags:
  - learning
  - elasticsearch
created: 2026-11-28
---

# Index Shard Allocation Filtering: Steering Shards With `index.routing.allocation` Settings

## English

Most people meet shard allocation only through cluster health going yellow, but there is a whole set of index-level settings that let you say, deliberately, where a shard's copies may live. They fall under `index.routing.allocation.*` and are set at index creation or via `PUT /my-index/_settings`. The two workhorses are `index.routing.allocation.include.<attribute>` and `index.routing.allocation.exclude.<attribute>`, where `<attribute>` is a node attribute you have declared in `elasticsearch.yml` as `node.attr.<name>: <value>` — for example `node.attr.temperature: hot`. Include means "only place this shard on nodes whose attribute matches one of these values"; exclude means "never place it there". There is also `require`, which is stricter than include in that every listed attribute must match, not just one.

The classic use is hot-warm tiering. You tag some nodes `node.attr.temperature: hot` with fast disks and others `warm` with big spinning disks, then create a new index with `index.routing.allocation.include.temperature: hot` so fresh writes land on fast hardware. Later, an ILM policy or a manual `PUT _settings` flips the setting to `warm`, and Elasticsearch migrates the shards in the background. Because the setting lives on the index, not on the cluster, you can run several tiers side by side and move each index independently. This is also the mechanism behind `index.routing.allocation.exclude._name` when you want to drain a specific node before maintenance: exclude its name, wait for relocation, then shut it down.

A subtler use is `index.routing.allocation.total_shards_per_node`. Setting it to, say, `2` caps how many copies of a single index may sit on one node. Without it, a cluster with few nodes can end up with both primary and replica of the same shard on the same machine, which defeats the point of a replica — one disk failure loses both copies. The setting is a safety rail, not a performance knob, and it interacts with `cluster.routing.allocation.same_shard.host` (which prevents primary and replica on the same physical host when node names differ).

What happens when you set an include rule that no node satisfies? The shard has nowhere legal to go, so it stays unassigned and the index goes yellow or red; `_cluster/allocation/explain` will report the exact reason, listing the deciders that said no. This is the most common self-inflicted outage with allocation filtering: someone excludes `temperature: hot` from all indices during a migration and forgets to add warm nodes first. The rule is to change allocation settings gradually, watch `_cat/shards` until relocation completes, and only then change the next thing.

One more nuance: allocation filtering is evaluated by the allocator, not by routing. Routing decides which shard a document belongs to; allocation filtering decides which node that shard may live on. They are independent, and confusing them leads to strange debugging sessions. If a document lands on the wrong shard, look at routing; if a shard lands on the wrong node, look at allocation. Keeping that distinction clear will save you hours.

## 中文

大部分人只在叢集健康變黃時才接觸分片分配，但其實有一整套索引層級的設定，讓你刻意指定某個分片的副本可以放在哪裡。它們都歸在 `index.routing.allocation.*` 之下，可以在建立索引時設定，或透過 `PUT /my-index/_settings` 修改。兩大主力是 `index.routing.allocation.include.<attribute>` 和 `index.routing.allocation.exclude.<attribute>`，其中 `<attribute>` 是你在 `elasticsearch.yml` 中以 `node.attr.<name>: <value>` 宣告的節點屬性 — 例如 `node.attr.temperature: hot`。include 的意思是「只把這個分片放在屬性符合這些值之一的節點上」；exclude 則是「永遠不要放在那裡」。另外還有 `require`，比 include 更嚴格，因為它要求每一個列出的屬性都要匹配，而不是只匹配一個。

最經典的用法是熱溫分層。你把一些節點標記為 `node.attr.temperature: hot` 並配上快速磁碟，另一些標記為 `warm` 並配上大容量慢速磁碟，然後建立新索引時設定 `index.routing.allocation.include.temperature: hot`，令新寫入落在快硬件上。之後，ILM 政策或手動 `PUT _settings` 把設定改為 `warm`，Elasticsearch 就會在背景遷移分片。因為設定存在索引上而非叢集上，你可以同時運行多個層級，並獨立移動每個索引。這也是 `index.routing.allocation.exclude._name` 的用途：維護前想清空某個節點，就先排除它的名字，等遷移完成，再關機。

更細緻的用法是 `index.routing.allocation.total_shards_per_node`。把它設為例如 `2`，就限制了單一索引在一個節點上最多可以有幾份副本。沒有這個設定，節點數少的叢集可能把同一個分片的主副本和副本放在同一部機器上，令副本失去意義 — 一次磁碟故障就同時失去兩份。這個設定是安全欄杆，不是效能旋鈕，而且它與 `cluster.routing.allocation.same_shard.host`（當節點名稱不同時，防止主副本放在同一實體主機）互相配合。

如果你設了一條沒有任何節點能滿足的 include 規則，會怎樣？分片無處可去，於是保持未分配，索引變黃或變紅；`_cluster/allocation/explain` 會報告確切原因，列出哪些決策器說不。這是分配過濾最常見的自製故障：有人在遷移期間把所有索引的 `temperature: hot` 排除，卻忘記先加入 warm 節點。原則是逐步修改分配設定，用 `_cat/shards` 觀察直到遷移完成，然後才改下一項。

還有一點微妙之處：分配過濾是由分配器評估，而不是由路由決定。路由決定一份文件屬於哪個分片；分配過濾決定該分片可以住在哪個節點。兩者互相獨立，混淆它們會導致奇怪的除錯過程。如果文件落在錯的分片，看路由；如果分片落在錯的節點，看分配。把這個區分記清楚，可以省你好幾小時。

## Key Takeaway

`index.routing.allocation` settings let you decide deliberately which nodes a shard may live on — and the most common outage is excluding a tier before the replacement nodes exist.

## Related Concepts
- hot-warm tiering
- cluster allocation explain

## Diagram
```mermaid
flowchart TD
    A[Node attributes in elasticsearch.yml] --> B[Index routing allocation settings]
    B --> C[include attribute value]
    B --> D[exclude attribute value]
    B --> E[require attribute value]
    C --> F[Shards placed on matching nodes]
    D --> G[Shards kept off matching nodes]
    E --> H[Shards placed only where all match]
    F --> I[Hot warm tiering and node draining]
```
