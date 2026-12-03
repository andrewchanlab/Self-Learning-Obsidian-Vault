---
title: "2026-12-04 - Elasticsearch - Learning Point 119"
tags:
  - learning
  - elasticsearch
created: 2026-12-04
---

# Choosing Between Query Context and Filter Context: The Decision That Shapes Speed and Score

## English

Every clause in an Elasticsearch query lives in one of two worlds: query context or filter context. In query context, the clause contributes to the `_score` — Elasticsearch must compute how well each document matches, which means reading term statistics, running BM25, and combining numbers across all matching documents. In filter context, the clause only asks a yes/no question: does this document match? No score is computed, and the result is a bitmap of document IDs that can be cached and reused across queries. Wrapping a clause in a `bool` filter — `{"bool": {"filter": [{"term": {"status": "active"}}]}}` — tells Elasticsearch you do not care about relevance for that clause, only about exclusion. This is not a micro-optimisation; it is often the single biggest lever on query latency.

The practical rule of thumb: anything that is a hard requirement should be a filter. Status codes, date ranges, tenant IDs, category tags, price bounds — these are binary facts, not relevance signals. A document either has `status: active` or it does not; there is no meaningful notion of being 'more active'. Putting them in `must` instead of `filter` forces the engine to score them, and worse, it prevents the filter cache from doing its job. Filters are cached at the shard level in a structure that remembers which documents matched a given clause, so the second query with the same filter skips the work entirely. `must` clauses are never cached this way because their score depends on the whole corpus.

There is a subtler point about the interaction with `minimum_should_match`. If you put a `should` clause inside a `bool` that also has `filter` or `must` clauses, the `should` becomes optional by default — it contributes to score but does not exclude documents. But if the `bool` has only `should` clauses, at least one must match. This asymmetry trips people up constantly. A query with `must: [A], should: [B]` returns documents matching A whether or not they match B, with B acting as a score booster. A query with only `should: [B, C]` requires B or C. Reading the `_explain` output is the fastest way to confirm which behaviour you are actually getting.

Filter context also enables a specific performance trick: `constant_score`. Wrapping a filter in `constant_score` assigns every matching document the same score (by default 1.0), which is useful when you want to combine filtered results with other scored clauses without the filter's presence distorting the ranking. For example, if you are boosting by recency via `function_score` but also filtering by category, you want the category filter to not contribute to score at all — otherwise a category that happens to be rarer in the corpus would score higher. `constant_score` makes the intent explicit in the query structure itself.

Finally, remember that the split is not just about speed but about correctness of ranking. Mixing hard constraints into scored clauses means your relevance ranking is silently influenced by facts that should not affect it. A user searching for 'red shoes' does not want results ranked higher because 'red' is a rare term in the shoe index; they want all red shoes, ranked by how well they match the rest of the query. Keeping filters and scorers separate keeps the ranking honest and the engine fast. When in doubt, ask: would I ever want this clause to make one document rank above another? If no, it belongs in a filter.

## 中文

Elasticsearch 查詢中的每一個子句，都活在兩個世界之一：query context（查詢上下文）或 filter context（過濾上下文）。在 query context 中，子句會貢獻 `_score`——Elasticsearch 必須計算每份文件匹配得有多好，也就是要讀取詞項統計、執行 BM25、並在所有匹配文件之間合併數值。在 filter context 中，子句只問一個是非題：這份文件符不符合？不計算分數，結果是一張文件 ID 的位圖（bitmap），可被快取並在多次查詢之間重用。把子句包進 `bool` 的 filter——`{"bool": {"filter": [{"term": {"status": "active"}}]}}`——等於告訴 Elasticsearch：這個子句我不在乎相關性，只在乎排不排除。這不是微觀優化，往往是查詢延遲上最大的一根槓桿。

實務上的經驗法則：任何屬於硬性要求的條件都應該放進 filter。狀態碼、日期範圍、租戶 ID、分類標籤、價格上下限——這些都是二元事實，不是相關性訊號。一份文件要麼是 `status: active`，要麼不是；不存在「比較 active」這回事。把它們放進 `must` 而非 `filter`，會逼引擎為它們打分，更糟的是讓 filter cache 無法發揮作用。Filter 在分片層級被快取，記住某個子句匹配了哪些文件，因此第二次執行相同 filter 時可完全跳過計算。`must` 子句永遠不會這樣被快取，因為它的分數取決於整個語料庫。

還有一個更微妙的點，關於與 `minimum_should_match` 的互動。如果你在一個同時含有 `filter` 或 `must` 子句的 `bool` 裡放 `should` 子句，這個 `should` 預設會變成可選的——它貢獻分數，但不排除文件。但如果 `bool` 裡只有 `should` 子句，則至少要匹配一個。這種不對稱經常讓人踩坑。`must: [A], should: [B]` 的查詢會回傳匹配 A 的文件，不論是否匹配 B，B 只扮演加分角色。只有 `should: [B, C]` 的查詢則要求 B 或 C。閱讀 `_explain` 的輸出，是確認你實際得到哪種行為最快的方法。

Filter context 還開啟了一個特定的效能技巧：`constant_score`。把 filter 包進 `constant_score`，會給每份匹配文件相同分數（預設 1.0），當你想把過濾結果與其他計分子句結合、又不希望 filter 的存在扭曲排名時很有用。例如，你透過 `function_score` 按新近度加分，同時又按分類過濾，你會希望分類 filter 完全不貢獻分數——否則在語料庫中剛好較罕見的分類就會得分更高。`constant_score` 把這個意圖明確寫進查詢結構本身。

最後，記住這個分界不只關乎速度，也關乎排名的正確性。把硬性限制混進計分子句，意味著你的相關性排名會被一些本不該影響它的事實悄悄左右。使用者搜尋「紅色鞋子」時，不會希望結果因為「紅色」在鞋子索引中是罕見詞而排名更高；他們要的是所有紅鞋，再按與查詢其餘部分匹配得多好來排名。把 filter 和 scorer 分開，排名才誠實，引擎才快。有疑問時就問自己：我會不會希望這個子句讓某份文件排到另一份前面？如果不會，它就屬於 filter。

## Key Takeaway

Put hard constraints in filter context and reserve query context for clauses that should genuinely influence ranking — it is both faster and more honest.

## Related Concepts
- Query context vs filter context
- constant_score query

## Diagram
```mermaid
flowchart TD
    A[Clause] --> B{Context}
    B -->|query| C[Compute Score]
    C --> D[Read Term Stats]
    D --> E[Run BM25]
    E --> F[Combine Scores]
    B -->|filter| G[Yes No Match]
    G --> H[Bitmap Cache Reuse]
```
