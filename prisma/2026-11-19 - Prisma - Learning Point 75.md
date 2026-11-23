---
title: "2026-11-19 - Prisma - Learning Point 75"
tags:
  - learning
  - prisma
created: 2026-11-19
---

# Prisma's `createMany` and `skipDuplicates`: Bulk Writes and What They Cannot Do

## English

Looping over `create` to insert a thousand rows is one of the most common performance mistakes in ORM code, because each call is a separate round trip to the database. Prisma's `createMany` exists to solve that: you pass an array of objects and the client sends a multi-row `INSERT` statement instead of one statement per row. The difference in latency is dramatic — a thousand round trips at one millisecond each is a second of pure network time, whereas a batched insert is a handful of round trips. It is not literally one statement regardless of row count: the client splits a large batch into multiple statements when it exceeds the connector's or the database's bound-parameter limits, so the win depends on staying under those limits. The rule is simple: if you are inserting more than a handful of rows and you do not need the created records back, reach for `createMany`.

The first catch is the return value. `createMany` returns a count of inserted rows, not the rows themselves. This is a deliberate design decision, because returning a thousand rows would defeat much of the point. If you need the generated IDs — for example to insert child rows referencing the new parents — `createMany` will not give them to you. You must either use `createManyAndReturn` (available on some connectors and versions) or fall back to individual creates, or generate IDs on the client side (such as UUIDs) before insert. Knowing which of these you need before you write the loop saves a rewrite later.

The second catch is `skipDuplicates`. This option tells the database to ignore rows that would violate a unique constraint, which sounds like an upsert but is not: `skipDuplicates` silently drops conflicting rows, whereas `upsert` updates them. It also depends on the database — PostgreSQL supports `ON CONFLICT DO NOTHING`, MySQL supports `INSERT IGNORE`, and SQLite has its own variant, but the exact semantics of which constraints trigger a skip can differ. More importantly, `skipDuplicates` is not available on every connector, and when it is not, Prisma will reject the option rather than silently ignoring it. Always check the connector support table rather than assuming it works because it compiles.

The third catch is that `createMany` bypasses some of what makes Prisma convenient. Nested writes — creating a user and their posts in one call — are a feature of `create`, not `createMany`. If your data has relations, you typically need to insert parents, collect the IDs, then insert children, ideally inside a `$transaction` so a failure does not leave half the data behind. This is not a limitation to work around but a reflection of how SQL works: a multi-row `INSERT` is one statement against one table, and relational integrity is enforced by the database, not by the ORM's convenience API.

A final practical note: `createMany` inside a `$transaction` is still a good idea for multi-table bulk loads, because the transaction groups the statements into one atomic unit. But be aware of transaction size limits — some databases impose a maximum number of statements or a time limit per transaction, and a very large bulk load may need to be chunked. Chunking into batches of, say, a few thousand rows, each in its own transaction, is a common pattern for imports. The general principle: `createMany` is a scalpel for bulk inserts, not a general-purpose replacement for `create`, and knowing its three edges — no return values, connector-dependent `skipDuplicates`, and no nested writes — is what separates a fast import from a debugging session.

## 中文

用迴圈逐個 `create` 插入一千列，是 ORM 程式碼中最常見的效能錯誤之一，因為每次呼叫都是一次獨立的資料庫往返。Prisma 的 `createMany` 正是為此而設：你傳入一個物件陣列，client 送出的是一條多列 `INSERT` 語句，而不是每列一條語句。延遲差異非常顯著 —— 一千次往返、每次一毫秒，就是整整一秒的純網路時間；而批次插入只是少數幾次往返。它並非嚴格意義上「無論列數多少都只是一條語句」：當批次超過 connector 或資料庫的綁定參數上限時，client 會把它拆成多條語句，所以收益取決於是否仍在限額之內。規則很簡單：如果你要插入超過寥寥數列，而且不需要取回建立的記錄，就用 `createMany`。

第一個陷阱是回傳值。`createMany` 回傳的是插入列數，而不是列本身。這是刻意的設計決定，因為回傳一千列會令這個功能失去大半意義。如果你需要產生的 ID —— 例如要插入參考這些新父列的子列 —— `createMany` 不會給你。你必須使用 `createManyAndReturn`（視 connector 與版本而定），或退回逐個 create，或在插入前於 client 端產生 ID（例如 UUID）。在寫迴圈之前先弄清楚你需要哪一種，可以省下日後重寫。

第二個陷阱是 `skipDuplicates`。這個選項告訴資料庫忽略會違反唯一約束的列，聽起來像 upsert 但並不是：`skipDuplicates` 會靜靜丟棄衝突的列，而 `upsert` 會更新它們。它也取決於資料庫 —— PostgreSQL 支援 `ON CONFLICT DO NOTHING`，MySQL 支援 `INSERT IGNORE`，SQLite 有自己的變體，但哪些約束會觸發跳過的確切語義可能不同。更重要的是，`skipDuplicates` 並非每個 connector 都支援，不支援時 Prisma 會拒絕該選項，而不是靜靜忽略。永遠查閱 connector 支援表，而不是因為它能編譯就假設它能運作。

第三個陷阱是 `createMany` 繞過了 Prisma 部分便利之處。巢狀寫入 —— 一次呼叫建立一個使用者及其文章 —— 是 `create` 的功能，不是 `createMany` 的。如果你的資料有關聯，通常需要先插入父列、收集 ID，再插入子列，最好放在 `$transaction` 內，這樣失敗時不會留下一半資料。這不是要繞過的缺陷，而是 SQL 運作方式的反映：多列 `INSERT` 是針對單一資料表的一條語句，而關聯完整性是由資料庫而非 ORM 的便利 API 來維持。

最後一個實用提醒：在多資料表的大量載入中，把 `createMany` 放進 `$transaction` 仍然是好主意，因為交易把語句群組為一個原子單位。但要留意交易大小限制 —— 有些資料庫對每個交易的語句數量或時間設上限，非常大的載入可能需要分塊。分成每批數千列、各自一個交易，是匯入的常見模式。一般原則是：`createMany` 是大量插入的手術刀，不是 `create` 的通用替代品；瞭解它的三個邊界 —— 不回傳值、`skipDuplicates` 視 connector 而定、不支援巢狀寫入 —— 就是快速匯入與漫長除錯之間的分界。

## Key Takeaway

`createMany` trades return values and nested writes for a single round trip — know its three edges before you replace your insert loop.

## Related Concepts
- Bulk inserts and round trips
- Prisma `upsert` vs `skipDuplicates`

## Diagram
```mermaid
flowchart TD
    A[Loop over create] --> B[Many round trips]
    A --> C[Slow latency]
    D[createMany array] --> E[Single multi row INSERT]
    E --> F[One round trip]
    E --> G[Returns count only]
    G --> H[No generated IDs back]
    E --> I[skipDuplicates drops conflicts]
```
