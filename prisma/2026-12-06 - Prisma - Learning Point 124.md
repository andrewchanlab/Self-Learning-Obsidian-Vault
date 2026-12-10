---
title: "2026-12-06 - Prisma - Learning Point 124"
tags:
  - learning
  - prisma
created: 2026-12-06
---

# Prisma's Relation Joins Preview: Changing How Relations Are Loaded

## English

By default, Prisma Client loads a relation in a separate query. Ask for `user.posts` and Prisma first fetches the users, then issues a second query with an `IN (...)` list of the user IDs to fetch their posts, then stitches the results together in memory. This is not the N+1 problem — it is one extra query per relation, not one per row — but it is still two round trips where a SQL `JOIN` would be one. Prisma calls this strategy `join` when the `relationJoins` preview feature is enabled, and it changes the shape of the SQL that reaches your database: a single statement with a `LEFT JOIN LATERAL` (on PostgreSQL) instead of two statements.

The trade-off is not obvious. A `JOIN` produces a wider result set: every user row is repeated for each of its posts, so the wire payload can be larger than two narrow result sets combined. Prisma's default strategy avoids that duplication by fetching each table's columns once. On the other hand, a `JOIN` lets the database's planner do the work — it can use indexes on both sides, choose a hash join or a nested loop, and push filters down. With two queries, the second query's `IN` list can become enormous if the first query returned thousands of rows, and some databases have a limit on how many parameters a single statement can carry.

There is also a correctness angle. When you filter a relation and also filter the parent, the two strategies must agree on what 'the same result' means. Prisma's in-memory stitching has to preserve ordering, handle one-to-one relations where the child may be missing, and deal with nested `include`s recursively. A `JOIN`-based loader shifts that responsibility to SQL, which is generally better at it but changes which rows appear when a relation is empty — an inner join would drop parents with no children, so Prisma uses an outer join variant to keep them.

Practically, the preview feature is worth measuring rather than assuming. Turn it on in a branch, run your slowest list endpoint, and compare both the SQL Prisma logs (with `log: ['query']`) and the wall-clock time. Deeply nested includes on large tables often improve dramatically because the number of round trips collapses from three or four to one. Shallow includes on small result sets may get slightly worse because the row duplication costs more than the saved round trip.

Remember that preview features are opt-in per generator block and can change between minor versions. Pin your Prisma version, read the release notes when you upgrade, and keep a benchmark script in the repo so you can re-measure after each bump. The feature is a knob, not a default — treat it as a performance decision you own.

## 中文

默認情況下，Prisma Client 會用一條獨立的查詢去載入關聯。當你要求 `user.posts`，Prisma 會先抓取用戶，然後再發一條帶著用戶 ID 的 `IN (...)` 列表的查詢去取他們的帖子，最後在記憶體中把結果拼合起來。這不是 N+1 問題——它是每個關聯多一條查詢，而不是每行多一條——但這仍然是兩次往返，而一條 SQL `JOIN` 只需一次。當啟用 `relationJoins` 預覽功能時，Prisma 稱這種策略為 `join`，它改變了到達資料庫的 SQL 形態：變成一條帶 `LEFT JOIN LATERAL`（在 PostgreSQL 上）的語句，而不是兩條語句。

取捨並不顯而易見。`JOIN` 會產生更寬的結果集：每個用戶行會因為它的每一篇帖子而重複，所以網絡傳輸的資料量可能比兩份窄結果集加起來還要大。Prisma 的默認策略透過只抓取每張表的欄位一次來避免這種重複。另一方面，`JOIN` 讓資料庫的查詢規劃器去做功——它可以在兩邊都用上索引、選擇 hash join 或 nested loop、把過濾條件下推。用兩條查詢時，如果第一條查詢返回幾千行，第二條查詢的 `IN` 列表就會變得極其龐大，而且有些資料庫對單條語句能攜帶多少個參數設有上限。

還有一個正確性的角度。當你同時過濾關聯和過濾父表時，兩種策略必須對「同一個結果」的含義達成一致。Prisma 的記憶體拼合必須保持排序、處理子記錄可能缺失的一對一關聯，並遞迴地處理嵌套的 `include`。基於 `JOIN` 的載入器把這個責任交給 SQL，SQL 通常更擅長，但它會改變關聯為空時哪些行會出現——inner join 會丟棄沒有子記錄的父記錄，所以 Prisma 使用 outer join 的變體來保留它們。

實際上，這個預覽功能值得去量度而不是假設。在一個分支上開啟它，跑你最慢的列表端點，同時比較 Prisma 記錄的 SQL（用 `log: ['query']`）和實際耗時。在大表上深度嵌套的 include 往往會顯著改善，因為往返次數從三、四次塌縮成一次。在小結果集上淺層的 include 可能反而稍微變差，因為行重複的代價超過了節省的往返。

請記住，預覽功能是按 generator 區塊選擇性啟用的，並且可能在次版本之間改變。鎖定你的 Prisma 版本，升級時閱讀發佈說明，並在倉庫裡保留一個基準測試腳本，以便每次升級後重新量度。這個功能是一個旋鈕，不是默認值——把它當作一個由你擁有的性能決策。

## Key Takeaway

Prisma's default relation loading trades one extra round trip for narrower payloads; the relationJoins preview flips that trade-off into a single JOIN and should be measured, not assumed.

## Related Concepts
- Prisma's Relation Loading Strategies: When One Query Becomes Many
- Prisma's Query Compilation Pipeline: From Method Call to Wire Protocol

## Diagram
```mermaid
flowchart TD
    A[Prisma Query user posts] --> B{relationJoins enabled}
    B -->|no| C[Query users first]
    C --> D[Second query posts with IN list]
    D --> E[Stitch results in memory]
    B -->|yes| F[Single SQL statement with LEFT JOIN LATERAL]
    F --> G[Database planner uses indexes and filters]
    E --> H[Two round trips narrow payload]
    G --> I[One round trip wider payload]
```
