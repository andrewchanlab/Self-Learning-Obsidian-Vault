---
title: "2026-11-22 - Prisma - Learning Point 82"
tags:
  - learning
  - prisma
created: 2026-11-22
---

# Prisma's Nested Writes: One Call, Many Rows, One Transaction

## English

When you call `prisma.user.create({ data: { name: 'A', posts: { create: [{ title: 'x' }, { title: 'y' }] } } })`, Prisma does not just insert one row. It walks the nested tree, inserts the parent first to obtain its generated ID, then inserts each child with that foreign key filled in. This is called a nested write, and the crucial guarantee is that the whole tree executes inside a single database transaction — if any child insert fails a constraint, the parent and every sibling insert are rolled back. That atomicity is the reason nested writes exist: doing it by hand means remembering to open a transaction, order operations correctly, and handle partial failure, which is exactly the class of bug that leaves orphan rows behind.

The nesting vocabulary mirrors the relation types you declared in the schema. For a one-to-many relation you can pass `create`, `connect`, `connectOrCreate`, `createMany`, `update`, `updateMany`, `upsert`, `delete`, `deleteMany`, `disconnect`, and `set` on the nested side, and the same keys appear under `update` calls too. `connect` is how you attach an existing row by its unique identifier (`{ id: 42 }` or `{ email: '...' }`), while `connectOrCreate` does a find-then-insert keyed on a unique field. `set` and `disconnect` are the tools for many-to-many relations, where you are literally replacing the contents of the join table for that parent.

The mental model that pays off: a nested write is a small declarative program describing the desired end state of a subgraph, and Prisma compiles it into an ordered sequence of SQL statements inside `BEGIN ... COMMIT`. The order is not arbitrary — parents before children for creates, children before parents for deletes when referential actions demand it — and Prisma relies on your `@relation` metadata and referential actions to figure that order out. If you declared `onDelete: Cascade`, a nested `delete` on the parent removes descendants; if you declared `Restrict`, the same call will fail because the database refuses.

There are real limits worth knowing. Nested writes are transactional but not magic: they execute statement by statement, so a deeply nested tree over thousands of children is slow and may hit transaction timeouts (Prisma's interactive transaction default is a few seconds). Bulk work is better expressed with `createMany` on the child side, or a plain `$transaction([...])` batch of independent calls. Also, nesting is a client-side convenience — the SQL that reaches the database is ordinary INSERT/UPDATE/DELETE, so anything you cannot express as a sequence of those (triggers, stored procedures, `INSERT ... SELECT`) is outside the nested-write vocabulary.

A practical habit: when a nested write fails, read the error's `meta` field before assuming the schema is wrong. Prisma reports which constraint or field caused it, and because the whole thing was one transaction, you can safely retry the entire call — there is no half-written state to clean up. That idempotent-on-failure property is the real reason to reach for nested writes instead of hand-rolled multi-step code.

## 中文

當你呼叫 `prisma.user.create({ data: { name: 'A', posts: { create: [{ title: 'x' }, { title: 'y' }] } } })` 時，Prisma 並不是只插入一列資料。它會走訪整棵嵌套的樹：先插入父資料以取得資料庫產生的主鍵，然後帶著這個外鍵逐個插入子資料。這叫做嵌套寫入（nested write），而最關鍵的保證是整棵樹在同一個資料庫交易（transaction）內執行 —— 只要任何一個子插入違反約束，父資料和所有兄弟插入都會一併回滾。這種原子性正是嵌套寫入存在的理由：如果自己手寫，就要記得開交易、正確排序操作、處理部分失敗，而這正是會留下孤兒資料列的那類 bug。

嵌套的詞彙與你在 schema 中宣告的關聯類型一一對應。對於一對多關聯，你可以在嵌套那一側傳入 `create`、`connect`、`connectOrCreate`、`createMany`、`update`、`updateMany`、`upsert`、`delete`、`deleteMany`、`disconnect` 和 `set`，而同一批鍵在 `update` 呼叫下也一樣適用。`connect` 是用唯一識別碼（例如 `{ id: 42 }` 或 `{ email: '...' }`）把既有資料列接上來；`connectOrCreate` 則是先查再插，以唯一欄位為鍵。`set` 和 `disconnect` 是多對多關聯的工具，你實際上是在替該父資料「替換」中介表（join table）的內容。

真正有用的心智模型是：嵌套寫入是一段小型宣告式程式，描述某個子圖（subgraph）最終應該長成什麼樣，而 Prisma 會把它編譯成在 `BEGIN ... COMMIT` 內依序執行的 SQL 語句。順序不是隨意的 —— 建立時父先於子，刪除時在參照動作（referential action）要求下子先於父 —— 而 Prisma 是根據你的 `@relation` 中介資料和參照動作來決定這個順序。如果你宣告了 `onDelete: Cascade`，對父資料的嵌套 `delete` 會一併移除子孫；如果你宣告 `Restrict`，同一個呼叫會失敗，因為資料庫拒絕執行。

有幾個實際限制值得知道。嵌套寫入具交易性但不是魔法：它逐句執行，所以幾千個子資料的深層嵌套會很慢，也可能撞上交易逾時（Prisma 互動式交易的預設值只有數秒）。大量工作更適合用子側的 `createMany`，或一批獨立的 `$transaction([...])` 呼叫來表達。另外，嵌套是客戶端（client）的便利功能 —— 送到資料庫的 SQL 就是普通的 INSERT/UPDATE/DELETE，所以任何無法用這幾種語句序列表達的東西（觸發器、預存程序、`INSERT ... SELECT`）都超出了嵌套寫入的詞彙範圍。

一個實用習慣：當嵌套寫入失敗時，先讀錯誤的 `meta` 欄位，不要立刻假設 schema 寫錯了。Prisma 會告訴你是哪個約束或欄位造成失敗，而且因為整件事就是一個交易，你可以安全地重試整個呼叫 —— 沒有半寫入的狀態需要清理。這種「失敗即可重試」的性質，才是選擇嵌套寫入而非手寫多步流程的真正理由。

## Key Takeaway

Nested writes let you describe a whole parent-and-children subgraph in one call, and Prisma compiles it into an ordered, single-transaction sequence of SQL statements so partial failure is impossible.

## Related Concepts
- Transactions and isolation levels
- Referential actions and cascade deletes

## Diagram
```mermaid
flowchart TD
    A[Nested Write Call] --> B[Walk Nested Tree]
    B --> C[Insert Parent Get ID]
    C --> D[Insert Each Child With FK]
    D --> E{Any Child Fails}
    E -->|Yes| F[Rollback Whole Tree]
    E -->|No| G[Commit Transaction]
    B --> H[Order Parents Before Children]
```
