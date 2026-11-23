---
title: "2026-11-21 - Prisma - Learning Point 80"
tags:
  - learning
  - prisma
created: 2026-11-21
---

# Fuzzy Matching and Text Search: contains, mode and Where Prisma Hands Off to the Database

## English

The most common search feature an app needs is 'find rows whose name contains this substring, case-insensitively'. In Prisma that is `where: { name: { contains: 'ada', mode: 'insensitive' } }`. The `contains`, `startsWith` and `endsWith` operators all accept a `mode` of `'insensitive'`, and on PostgreSQL this compiles to `ILIKE` rather than `LIKE`. On MySQL the collation usually makes string comparison case-insensitive already, so `mode` is accepted but may be a no-op; on SQLite it depends on how the column was declared. Knowing which database you are on matters, because the same Prisma query can behave differently across providers.

The performance story is the part people miss. `contains` with a leading wildcard — the SQL `LIKE '%ada%'` — cannot use an ordinary B-tree index, so it degrades to a sequential scan as the table grows. `startsWith` compiles to `LIKE 'ada%'`, which can use an index in many databases, so it is dramatically cheaper. If your UI allows substring search, budget for it: either accept the scan on small tables, add a trigram index on PostgreSQL, or move to a dedicated search engine.

Prisma does not give you full-text search as a first-class query operator. PostgreSQL's `tsvector`/`tsquery`, MySQL's `MATCH ... AGAINST`, and SQLite's FTS5 virtual tables are all reachable only through raw SQL or a schema feature your provider supports. This is a deliberate boundary: full-text search semantics, stemming, ranking and language configuration differ so much between engines that a portable abstraction would either lie or be uselessly generic. The honest answer is that Prisma gets you to the door and the database opens it.

A related trap is accent and Unicode handling. Case-insensitivity is not the same as accent-insensitivity: `mode: 'insensitive'` will match 'Ada' against 'ada' but generally not 'Áda' against 'ada' unless the collation is set up for it. If your users type accented characters, you may need a normalised shadow column populated at write time, or a database-level collation, rather than expecting the ORM to solve it.

So the practical pattern is a ladder. Start with `startsWith` and `mode: 'insensitive'` for prefix search on indexed columns. Move to `contains` only when the table is small or you have added the right index. When you need ranking, stemming or multi-column relevance, reach for the database's native full-text capability through `$queryRaw` and keep the results typed with TypedSQL. Each rung trades portability for capability, and knowing where the rungs are is the skill.

## 中文

應用程式最常見的搜尋功能是「找出名稱包含此子字串的資料列，且不分大小寫」。在 Prisma 裡那就是 `where: { name: { contains: 'ada', mode: 'insensitive' } }`。`contains`、`startsWith` 和 `endsWith` 運算子都接受 `mode` 為 `'insensitive'`，而在 PostgreSQL 上這會編譯成 `ILIKE` 而非 `LIKE`。在 MySQL 上，定序（collation）通常已令字串比較不分大小寫，所以 `mode` 會被接受但可能是空操作；在 SQLite 上則取決於欄位如何宣告。知道你用的是哪個資料庫很重要，因為同一個 Prisma 查詢在不同供應者上可能行為不同。

效能的故事是人們常忽略的部分。帶前置萬用字元的 `contains`——即 SQL 的 `LIKE '%ada%'`——無法使用普通的 B-tree 索引，所以隨著表增長會退化成循序掃描。`startsWith` 編譯成 `LIKE 'ada%'`，在許多資料庫裡可以使用索引，所以便宜得多。如果你的介面允許子字串搜尋，就要為它編預算：要麼在小表上接受掃描，要麼在 PostgreSQL 上加 trigram 索引，要麼改用專門的搜尋引擎。

Prisma 不把全文搜尋當作一等查詢運算子提供。PostgreSQL 的 `tsvector`/`tsquery`、MySQL 的 `MATCH ... AGAINST`、SQLite 的 FTS5 虛擬表，全都只能透過原生 SQL 或你的供應者支援的 schema 功能觸及。這是一條刻意的界線：全文搜尋的語意、詞幹化、排序與語言設定在各引擎之間差異太大，可移植的抽象要麼說謊，要麼泛用得毫無用處。誠實的答案是：Prisma 把你帶到門口，資料庫替你開門。

一個相關的陷阱是重音與 Unicode 處理。不分大小寫不等於不分重音：`mode: 'insensitive'` 會把 'Ada' 對上 'ada'，但一般不會把 'Áda' 對上 'ada'，除非定序設定成支援。如果你的使用者會輸入帶重音的字元，你可能需要一個在寫入時填好的正規化影子欄位，或資料庫層級的定序，而不是期望 ORM 解決。

所以實務上的模式是一道階梯。先對有索引的欄位用 `startsWith` 加 `mode: 'insensitive'` 做前綴搜尋。只在表小或你已加上正確索引時才用 `contains`。當你需要排序、詞幹化或多欄位相關性時，透過 `$queryRaw` 動用資料庫的原生全文能力，並用 TypedSQL 保持結果有型別。每一級都以可移植性換取能力，而知道各級在哪裡，就是這門手藝。

## Key Takeaway

Prisma's contains/startsWith with mode: 'insensitive' covers simple matching, but index behaviour and full-text search are database concerns you must handle deliberately.

## Related Concepts
- Database collations
- Full-text search indexes

## Diagram
```mermaid
flowchart TD
    A[Prisma query with contains mode insensitive] --> B[Compiles to ILIKE on PostgreSQL]
    A --> C[May be no op on MySQL]
    A --> D[Depends on column on SQLite]
    B --> E[Leading wildcard forces sequential scan]
    B --> F[StartsWith can use index]
    A --> G[Full text search handed to database]
    G --> H[Raw SQL or provider feature]
```
