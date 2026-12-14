---
title: "2026-12-12 - Prisma - Learning Point 144"
tags:
  - learning
  - prisma
created: 2026-12-12
---

# Schema Drift Detection Without Migrations: Comparing What Prisma Thinks to What the Database Actually Has

## English

Prisma Migrate assumes it owns the schema. It writes migration files, tracks them in a `_prisma_migrations` table, and expects the database to match the migration history exactly. But real projects often do not have that luxury: a DBA ran a hotfix at 2 a.m., a teammate added an index by hand to unblock a slow query, or you inherited a database that predates Prisma entirely. In those situations the schema and the database disagree, and the disagreement is called drift. Prisma has a specific tool for finding it — `prisma migrate diff` — and understanding what it can and cannot see is the difference between a safe deploy and a surprise.

The command compares two things and prints the SQL needed to make them match. The two things are specified by flags: `--from-schema-datamodel` (your `schema.prisma` file), `--from-migrations` (the accumulated migration history), `--from-url` (a live database connection string), and `--to-*` equivalents for the destination. So `prisma migrate diff --from-url $DATABASE_URL --to-schema-datamodel prisma/schema.prisma --script` prints the SQL that would bring the live database in line with your schema file. That is enormously useful in CI: you can fail a build if the diff is non-empty, proving that the database and the schema agree before anything ships.

The limitation is that `migrate diff` compares structure, not data. It sees tables, columns, types, indexes, foreign keys, and defaults. It does not see that a column has values outside the range your new `@db.SmallInt` allows, or that a `NOT NULL` constraint you are about to add would be violated by existing rows. Those are data-level problems, and no schema diff tool can catch them because they depend on the contents of the table, not its definition. This is why production migrations that add constraints need a backfill step first — the diff will happily generate `ALTER TABLE ... SET NOT NULL` and the database will happily reject it at deploy time.

A second subtlety: `migrate diff` compares against the database's introspected structure, which means it sees things Prisma does not model. Triggers, stored procedures, check constraints, partial indexes, and custom types may appear as differences you cannot express in `schema.prisma`. If your database has a trigger that keeps an `updated_at` column fresh, `migrate diff` may not complain (Prisma ignores what it does not track), but if you ever run `prisma db pull` to introspect, that trigger will not appear in the schema and a subsequent `migrate dev` could generate a migration that conflicts with it. The safe habit is to treat hand-written database objects as out of scope for Prisma and document them separately.

The practical workflow is: run `migrate diff` in CI against a freshly migrated shadow database to prove the migration history is internally consistent; run it against staging to detect drift introduced by manual changes; and run it before any production deploy to see exactly what SQL will run. Treat a non-empty diff in the first case as a build failure, in the second as a warning that someone bypassed the process, and in the third as a review artefact. Drift is not always a mistake — sometimes it is a deliberate hotfix — but it should always be visible, and `migrate diff` is the cheapest way to make it so.

## 中文

Prisma Migrate 假設個 schema 係佢話事。佢會寫 migration 檔、喺 `_prisma_migrations` 表度追蹤，並且預期數據庫同 migration 歷史完全一致。但真實嘅專案好多時冇呢個奢侈：DBA 喺凌晨兩點跑咗個 hotfix、同事為咗解決慢查詢手動加咗個 index、又或者你接手咗一個早過 Prisma 存在嘅數據庫。喺呢啲情況下，schema 同數據庫唔一致，而呢個唔一致就叫漂移（drift）。Prisma 有個專門嘅工具去搵佢——`prisma migrate diff`——而理解佢睇得到啲乜、睇唔到啲乜，就係安全部署同驚喜之間嘅分別。

呢個指令會比較兩樣嘢，然後印出令佢哋一致所需嘅 SQL。呢兩樣嘢由 flag 指定：`--from-schema-datamodel`（你嘅 `schema.prisma` 檔）、`--from-migrations`（累積嘅 migration 歷史）、`--from-url`（一個 live 數據庫連線字串），仲有對應嘅 `--to-*` 版本用嚟指定目的地。所以 `prisma migrate diff --from-url $DATABASE_URL --to-schema-datamodel prisma/schema.prisma --script` 會印出令 live 數據庫對齊你 schema 檔所需嘅 SQL。呢個喺 CI 非常有用：你可以喺 diff 非空嗰陣令 build 失敗，即係喺任何嘢出貨之前證明數據庫同 schema 一致。

限制係 `migrate diff` 比較嘅係結構，唔係數據。佢睇得到表、欄、類型、index、外鍵同默認值。佢睇唔到某個欄有值超出你新加嘅 `@db.SmallInt` 範圍，又或者你準備加嘅 `NOT NULL` 約束會被現有行違反。呢啲係數據層面嘅問題，冇任何 schema diff 工具捉得到，因為佢哋取決於表嘅內容，而唔係表嘅定義。所以生產環境加約束嘅 migration 要先做 backfill——diff 會好開心咁生成 `ALTER TABLE ... SET NOT NULL`，而數據庫又會好開心咁喺部署時拒絕佢。

第二個微妙之處：`migrate diff` 係同數據庫 introspect 出嚟嘅結構比較，即係佢睇得到 Prisma 冇 model 嘅嘢。觸發器、預存程序、check 約束、partial index、自訂類型，都可能以你喺 `schema.prisma` 表達唔到嘅差異形式出現。如果你嘅數據庫有個觸發器令 `updated_at` 欄保持新鮮，`migrate diff` 可能唔會投訴（Prisma 唔追蹤嘅嘢佢唔理），但如果你日後跑 `prisma db pull` 去 introspect，嗰個觸發器唔會出現喺 schema，之後嘅 `migrate dev` 就可能生成一個同佢衝突嘅 migration。安全嘅習慣係：將手寫嘅數據庫物件當成 Prisma 範圍以外嘅嘢，另外記錄。

實用嘅流程係：喺 CI 對一個啱啱 migrate 完嘅 shadow 數據庫跑 `migrate diff`，證明 migration 歷史內部一致；對 staging 跑，偵測手動改動帶嚟嘅漂移；喺任何生產部署之前跑，睇清楚究竟會行咩 SQL。第一種情況 diff 非空就當 build 失敗，第二種就當有人繞過流程嘅警告，第三種就當審查材料。漂移唔一定係錯——有時係刻意嘅 hotfix——但佢應該永遠可見，而 `migrate diff` 就係令佢可見最便宜嘅方法。

## Key Takeaway

`prisma migrate diff` compares structure across schema files, migration history and live databases — it catches drift but is blind to data-level violations, so constraint changes still need a backfill.

## Related Concepts
- Schema drift
- Shadow database

## Diagram
```mermaid
flowchart TD
    A[Schema Prisma File] --> C[migrate diff]
    B[Migration History] --> C
    D[Live Database URL] --> C
    C --> E[Structural Diff SQL]
    E --> F{Drift Found}
    F -->|Yes| G[Fail CI Build]
    F -->|No| H[Safe Deploy]
```
