---
title: "2026-11-24 - Prisma - Learning Point 88"
tags:
  - learning
  - prisma
created: 2026-11-24
---

# Prisma's Relation Loading Strategies: When One Query Becomes Many

## English

When you ask Prisma Client for a parent row and its children in a single call, the ORM has to decide how to fetch both shapes. Prisma exposes this decision through the `relationLoadStrategy` option, which accepts `join` or `query` (and historically defaulted to `query` on most databases). With `query`, Prisma issues one SQL statement per relation level — a parent query, then a child query with an `IN (...)` list of parent IDs — and stitches the results together in memory. With `join`, Prisma emits a single SQL statement using `LEFT JOIN LATERAL` on PostgreSQL or correlated subqueries elsewhere, letting the database do the assembly. Neither is universally better: joins can blow up row counts when a parent has many children, while separate queries incur round trips and can be slower over high-latency links.

A concrete example makes the trade-off visible. Imagine fetching 100 blog posts, each with up to 50 comments. Under `query`, that is two statements: `SELECT ... FROM Post WHERE ...` and `SELECT ... FROM Comment WHERE postId IN (...)` — 5,000 comment rows travel back in one shot. Under `join`, PostgreSQL executes a lateral join and returns 5,000 rows with the post columns repeated 50 times each — more bytes on the wire, but one round trip. For a single post with one author, the join strategy is often faster; for a list of 100 posts where each has many comments, the query strategy usually wins because the repeated parent columns dominate.

The strategy is set per query, not globally, via `prisma.post.findMany({ relationLoadStrategy: 'join' })` or on a nested `include`. It is not available on every connector — SQLite, for instance, does not support it — and mixing strategies in one call is not allowed. Prisma's default is `query` on PostgreSQL, MySQL and SQLite, and `join` is available on PostgreSQL (with the `relationJoins` preview feature in older versions, stable in newer ones). If you have never thought about this, your queries are silently using the default, which may or may not match your access pattern.

The mental model is the same one behind the N+1 problem, but inverted: Prisma is not making N+1 queries behind your back, it is making a deliberate fan-out you can control. The crucial difference from a naive ORM is that Prisma always batches the child fetch into a single `IN` query rather than looping. So the real question is not 'is this N+1?' but 'do I want one wide statement or two narrow ones?' Measure with your database's `EXPLAIN ANALYZE` output — Prisma's query log will show you the exact SQL it emitted, and you can compare the two strategies against realistic data volumes.

Practical guidance: start with the default, then flip to `join` when you fetch a single parent with a small number of children and round-trip latency matters (serverless, cross-region). Stay on `query` when you fetch lists of parents with unbounded children, because the row multiplication in a join is real and can exhaust memory before it reaches your application. Treat the strategy as a per-query tuning knob, not a global setting — different endpoints in the same app have different shapes.

## 中文

當你透過 Prisma Client 一次呼叫就要拿父資料列同埋佢嘅子資料列，ORM 就要決定點樣去攞呢兩個形狀。Prisma 透過 `relationLoadStrategy` 選項將呢個決定交畀你，佢接受 `join` 或者 `query`（喺大部分資料庫上，歷史上預設係 `query`）。用 `query` 嘅話，Prisma 會為每一層關聯發出一條 SQL 語句——先查父表，再用父 ID 嘅 `IN (...)` 清單查子表——然後喺記憶體入面砌返埋一齊。用 `join` 嘅話，Prisma 會發出一條 SQL 語句，喺 PostgreSQL 上用 `LEFT JOIN LATERAL`，喺其他地方就用相關子查詢，等資料庫自己去做組裝。兩者都唔係永遠好啲：當一個父有好多子嘅時候，join 會令資料列數量暴增；而分開查詢就會有多次來回，喺高延遲嘅連線上可能仲慢。

一個具體例子可以令個取捨睇得清楚啲。想像你要攞 100 篇 blog post，每篇最多有 50 個 comment。用 `query` 嘅話，就係兩條語句：`SELECT ... FROM Post WHERE ...` 同埋 `SELECT ... FROM Comment WHERE postId IN (...)`——5,000 行 comment 一次過返嚟。用 `join` 嘅話，PostgreSQL 會執行 lateral join，返 5,000 行，而每篇 post 嘅欄位會重複 50 次——網絡上嘅位元組多咗，但只係一次來回。如果係一篇 post 配一個 author，join 策略通常快啲；如果係 100 篇 post 每篇有好多 comment，query 策略通常贏，因為重複嘅父欄位會佔咗大部分。

呢個策略係逐個查詢設定，唔係全域設定，透過 `prisma.post.findMany({ relationLoadStrategy: 'join' })` 或者喺巢狀 `include` 上面設定。佢唔係每個 connector 都支援——例如 SQLite 就唔支援——而且喺同一個呼叫入面唔可以混用策略。Prisma 喺 PostgreSQL、MySQL 同 SQLite 上嘅預設係 `query`；`join` 喺 PostgreSQL 上面可以用（舊版本要開 `relationJoins` preview feature，新版本已經穩定）。如果你從來冇諗過呢件事，你嘅查詢就係靜靜雞用緊預設，而個預設未必配合你嘅存取模式。

心智模型同 N+1 問題背後嗰個一樣，不過係反過嚟：Prisma 唔係喺你背後做 N+1 查詢，佢係做一個你可以控制嘅刻意 fan-out。同一個天真嘅 ORM 最關鍵嘅分別，係 Prisma 永遠會將子查詢合併成一條 `IN` 查詢，而唔係逐個 loop。所以真正嘅問題唔係「呢個係咪 N+1？」，而係「我想一條闊嘅語句，定係兩條窄嘅語句？」用你資料庫嘅 `EXPLAIN ANALYZE` 輸出去量度——Prisma 嘅 query log 會顯示佢實際發出嘅 SQL，你可以喺貼近真實資料量嘅情況下比較兩個策略。

實用建議：由預設開始，當你攞單一父配少量子、而且來回延遲好重要（serverless、跨區域）嘅時候，就轉去 `join`。當你攞一批父、而子嘅數量無上限嘅時候，就留喺 `query`，因為 join 嘅資料列倍增係真實嘅，可能未到應用程式就已經耗盡記憶體。將策略當成逐個查詢嘅調校旋鈕，唔係全域設定——同一個 app 入面唔同 endpoint 有唔同形狀。

## Key Takeaway

relationLoadStrategy lets you choose between one wide JOIN and two narrow batched queries per relation, and the right choice depends on parent count and child cardinality, not on a global rule.

## Related Concepts
- N+1 problem
- Query execution plans

## Diagram
```mermaid
flowchart TD
    A[Prisma Client Call] --> B[relationLoadStrategy Option]
    B --> C[query]
    B --> D[join]
    C --> E[Parent Query]
    E --> F[Child Query with IN List]
    F --> G[Stitch Results in Memory]
    D --> H[Single SQL Statement with LEFT JOIN LATERAL]
    H --> I[Database Assembles Rows]
```
