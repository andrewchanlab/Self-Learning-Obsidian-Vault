---
title: "2026-11-26 - Prisma - Learning Point 95"
tags:
  - learning
  - prisma
created: 2026-11-26
---

# The Cost of a Query You Cannot See: Reading Prisma Calls as Row Estimates

## English

Every Prisma Client call looks like a function call, and that is exactly the problem: the visual weight of `prisma.post.findMany({ where: { authorId: 1 } })` is the same whether it returns three rows or three hundred thousand. The database does not care how short the code is. Before you run a query, you can build a rough cost model by asking three questions: how many rows will the filter match, how many rows will the `select`/`include` pull back per match, and how many round trips will the query cause. Answering those in your head catches most performance disasters before they reach production.

Start with selectivity. A `where` on a primary key or a unique column matches at most one row — cheap. A `where` on an indexed column with high cardinality matches a small fraction — usually fine. A `where` on an unindexed column, or a `contains` filter with a leading wildcard, forces the database to scan every row in the table. Prisma will not warn you; the query is syntactically valid and returns correct results, just slowly. The fix is almost always an index, and the index lives in your schema via `@@index` or `@unique`. Reading a Prisma filter and asking "is this column indexed?" is the single highest-leverage habit you can build.

Next, fan-out. `include` on a one-to-many relation multiplies the result set: fetching 100 posts with their comments can return thousands of comment rows, all serialised into JavaScript objects and held in memory. Prisma has two relation load strategies — `query` (separate SQL statements, merged in the application layer, the default) and `join` (a LATERAL JOIN that fetches everything in one round trip, available via the `relationJoins` preview feature and selectable per query with `relationLoadStrategy`) — so the fan-out cost is real either way even though the code looks like one call. A `select` that picks only the fields you need is not just tidier — it is materially cheaper on the wire and in memory. The over-fetching trap is that `findMany()` with no `select` returns every column, including large text or JSON blobs you never read.

Finally, round trips and nesting. Deeply nested `include`s can turn one Prisma call into several SQL statements, and if you loop over results and call Prisma inside the loop, you have rebuilt the N+1 problem by hand. A useful sanity check: for any query in a hot path, write down the estimated number of rows returned and the estimated number of SQL statements issued. If either number is unbounded — for example, a `findMany` with no `take` on a table that grows forever — that is a design smell, not a tuning problem. Pagination is not optional on unbounded tables.

The practical discipline is to treat every Prisma call as a small cost estimate you owe yourself. You do not need exact numbers; order-of-magnitude intuition is enough. "This matches one row, returns five columns, one statement" is safe. "This matches an unknown number of rows, includes two relations, and runs inside a loop" is a red flag. The database will tell you the truth eventually via query logs and `EXPLAIN`, but by then the query is already in production. Building the estimate habit means you catch the obvious ones at review time, when the fix costs a line of code instead of an incident.

## 中文

每個 Prisma Client 呼叫睇落都只係一個函數呼叫，而呢個正正就係問題所在：`prisma.post.findMany({ where: { authorId: 1 } })` 呢行字嘅視覺重量，同佢回傳三行定三十萬行完全一樣。數據庫唔會因為你段碼短就收順啲。喺你行查詢之前，可以問三個問題去建個粗略成本模型：個 filter 會 match 幾多行、每個 match 嘅 `select`/`include` 會拉返幾多行、呢個查詢會造成幾多次 round trip。喺腦裡面答到呢三條，就已經捉到大部分未到生產就爆嘅效能災難。

先講選擇性（selectivity）。喺主鍵或者 unique 欄位上嘅 `where` 最多 match 一行——便宜。喺高基數（cardinality）嘅有索引欄位上嘅 `where` match 一小部分——通常冇問題。喺冇索引嘅欄位上嘅 `where`，或者帶前導萬用字元嘅 `contains` filter，就會逼數據庫掃成張表每一行。Prisma 唔會警告你；個查詢語法正確、結果正確，只係慢。解決方法幾乎永遠都係加索引，而索引喺 schema 度用 `@@index` 或 `@unique` 寫。睇住一個 Prisma filter 然後問「呢個欄位有冇索引？」，係你可以建立嘅最高槓桿習慣。

跟住講扇出（fan-out）。喺一對多 relation 上面 `include` 會令結果集倍增：攞 100 篇 post 連佢哋嘅留言，可以回傳幾千行留言，全部序列化成 JavaScript 物件擺喺記憶體。Prisma 有兩種 relation 載入策略——`query`（分開多條 SQL 查詢，然後喺應用層合併，係預設）同 `join`（用 LATERAL JOIN 一次過喺資料庫攞齊，經 `relationJoins` preview feature 啟用，亦可以逐個查詢用 `relationLoadStrategy` 揀）——所以無論用邊種，扇出嘅成本都係真實嘅，就算段碼睇落只係一個呼叫。一個只揀你需要嘅欄位嘅 `select` 唔止整齊啲——喺網絡同記憶體上都實實在在便宜啲。過度抓取（over-fetching）嘅陷阱就係：冇 `select` 嘅 `findMany()` 會回傳每一欄，包括你從來唔讀嘅大段文字或者 JSON blob。

最後講 round trip 同嵌套。好深嘅嵌套 `include` 可以將一個 Prisma 呼叫變成幾條 SQL 語句，而如果你 loop 住結果喺裡面再呼叫 Prisma，你就親手重建咗 N+1 問題。一個好用嘅 sanity check：對熱路徑上任何一條查詢，寫低估計回傳行數同估計發出嘅 SQL 語句數。如果任何一個數字係無上限——例如喺一張永遠增長嘅表上冇 `take` 嘅 `findMany`——咁呢個係設計問題，唔係調優問題。無上限嘅表上面，分頁唔係可選項。

實用嘅紀律係：當每一個 Prisma 呼叫都係你欠自己嘅一個小型成本估算。你唔需要準確數字；數量級直覺就夠。「呢個 match 一行、回傳五欄、一條語句」係安全嘅。「呢個 match 未知數量嘅行、include 兩個 relation、仲喺 loop 裡面行」就係紅旗。數據庫最終會透過 query log 同 `EXPLAIN` 話你知真相，但到嗰時個查詢已經喺生產行緊。建立估算習慣，代表你喺 code review 時就捉到明顯嗰啲，而嗰時嘅修復成本係一行碼，唔係一單事故。

## Key Takeaway

Before running any Prisma query, estimate its rows matched, rows returned per match, and statement count — unbounded numbers anywhere mean a design fix, not a tuning fix.

## Related Concepts
- Reading a Prisma Query as a Cost Estimate: Anticipating Rows Before You Run It
- Sorting, Pagination and Stable Ordering: Why `skip` and `take` Are Trickier Than They Look

## Diagram
```mermaid
flowchart TD
    A[Prisma Call] --> B[Selectivity Check]
    B --> C[Indexed or Unique]
    B --> D[Unindexed or Wildcard]
    C --> E[Few Rows Matched]
    D --> F[Full Table Scan]
    A --> G[Fan Out Check]
    G --> H[Select or Include Cost]
    H --> I[Rows Times Fields Times Round Trips]
```
