---
title: "2026-12-06 - Prisma - Learning Point 126"
tags:
  - learning
  - prisma
created: 2026-12-06
---

# Prisma in CI: The Commands That Prove Your Schema and Database Agree

## English

A Prisma project has two artefacts that can silently drift: the schema file and the generated client. Both live in the repository, both are consumed by your application code, and both can be out of date without any test failing. Continuous integration is where you catch this. The first command to run is `prisma generate`, which regenerates the client from the schema. If the generated output is checked into the repository (some teams do this, some do not), running `generate` in CI and then checking `git diff --exit-code` tells you whether a developer forgot to regenerate after editing the schema. If the output is not checked in, the command is still necessary because the build needs the client to exist.

The second command is `prisma validate`, which parses the schema and reports syntax and semantic errors without touching a database. It is fast, needs no connection string, and catches a surprising number of mistakes — a misspelled attribute, a relation missing its opposite side, a field referenced in an index that does not exist. Running it as the very first step of the pipeline gives developers a fast failure before anything expensive happens.

The third is `prisma migrate diff`, which compares two schema sources and emits the SQL or Prisma-schema difference between them. You can point it at your migrations folder versus your schema file, or at your schema file versus a live database, and it will tell you whether they have diverged. A common CI check is `prisma migrate diff --from-migrations ./prisma/migrations --to-schema-datamodel ./prisma/schema.prisma --exit-code`, which fails the build if the migrations do not reproduce the current schema. This catches the case where someone edited the schema by hand without creating a migration.

There is also the question of applying migrations in CI. A test job that spins up a disposable database (a Docker service container, for example) typically runs `prisma migrate deploy` against it — not `migrate dev`, which is interactive and may want to reset the database. `deploy` applies pending migrations in order and is safe to run repeatedly. If your tests need seed data, `prisma db seed` runs the seed command configured in `package.json` under the `prisma.seed` key, or in Prisma 7 and later the `migrations.seed` field of `prisma.config.ts`. Doing this against a real database in CI, even a throwaway one, catches SQL that only fails on a specific engine version.

Finally, be honest about what CI cannot prove. It cannot tell you that your production database has the same schema as your repository, that a migration will run fast enough on real data volumes, or that a column's type change will not lock a table for ten minutes. Those require a staging environment and a rehearsal. CI proves that the schema is valid, that the client matches it, and that the migrations reproduce it — three narrow but genuinely valuable guarantees that catch the most common class of Prisma mistakes before they reach anyone.

## 中文

一個 Prisma 專案有兩件會悄悄漂移的產物：schema 檔案和生成的 client。兩者都存放在倉庫裡，兩者都被你的應用代碼消費，而兩者都可能過時卻沒有任何測試失敗。持續整合就是抓住這個問題的地方。要跑的第一條命令是 `prisma generate`，它會從 schema 重新生成 client。如果生成的輸出被簽入倉庫（有些團隊這樣做，有些不），在 CI 中運行 `generate` 然後用 `git diff --exit-code` 檢查，就能告訴你是否有開發者編輯 schema 後忘記重新生成。如果輸出沒有被簽入，這條命令仍然必要，因為構建需要 client 存在。

第二條命令是 `prisma validate`，它解析 schema 並報告語法和語義錯誤，而不接觸資料庫。它很快、不需要連接字串，並且能抓住數量驚人的錯誤——拼錯的屬性、缺少對側的關聯、在索引中引用了一個不存在的欄位。把它作為流水線的第一步運行，能在任何昂貴的事情發生之前給開發者一個快速的失敗。

第三條是 `prisma migrate diff`，它比較兩個 schema 來源並輸出它們之間的 SQL 或 Prisma schema 差異。你可以把它指向你的遷移資料夾對比你的 schema 檔案，或指向你的 schema 檔案對比一個活的資料庫，它會告訴你它們是否已經分叉。一個常見的 CI 檢查是 `prisma migrate diff --from-migrations ./prisma/migrations --to-schema-datamodel ./prisma/schema.prisma --exit-code`，如果遷移無法重現當前 schema，就讓構建失敗。這能抓住有人手工編輯 schema 卻沒有創建遷移的情況。

還有在 CI 中應用遷移的問題。一個會啟動一次性資料庫（例如一個 Docker 服務容器）的測試任務，通常會對它運行 `prisma migrate deploy`——而不是 `migrate dev`，後者是互動式的並且可能想要重置資料庫。`deploy` 按順序應用待處理的遷移，並且可以安全地重複運行。如果你的測試需要種子資料，`prisma db seed` 會運行 `package.json` 中 `prisma.seed` 鍵所配置的種子命令（在 Prisma 7 之後則是 `prisma.config.ts` 的 `migrations.seed` 欄位）。在 CI 中對一個真實資料庫（即使是一次性的）這樣做，能抓住只在特定引擎版本上才失敗的 SQL。

最後，要誠實面對 CI 無法證明的事情。它無法告訴你你的生產資料庫與你的倉庫有相同的 schema、一條遷移在真實資料量上會跑得足夠快、或者一次欄位類型變更不會把一張表鎖住十分鐘。那些需要一個預備環境和一次演練。CI 證明的是 schema 有效、client 與它匹配、遷移能重現它——三個範圍狹窄但真正有價值的保證，能在任何人受到影響之前抓住最常見的一類 Prisma 錯誤。

## Key Takeaway

CI can prove three narrow things about a Prisma project — the schema is valid, the generated client matches it, and the migrations reproduce it — and those three checks catch the most common silent drift.

## Related Concepts
- The Generated Client Is a Dependency: Versioning, Lockfiles and CI
- Migrations, Drift and the dev / deploy Workflow

## Diagram
```mermaid
flowchart TD
    A[Developer edits schema] --> B[prisma generate]
    B --> C[Client regenerated]
    C --> D[git diff exit code]
    D --> E[Drift caught]
    A --> F[prisma validate]
    F --> G[Schema errors caught]
    A --> H[prisma migrate diff]
    H --> I[Migrations match schema]
```
