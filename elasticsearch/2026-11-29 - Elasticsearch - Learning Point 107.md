---
title: "2026-11-29 - Elasticsearch - Learning Point 107"
tags:
  - learning
  - elasticsearch
created: 2026-11-29
---

# Ranking Under Constraints: How Filters, Minimum Should Match, and Tie-Breakers Reshape Results

## English

A `match` query that scores documents is only half the story of how results are ordered. When you wrap a clause in a `filter` context, Elasticsearch skips scoring entirely — the clause becomes a yes/no test and contributes zero to `_score`. This is not a micro-optimisation; it changes what the ranking means. If you filter on `status: active` and score on `title`, the score reflects only the title match, which is usually what you want. But if you accidentally put a `term` query in a `must` clause instead of a `filter` clause, its contribution to the score is nonzero and can distort ordering in ways that are hard to debug. The practical rule: anything that is purely a constraint (dates, status flags, tenant IDs, category tags) belongs in `filter` or `must_not`; anything that expresses relevance belongs in `must` or `should`.

`minimum_should_match` is the other lever that quietly reshapes results. In a `bool` query with only `should` clauses, at least one must match by default. But once you add a `must` or `filter`, that default flips to zero — meaning a document can match with none of the `should` clauses satisfied. This is a classic source of surprising results when you add a filter to an existing query and suddenly get more, not fewer, hits. Setting `minimum_should_match` explicitly (as a number or a percentage like `"75%"`) makes the intent visible and prevents this flip from biting you in production.

Tie-breaking is the third piece. Elasticsearch sorts by `_score` descending by default, but many documents share the same score — especially after aggressive filtering reduces the candidate set. When you need deterministic ordering (for pagination, for caching, for reproducibility), add a secondary sort such as `sort: ["_score", {"created_at": "desc"}]`. Without a tie-breaker, two documents with equal scores may appear in different orders across identical requests, which breaks `search_after` pagination and confuses users who refresh the page.

A concrete example: a product search that filters on `in_stock: true` and `category: shoes`, scores on `name` and `description`, and needs stable pagination. The query should put the stock and category in `filter`, put name and description in `should` with `minimum_should_match: 1`, and sort by `_score` then `price` ascending. Swap any of those and the result set may look plausible but behave unpredictably under load or across refreshes.

Finally, remember that `constant_score` and `function_score` are the escape hatches when the default scoring model is wrong for your domain. `constant_score` gives every matching document the same score (useful when you only care about which documents match, not how well). `function_score` lets you multiply or replace the score with a function of field values — recency, popularity, distance — which is often what real ranking needs. The lesson is that `_score` is not a magic number; it is a sum of contributions you chose, and every clause you add is a vote.

## 中文

一個會計分的 `match` 查詢，只是結果排序故事的其中一半。當你把某個子句包進 `filter` context，Elasticsearch 會完全跳過評分 — 該子句變成單純的是/否判斷，對 `_score` 的貢獻為零。這不是微觀優化，而是改變了排名的意義。如果你用 `status: active` 做過濾、用 `title` 做評分，分數就只反映標題的匹配程度，這通常正是你要的。但如果你不小心把 `term` 查詢放進 `must` 而不是 `filter`，它對分數的貢獻就不為零，會以難以除錯的方式扭曲排序。實務原則是：純粹作為約束條件的東西（日期、狀態旗標、租戶 ID、分類標籤）應該放進 `filter` 或 `must_not`；表達相關性的東西才放進 `must` 或 `should`。

`minimum_should_match` 是另一個悄悄改變結果的槓桿。在只有 `should` 子句的 `bool` 查詢中，預設至少要匹配一個。但一旦你加入 `must` 或 `filter`，這個預設就翻轉為零 — 意思是文件即使沒有任何 `should` 子句被滿足也算匹配。這是個經典的意外來源：你在既有查詢上加了一個 filter，結果命中數反而變多而不是變少。明確設定 `minimum_should_match`（數字或像 `"75%"` 這樣的百分比）能讓意圖清楚可見，避免這個翻轉在生產環境中咬你一口。

第三塊是打破平手。Elasticsearch 預設按 `_score` 由高到低排序，但很多文件分數相同 — 尤其在積極過濾縮小候選集之後。當你需要確定性的排序（為了分頁、為了快取、為了可重現性），要加上次要排序，例如 `sort: ["_score", {"created_at": "desc"}]`。沒有打破平手的規則，兩份同分文件在相同請求之間可能以不同順序出現，這會破壞 `search_after` 分頁，也會讓重新整理頁面的使用者一頭霧水。

具體例子：一個商品搜尋，過濾 `in_stock: true` 和 `category: shoes`，對 `name` 和 `description` 評分，並需要穩定分頁。查詢應該把庫存和分類放進 `filter`，把名稱和描述放進 `should` 並設 `minimum_should_match: 1`，先按 `_score` 再按 `price` 升序排序。把其中任何一項對調，結果集可能看起來合理，但在高負載或重新整理時行為會不可預測。

最後，當預設評分模型不適合你的領域時，`constant_score` 和 `function_score` 就是逃生出口。`constant_score` 給每份匹配文件相同分數（當你只在乎哪些文件匹配、不在乎匹配得多好時很有用）。`function_score` 讓你用欄位值的函數（新近度、人氣、距離）來乘上或取代分數 — 這往往才是真實排名需要的。教訓是：`_score` 不是什麼神奇數字，它是你選擇的各種貢獻之和，而你加的每個子句都是一張選票。

## Key Takeaway

Every clause you add to a bool query is a vote on the final score, and where you put it (filter vs should) decides whether that vote counts.

## Related Concepts
- bool query clause contexts
- minimum_should_match semantics

## Diagram
```mermaid
flowchart TD
    A[Query with bool clauses] --> B{Clause context}
    B -->|must or should| C[Scores documents]
    B -->|filter or must not| D[Yes no test zero score]
    C --> E[Score reflects relevance only]
    D --> F[Constraints do not distort ranking]
    E --> G[Minimum should match explicit]
    F --> G
    G --> H[Add tie breaker sort for deterministic order]
```
