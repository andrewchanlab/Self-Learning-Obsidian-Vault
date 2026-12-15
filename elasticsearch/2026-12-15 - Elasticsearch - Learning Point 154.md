---
title: "2026-12-15 - Elasticsearch - Learning Point 154"
tags:
  - learning
  - elasticsearch
created: 2026-12-15
---

# Shard Preference, Adaptive Replica Selection, and the Search Routing You Never Configured

## English

When you send a search request, Elasticsearch has to choose which copy of each shard to ask. If you have one primary and one replica, every shard exists on two nodes, and the coordinator has to pick one. The default behaviour is called *adaptive replica selection*, and it is not random: the coordinating node keeps a moving estimate of each candidate node's response time, queue depth, and how recently it has been used, and it routes to the copy it expects to be fastest. This is why the same query can be fast one second and slow the next — the request may have gone to a different replica, on a node that happens to be busy merging segments or running someone else's aggregation.

You can override this with the `preference` parameter. Setting `preference=_local` tells the coordinator to prefer shards on the same node it is running on, which avoids a network hop. Setting `preference=_only_local` restricts the search to local shards only — and will fail if a shard has no local copy. Setting `preference=<some string>` computes a hash of that string and uses it to pick a consistent set of shards, so the same user's requests keep hitting the same copies. That last one is useful for pinning searches to a consistent set of copies, but it is not a "search after write" mechanism: `preference` applies to search only, while an index request always goes to the primary shard of the routed shard, and a document becomes searchable only once that shard has refreshed. For read-your-writes you want `refresh=wait_for` (or `refresh=true`) on the write, or you search the primary explicitly. Without it, the search may hit a replica that has not yet received the refresh.

There is also `routing`, which is a different thing entirely. `preference` chooses *which copy* of a shard; `routing` chooses *which shard* the document or query belongs to. Custom routing is how you co-locate related documents on the same shard so a query only touches one shard instead of all of them. The cost is uneven shard sizes: if your routing key is a tenant ID and one tenant is huge, that shard grows and becomes a hot spot. Routing is a design decision made at index time, and changing it later requires reindexing.

A third knob is `search_type`, and the one worth knowing is `dfs_query_then_fetch`. The default `query_then_fetch` computes term statistics per shard, which means relevance scores are computed against each shard's local view of the corpus — a document in a small shard can score higher than an identical document in a large one. `dfs_query_then_fetch` does an extra round trip to gather global term statistics first, producing consistent scores at the cost of latency. This matters most on small indices where shard-level statistics diverge significantly; on large indices the difference is usually negligible.

Put together, these three parameters are the invisible layer between your query and the physical cluster. Most of the time the defaults are right, and the adaptive selection quietly does the load balancing for you. The moment you care about consistency, latency, or shard-level skew, you need to know they exist — because none of them appear in your query body, and all of them change what your results mean.

## 中文

當你送出一個搜尋請求，Elasticsearch 必須決定要向每一個分片的哪一份副本發問。如果你有一個主分片和一個副本，每個分片都存在於兩個節點上，協調節點必須挑一個。預設行為叫做*自適應副本選擇*（adaptive replica selection），而且它不是隨機的：協調節點會持續估計每個候選節點的回應時間、佇列深度，以及它最近被使用的程度，然後把請求路由到它預期最快的那一份。這就是為什麼同一個查詢這一秒很快、下一秒很慢 —— 請求可能被送到了不同的副本，落在一個剛好在合併段（segment）或跑著別人的聚合的忙碌節點上。

你可以用 `preference` 參數覆寫這個行為。設定 `preference=_local` 會告訴協調節點優先使用與它自己同一個節點上的分片，省掉一次網路跳躍。設定 `preference=_only_local` 則把搜尋限制在本地分片 —— 如果某個分片在本地沒有副本，就會失敗。設定 `preference=<某個字串>` 會計算該字串的雜湊，並用它挑選一組一致的分片，讓同一個使用者的請求持續打到同一批副本。最後這一招可以用來把搜尋釘死喺一組一致嘅副本上，但佢唔係「寫入後搜尋」機制：`preference` 只適用於搜尋，而索引請求一律去路由分片嘅主分片，而且一份文件要等該分片刷新之後才會被搜尋到。要做到讀己之寫，你要在寫入時用 `refresh=wait_for`（或 `refresh=true`），或者明確去搜尋主分片。冇它的話，搜尋可能打到一個還沒收到刷新的副本。

還有一個 `routing`，那是完全不同的東西。`preference` 選擇分片的*哪一份副本*；`routing` 選擇文件或查詢屬於*哪一個分片*。自訂 routing 是你把相關文件共置（co-locate）在同一個分片上的方法，讓查詢只觸及一個分片而不是全部。代價是分片大小不均：如果你的 routing 鍵是租戶 ID，而某個租戶特別巨大，那個分片就會長大並成為熱點。routing 是在索引時做的設計決定，事後要改就得重建索引。

第三個旋鈕是 `search_type`，值得知道的是 `dfs_query_then_fetch`。預設的 `query_then_fetch` 是按分片計算詞項統計，這意味著相關性分數是相對於每個分片自己看到的語料庫來算的 —— 小分片裡的一份文件，可能比大分片裡一份一模一樣的文件分數更高。`dfs_query_then_fetch` 會多跑一趟往返，先收集全域的詞項統計，產生一致的分數，代價是延遲。這在小型索引上最重要，因為分片層級的統計差異大；在大型索引上差異通常可以忽略。

把這三者放在一起看，它們就是你查詢與實體叢集之間那層看不見的介面。大部分時候預設值是對的，自適應選擇會默默幫你做負載平衡。但一旦你在意一致性、延遲或分片層級的傾斜，你就必須知道它們存在 —— 因為它們都不出現在你的查詢主體裡，而每一個都會改變你結果的意義。

## Key Takeaway

Preference, routing, and search_type are invisible query parameters that decide which shard copy answers you and how scores are computed, so knowing them explains inconsistent results.

## Related Concepts
- Adaptive replica selection
- Custom routing keys

## Diagram
```mermaid
flowchart TD
A[Search Request] --> B[Coordinator Node]
B --> C{Choose Shard Copy}
C --> D[Adaptive Replica Selection]
C --> E[Preference Parameter]
D --> F[Fastest Estimated Node]
E --> G[Local or Hash Chosen Copy]
F --> H[Shard Copy Receives Query]
G --> H
```
