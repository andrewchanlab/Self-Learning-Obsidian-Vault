---
title: "2026-11-24 - Prisma - Learning Point 90"
tags:
  - learning
  - prisma
created: 2026-11-24
---

# Prisma and Database-Generated Values: Reading Back What the Database Wrote

## English

Prisma's `@default` attribute looks like it sets a value, but the database is often the one that decides. `@default(autoincrement())` maps to a sequence or identity column, `@default(now())` maps to `CURRENT_TIMESTAMP` or equivalent, and `@default(uuid())` maps to a client-side or database-side UUID generator depending on the connector and the `dbgenerated()` variant. The important consequence: when you call `prisma.user.create({ data: { email: 'a@b.c' } })`, the returned object contains the `id` and `createdAt` that the database just produced — Prisma reads them back. On PostgreSQL this is typically done with `RETURNING`, which is why the insert and the read-back are atomic and cheap.

This has a subtle implication for bulk operations. `createMany` returns a count, not the created rows, precisely because reading back generated values for thousands of rows is not free and not portable across databases. If you need the generated IDs from a bulk insert, you have to either loop over individual `create` calls (slow, but returns each row) or insert with client-supplied IDs (fast, but you own uniqueness). The same logic explains why `updateMany` and `deleteMany` return counts rather than rows — the database can tell you how many matched without materialising them.

A related trap is trusting the returned object as a snapshot. If a database trigger modifies a column after insert — say, a `updated_at` trigger or a computed column — Prisma's `RETURNING` clause may or may not reflect the trigger's effect depending on when the trigger fires relative to the returning clause. PostgreSQL's `RETURNING` sees the row after `BEFORE` triggers but before `AFTER` triggers, so a value set in an `AFTER` trigger will not appear in the returned object. The row in the database is correct; your in-memory copy is stale. If you depend on trigger-written columns, re-read the row after the write, or move the logic into the application layer where Prisma can see it.

Another place this matters is `@default(dbgenerated("..."))`, which tells Prisma 'the database will fill this in, I cannot predict it'. Prisma will not include the column in the `INSERT` at all, and it will attempt to read it back — but only if the connector supports returning generated values for that column type. For exotic defaults (a function call, a `GENERATED ALWAYS AS` expression, a `DEFAULT` referencing another column), you may find the returned object missing the field entirely, and you need a follow-up `findUnique` to see the real value. This is not a bug; it is the boundary between what Prisma knows and what only the database knows.

The mental model is that Prisma is a client with a partial view of the database's behaviour. It knows the schema you declared, but it does not know about triggers, stored procedures, or defaults that reference other rows. Anywhere the database can change data behind Prisma's back, Prisma's returned object is a best-effort snapshot, not a guarantee. The practical rule: for columns whose values come from the database, either trust `RETURNING` (simple defaults, `now()`, `autoincrement`) or re-read after the write (triggers, `dbgenerated` with side effects). Knowing which category a column falls into is part of understanding your schema, not an advanced trick.

## 中文

Prisma 嘅 `@default` 屬性睇落好似係佢設定一個值，但好多時真正決定嘅係資料庫。`@default(autoincrement())` 對應一個 sequence 或者 identity 欄位，`@default(now())` 對應 `CURRENT_TIMESTAMP` 或者同等嘅嘢，而 `@default(uuid())` 就視乎 connector 同 `dbgenerated()` 變體，對應客戶端或者資料庫端嘅 UUID 產生器。重要嘅後果係：當你呼叫 `prisma.user.create({ data: { email: 'a@b.c' } })`，返回嘅物件會包含資料庫啱啱產生嘅 `id` 同 `createdAt`——Prisma 會讀返佢哋。喺 PostgreSQL 上面，呢個通常係用 `RETURNING` 做嘅，所以插入同讀返係原子同便宜嘅。

呢點對批量操作有個微妙嘅含意。`createMany` 返回一個數量，唔係返回建立咗嘅資料列，正正因為為幾千行讀返產生嘅值唔係免費，而且唔係每個資料庫都支援。如果你需要批量插入嘅產生 ID，你要麼逐個 `create` 呼叫去 loop（慢，但會返回每一行），要麼用客戶端提供嘅 ID 去插入（快，但唯一性由你負責）。同樣嘅邏輯解釋咗點解 `updateMany` 同 `deleteMany` 返回數量而唔係資料列——資料庫可以話你知有幾多行符合，而唔使將佢哋實體化。

一個相關嘅陷阱係將返回嘅物件當成快照咁信。如果一個資料庫 trigger 喺插入之後修改咗一個欄位——例如一個 `updated_at` trigger 或者一個計算欄位——Prisma 嘅 `RETURNING` 子句會唔會反映 trigger 嘅效果，就要睇 trigger 相對於 returning 子句幾時觸發。PostgreSQL 嘅 `RETURNING` 會喺 `BEFORE` trigger 之後、`AFTER` trigger 之前睇到嗰行，所以喺 `AFTER` trigger 入面設定嘅值唔會出現喺返回嘅物件度。資料庫入面嗰行係啱嘅；你記憶體入面嗰份副本係過時嘅。如果你依賴 trigger 寫入嘅欄位，就要喺寫入之後再讀一次嗰行，或者將邏輯搬去應用程式層，等 Prisma 睇得到。

另一個相關嘅地方係 `@default(dbgenerated("..."))`，佢話畀 Prisma 知「資料庫會填呢個，我預測唔到」。Prisma 完全唔會將呢個欄位放入 `INSERT`，而佢會嘗試讀返——但只限於 connector 支援為嗰種欄位類型返回產生值嘅情況。對於奇特嘅預設值（一個函數呼叫、一個 `GENERATED ALWAYS AS` 表達式、一個引用另一欄嘅 `DEFAULT`），你可能會發現返回嘅物件完全冇咗嗰個欄位，而你需要一個後續嘅 `findUnique` 去睇真正嘅值。呢個唔係 bug；呢個係 Prisma 所知同只有資料庫所知之間嘅邊界。

心智模型係：Prisma 係一個對資料庫行為只有部分視野嘅客戶端。佢知道你宣告嘅 schema，但佢唔知 trigger、stored procedure，或者引用其他行嘅預設值。任何資料庫可以喺 Prisma 背後改資料嘅地方，Prisma 返回嘅物件都係盡力而為嘅快照，唔係保證。實用規則：對於值嚟自資料庫嘅欄位，要麼信 `RETURNING`（簡單預設值、`now()`、`autoincrement`），要麼喺寫入之後再讀（trigger、有副作用嘅 `dbgenerated`）。知道一個欄位屬於邊一類，係理解你 schema 嘅一部分，唔係咩高級技巧。

## Key Takeaway

Prisma returns database-generated values by reading them back with RETURNING, but that snapshot is only as fresh as the moment RETURNING fires, so trigger-written columns and complex dbgenerated defaults need an explicit re-read.

## Related Concepts
- Database triggers
- RETURNING clause

## Diagram
```mermaid
flowchart TD
    A[prisma create call] --> B[INSERT statement]
    B --> C[Database applies defaults]
    C --> D[Sequence or identity id]
    C --> E[Current timestamp]
    C --> F[UUID generator]
    D --> G[RETURNING reads row back]
    E --> G
    F --> G
    G --> H[Prisma returns object with generated values]
```
