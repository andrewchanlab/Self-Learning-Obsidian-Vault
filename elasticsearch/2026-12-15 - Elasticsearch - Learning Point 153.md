---
title: "2026-12-15 - Elasticsearch - Learning Point 153"
tags:
  - learning
  - elasticsearch
created: 2026-12-15
---

# Query-Time Joins Without Joining: The `terms` Lookup and Filter-by-List Patterns

## English

Elasticsearch cannot join documents at query time the way a relational database can, and every attempt to fake it has a cost. But there is one query-time join that is cheap, well-supported, and underused: the `terms` query with a `lookup` clause. Instead of writing out a list of values in your query body — which is fine for ten values and disastrous for ten thousand — you point the query at an index, a document id and a field path, and Elasticsearch fetches that one document's field values at query time. The lookup needs `index` (required), `id` (required — the document whose field is read) and `path` (required — the field name), plus an optional `routing`; the field's `_source` must be enabled, and cross-cluster search cannot be used. The classic shape is: "find all products whose `category_id` is in the set of categories the current user is allowed to see." The permission list lives in its own index, and the main query does the lookup.

The mechanics matter. The document is fetched from a shard on a local data node where possible, which cuts network traffic, and the fetched terms are then broadcast to every shard that the outer query touches. That means the cost is roughly (number of fetched terms) × (number of shards), which is fine when the fetched set is small and painful when it is large. There is an `index.max_terms_count` index setting (defaulting to 65,536) that caps how many terms can be fetched, and that cap includes terms pulled in via a lookup, and there is no caching of the lookup result by default — each request re-fetches. If your permission list changes rarely, you are paying a fetch on every single search. The fix is usually to cache the list in your application and pass it in directly, or to accept the fetch cost because it is a single small lookup.

A related pattern is the `terms` query fed by a *parent* query in an aggregation, or the `enrich` processor at ingest time, which does the same lookup but once, when the document is written, rather than on every read. The trade is exactly the one you would expect: enrich at ingest means the value is frozen at write time and you must reindex when the reference data changes; lookup at query time means the value is always fresh but you pay on every request. There is no free version of this, and the right answer depends on how often the reference data changes relative to how often you query.

Note that the `terms` *aggregation* has no `lookup` option at all — only the `terms` *query* supports one. If you want to enumerate which categories actually have products, or to build a facet list, you use a `terms` aggregation, whose own ceiling is different: it returns only the top N buckets by default, so it will not tell you the full set of distinct values unless you raise `size` deliberately and accept the cost.

One more trap: the `terms` query on a `keyword` field is exact-match and does not analyze, so the values you fetch from the lookup index must be the *indexed* form of the field, not the original text. If the lookup returns "New York" but your field is analyzed into lowercase tokens, nothing will match. Check with the `_analyze` API or by inspecting what the lookup index actually stores, and you will save an afternoon of confusion.

## 中文

Elasticsearch 無法像關聯式資料庫那樣在查詢時 join 檔案，而每一種假裝做到的辦法都有代價。但有一種查詢時 join 既便宜、支援良好、又被低估：帶 `lookup` 子句的 `terms` 查詢。你不必在查詢主體裡把一堆值寫出來 —— 十個值還好，一萬個值就是災難 —— 而是把查詢指向另一個索引、一份文件 id 同一個欄位路徑，讓 Elasticsearch 在查詢時去取嗰份文件嘅欄位值。lookup 需要 `index`（必填）、`id`（必填，要讀邊份文件嘅欄位）同 `path`（必填，欄位名），另外可以選配 `routing`；該欄位嘅 `_source` 必須開啟，而且不能用跨叢集搜尋。典型的形狀是：「找出所有 `category_id` 落在目前使用者可見分類集合裡的產品。」許可權清單住在自己的索引裡，主查詢負責查表。

機制很重要。取文件的動作會盡量在本地資料節點上的分片執行，以節省網絡流量，而取回來的詞項之後會被廣播到外層查詢所觸及的每一個分片。這意味著成本大約是（取回的詞項數）×（分片數），取回集合小的時候沒問題，大的時候就很痛。有一個 `index.max_terms_count` 索引設定（預設 65,536）限制可以取回多少詞項，而呢個上限係包埋經由 lookup 攞到嘅詞項，而且預設並不快取 lookup 的結果 —— 每個請求都重新取一次。如果你的許可權清單很少變動，你等於在每一次搜尋時都付一次取值的錢。解法通常是：在應用程式裡快取這份清單然後直接傳入，或者接受取值成本，因為那只是一次小小的 lookup。

一個相關的模式是：由聚合中的*父層*查詢餵給 `terms` 查詢，或者在寫入時由 `enrich` 處理器做同樣的查表 —— 一次做完，在檔案寫入的時候，而不是每次讀取的時候。這個取捨完全如你所料：在寫入時 enrich，代表值在寫入那一刻就凍結了，參考資料一變你就得重建索引；在查詢時 lookup，代表值永遠是新鮮的，但你每個請求都要付錢。這件事沒有免費版，正確答案取決於參考資料變動的頻率相對於你查詢的頻率。

要注意 `terms` *聚合*根本冇 `lookup` 選項 —— 只有 `terms` *查詢* 支援。如果你想要列舉哪些分類真的有產品，或者建立 facet 清單，你要用的是 `terms` 聚合，而佢有另一個天花板：聚合預設只回傳前 N 個桶，所以除非你刻意調高 `size` 並接受成本，否則它不會告訴你完整的相異值集合。

還有一個陷阱：對 `keyword` 欄位做 `terms` 查詢是精確比對且不會分詞，所以你從 lookup 索引取回的值必須是欄位的*索引形式*，而不是原始文字。如果 lookup 回傳「New York」，但你的欄位被分詞成小寫詞元，那就什麼都對不上。用 `_analyze` API 檢查，或者直接看 lookup 索引實際存了什麼，可以省下你一整個下午的困惑。

## Key Takeaway

The terms lookup query is the one cheap query-time join Elasticsearch offers, but its cost scales with fetched terms times shards, so cache the list or enrich at ingest instead.

## Related Concepts
- The enrich processor
- Denormalisation in document stores

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B[Lookup Terms Query]
    B --> C[Reference Index]
    C --> D[Fetch Terms On Coordinating Node]
    D --> E[Broadcast Terms To Shards]
    E --> F[Outer Query Matches Documents]
    F --> G[Return Results]
    D --> H[Max Terms Count Limit]
```
