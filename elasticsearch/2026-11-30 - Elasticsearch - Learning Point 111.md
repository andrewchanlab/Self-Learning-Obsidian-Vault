---
title: "2026-11-30 - Elasticsearch - Learning Point 111"
tags:
  - learning
  - elasticsearch
created: 2026-11-30
---

# The Shard Is the Unit of Everything: Why Query Cost Is Measured in Shards, Not Documents

## English

In a relational database you reason about query cost in rows and indexes. In Elasticsearch you should reason about it in shards, because the shard — not the document, not the index — is the smallest unit of work the cluster schedules. A search request is broadcast to every shard that the index (or indices) live on; each shard runs the query locally against its own Lucene index, produces a sorted top-N list of hits plus any aggregation partials, and returns that to the coordinating node. The coordinating node then merges the per-shard lists into a global top-N. This is the query-then-fetch pattern, and its cost scales with the number of shards, not the number of matching documents.

This has a counter-intuitive consequence: splitting an index into more shards makes many queries slower, not faster, even though each shard has less data. If you have a 10-million-document index on 1 shard and you split it into 10 shards, a simple `match` query still has to visit all 10 shards, and each shard returns its own top 10 hits, so the coordinating node merges 100 candidates to produce the final 10. The per-shard overhead (opening a Lucene searcher, running the collector, serialising results) multiplies. The rule of thumb most operators converge on is to keep shard count modest — tens per node, not hundreds — and to size shards so each holds a reasonable amount of data (often quoted around tens of gigabytes, though the right number depends on your heap and query patterns).

Aggregations amplify this. A `terms` aggregation over a `keyword` field must be computed on every shard, and each shard returns its top buckets to the coordinating node, which merges them. If you ask for the top 100 buckets, each of 10 shards sends up to 100 buckets, and the coordinator merges 1,000 candidates — some buckets that would have been in the global top 100 may be missed if they were split thinly across shards. This is why the `shard_size` parameter exists on terms aggregations: it lets you ask each shard for more buckets than you ultimately want, trading accuracy for memory.

Routing is the escape hatch. Every document has a routing value (default: its `_id`), hashed to pick a shard. If you supply a custom routing key — say, the user ID — then a query that includes that routing value can be sent to exactly one shard instead of all of them. This is why the `_routing` field matters for multi-tenant indices: a per-user query becomes a single-shard query, and cost drops by a factor equal to your shard count. The trade-off is that routing concentrates load: a hot user with many documents lands entirely on one shard, and a rebalance can only move whole shards, not individual users.

The mental model to carry: the shard is the atom. Every query is a fan-out over shards followed by a merge. Every optimisation either reduces the number of shards touched (routing, aliases pointing to fewer indices, filtering by index name) or reduces the work each shard does (filters instead of queries, doc values instead of field data, smaller top-N). When a query is slow, the first question is not 'how many documents matched?' but 'how many shards did it touch, and what did each one have to do?'

## 中文

在關聯式資料庫裡，你會用「列數」和「索引」來思考查詢成本。在 Elasticsearch 裡，你應該用「分片」來思考，因為分片——不是檔案，也不是索引——才是叢集排程工作的最小單位。一個搜尋請求會被廣播到該索引（或那些索引）所在的每一個分片；每個分片在自己的 Lucene 索引上本地執行查詢，產生一份排好序的 top-N 命中清單，加上任何聚合的部分結果，回傳給協調節點。協調節點再把各分片的名單合併成全域 top-N。這就是 query-then-fetch 模式，而它的成本隨分片數量增長，不是隨命中檔案數增長。

這有個反直覺的後果：把一個索引拆成更多分片，會讓許多查詢變慢，而不是變快，即使每個分片的資料變少了。假設你有一個一千萬份檔案的索引放在 1 個分片上，你把它拆成 10 個分片，一個簡單的 `match` 查詢仍然得拜訪全部 10 個分片，每個分片各自回傳 top 10 命中，於是協調節點要合併 100 個候選，才能產生最終的 10 個。每個分片的固定開銷（開啟 Lucene searcher、執行 collector、序列化結果）會乘上去。多數維運者收斂出的經驗法則是：分片數保持節制——每節點數十個，不是數百個——並且把分片大小調到每個分片裝合理的資料量（常聽到的說法是數十 GB 左右，但正確數字取決於你的 heap 與查詢模式）。

聚合會把這個效應放大。對 `keyword` 欄位做 `terms` 聚合，必須在每個分片上計算，每個分片把它的前幾個 bucket 回傳給協調節點合併。如果你要前 100 個 bucket，10 個分片各送最多 100 個 bucket，協調節點要合併 1,000 個候選——某些本該進全域前 100 的 bucket，若被稀薄地拆散在各分片上，可能會被漏掉。這就是 `terms` 聚合有 `shard_size` 引數的原因：它讓你向每個分片要多一點 bucket，用精確度換記憶體。

路由是逃生門。每份檔案都有一個 routing 值（預設是它的 `_id`），經雜湊後決定落在哪個分片。如果你提供自訂 routing key——比如使用者 ID——那麼帶有該 routing 值的查詢就能只送到一個分片，而不是全部。這就是 `_routing` 欄位對多租戶索引很重要的原因：一個按使用者的查詢變成單分片查詢，成本降到原來的分片數分之一。代價是路由會集中負載：檔案很多的熱門使用者整個落在一個分片上，而重新平衡只能搬整個分片，不能搬個別使用者。

要帶著走的心智模型：分片是原子。每個查詢都是對分片的 fan-out 再合併。每個最佳化，要嘛減少碰到的分片數（路由、用 alias 指向更少的索引、按索引名過濾），要嘛減少每個分片要做的工作（用 filter 取代 query、用 doc values 取代 field data、縮小 top-N）。當查詢很慢，第一個問題不是「命中了多少檔案？」，而是「它碰了幾個分片，每個分片得做什麼？」

## Key Takeaway

Query cost in Elasticsearch is a function of shards touched and work per shard, not documents matched — so fewer, well-sized shards and deliberate routing beat naive over-sharding.

## Related Concepts
- Query-then-fetch
- Custom routing

## Diagram
```mermaid
flowchart TD
    A[Client Search Request] --> B[Coordinating Node]
    B --> C[Broadcast To Every Shard]
    C --> D[Shard 1 Local Lucene Query]
    C --> E[Shard 2 Local Lucene Query]
    C --> F[Shard N Local Lucene Query]
    D --> G[Coordinating Node Merges Top N]
    E --> G
    F --> G
    G --> H[Fetch Phase Returns Documents]
```
