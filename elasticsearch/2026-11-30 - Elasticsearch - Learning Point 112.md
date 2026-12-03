---
title: "2026-11-30 - Elasticsearch - Learning Point 112"
tags:
  - learning
  - elasticsearch
created: 2026-11-30
---

# Filters, Caching, and the Two Kinds of Query Context

## English

Elasticsearch splits every query clause into one of two contexts, and the split is one of the highest-leverage things to understand. Query context asks 'how well does this document match?' and produces a relevance score in `_score`. Filter context asks only 'does this document match?' and produces a yes/no answer with no score. The syntax difference is small — wrap a clause in a `bool` filter, or use `filter` instead of `must` — but the consequences are large: filter clauses are cheaper (no scoring work), they can be cached, and they do not disturb the ranking of the clauses that do score.

Why does skipping scoring matter so much? Scoring a `match` query requires computing BM25 for each matching document: term frequency, inverse document frequency, field-length normalisation. That is real CPU work per candidate. If you are filtering by `status: "published"` and `category: "books"`, you do not care how well a document matches those — you care whether it does. Moving them into filter context means the engine can evaluate them with a simple set intersect on doc IDs, and can cache the resulting bitset. A `term` query on a `keyword` field in filter context is the canonical example: it builds a bitset of matching document IDs, and that bitset can be reused across queries until the segment is merged or the cache is invalidated.

The cache in question is the node-level query cache (also called the filter cache or bitset cache). It is not unlimited: it is bounded by `indices.queries.cache.size` (a percentage of heap, defaulting around 10%). Entries are evicted by LRU. Only certain kinds of clauses are cacheable — notably `term`, `terms`, `range`, `prefix`, and `exists` on fields with doc values or an index — and only when the same clause is seen repeatedly. A filter that appears once will not warm the cache usefully; a filter that appears in every request from every user (like `tenant_id: 42` or `status: "active"`) is a perfect candidate. This is why the classic advice is: put the repetitive, low-cardinality, non-scoring predicates in filter context, and reserve query context for the clauses whose ranking actually matters.

A subtle but important point: filter context also changes how `minimum_should_match` and `bool` clauses behave, and it affects whether a `must` clause contributes to the score at all. If you put a `match` clause in `filter`, it still matches — but its score contribution vanishes, and the final `_score` comes entirely from the remaining scoring clauses (or is 0 if none remain). That is often exactly what you want: rank by the title match, filter by language, category, and price range. It is also why `constant_score` exists: it lets you wrap a filter and give every matching document the same score (default 1.0), which is useful when you want to boost a whole set of documents uniformly — say, a `constant_score` over a `term` filter for 'featured' items, added into a `bool` `should` clause.

The practical habit: look at your queries and ask of each clause, 'do I care about how well, or only whether?' Clauses in the 'whether' bucket belong in `filter`. Clauses in the 'how well' bucket belong in `must` or `should`. The payoff is not just speed — it is also stability, because filter clauses do not perturb relevance when their match counts change, and it is also memory, because the cache can hold those bitsets across many requests. Most slow queries in production are slow not because the `match` is expensive but because a cheap-looking filter was left in query context and is being scored on every request.

## 中文

Elasticsearch 把每個查詢子句分到兩種 context 之一，而這個區分是最值得理解的槓桿之一。Query context 問的是「這份文件匹配得多好？」，並在 `_score` 產生相關性分數。Filter context 只問「這份文件匹配嗎？」，產生是／否的答案，不計分。語法差異很小——把子句包進 `bool` 的 filter，或用 `filter` 取代 `must`——但後果很大：filter 子句更便宜（不做計分工作）、可以被快取、而且不會擾亂那些真正計分子句的排名。

為什麼跳過計分這麼重要？對 `match` 查詢計分，需要為每份匹配文件計算 BM25：詞頻、逆文件頻率、欄位長度正規化。這是每個候選文件實打實的 CPU 工作。如果你是在過濾 `status: "published"` 和 `category: "books"`，你不在乎文件匹配這些條件「多好」——你只在乎它「是否」匹配。把它們移到 filter context，引擎就能用文件 ID 的簡單集合交集來評估，並把結果 bitset 快取起來。`keyword` 欄位上的 `term` 查詢在 filter context 是經典例子：它建立一個匹配文件 ID 的 bitset，而這個 bitset 可以在多次查詢間重用，直到 segment 被合併或快取失效。

這裡說的快取是節點層級的 query cache（也叫 filter cache 或 bitset cache）。它不是無限的：受 `indices.queries.cache.size` 限制（佔 heap 的百分比，預設約 10%）。項目按 LRU 淘汰。只有某些種類的子句可快取——特別是對有 doc values 或索引的欄位做 `term`、`terms`、`range`、`prefix`、`exists`——而且只在同一子句反覆出現時才有用。只出現一次的 filter 不會有效暖機；但每個使用者的每個請求都出現的 filter（像 `tenant_id: 42` 或 `status: "active"`）就是完美候選。這就是那句經典建議的由來：把重複的、低基數的、不計分的謂詞放進 filter context，把 query context 留給排名真正重要的子句。

一個微妙但重要的點：filter context 也會改變 `minimum_should_match` 和 `bool` 子句的行為，並影響 `must` 子句到底有沒有貢獻分數。如果你把 `match` 子句放進 `filter`，它仍然會匹配——但它的分數貢獻消失了，最終 `_score` 完全來自其餘計分子句（若沒有就為 0）。這往往正是你要的：按標題匹配排名，按語言、分類、價格區間過濾。這也是 `constant_score` 存在的原因：它讓你包住一個 filter，給每份匹配文件相同的分數（預設 1.0），當你想均勻地提升一整組文件時很有用——比如對「精選」項目的 `term` filter 做 `constant_score`，再放進 `bool` 的 `should` 子句裡。

實務習慣：檢視你的查詢，對每個子句問「我在乎它匹配得多好，還是只在乎它是否匹配？」落在「是否」那一桶的子句，屬於 `filter`。落在「多好」那一桶的，屬於 `must` 或 `should`。回報不只是速度——也是穩定性，因為 filter 子句的匹配數變化不會擾動相關性；也是記憶體，因為快取能把那些 bitset 跨請求保留。生產環境中大多數慢查詢之所以慢，不是因為 `match` 很貴，而是因為一個看起來很便宜的 filter 被留在 query context，每個請求都在對它計分。

## Key Takeaway

Put 'does it match' predicates in filter context to skip scoring and enable bitset caching, and reserve query context for the clauses whose ranking you actually care about.

## Related Concepts
- Query cache
- constant_score

## Diagram
```mermaid
flowchart TD
    A[Query Clause] --> B{Which Context}
    B --> C[Query Context]
    B --> D[Filter Context]
    C --> E[Compute BM25 Score]
    E --> F[Relevance Score]
    D --> G[Bitset Match Only]
    G --> H[Query Cache Reuse]
```
