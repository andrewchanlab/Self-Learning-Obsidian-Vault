---
title: "2026-12-01 - Elasticsearch - Learning Point 98"
tags:
  - learning
  - elasticsearch
created: 2026-12-01
---

# The `_search_shards` API and Shard Targeting: Knowing Which Shards a Query Will Touch

## English

Before a query runs, Elasticsearch must decide which shards it will actually visit. That decision is not always obvious: a query with a routing value hits exactly one shard per index, a query on a single index with no routing hits all primary shards of that index, and a query on a wildcard pattern or an alias spanning many indices can fan out to hundreds of shards. The `_search_shards` API exists to make this visible. Sending a GET to `/<index>/_search_shards` returns the list of shard copies the coordinating node would pick for the next search, along with each shard's node and its `primary` flag. It is a read-only planning call: nothing is executed, nothing is scored, but you learn exactly how wide your fan-out will be.

The practical value is diagnosis. If a query you expected to be cheap is timing out, calling `_search_shards` with the same routing parameter the real query uses tells you whether the routing key is actually collapsing the search to a single shard or whether the value is wrong and every shard is being consulted. A common bug is passing a routing value that was hashed from a different field than the one used at index time, so the document lives on shard 3 but the query is broadcast to all five. The API surfaces that mismatch immediately.

Shard targeting also matters for correctness, not just speed. When you use custom routing, the same routing value must be supplied on read as on write. The `_search_shards` response lists the chosen shards by index and shard id, so you can compare against `_cat/shards` to confirm the document's home shard is among them. If it is not, the query will silently return nothing even though the document exists, which is one of the most confusing failure modes in a routed cluster.

There is a cost dimension too. Each shard a search touches consumes a slice of the search thread pool and a small fixed overhead for merging results at the coordinating node. Ten shards with ten hits each is not ten times the work of one shard with a hundred hits; it is more, because the coordinating node must merge, sort, and reduce partial results. The `_search_shards` API does not tell you the cost directly, but it tells you the multiplier, and that is usually the number you need when deciding whether an alias is too broad or a routing scheme is working.

Finally, remember that `_search_shards` reflects the cluster state at the moment you call it. If a shard is relocating or a replica is being promoted, the answer can differ seconds later. Treat it as a diagnostic snapshot, not a contract. Pair it with `profile: true` when you want to see time spent per shard, and with `_cat/shards` when you want to see where those shards physically live.

## 中文

查詢執行之前，Elasticsearch 必須先決定它實際會拜訪哪些分片。這個決定並不總是顯而易見：帶有 routing 值的查詢在每個索引只命中一個分片；對單一索引、沒有 routing 的查詢會命中該索引的所有主分片；而對萬用字元樣式或橫跨多個索引的 alias 的查詢，則可能扇出到數百個分片。`_search_shards` API 的存在，就是為了讓這一切變得可見。對 `/<index>/_search_shards` 發出 GET，會回傳協調節點在下一次搜尋時會挑選的分片副本清單，以及每個分片所在的節點和它的 `primary` 旗標。這是一個唯讀的規劃呼叫：不執行任何東西、不計算任何分數，但你會確切知道扇出會有多寬。

它的實用價值在於診斷。如果你預期很便宜的查詢卻逾時了，用真實查詢所用的同一個 routing 參數去呼叫 `_search_shards`，就能告訴你 routing key 是否真的把搜尋收斂到單一分片，還是這個值根本錯了、每個分片都被諮詢了。一個常見的 bug 是傳入的 routing 值是從另一個欄位雜湊而來，跟索引時用的欄位不同，於是文件住在分片 3，查詢卻被廣播到全部五個分片。這個 API 會立刻把這個不匹配暴露出來。

分片鎖定也關係到正確性，不只是速度。當你使用自訂 routing，讀取時必須提供跟寫入時相同的 routing 值。`_search_shards` 的回應會依索引和分片 id 列出被選中的分片，你可以拿它跟 `_cat/shards` 比對，確認文件的家分片在清單裡。如果不在，查詢會默默回傳空結果，即使文件明明存在——這是路由叢集裡最令人困惑的失敗模式之一。

還有成本這個面向。搜尋觸及的每個分片都會消耗搜尋執行緒池的一小塊，以及在協調節點合併結果的一點固定開銷。十個分片各十筆命中，並不是一個分片一百筆命中工作量的十倍；而是更多，因為協調節點必須合併、排序、歸約部分結果。`_search_shards` API 不會直接告訴你成本，但它會告訴你乘數，而那通常就是你判斷 alias 是否太寬、routing 方案是否奏效時所需要的數字。

最後，請記住 `_search_shards` 反映的是你呼叫當下的叢集狀態。如果某個分片正在遷移，或某個副本正在被提升為主分片，幾秒之後答案就可能不同。把它當成診斷快照，而不是合約。想看到每個分片花費的時間，就搭配 `profile: true`；想看到這些分片實際住在哪裡，就搭配 `_cat/shards`。

## Key Takeaway

Use `_search_shards` to see exactly which shards a query will touch before it runs, and to catch routing mismatches that silently return empty results.

## Related Concepts
- Routing and fan-out
- Search phases and the coordinating node

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B[Coordinating Node]
    B --> C[Resolve Index and Routing]
    C --> D[Search Shards API]
    D --> E[Chosen Shard Copies]
    E --> F[Node and Primary Flag]
    F --> G[Compare With Cat Shards]
    G --> H[Diagnose Fan Out or Match]
```
