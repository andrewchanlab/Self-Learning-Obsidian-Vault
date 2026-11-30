---
title: "2026-11-25 - Prisma - Learning Point 93"
tags:
  - learning
  - prisma
created: 2026-11-25
---

# Reading a Prisma Query as a Cost Estimate: Anticipating Rows Before You Run It

## English

Most performance advice about ORMs is reactive: run the query, look at the slow log, add an index. A more useful skill is to read a Prisma query and predict its cost before it ever reaches the database. That means thinking in three currencies: how many round trips, how many rows scanned, and how many rows returned. Prisma's API makes all three visible if you know where to look, and the biggest surprises come from the gap between the second and third.

Start with round trips. A single `findMany` with a `select` on scalar fields is one query. Add an `include` on a to-one relation and Prisma can resolve it with a join or a second query, depending on the relation loading strategy — one extra round trip at worst. That strategy is chosen with the `relationLoadStrategy` preview feature (`relationJoins`), which today is available only for PostgreSQL, CockroachDB and MySQL, and which offers two settings: `join` (the default once the preview feature is enabled) and `query`. Add an `include` on a to-many relation and you are in the territory of one query for the parents plus one query for all children (the `query` strategy, which avoids the classic N+1), or, with the `join` strategy, a single wider query whose result set is deliberately not a Cartesian product: on PostgreSQL Prisma uses a combination of `LATERAL JOIN`s and JSON aggregation to reduce redundancy in the result set, and on MySQL correlated subqueries. Either way the wider query returns more bytes over the wire and can multiply row counts in ways that surprise you when a parent has hundreds of children.

Next, rows scanned. The `where` clause determines this, and the question is always: does an index exist that the planner can use for this predicate? Equality on an indexed column is cheap. A range on an indexed column is cheap. `contains` with `mode: 'insensitive'` on a `text` column is a sequential scan unless you have a trigram index — Prisma will happily generate the `ILIKE` and let the database do the work, but the work is O(rows). A `pg_trgm` GIN or GiST index does serve `ILIKE '%...%'`, so a trigram index is exactly the right fix; a full-text index is not, because `to_tsvector`-based indexes do not serve `ILIKE` pattern matching. A filter on a relation (`some`, `every`, `none`) becomes a subquery or a join with an `EXISTS`, and its cost depends on whether the child table's foreign key is indexed — which, in PostgreSQL, is not created automatically for the referencing side. Prisma, however, requires an index on relation scalar fields and emits one in its migrations, so in a Prisma-managed schema the index usually does exist; the trap is a database where the relationship was created outside Prisma.

Then, rows returned. This is where `select` and `take` earn their keep. Fetching a row with twenty columns when you need two is not just wasteful bandwidth; it also prevents certain covering-index optimisations, because the index cannot satisfy the query if you ask for columns it does not contain. `take` limits the rows returned, but it does not limit the work of evaluating the `where` clause, and whether the database must sort the full result set first depends on the plan: with an `orderBy` that an index can satisfy, the planner can walk the index and return the first ten rows without a full sort. So the accurate statement is that `take` and `skip` bound the result size, not the work behind it. And `skip` with a large offset is the classic trap: the database still walks the skipped rows, so page 1000 costs roughly a thousand times page 1. Cursor pagination avoids this because the cursor is a value, not a count.

Putting it together: before running a query, ask what index the `where` and `orderBy` imply, whether the `include` multiplies rows or adds a round trip, and whether the `select` matches what the page actually renders. Then confirm with the database's own tools — `EXPLAIN` in PostgreSQL, or Prisma's query logging with the `query` event — rather than trusting intuition. The point is not to memorise costs but to build a reflex: every Prisma call is a small program that the database will compile, and the shape of that program is visible in the code you just wrote.

## 中文

關於 ORM 效能的建議大多是反應式的：先跑查詢、看慢查詢日誌、再加索引。更有用的技能，是在查詢還沒送到資料庫之前，就讀懂一個 Prisma 查詢並預測它的成本。那意味著要用三種貨幣來思考：多少次來回、掃描多少列、回傳多少列。只要你懂得往哪裡看，Prisma 的 API 會讓這三者都可見，而最大的意外通常來自第二與第三之間的落差。

