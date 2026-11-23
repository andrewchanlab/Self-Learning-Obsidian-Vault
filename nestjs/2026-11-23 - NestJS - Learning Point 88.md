---
title: "2026-11-23 - NestJS - Learning Point 88"
tags:
  - learning
  - nestjs
created: 2026-11-23
---

# Migrations, Schema Drift and the Discipline of Evolving a Database

## English

Your NestJS app will outlive several versions of its schema. The question is whether you evolve that schema deliberately or accidentally. A migration is a versioned, ordered script that transforms the database from one known state to the next. TypeORM generates migrations by diffing your entities against the live database; Prisma generates them by diffing `schema.prisma` against a shadow database. Both approaches produce SQL you should read before running, because the tool does not know your intent — it only knows structure.

Schema drift is what happens when the database no longer matches your code. It creeps in through manual `ALTER TABLE` in production, through a hotfix that skipped the migration pipeline, or through two developers running `synchronize: true` locally and then hand-editing a shared dev database. The dangerous part is that drift is silent: queries keep working until they do not. The antidote is a simple rule — never let the application change the schema at runtime. In TypeORM, that means `synchronize: false` outside of throwaway local databases. In Prisma, it means `prisma migrate deploy` in CI/CD, never `db push` against production. The schema is owned by migrations, and migrations are owned by version control.

Some changes are safe and fast; others lock tables and can take down a service. Adding a nullable column is cheap. Renaming a column is not — the old and new names must coexist for a deploy window. Dropping a column that the currently running code still reads will break requests mid-deploy. The expand-and-contract pattern handles this: first expand (add the new column, write to both, backfill), then migrate reads, then contract (drop the old column) in a later deploy. Each step is a separate migration and a separate release, which feels slow but is the only way to deploy without downtime.

Large tables add another dimension: a migration that rewrites millions of rows will hold locks and bloat the write-ahead log. Backfills should be batched — update a few thousand rows per transaction, sleep between batches, and make the job resumable. In NestJS, that backfill is often a standalone script or a BullMQ job, not a migration. The migration only adds the column; the backfill fills it. Keeping the two separate means the deploy is fast and the data work is observable and retryable.

Finally, test your migrations. A common practice is to run every migration against a fresh database in CI, seed a little data, and run your end-to-end tests. If a migration fails on a clean database, it will fail on the next environment too. Migrations are code: they deserve review, tests, and the same care as the services that depend on them.

## 中文

你嘅 NestJS 應用會比佢嘅 schema 活得更久，經歷好幾個版本。問題係：你係刻意定係意外地演進呢個 schema？Migration 係一個有版本、有次序嘅腳本，將資料庫由一個已知狀態轉去下一個。TypeORM 透過比對你嘅 entity 同線上資料庫嚟產生 migration；Prisma 就透過比對 `schema.prisma` 同一個 shadow 資料庫嚟產生。兩種做法都會產生 SQL，你應該喺執行之前讀一讀，因為工具唔知道你嘅意圖——佢只知結構。

Schema drift 就係資料庫唔再同你嘅程式碼吻合嘅情況。佢會透過喺生產環境手動 `ALTER TABLE`、透過一個跳過 migration pipeline 嘅緊急修正、或者透過兩個開發者喺本地開咗 `synchronize: true` 然後手改一個共用 dev 資料庫而悄悄滲入。危險嘅地方係 drift 係無聲嘅：查詢會繼續運作，直到有一日唔得。解藥係一條簡單規則——永遠唔好俾應用喺執行時改 schema。喺 TypeORM，即係喺用完即棄嘅本地資料庫以外，`synchronize: false`。喺 Prisma，即係喺 CI/CD 用 `prisma migrate deploy`，永遠唔好對生產用 `db push`。Schema 由 migration 擁有，而 migration 由版本控制擁有。

有啲變更係安全又快；有啲會鎖表，可以搞到服務停擺。加一個可為空嘅欄位好便宜。改欄位名就唔係——舊名同新名要喺一個部署窗口內共存。刪一個現行執行中嘅程式碼仍然會讀嘅欄位，會喺部署中途搞壞請求。Expand-and-contract 模式處理呢個：先 expand（加新欄位、同時寫兩邊、回填），然後遷移讀取，最後 contract（喺之後嘅部署刪舊欄位）。每一步都係獨立嘅 migration 同獨立嘅發佈，聽落慢，但係唯一可以零停機部署嘅方法。

大表加多一個維度：一個重寫幾百萬行嘅 migration 會鎖表同膨脹 write-ahead log。回填應該分批——每個交易更新幾千行，批次之間休息，令任務可以恢復。喺 NestJS，回填通常係一個獨立腳本或者 BullMQ 任務，唔係 migration。Migration 只加欄位；回填負責填資料。將兩者分開，部署就快，而資料工作就可觀察、可重試。

最後，測試你嘅 migration。一個常見做法係喺 CI 對一個全新資料庫執行所有 migration，播少少種子資料，再跑你嘅端對端測試。如果 migration 喺乾淨資料庫上失敗，佢喺下一個環境都會失敗。Migration 係程式碼：佢值得被審查、被測試，同埋得到同依賴佢嘅 service 一樣嘅重視。

## Key Takeaway

Treat the schema as migration-owned and version-controlled, deploy changes with expand-and-contract, and batch large backfills outside the migration itself.

## Related Concepts
- Database migration
- Expand-and-contract pattern

## Diagram
```mermaid
flowchart TD
    A[Entity or Schema Change] --> B[Generate Migration by Diffing]
    B --> C[Read Generated SQL]
    C --> D[Commit Migration to Version Control]
    D --> E[Deploy Migration in CI CD]
    E --> F[Schema Matches Code]
    G[Manual ALTER or db push] --> H[Schema Drift]
    H --> C
```
