---
title: "2026-11-26 - Elasticsearch - Learning Point 96"
tags:
  - learning
  - elasticsearch
created: 2026-11-26
---

# Index Boost, Named Queries, and Debugging Which Clause Won

## English

When a query spans multiple indices — for example a `products` index and a `legacy_products` index — Elasticsearch lets you apply a per-index multiplier with `indices_boost`. The syntax is `indices_boost: [{products: 2.0}, {legacy_products: 0.5}]`, and the multiplier is applied to every score coming from that index. This is a blunt but fast way to encode 'fresh data beats archival data' without touching the documents themselves. Because the boost is applied after scoring, it does not change which documents match, only how they rank against each other across indices.

A subtler tool is the `_name` parameter, which lets you tag any query clause with a label: `match: { title: { query: "widget", _name: "title_match" } }`. When you set `"named_queries": true` on the search request, each hit comes back with a `matched_queries` array listing the names of clauses that matched that document. This is invaluable for debugging relevance — you can see immediately whether a document ranked high because of the title clause, the description clause, or both.

Named queries also shine in `bool.should` with `minimum_should_match`. If a document matches three of five `should` clauses, `matched_queries` tells you exactly which three. Without it, you would be guessing from the total score, which is an opaque aggregate. The names do not affect scoring or matching at all, so they are safe to leave in production code — the only cost is the (small) space for the names in the response.

There is a related diagnostic called `explain`. Setting `"explain": true` on a request makes each hit include a full breakdown of how its `_score` was computed: which clauses matched, their individual scores, the term frequencies used, the IDF values, and how the boosts multiplied through. The output is verbose and can be slow, so it is meant for spot-checking individual queries, not for serving traffic. Reading an explain tree is a skill — start at the leaves (term stats) and work upward through the `bool` nodes to see how scores combined.

One practical pattern: during relevance tuning, run the same query with `explain: true` and `named_queries: true` against a handful of representative documents, and compare the explain trees. If document A outranks document B but you expected the opposite, the explain output will show whether the difference came from field length normalisation, term frequency, or a boost you forgot was there. That turns relevance debugging from guesswork into reading a trace.

## 中文

當查詢跨越多個索引——例如 `products` 索引與 `legacy_products` 索引——Elasticsearch 讓你用 `indices_boost` 套用逐索引的乘數。語法是 `indices_boost: [{products: 2.0}, {legacy_products: 0.5}]`，乘數會套用到來自該索引的每個分數。這是把「新資料勝過歸檔資料」編碼進去的一種笨拙但快速的方法，不必改動文件本身。因為 boost 是在評分之後套用，它不改變哪些文件匹配，只改變它們跨索引之間的相對排名。

更微妙的工具是 `_name` 參數，讓你能替任何查詢子句貼上標籤：`match: { title: { query: "widget", _name: "title_match" } }`。當你在搜尋請求上設定 `"named_queries": true`（或在 `fields` 或 `_source` 過濾中包含 `matched_queries`），每個命中都會帶回一個 `matched_queries` 陣列，列出匹配該文件的子句名稱。這對除錯相關性極有價值——你可以立刻看出某文件排名高是因為 title 子句、description 子句，還是兩者皆是。

具名查詢在搭配 `minimum_should_match` 的 `bool.should` 中也大放異彩。若某文件匹配五個 `should` 子句中的三個，`matched_queries` 會告訴你確切是哪三個。沒有它，你只能從總分猜測，而總分是不透明的聚合值。名稱完全不影響評分或匹配，所以留在生產程式碼中是安全的——唯一代價是回應中存放名稱的（少量）空間。

還有一個相關的診斷工具叫 `explain`。在請求上設定 `"explain": true` 會讓每個命中包含其 `_score` 如何計算的完整分解：哪些子句匹配、各自的個別分數、使用的詞頻、IDF 值，以及各 boost 如何相乘。輸出冗長且可能很慢，所以它是用來抽查個別查詢，而非服務流量。讀 explain 樹是一項技能——從葉節點（詞項統計）開始，往上經過 `bool` 節點，看分數如何組合。

一個實用模式：在相關性調校期間，對幾份具代表性的文件用 `explain: true` 與 `named_queries: true` 跑同一查詢，比較 explain 樹。若文件 A 排名高於文件 B 但你預期相反，explain 輸出會顯示差異來自欄位長度正規化、詞頻，還是你忘了存在的某個 boost。這把相關性除錯從猜謎變成讀取軌跡。

## Key Takeaway

Use indices_boost for cross-index weighting and named queries plus explain to see exactly which clause drove a document's score.

## Related Concepts
- Relevance tuning
- Explain API

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B{Multiple Indices}
    B --> C[products Index]
    B --> D[legacy_products Index]
    C --> E[indices_boost 2.0]
    D --> F[indices_boost 0.5]
    E --> G[Scored Hits]
    F --> G
    G --> H[matched_queries and explain Diagnostics]
```
