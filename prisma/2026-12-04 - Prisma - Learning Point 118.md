---
title: "2026-12-04 - Prisma - Learning Point 118"
tags:
  - learning
  - prisma
created: 2026-12-04
---

# Prisma and the Art of the Migration File: Reading SQL You Did Not Write

## English

A Prisma migration is not a black box that magically appears after you run a command. When you generate a migration, Prisma writes a plain `.sql` file into a `migrations/` folder, and that file is the actual artefact your database will execute. Learning to read it is one of the highest-leverage skills you can develop with Prisma, because it is the only place where the abstract schema language meets the concrete dialect of your database.

Open a migration file after adding a simple field and you will typically see an `ALTER TABLE` statement adding a column, possibly with a `DEFAULT` clause, and maybe a `NOT NULL` constraint. These are ordinary SQL statements in the dialect of your provider — PostgreSQL, MySQL, SQLite and SQL Server each produce slightly different output. Prisma's job is to translate your schema diff into statements your database understands, but the translation is not always one-to-one with what you imagined. A field marked `@unique` becomes a unique index; a relation becomes a foreign key; a `String` with no length becomes `TEXT` in Postgres but `VARCHAR(191)` in MySQL for index reasons.

Reading the file is where you catch surprises. If you rename a field, Prisma's diff engine may see a drop and an add rather than a rename, which means data loss. The migration file makes this visible before it runs. If you add a `NOT NULL` column to a table with existing rows, the SQL will fail unless you provide a default or a backfill step — and you can only see that by looking at the generated `ALTER TABLE`. Some teams edit migration files by hand to add backfills, rename columns explicitly, or wrap statements in transactions where the provider supports it.

A practical habit: after every `prisma migrate dev`, open the newest folder under `migrations/` and read the `migration.sql` top to bottom. Ask three questions — does this do what I intended? Could it lose data? Could it lock a large table for a long time? Those three questions catch most production incidents before they happen. The migration file is also your audit trail: months later, when someone asks why a column exists, the migration that introduced it tells the story in SQL that any database administrator can read.

Finally, treat the migration folder as append-only history. Once a migration has been applied to a shared environment, do not edit it — create a new one. Editing applied migrations causes drift between what your database has executed and what your repository claims, and Prisma will detect this and complain. The discipline of immutable migration files is not Prisma-specific, but Prisma makes it easy to follow because each migration is a numbered folder with a checksum.

## 中文

Prisma 的遷移不是執行完指令後憑空出現的黑盒。當你產生一個遷移時，Prisma 會把一份純 `.sql` 檔案寫進 `migrations/` 資料夾，而這份檔案才是你的資料庫真正會執行的產物。學會讀它，是使用 Prisma 時最高槓桿的技能之一，因為這是抽象 schema 語言與你資料庫具體方言唯一交會的地方。

加一個簡單欄位後打開遷移檔，你通常會看到一條 `ALTER TABLE` 語句新增欄位，可能帶 `DEFAULT` 子句，也可能帶 `NOT NULL` 約束。這些都是你所用 provider 方言的普通 SQL —— PostgreSQL、MySQL、SQLite、SQL Server 各自產生的輸出略有不同。Prisma 的工作是把你的 schema diff 翻譯成資料庫能理解的語句，但翻譯不一定等同你腦中的想像。標了 `@unique` 的欄位會變成唯一索引；關聯會變成外鍵；沒有長度限制的 `String` 在 Postgres 是 `TEXT`，在 MySQL 卻因為索引理由變成 `VARCHAR(191)`。

讀檔正是你發現意外的地方。若你重新命名欄位，Prisma 的 diff 引擎可能看到的是「刪除再加新增」而非「改名」，這意味著資料遺失。遷移檔讓這件事在執行前就看得見。若你在已有資料列的表上新增 `NOT NULL` 欄位，除非提供預設值或回填步驟，SQL 會失敗 —— 而這只能靠看生成的 `ALTER TABLE` 才能察覺。有些團隊會手動編輯遷移檔，加入回填、明確改名，或在 provider 支援時把語句包進交易。

一個實用習慣：每次 `prisma migrate dev` 之後，打開 `migrations/` 下最新的資料夾，把 `migration.sql` 從頭讀到尾。問三個問題 —— 這真的做了我想做的事嗎？會不會遺失資料？會不會長時間鎖住大表？這三個問題能擋下大部分生產事故。遷移檔同時是你的審計軌跡：幾個月後有人問某欄位為何存在，引入它的那份遷移會用任何資料庫管理員都讀得懂的 SQL 說出故事。

最後，把遷移資料夾當成只可追加的歷史。一旦某份遷移已套用到共享環境，就不要改它 —— 建立新的。編輯已套用的遷移會讓資料庫實際執行過的內容與倉庫聲稱的內容產生漂移，Prisma 會偵測到並抱怨。不可變遷移檔的紀律並非 Prisma 專屬，但 Prisma 讓你容易遵守，因為每份遷移都是一個帶 checksum 的編號資料夾。

## Key Takeaway

Every Prisma migration is a readable SQL file — open it, ask whether it matches your intent, could lose data, or could lock a table, and never edit one that has already been applied.

## Related Concepts
- Migration file anatomy
- Schema drift detection

## Diagram
```mermaid
flowchart TD
    A[Change Prisma schema] --> B[Run prisma migrate dev]
    B --> C[Prisma diffs schema]
    C --> D[Writes SQL migration file]
    D --> E[Read the SQL file]
    E --> F[Spot surprises]
    F --> G[Edit file if needed]
    G --> H[Apply migration to database]
```
