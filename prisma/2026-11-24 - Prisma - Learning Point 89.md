---
title: "2026-11-24 - Prisma - Learning Point 89"
tags:
  - learning
  - prisma
created: 2026-11-24
---

# Prisma's Relation Filters: Filtering Parents by the Shape of Their Children

## English

Most filtering in Prisma happens on a single table's columns, but the `where` clause also understands relations. You can ask for posts where `comments: { some: { ... } }` (at least one matching child), `every: { ... }` (all children match, and vacuously true for empty sets), or `none: { ... }` (no child matches). These three operators compile to `EXISTS`, `NOT EXISTS` and a correlated subquery with `NOT` — the exact SQL shapes you would write by hand. The subtlety is that `every` and `none` are not opposites: `every` on an empty relation is true, while `none` on an empty relation is also true. Both are vacuously satisfied, which trips up developers who expect a partition.

A worked example: `prisma.post.findMany({ where: { comments: { some: { authorId: 7 } } } })` returns posts that have at least one comment by user 7. `prisma.post.findMany({ where: { comments: { none: { authorId: 7 } } } })` returns posts with zero comments by user 7 — including posts with no comments at all. If you wanted 'posts with comments, but none by user 7', you need `AND: [{ comments: { some: {} } }, { comments: { none: { authorId: 7 } } }]`. The empty-object `some: {}` is the idiom for 'has at least one related row', and it compiles to a plain `EXISTS` with no further predicate — useful for finding orphans or excluding them.

Relation filters compose with scalar filters and with each other. You can nest them: `comments: { some: { author: { profile: { verified: true } } } }` asks for posts with at least one comment whose author has a verified profile. Each level compiles to another `EXISTS` subquery, and the database planner is usually smart enough to decorrelate them, but deeply nested relation filters can produce SQL that looks intimidating in `EXPLAIN` output. The rule of thumb: one or two levels is fine, three or more is a signal to consider a denormalised column or a view.

There is a performance trap worth knowing. `some` and `none` are usually cheap because the database can stop at the first match. `every` is often more expensive because it must prove a universal claim — it typically compiles to `NOT EXISTS (... WHERE NOT (...))`, which is harder to index. On large tables, an `every` filter can degrade to a sequential scan. If you find yourself filtering on `every` frequently, consider whether an aggregate or a materialised column would express the same intent more efficiently.

The mental model is that `where` is a small logical language over your data graph, not just a column filter. `some`, `every` and `none` are the quantifiers — 'exists', 'for all', 'does not exist' — and they map one-to-one onto SQL's `EXISTS` and `NOT EXISTS`. Once you internalise that mapping, you can predict the SQL Prisma will emit and reason about index usage before you run the query. It also means relation filters are not a Prisma invention; they are a typed surface over standard SQL quantifiers, which is why they compose cleanly with everything else in the `where` clause.

## 中文

Prisma 入面大部分過濾都係喺單一表嘅欄位上面發生，但 `where` 子句其實都識得處理關聯。你可以搵 `comments: { some: { ... } }` 嘅 post（至少有一個符合嘅子資料列）、`every: { ... }`（所有子資料列都符合，而空集合會空洞地為真），或者 `none: { ... }`（冇任何子資料列符合）。呢三個運運算元會編譯成 `EXISTS`、`NOT EXISTS`，同埋一個帶 `NOT` 嘅相關子查詢——正正就係你手寫會寫嘅 SQL 形狀。微妙之處在於 `every` 同 `none` 唔係對立嘅：空關聯上面嘅 `every` 係真，空關聯上面嘅 `none` 都係真。兩者都係空洞地滿足，呢點會考起啲以為佢哋係一個劃分嘅開發者。

一個例項：`prisma.post.findMany({ where: { comments: { some: { authorId: 7 } } } })` 會返回至少有一條由使用者 7 寫嘅 comment 嘅 post。`prisma.post.findMany({ where: { comments: { none: { authorId: 7 } } } })` 會返回冇任何由使用者 7 寫嘅 comment 嘅 post——包括完全冇 comment 嘅 post。如果你想搵「有 comment，但冇使用者 7 嘅 comment」嘅 post，就要寫 `AND: [{ comments: { some: {} } }, { comments: { none: { authorId: 7 } } }]`。空物件 `some: {}` 係「至少有一條相關資料列」嘅慣用寫法，佢會編譯成一個冇額外謂詞嘅普通 `EXISTS`——用嚟搵孤兒或者排除孤兒都好有用。

關聯過濾器可以同純量過濾器以及其他關聯過濾器組合。你可以巢狀咁用：`comments: { some: { author: { profile: { verified: true } } } }` 意思係搵啲 post，佢哋至少有一條 comment，而嗰條 comment 嘅作者有個已驗證嘅 profile。每一層都會編譯成另一個 `EXISTS` 子查詢，資料庫 planner 通常都夠聰明去 decorrelate 佢哋，但巢狀得太深嘅關聯過濾器會產生啲喺 `EXPLAIN` 輸出度睇落好嚇人嘅 SQL。經驗法則：一兩層冇問題，三層或以上就係一個訊號，話你應該考慮用一個反正規化嘅欄位或者一個 view。

有個值得知嘅效能陷阱。`some` 同 `none` 通常都便宜，因為資料庫一搵到第一個符合就可以停。`every` 就通常貴啲，因為佢要證明一個全稱命題——佢通常會編譯成 `NOT EXISTS (... WHERE NOT (...))`，呢種形狀比較難用索引。喺大表上面，一個 `every` 過濾器可以退化做順序掃描。如果你發現自己頻繁咁用 `every` 去過濾，就要諗嚇一個聚合或者一個物化欄位會唔會更有效率咁表達同一個意圖。

心智模型係：`where` 係一個喺你資料圖上面嘅小型邏輯語言，唔單止係欄位過濾器。`some`、`every` 同 `none` 就係量詞——「存在」、「對所有」、「不存在」——佢哋一對一咁對應 SQL 嘅 `EXISTS` 同 `NOT EXISTS`。一旦你內化咗呢個對應，你就可以喺執行查詢之前預測 Prisma 會發出咩 SQL，同埋推斷索引使用情況。呢個亦都意味住關聯過濾器唔係 Prisma 嘅發明；佢哋係標準 SQL 量詞上面嘅一層有型別嘅表面，所以佢哋先可以同 `where` 子句入面其他嘢乾淨咁組合。

## Key Takeaway

some, every and none are typed quantifiers over relations that compile to EXISTS and NOT EXISTS, and remembering that every and none are both vacuously true on empty relations prevents a whole class of filtering bugs.

## Related Concepts
- Three-valued logic in SQL
- Correlated subqueries

## Diagram
```mermaid
flowchart TD
    A[Prisma where clause] --> B[Relation filter on comments]
    B --> C[some]
    B --> D[every]
    B --> E[none]
    C --> F[EXISTS at least one child matches]
    D --> G[NOT EXISTS any child fails]
    E --> H[NOT EXISTS any child matches]
    G --> I[Empty relation is true]
    H --> I
    I --> J[every and none both vacuously true]
```
