---
title: "2026-12-11 - Prisma - Learning Point 139"
tags:
  - learning
  - prisma
created: 2026-12-11
---

# Lazy vs Eager Relations: The `relationLoadStrategy` Setting and What It Changes

## English

When you call `prisma.user.findMany({ include: { posts: true } })`, Prisma has to decide how to fetch the posts. Historically it does this with a separate query per relation — one query for the users, then one query for all posts whose `userId` matches any of those users (Prisma batches the IDs into a single `IN (...)` clause rather than issuing one query per user, so it is not the classic N+1). This is called the `join` vs `query` strategy, and until recently Prisma only supported the query strategy on most databases. The newer `relationLoadStrategy: 'join'` option asks the database to do the work with a `LEFT JOIN` instead, returning one wide result set that Prisma then reshapes into nested objects.

The trade-off is real and worth understanding. The `query` strategy produces more round trips but each query is narrow and simple; the database can use indexes on the foreign key efficiently, and if you only need the first few parents the second query is small. The `join` strategy produces one round trip but can multiply rows — a user with 100 posts appears 100 times in the raw result, so you transfer redundant parent columns over the wire and the database has to do more work in the join and sort. For deeply nested includes the join can also explode combinatorially.

A concrete example: fetching 50 users with their 10 most recent posts each. With `query`, Prisma sends one query for the 50 users, then one query with `WHERE userId IN (...)` and `LIMIT` applied per user via a window function or a lateral join depending on the database. With `join`, the database returns 500 rows with user columns repeated 10 times each. If the user table has a large `bio` text column, that is 500 copies of the bio over the wire instead of 50.

When should you reach for `join`? When the parent rows are small and the relation is small, when you are on a serverless database where round trips are expensive, or when the query strategy is causing an extra round trip that dominates latency. When should you stay with `query`? When parents are wide, relations are large, or you are paginating parents and only need a page of children. The setting is per-query, so you can tune it where it matters rather than globally.

One caveat: `relationLoadStrategy` is gated behind a preview feature flag in the schema's `generator` block for most databases, and support varies by provider — check the docs for your specific version. It is also not available when using certain driver adapters or older engines. Treat it as a scalpel, not a default.

## 中文

當你呼叫 `prisma.user.findMany({ include: { posts: true } })` 時，Prisma 必須決定如何取得 posts。傳統做法是每個關聯用一條獨立查詢——先查 users，再查所有 `userId` 符合的 posts（Prisma 會把所有 ID 批次塞進一個 `IN (...)` 子句，而非每個 user 發一條查詢，所以這不是經典的 N+1）。這稱為 `query` 策略，而較新的 `relationLoadStrategy: 'join'` 選項則要求資料庫用 `LEFT JOIN` 完成，回傳一個寬結果集，再由 Prisma 重塑成巢狀物件。

取捨是真實的。`query` 策略產生較多往返，但每條查詢都窄而簡單；資料庫可有效利用外鍵索引，而且如果你只需要前幾個 parent，第二條查詢就很細。`join` 策略只有一次往返，但會令行數倍增——一個有 100 篇 posts 的 user 在原始結果中會出現 100 次，所以你要在網路上傳輸重複的 parent 欄位，資料庫在 join 與排序上也要做更多工作。對於深層巢狀 include，join 更可能組合爆炸。

具體例子：取 50 個 user 各配 10 篇最新 posts。用 `query`，Prisma 先發一條查詢拿 50 個 user，再發一條帶 `WHERE userId IN (...)` 的查詢，並按資料庫用 window function 或 lateral join 對每個 user 套用 `LIMIT`。用 `join`，資料庫回傳 500 行，user 欄位每 10 行重複一次。若 user 表有一個大的 `bio` 文字欄，那就是網路上傳 500 份 bio 而非 50 份。

何時用 `join`？當 parent 行很細、關聯很小、你在 serverless 資料庫上（往返成本高），或 `query` 策略的額外往返主導了延遲。何時留在 `query`？當 parent 很寬、關聯很大，或你在分頁 parent 而只需要一頁 children。此設定是逐查詢的，所以你可以只在有需要的地方調校，而非全域一刀切。

一個注意事項：在大多數資料庫上，`relationLoadStrategy` 在 schema 的 `generator` 區塊中受 preview feature flag 管制，各 provider 支援程度不一——請查你所使用版本的官方文件。某些 driver adapter 或較舊引擎也不支援。把它當手術刀，而非預設值。

## Key Takeaway

`relationLoadStrategy` lets you choose between extra round trips with narrow queries and a single wide join, and the right answer depends on how wide your parent rows are and how large the relation is.

## Related Concepts
- Prisma's Relation Joins Preview
- The Cost of a Relation: What include Actually Asks the Database For

## Diagram
```mermaid
flowchart TD
    A[Prisma findMany with include] --> B{relationLoadStrategy}
    B --> C[query strategy]
    B --> D[join strategy]
    C --> E[One query for parents]
    E --> F[Second query with IN clause]
    F --> G[Narrow simple results]
    D --> H[LEFT JOIN one round trip]
    H --> I[Wide result with repeated parent rows]
```
