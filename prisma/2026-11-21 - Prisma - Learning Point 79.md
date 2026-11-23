---
title: "2026-11-21 - Prisma - Learning Point 79"
tags:
  - learning
  - prisma
created: 2026-11-21
---

# Counting and Aggregating in Prisma: aggregate, groupBy and the Limits of What the Client Will Do

## English

Prisma Client exposes three sibling methods for summarising data: `count`, `aggregate` and `groupBy`. `count` is the simplest — `prisma.user.count({ where: { active: true } })` compiles to a `SELECT COUNT(*)` with the filter pushed down, and it also accepts a nested `select` so you can count relations in one round trip rather than loading rows and counting them in JavaScript. `aggregate` returns the scalar summaries the database knows how to compute: `_count`, `_sum`, `_avg`, `_min` and `_max`, each applied to numeric or comparable fields you name explicitly. The point of all three is that the arithmetic happens in the database, not in your process — the rows never cross the wire.

`groupBy` is the interesting one, and it has a rule that trips people up. Every field you group by has to appear in the `by` array, and the `orderBy` clause is constrained: you may order by a field that is present in `by`, and you may order by an aggregate such as `orderBy: { _count: { city: 'desc' } }` — but you cannot order by some unrelated column that is not part of the grouping. Prisma validates this at the type level so that the generated SQL is always well-formed. A typical call groups orders by `customerId`, sums `total`, and orders by that sum descending to find your biggest spenders. The result is an array of plain objects shaped exactly like your selection, so downstream code stays typed.

What Prisma deliberately does not do is give you window functions, `HAVING` clauses on arbitrary expressions, or `DISTINCT ON`. Those are expressible in SQL but not in the portable query API, because each database spells them differently. When you need them, the escape hatch is `$queryRaw` or TypedSQL, which keeps the type safety while letting you write the SQL yourself. Recognising this boundary early saves hours of hunting for a Prisma method that does not exist.

A practical caution: aggregates run against the current transaction or connection, so a `count` followed by a `findMany` with the same filter is two snapshots and may disagree under concurrent writes. If the number and the rows must match, wrap them in `$transaction`. Also remember that `_avg` and `_sum` on a `Decimal` field return `Prisma.Decimal` objects, not JavaScript numbers — treating them as floats silently loses precision on money.

Finally, aggregation is where the ORM's convenience meets the database's cost model. A `groupBy` over an unindexed column on a large table will scan; Prisma will happily send it and your query will be slow. The mental model to keep is that Prisma shapes the query, but the planner and the indexes decide the speed — always check the plan for anything that aggregates at scale.

## 中文

Prisma Client 提供三個姊妹方法來彙總資料：`count`、`aggregate` 和 `groupBy`。`count` 最簡單——`prisma.user.count({ where: { active: true } })` 會編譯成帶有下推篩選條件的 `SELECT COUNT(*)`，它亦接受巢狀的 `select`，讓你可以一次往返就數出關聯的數量，而不必先把資料列載入再在 JavaScript 裡數。`aggregate` 回傳資料庫懂得計算的純量摘要：`_count`、`_sum`、`_avg`、`_min` 和 `_max`，每一個都套用在你明確指名的數值或可比較欄位上。這三者的重點是：算術在資料庫裡發生，不在你的程序裡——資料列根本不會橫越網路。

`groupBy` 是最有趣的一個，而它有一條容易令人絆倒的規則。每一個用來分組的欄位都必須出現在 `by` 陣列裡，而 `orderBy` 子句亦有約束：你可以按 `by` 裡出現的欄位排序，也可以按聚合排序（例如 `orderBy: { _count: { city: 'desc' } }`），但不能按與分組無關的其他欄位排序——Prisma 在型別層面驗證這一點，確保產生的 SQL 永遠格式正確。一個典型呼叫會按 `customerId` 分組訂單、加總 `total`，再按該總和降序排列，找出消費最多的客戶。結果是一個純物件的陣列，形狀與你的選擇完全一致，所以下游程式碼保持有型別。

Prisma 刻意不做的是：視窗函式、套用在任意運算式上的 `HAVING` 子句，以及 `DISTINCT ON`。這些在 SQL 裡表達得到，但在可移植的查詢 API 裡不行，因為每個資料庫的寫法都不同。當你需要它們時，逃生門是 `$queryRaw` 或 TypedSQL，在讓你自己寫 SQL 的同時保住型別安全。及早認清這條界線，可以省下幾小時去尋找一個根本不存在的 Prisma 方法。

一個實務上的告誡：聚合是在當前交易或連線上執行的，所以一個 `count` 接著一個用相同篩選條件的 `findMany` 是兩個快照，在並發寫入下可能互相矛盾。如果數字與資料列必須一致，就用 `$transaction` 把它們包起來。另外要記住，對 `Decimal` 欄位做 `_avg` 和 `_sum` 會回傳 `Prisma.Decimal` 物件，而不是 JavaScript 數字——把它們當浮點數處理會悄悄地在金錢上損失精度。

最後，聚合正是 ORM 的便利遇上資料庫成本模型的地方。在一張大表上對沒有索引的欄位做 `groupBy` 會全表掃描；Prisma 會照樣送出，而你的查詢會很慢。要記住的心智模型是：Prisma 塑造查詢，但規劃器和索引決定速度——對任何大規模聚合，都要檢查執行計畫。

## Key Takeaway

Prisma's count, aggregate and groupBy push the arithmetic into the database, but window functions and HAVING are outside the portable API and belong in raw or TypedSQL queries.

## Related Concepts
- SQL aggregate functions
- Query execution plans

## Diagram
```mermaid
flowchart TD
    A[Prisma Client] --> B[count]
    A --> C[aggregate]
    A --> D[groupBy]
    B --> E[Database COUNT]
    C --> F[Database SUM AVG MIN MAX]
    D --> G[Grouped Rows and Aggregates]
    E --> H[No Rows Cross Wire]
    F --> H
    G --> H
    H --> I[Raw SQL Escape Hatch]
```
