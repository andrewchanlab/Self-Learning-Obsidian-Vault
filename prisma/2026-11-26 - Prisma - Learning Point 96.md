---
title: "2026-11-26 - Prisma - Learning Point 96"
tags:
  - learning
  - prisma
created: 2026-11-26
---

# What You Cannot Ask Prisma to Do: The Deliberate Gaps in the ORM

## English

Prisma is opinionated about what belongs in an ORM and what does not, and knowing the boundary saves you hours of searching for a feature that will never exist. The gaps fall into a few families. First, Prisma does not manage your database server: it will not create roles, tune the connection pool at the Postgres level, set up replication, schedule backups, or perform point-in-time recovery. Those are DBA concerns that live outside the schema. Second, Prisma does not enforce business logic in the database: it can declare a `@unique` or a relation, and it will emit the DDL for those, but it will not let you write a CHECK constraint, a trigger, or a stored procedure through the schema language. (Partial indexes *are* supported: with the `partialIndexes` preview feature you can put a `where` clause on `@unique`/`@@unique`/`@@index` — on PostgreSQL, SQLite, SQL Server and CockroachDB, but not MySQL.) If you need those, you write raw SQL in a migration — Prisma Migrate lets you edit the generated SQL file before applying it, which is the intended escape hatch.

Third, Prisma's query API is deliberately not a full SQL surface. There is no window function syntax, no `LATERAL` join, no recursive CTE, no `GROUPING SETS`, no `FILTER` clause, no `DISTINCT ON`. `groupBy` exists and covers common cases, but complex analytical queries are not its target. When you hit that wall, the answer is `$queryRaw` or TypedSQL — both keep you inside the Prisma toolchain while writing real SQL, and both return typed results if you declare the shape. The mistake is trying to compose these features out of Prisma calls; you will end up with multiple round trips and JavaScript-side aggregation that is slower and harder to read than one SQL statement.

Fourth, Prisma does not do caching, rate limiting, authorisation, or request validation. It has no concept of "who is asking" — every query runs with the credentials in the connection string. Row-level security in Postgres, if you use it, is enforced by the database based on session variables you set yourself; Prisma does not manage those for you. Similarly, Prisma Accelerate is a separate product for caching and connection pooling at the edge, not a feature of the client itself. If you need per-user access control, it lives in your application layer, not in the schema.

Fifth, Prisma does not replace your migration review process. It generates SQL, but it cannot know whether dropping a column is safe, whether a rename was intended, or whether a backfill is needed. It will happily generate a migration that drops and recreates a table when you renamed a model. The human review step is not bureaucracy; it is the part of the system that understands intent. Treating the generated SQL as something to skim is how teams lose data.

Knowing these gaps is not a criticism of Prisma — it is how you use it well. The ORM handles the 80% of queries that are simple CRUD and relation traversal, with type safety and a schema that doubles as documentation. The remaining 20% — analytics, constraints, access control, operations — belongs to SQL, your database, and your application code. The skill is recognising which side of the line you are on before you spend an afternoon trying to make the ORM do something it was designed not to do.

## 中文

Prisma 對「咩嘢應該屬於 ORM、咩嘢唔應該」有好強嘅立場，而知道條界線喺邊，可以幫你慳返幾個鐘去搵一個永遠唔會存在嘅功能。啲缺口可以分幾類。第一，Prisma 唔會管你嘅數據庫伺服器：佢唔會建立角色、唔會喺 Postgres 層面調 connection pool、唔會設定 replication、唔會排 backup、唔會做 point-in-time recovery。呢啲係 DBA 嘅事，喺 schema 以外。第二，Prisma 唔會喺數據庫度執行業務邏輯：佢可以宣告 `@unique` 或者 relation，亦會為呢啲產生 DDL，但佢唔會俾你透過 schema 語言寫 CHECK 約束、trigger 或者 stored procedure。（Partial index **係支援**嘅：開啟 `partialIndexes` preview feature 之後，可以喺 `@unique`／`@@unique`／`@@index` 加 `where` 子句——支援 PostgreSQL、SQLite、SQL Server 同 CockroachDB，MySQL 就唔支援。）如果你要呢啲，就要喺 migration 裡面寫 raw SQL——Prisma Migrate 俾你喺套用之前編輯生成嘅 SQL 檔案，呢個就係官方預留嘅逃生門。

第三，Prisma 嘅查詢 API 刻意唔係完整嘅 SQL 表面。冇 window function 語法、冇 `LATERAL` join、冇遞歸 CTE、冇 `GROUPING SETS`、冇 `FILTER` 子句、冇 `DISTINCT ON`。`groupBy` 存在，覆蓋常見情況，但複雜分析型查詢唔係佢嘅目標。撞到呢幅牆嘅時候，答案係 `$queryRaw` 或者 TypedSQL——兩者都令你留喺 Prisma 工具鏈裡面寫真正嘅 SQL，只要你宣告形狀，兩者都會回傳有型別嘅結果。錯誤做法係嘗試用 Prisma 呼叫砌出呢啲功能；你最終會得到幾次 round trip 同 JavaScript 端嘅聚合，又慢又難讀，仲差過一條 SQL 語句。

第四，Prisma 唔做快取、限流、授權或者請求驗證。佢冇「邊個喺問」呢個概念——每條查詢都用 connection string 裡面嘅憑證行。如果你用 Postgres 嘅 row-level security，佢係由數據庫根據你自己設定嘅 session 變數去執行；Prisma 唔會幫你管理呢啲。同樣，Prisma Accelerate 係一個獨立產品，喺邊緣做快取同 connection pooling，唔係 client 本身嘅功能。如果你要逐個使用者嘅存取控制，佢住喺你嘅應用層，唔係 schema。

第五，Prisma 唔會取代你嘅 migration 審查流程。佢生成 SQL，但佢唔會知刪一欄安唔安全、個改名係咪有意的、要唔要 backfill。當你將一個 model 改名，佢會好開心咁生成一個 drop 再 create 嘅 migration。人手審查呢一步唔係官僚主義；佢係系統裡面唯一明白「意圖」嘅部分。當團隊當生成嘅 SQL 係求其掃一眼嘅嘢，就係咁樣唔見資料。

知道呢啲缺口唔係批評 Prisma——而係咁樣先至用得好。ORM 處理 80% 簡單 CRUD 同 relation 遍歷嘅查詢，有型別安全，schema 仲兼任文件。剩低嘅 20%——分析、約束、存取控制、維運——屬於 SQL、你嘅數據庫同你嘅應用碼。真正嘅技能係喺你花成個下晝去逼 ORM 做佢設計上唔做嘅嘢之前，認得出自己企喺條線嘅邊一邊。

## Key Takeaway

Prisma deliberately stops at CRUD and relation traversal — when you need constraints, analytics, access control or operations, reach for SQL and your database instead of forcing the ORM.

## Related Concepts
- Prisma's Ecosystem Boundary: What It Deliberately Does Not Do
- TypedSQL and Raw Queries: Escaping the ORM Without Losing Type Safety

## Diagram
```mermaid
flowchart TD
    A[Prisma ORM boundary] --> B[Database server admin]
    A --> C[Database business logic]
    A --> D[Advanced SQL queries]
    A --> E[App layer concerns]
    B --> B1[Roles pools backups outside schema]
    C --> C1[Checks triggers procedures raw SQL migration]
    D --> D1[Window lateral CTE raw SQL TypedSQL]
    E --> E1[Caching auth validation not its job]
```
