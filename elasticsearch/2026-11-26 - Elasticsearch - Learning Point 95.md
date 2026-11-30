---
title: "2026-11-26 - Elasticsearch - Learning Point 95"
tags:
  - learning
  - elasticsearch
created: 2026-11-26
---

# The `constant_score` and `filter` Context: When Scoring Is Waste

## English

Every query clause in Elasticsearch runs in one of two contexts: query context, where the engine computes a relevance score (`_score`) using BM25, or filter context, where it only answers yes/no and skips scoring entirely. A filter clause is cached in a bitset-like structure per segment, so repeated identical filters — say `status: "active"` on a million documents — are answered by a fast bitmap lookup rather than re-evaluating the term against every document. That is why experienced users wrap structural constraints in `bool.filter` and reserve `bool.must` for the clauses that genuinely affect ranking.

The `constant_score` query is the explicit way to say 'I want this clause to contribute a fixed score.' It wraps a filter (or any query) and assigns every matching document the same `boost` value, defaulting to 1.0. This is useful when you want to blend a hard constraint into a scoring context without letting BM25 distort the ranking — for example, boosting all documents from a preferred category to a flat score so that a secondary `should` clause decides the order.

A common mistake is putting cheap, non-scoring constraints into `must`. Consider a query like `bool: { must: [ {term: {tenant_id: 42}}, {match: {title: "invoice"}} ] }`. The tenant filter is evaluated and scored, even though its contribution to relevance is meaningless. Moving it to `filter` both removes that scoring work and lets the filter cache kick in across requests, which matters enormously in multi-tenant systems where the same tenant filter repeats thousands of times per second.

There is a subtlety: filter caching is not governed by how selective the filter is. Lucene decides whether to cache a filter's bitset by two heuristics: how often the non-scoring query has been used recently (it must have appeared in the last 256 queries), and whether the segment is large enough to be worth caching (more than 10,000 documents, or more than 3% of the total). Some filters are never cached by default, such as script filters, geo filters and date ranges containing `now`. So `filter` is not automatically faster; it is faster when the constraint is repeated often and lands on sizeable segments.

Finally, `constant_score` combined with a `filter` inside a `bool.should` is a clean way to implement 'boost if present' logic. If you want documents tagged `featured` to rank above others without disturbing relative order within each group, wrap `{term: {featured: true}}` in `constant_score` with a boost, and add it as a `should` clause. The scored `must` clauses still order documents within each group, while the constant score simply lifts the featured group as a whole.

## 中文

Elasticsearch 中每一個查詢子句都運行於兩種上下文之一：query context（查詢上下文），引擎用 BM25 計算相關性分數（`_score`）；或 filter context（過濾上下文），只回答是或否，完全跳過評分。filter 子句會以類似 bitset 的結構在每個 segment 上被快取，因此重複的相同過濾條件——例如在一百萬份文件上過濾 `status: "active"`——可以用快速的位圖查找回答，而不必對每份文件重新評估詞項。這就是為什麼有經驗的使用者會把結構性限制包在 `bool.filter` 裡，而把 `bool.must` 留給真正影響排序的子句。

`constant_score` 查詢是明確表達「我要這個子句貢獻固定分數」的方式。它包住一個 filter（或任何查詢），給每個匹配文件相同的 `boost` 值，預設為 1.0。當你想把硬性限制混入評分上下文、又不讓 BM25 扭曲排序時，這就很有用——例如把某個偏好分類的所有文件提升到一個固定分數，讓次要的 `should` 子句決定順序。

常見錯誤是把便宜、不參與評分的限制放進 `must`。考慮 `bool: { must: [ {term: {tenant_id: 42}}, {match: {title: "invoice"}} ] }` 這樣的查詢。tenant 過濾條件會被評估並計分，儘管它對相關性的貢獻毫無意義。把它移到 `filter` 既省下評分工作，又讓 filter 快取能跨請求生效，這在多租戶系統中極為重要——同一個 tenant 過濾條件每秒可能重複上千次。

有個微妙之處：filter 快取與過濾器是否具選擇性無關。Lucene 依兩個啟發式條件決定是否快取某個 filter 的位圖：非評分查詢最近被用得幾頻密（要出現於最近 256 次查詢中），以及 segment 是否夠大值得快取（文件數超過 10,000，或佔總數 3% 以上）。有些過濾器預設永遠不會被快取，例如 script filter、geo filter，以及含 `now` 的日期範圍。所以 `filter` 並非自動更快；只有當限制經常重複使用、而且落在夠大的 segment 上時才更快。

最後，把 `constant_score` 與 `bool.should` 內的 `filter` 結合，是實現「有就加分」邏輯的乾淨方式。若你想讓標記為 `featured` 的文件排在前面、又不打亂各組內的相對順序，可把 `{term: {featured: true}}` 包進帶 boost 的 `constant_score`，再作為 `should` 子句加入。計分的 `must` 子句仍在各組內排序文件，而固定分數只是把 featured 這一整組抬高。

## Key Takeaway

Put structural constraints in filter context and use constant_score when you want a clause to influence ranking without BM25 noise.

## Related Concepts
- Query DSL
- Filter cache

## Diagram
```mermaid
flowchart TD
    A[Query Clause] --> B{Context}
    B --> C[Query Context]
    B --> D[Filter Context]
    C --> E[Compute BM25 Score]
    D --> F[Yes No Only]
    F --> G[Bitset Cache]
    G --> H[Fast Bitmap Lookup]
    E --> I[constant_score Fixed Boost]
```