先講來回次數。一個對純量欄位做 `select` 的 `findMany` 就是一個查詢。加上對 to-one 關聯嘅 `include`，Prisma 可以用 join 或第二個查詢嚟解析，取決於關聯載入策略——最壞情況就係多一次來回。嗰個策略係用 `relationLoadStrategy` preview feature（`relationJoins`）嚟揀，現時只支援 PostgreSQL、CockroachDB 同 MySQL，而且提供兩個設定：`join`（開啟 preview feature 後嘅預設）同 `query`。加上對 to-many 關聯嘅 `include`，你就進入咗「一個查詢取父列、再加一個查詢取所有子列」嘅領域（`query` 策略，避開咗經典嘅 N+1），或者用 `join` 策略時，一條更寬嘅查詢，而佢嘅結果集刻意唔係笛卡兒積：喺 PostgreSQL 上 Prisma 用 `LATERAL JOIN` 同 JSON 聚合嚟減少結果集嘅冗餘，喺 MySQL 就用相關子查詢。兩種做法都會喺網路上傳回更多位元組，而且當某個父列有數百個子列時，列數會以令你意外的方式倍增。

接著是掃描列數。`where` 子句決定這個，而問題永遠是：有沒有索引能讓查詢規劃器用於這個謂詞？在索引欄位上做等值是便宜的。在索引欄位上做範圍是便宜的。喺 `text` 欄位上用 `contains` 搭配 `mode: 'insensitive'` 就係循序掃描，除非你有 trigram 索引——Prisma 會欣然產生 `ILIKE` 然後任由資料庫去做工，但嗰項工作係 O(列數)。`pg_trgm` 嘅 GIN 或 GiST 索引確實可以服務 `ILIKE '%...%'`，所以 trigram 索引正正就係正確嘅修法；全文索引就唔得，因為以 `to_tsvector` 為基礎嘅索引唔會服務 `ILIKE` 嘅樣式比對。對關聯做過濾（`some`、`every`、`none`）會變成子查詢或帶 `EXISTS` 嘅 join，其成本取決於子表嘅外鍵係咪有索引——喺 PostgreSQL 中，引用方嗰邊唔會自動建立索引。不過 Prisma 要求關聯 scalar field 要有索引，並會喺遷移入面產生一個，所以喺 Prisma 管理嘅 schema 入面，個索引通常真係存在；真正嘅陷阱係關係喺 Prisma 之外建立嘅資料庫。

然後是回傳列數。這正是 `select` 與 `take` 發揮價值的地方。當你只需要兩欄卻取回二十欄，不只是浪費頻寬；它還排除了某些覆蓋索引的最佳化，因為若你要求的欄位不在索引中，索引就無法滿足該查詢。`take` 限制回傳嘅列數，但佢唔會限制評估 `where` 子句嘅工作量，而資料庫係咪要先排序完整結果集就視乎執行計劃：如果有個索引可以滿足嘅 `orderBy`，規劃器可以行個索引並喺唔使完整排序嘅情況下回傳前十列。所以準確嘅講法係：`take` 同 `skip` 限制嘅係結果大小，而唔係背後嘅工作量。而搭配大 offset 的 `skip` 是經典陷阱：資料庫仍會走過被跳過的列，所以第一千頁的成本大約是第一頁的一千倍。Cursor 分頁避開這點，因為 cursor 是一個值，不是一個計數。

把這些合起來：在跑查詢之前，先問 `where` 與 `orderBy` 暗示了什麼索引、`include` 是讓列數倍增還是多一次來回、以及 `select` 是否符合頁面實際渲染的內容。然後用資料庫自己的工具確認——PostgreSQL 的 `EXPLAIN`，或 Prisma 搭配 `query` 事件的查詢日誌——而不是相信直覺。重點不是背誦成本，而是建立一種反射：每個 Prisma 呼叫都是一個小程式，資料庫會去編譯它，而那個程式的形狀，就寫在你剛剛打出的程式碼裡。

## Key Takeaway

Read every Prisma call in three currencies — round trips, rows scanned, rows returned — and confirm the guess with EXPLAIN rather than intuition.

## Related Concepts
- EXPLAIN and query planning
- Covering indexes and select shaping

## Diagram
```mermaid
flowchart TD
    A[Prisma Query] --> B[Round Trips]
    A --> C[Rows Scanned]
    A --> D[Rows Returned]
    B --> E[Scalar Select One Trip]
    B --> F[ToMany Include Join Or Two Queries]
    C --> G[Where Clause Index Use]
    G --> H[Sequential Scan Risk]
    F --> D
    H --> D
```
