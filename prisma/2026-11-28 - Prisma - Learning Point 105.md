---
title: "2026-11-28 - Prisma - Learning Point 105"
tags:
  - learning
  - prisma
created: 2026-11-28
---

# Reading a Prisma Schema as a Review Document: What to Look For Before Merging

## English

A Prisma schema change is a database change wearing a friendly syntax, and the review habits that work for application code do not transfer automatically. A one-line diff — adding `@unique` to a column, changing a relation from optional to required, adding `onDelete: Cascade` — can be a safe no-op on an empty dev database and a multi-hour outage on a table with fifty million rows. The skill worth building is reading a schema diff the way a DBA reads a migration: ask what it does to existing data, what locks it takes, and what it cannot undo.

Start with nullability and uniqueness, because those are the changes that fail on populated tables. Making a field required (`String` instead of `String?`) on a table that already has nulls will fail the migration, and Prisma will not guess a backfill for you. Adding `@unique` requires a unique index build, which on large tables can take a long time and, depending on the database, may block writes; on PostgreSQL you may want a concurrent index build outside the normal migration path. Adding a default (`@default(now())`) to an existing column is usually cheap, but backfilling a non-null default to every existing row is a write of the whole table on some engines. These are the changes that deserve a comment in the PR explaining the plan.

Next, look at relations and referential actions. A new relation adds a foreign key constraint, which means the database validates every existing row and takes a lock while doing so. Changing `onDelete` behaviour is a semantic change that the ORM surfaces but the database enforces — `Cascade` means deleting a parent silently deletes children, which is either exactly right or a data-loss incident depending on the model. Renaming a field is the sneakiest: if you rename the Prisma field but keep the column via `@map`, the database is untouched and the change is safe; if you rename the column too, you have a migration that rewrites the table on some engines and breaks any code or report that reads the column directly. Reviewers should ask explicitly: is the column name changing, or only the Prisma name?

Then consider the deploy sequence. Prisma Migrate generates SQL from the diff, and that SQL runs at deploy time against the production database. A migration that adds a required column with no default cannot succeed on a non-empty table in one step; the safe pattern is expand-contract — add the column as nullable, backfill in a separate step, then make it required in a later migration once the application writes it. The schema diff itself will not tell you this; it will show a clean one-liner. The reviewer's job is to notice that the one-liner implies a three-step rollout.

Finally, check what the schema does not say. Prisma models express columns, types, defaults and relations, but not check constraints, partial indexes, triggers or exclusion constraints. A PR that adds a status field as a `String` with a comment "must be one of PENDING, PAID, CANCELLED" is expressing an invariant the database will not enforce; either use an enum (which Prisma maps to a database enum where supported) or accept that the guarantee lives only in application code. Reviewing a schema change well means asking both "what will this do to the data" and "what does this appear to guarantee that it actually does not".

## 中文

Prisma schema 的變更，是一個穿著友善語法的資料庫變更，而適用於應用程式碼的審查習慣不會自動轉移過來。一行 diff——在某個欄位加上 `@unique`、把一個關聯從可選改成必填、加上 `onDelete: Cascade`——在空白的開發資料庫上可能是安全無害，但在五千萬列的資料表上可能是好幾小時的停機。值得培養的技能，是像 DBA 讀 migration 那樣讀 schema diff：問它對既有資料做了什麼、它拿了什麼鎖、以及它無法復原什麼。

先看可空性與唯一性，因為這些是在有資料的資料表上會失敗的變更。在已經有 null 的資料表上把欄位改成必填（`String` 而非 `String?`）會讓 migration 失敗，而 Prisma 不會幫你猜一個 backfill。加上 `@unique` 需要建立唯一索引，在大表上可能耗時很久，而且視資料庫而定可能阻擋寫入；在 PostgreSQL 上你可能會想在正常 migration 路徑之外用 concurrent index build。在既有欄位上加預設值（`@default(now())`）通常很便宜，但把一個非 null 的預設值 backfill 到每一列既有資料，在某些引擎上是整張表的寫入。這些就是值得在 PR 裡加註解說明計畫的變更。

接著看關聯與 referential action。一個新關聯會加上外鍵約束，意味著資料庫要驗證每一列既有資料，並在過程中拿鎖。改變 `onDelete` 行為是一個語意變更，ORM 會把它呈現出來，但由資料庫執行——`Cascade` 意味著刪除父列會默默刪掉子列，這視 model 而定，可能完全正確，也可能是一場資料遺失事故。重新命名欄位是最狡猾的：如果你改的是 Prisma 欄位名但用 `@map` 保留欄位名，資料庫完全沒動，變更是安全的；如果你連欄位名也改，你就有一個在某些引擎上會重寫整張表、並且會弄壞任何直接讀該欄位的程式或報表的 migration。審查者應該明確地問：是欄位名在變，還是只有 Prisma 名稱在變？

然後考慮部署順序。Prisma Migrate 從 diff 產生 SQL，而那段 SQL 在部署時對著生產資料庫執行。一個加上必填欄位卻沒有預設值的 migration，無法在非空的資料表上一步成功；安全的模式是 expand-contract——先把欄位加成可空、在另一個步驟 backfill、等應用程式開始寫入之後，再於後續 migration 改成必填。schema diff 本身不會告訴你這件事；它只會顯示一行乾淨的變更。審查者的工作，是注意到那一行隱含著三階段的推出。

最後，檢查 schema 沒有說什麼。Prisma model 表達欄位、型別、預設值與關聯，但不表達 check constraint、partial index、trigger 或 exclusion constraint。一個 PR 把狀態欄位加成 `String` 並附註「必須是 PENDING、PAID、CANCELLED 之一」，是在表達一個資料庫不會強制的不變量；要嘛用 enum（Prisma 在支援的資料庫上會對應到資料庫 enum），要嘛接受這個保證只存在於應用程式碼裡。好好審查一個 schema 變更，意味著同時問「這對資料會做什麼」和「這看起來保證了什麼、但實際上並沒有」。

## Key Takeaway

Review a Prisma schema diff for what it does to existing data and what it only appears to guarantee — nullability, uniqueness, relation changes and missing constraints are where outages hide.

## Related Concepts
- Expand-contract migrations
- Database schema review

## Diagram
```mermaid
flowchart TD
    A[Schema Diff] --> B[Check Nullability]
    A --> C[Check Uniqueness]
    A --> D[Check Relations]
    A --> E[Check Renames]
    B --> F[Fails On Nulls]
    C --> G[Index Build Locks]
    D --> H[Foreign Key Validation]
    E --> I[Silent Data Loss]
    F --> J[Review Plan]
    G --> J
    H --> J
    I --> J
```
