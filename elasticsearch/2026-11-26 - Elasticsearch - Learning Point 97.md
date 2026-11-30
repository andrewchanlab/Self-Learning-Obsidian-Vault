---
title: "2026-11-26 - Elasticsearch - Learning Point 97"
tags:
  - learning
  - elasticsearch
created: 2026-11-26
---

# The `_validate` API and `rewrite` Parameter: Checking Queries Before They Hurt

## English

Not every query you can write is a query you should run. Elasticsearch offers a cheap way to check a query without executing it: the `_validate/query` endpoint. `GET /my-index/_validate/query` with a query in the body returns whether the query is valid; adding `explain=true` returns detailed diagnostics when the query *fails* (to see how a query will actually be executed you want `rewrite=true`, not `explain=true`). This is useful in CI pipelines — you can validate every query template your application generates against a test index before deploying, catching syntax errors and pathological shapes early.

The `rewrite` parameter is more interesting. Certain query types — `prefix`, `wildcard`, `regexp`, `fuzzy`, and `query_string` — cannot be evaluated directly against the index. Instead, they are 'rewritten' at query time into a lower-level form: a `prefix` query on a term dictionary becomes a `constant_score` over a set of matching terms. The `rewrite` parameter of those multi-term query DSLs controls how aggressive the rewriting is: `constant_score_blended` (the current default), `constant_score`, `constant_score_boolean`, `scoring_boolean`, `top_terms_boost_N`, `top_terms_blended_freqs_N`, and `top_terms_N`. This is a different parameter from the `rewrite` on the `_validate/query` endpoint, where it is a boolean — `rewrite=true` returns the rewritten Lucene query as text, which is how you inspect the expansion. (`explain` is for error diagnostics, not for counting expanded terms.)

Why does this matter? Because rewriting has a cost. A `prefix` query that matches a million terms in the term dictionary will be rewritten into a million-term boolean query, and that is expensive. The `top_terms_N` variants cap the number of terms considered to the top N by frequency, trading exactness for speed. If your prefix query is slow, checking `_validate/query?rewrite=true&explain=true` will show you exactly how many terms the rewrite produced — a number that can be startling.

A related trap is the `fuzzy` query with a low `prefix_length`. Fuzzy matching expands each term into all terms within an edit distance, and without a prefix length the expansion can be enormous. Setting `prefix_length: 2` or higher, and `max_expansions` to a small number, keeps the rewrite bounded. `_validate` with `rewrite=true` reveals the actual expansion count, which is the number you want to watch.

In practice, treat `_validate` as a linting step. Run it in tests against a representative index, log the rewrite counts for any query using prefix, wildcard, or fuzzy, and set a budget — say, no query should rewrite to more than a few thousand terms. Queries that exceed the budget should be redesigned (for example, by indexing an n-gram field for autocomplete instead of using a wildcard prefix). The `_validate` API turns a performance problem that would only appear in production into a warning you can see before shipping.

## 中文

不是每一條你能寫出的查詢都是你該跑的查詢。Elasticsearch 提供了一種便宜的方式，在不執行查詢的情況下檢查它：`_validate/query` 端點。`GET /my-index/_validate/query` 搭配 body 中的查詢，會回傳該查詢是否有效；加上 `explain=true` 則會在查詢**出錯**時回傳詳細診斷（如果你想看查詢實際會怎樣執行，要用 `rewrite=true`，而不是 `explain=true`）。這在 CI 流程中很有用——你可以在部署前，對測試索引驗證應用程式產生的每一個查詢範本，及早捕捉語法錯誤與病態查詢形狀。

`rewrite` 引數更有趣。某些查詢型別——`prefix`、`wildcard`、`regexp`、`fuzzy`，以及 `query_string`——不會直接對索引評估。它們會在查詢時被「改寫」成更低階的形式：對詞項字典的 `prefix` 查詢會變成對一組匹配詞項的 `constant_score`。這些多詞查詢 DSL 上 `rewrite` 引數控制的是改寫的積極程度：`constant_score_blended`（現行預設）、`constant_score`、`constant_score_boolean`、`scoring_boolean`、`top_terms_boost_N`、`top_terms_blended_freqs_N` 與 `top_terms_N`。這與 `_validate/query` 端點上的 `rewrite` 是不同的參數——那個是布林值，`rewrite=true` 會以文字回傳改寫後的 Lucene 查詢，正是你檢視展開結果的方法。（`explain` 是用來做錯誤診斷，不是數展開了幾多詞項。）

為什麼這很重要？因為改寫有成本。一個在詞項字典中匹配一百萬個詞項的 `prefix` 查詢，會被改寫成一百萬詞項的布林查詢，那非常昂貴。`top_terms_N` 變體把考慮的詞項數上限設為按頻率排序的前 N 個，以精確性換取速度。若你的 prefix 查詢很慢，用 `_validate/query?rewrite=true&explain=true` 檢查會顯示改寫產生了多少詞項——這個數字可能令人吃驚。

相關的陷阱是 `prefix_length` 很低的 `fuzzy` 查詢。模糊匹配把每個詞項展開成編輯距離內的所有詞項，沒有 prefix 長度時展開量可能極大。設定 `prefix_length: 2` 或更高，並把 `max_expansions` 設為小數字，可讓改寫有界。帶 `rewrite=true` 的 `_validate` 會揭露實際展開數量，那正是你要盯著的數字。

實務上，把 `_validate` 當作 lint 步驟。在測試中對具代表性的索引跑它，記錄任何使用 prefix、wildcard 或 fuzzy 的查詢的改寫數量，並設定預算——比如說，任何查詢都不該改寫成超過幾千個詞項。超過預算的查詢應重新設計（例如為自動完成索引一個 n-gram 欄位，而不用 wildcard prefix）。`_validate` API 把一個只會在生產環境出現的效能問題，變成你在上線前就能看到的警告。

## Key Takeaway

Validate queries in CI and watch rewrite counts for prefix, wildcard, and fuzzy clauses — they can expand into thousands of terms.

## Related Concepts
- Query rewriting
- Wildcard and prefix queries

## Diagram
```mermaid
flowchart TD
    A[Application Query Template] --> B[Validate Query API]
    B --> C{Valid Query}
    C -->|No| D[Catch Syntax Error]
    C -->|Yes| E[Rewrite Parameter]
    E --> F[Rewrite to Lower Level Form]
    F --> G[Count Expanded Terms]
    G --> H[Cap with Top Terms N]
```
