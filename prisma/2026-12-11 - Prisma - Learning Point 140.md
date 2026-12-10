---
title: "2026-12-11 - Prisma - Learning Point 140"
tags:
  - learning
  - prisma
created: 2026-12-11
---

# Reading a Prisma Schema as a Normalisation Audit

## English

A Prisma schema is usually read as a description of tables. Read it instead as a description of dependencies, and it becomes a normalisation audit. Every scalar field that repeats across rows of a relation is a candidate for extraction; every array-like relation that stores what should be a join table is a candidate for restructuring; every optional field that is only null for historical reasons is a candidate for a backfill. Prisma's syntax makes these patterns visible in a way that a sprawling SQL file often does not.

Consider a `Post` model with `authorName`, `authorEmail` and `authorId` fields, where `authorId` is the relation to `User`. The schema compiles and the queries work, but `authorName` and `authorEmail` are denormalised copies of `User.name` and `User.email`. Prisma will not warn you — it just generates fields. The schema is technically valid; the data model is not normalised. This is the kind of thing a schema review should catch, and the reason schema review is worth doing at all.

Another pattern: a `Tag` model with a `postIds String[]` field on PostgreSQL. It works, but it is an array of foreign keys the database cannot enforce, cannot index efficiently for joins, and cannot cascade on delete. The normalised version is an explicit join table (`PostTag` with `postId` and `tagId` and a composite primary key), which Prisma supports directly and which lets referential actions do their job. Reading the schema and asking "what would I have to do to delete a tag?" often reveals the problem.

A third pattern: nullable fields that are never actually null in production. If `User.deletedAt` is `DateTime?` but every row has a value, the schema is lying about the shape of your data. The fix is either to backfill and make it required, or to add a partial index and accept the null, or to move soft-deleted rows to a separate table. Prisma cannot tell you which; you have to read the schema, look at the data, and decide.

Finally, watch for relations that exist only because someone needed a back-reference and never got used. An unused `@relation` is not free: it changes the generated client's type surface, adds a join option, and invites future code to depend on it. Deleting it is a schema change, which means a migration, which means a review — exactly the friction you want when removing a dependency. Reading schemas this way turns every migration into a small design conversation.

## 中文

Prisma schema 通常被當作資料表的描述來讀。改為把它讀成依賴關係的描述，它就成了正規化稽核。每個在關聯各列之間重複的純量欄位，都是抽出的候選；每個儲存了本應是 join table 的陣列式關聯，都是重構的候選；每個只因歷史原因才可為 null 的欄位，都是回填的候選。Prisma 的語法讓這些模式比散亂的 SQL 檔更易看見。

考慮一個 `Post` model，有 `authorName`、`authorEmail` 和 `authorId` 欄位，其中 `authorId` 是連到 `User` 的關聯。Schema 能編譯、查詢能跑，但 `authorName` 和 `authorEmail` 是 `User.name` 與 `User.email` 的反正規化副本。Prisma 不會警告你——它只會生成欄位。Schema 技術上有效；資料模型並未正規化。這正是 schema 審查應捕捉的東西，也是 schema 審查值得做的原因。

另一個模式：PostgreSQL 上一個 `Tag` model 帶 `postIds String[]` 欄位。它能用，但那是資料庫無法強制、無法有效索引作 join、也無法在刪除時串接的外鍵陣列。正規化版本是一個顯式 join table（`PostTag` 帶 `postId`、`tagId` 及複合主鍵），Prisma 直接支援，並讓 referential action 發揮作用。讀 schema 時問「我要刪一個 tag 得做什麼？」往往就揭露了問題。

第三個模式：生產環境中從不真正為 null 的可空欄位。若 `User.deletedAt` 是 `DateTime?` 但每行都有值，schema 就在對你資料的形狀說謊。修法是要麼回填並改為必填，要麼加 partial index 並接受 null，要麼把軟刪除的行搬到另一張表。Prisma 無法告訴你選哪個；你得讀 schema、看資料、再決定。

最後，留意那些只因某人需要反向引用而存在、從未用過的關聯。未使用的 `@relation` 不是免費的：它改變生成 client 的型別表面、多一個 join 選項、並引誘未來的程式碼依賴它。刪除它是 schema 變更，即一次遷移、一次審查——正是你移除依賴時想要的摩擦力。這樣讀 schema，會把每次遷移都變成一次小型設計對話。

## Key Takeaway

Reading a Prisma schema as a dependency map rather than a table list surfaces denormalisation, unenforceable arrays and lying nullability before they become production bugs.

## Related Concepts
- The Schema as a Contract With Your Team: Reviewing Prisma Changes
- Prisma's Many-to-Many Models: Implicit vs Explicit Join Tables

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema] --> B[Read As Dependencies]
    B --> C[Repeated Scalars]
    B --> D[Array Of Foreign Keys]
    B --> E[Nullable Fields Never Null]
    C --> F[Extract To Relation]
    D --> G[Add Join Table]
    E --> H[Backfill And Make Required]
```
