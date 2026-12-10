---
title: "2026-12-07 - Prisma - Learning Point 128"
tags:
  - learning
  - prisma
created: 2026-12-07
---

# The `@db` Native Type Attributes: Talking to the Database in Its Own Dialect

## English

Prisma's schema language is deliberately database-agnostic: you write `String`, `Int`, `DateTime`, and Prisma maps them to something reasonable on whatever provider you use. But "reasonable" is not always what you want. Postgres has `varchar(191)`, `text`, `citext`, `uuid`, `timestamptz`, `numeric(10,2)` and dozens of other types that carry meaning — length limits, case-insensitivity, precision, timezone-awareness — and a plain `String` cannot express any of that. This is what the `@db` native type attribute is for: it lets you pin a Prisma field to a specific underlying database type without abandoning the schema-first workflow.

A concrete example: `email String @db.VarChar(320)` tells Prisma to emit `VARCHAR(320)` in the migration SQL instead of the provider's default text type. `price Decimal @db.Decimal(10, 2)` ensures money is stored with exactly two decimal places and a maximum of ten significant digits, which a bare `Decimal` might not guarantee depending on the provider's default. `createdAt DateTime @db.Timestamptz(3)` asks Postgres for a timezone-aware timestamp with millisecond precision. `id String @id @default(uuid()) @db.Uuid` stores the identifier as Postgres's native `uuid` type (16 bytes) rather than a 36-character string, which saves space and lets the database validate the format.

Why does this matter beyond storage efficiency? Because types carry behaviour. A `citext` column in Postgres compares case-insensitively in `WHERE` clauses and unique indexes, so `@db.Citext` on an email field means `WHERE email = 'A@B.com'` matches `'a@b.com'` without you needing `mode: 'insensitive'` on every query. A `timestamptz` column stores an absolute instant, while a plain `timestamp` does not — choosing `@db.Timestamptz` versus `@db.Timestamp` is the difference between a value that survives a server timezone change and one that quietly shifts. A `numeric(10,2)` column rounds at the database boundary, catching bugs at write time rather than at report time.

The catch is portability. `@db.Uuid` only exists on providers that have a UUID type; `@db.Citext` is Postgres-specific (it comes from an extension); `@db.TinyInt` behaves differently across MySQL and SQL Server. The moment you use a native type attribute, you have coupled your schema to one database. That is often fine — most projects do not switch databases — but it is a decision, not a default, and it should be a conscious one. The `prisma validate` command will tell you if an attribute is unsupported for your provider, and `prisma migrate dev` will fail loudly rather than silently producing the wrong column type.

There is a related trap: native types influence *introspection*. If you run `prisma db pull` against an existing database, Prisma will read the actual column types and write `@db` attributes into your schema to preserve them. If you then strip those attributes because they look noisy, your next migration will try to alter the column to the provider's default type — potentially a destructive change on a large table. Treat `@db` attributes as load-bearing documentation of what the database actually contains, and never delete them casually during a schema cleanup.

## 中文

Prisma 的 schema 語言刻意做到與資料庫無關：你寫 `String`、`Int`、`DateTime`，Prisma 會在你使用的任何 provider 上映射到某個合理的型別。但「合理」不一定是你想要的。Postgres 有 `varchar(191)`、`text`、`citext`、`uuid`、`timestamptz`、`numeric(10,2)` 以及數十種其他型別，各自帶有意義——長度限制、大小寫不敏感、精度、時區感知——而單純的 `String` 無法表達這些。這正是 `@db` 原生型別屬性的用途：它讓你將某個 Prisma 欄位釘選到特定的底層資料庫型別，而不必放棄 schema-first 的工作流程。

具體例子：`email String @db.VarChar(320)` 告訴 Prisma 在遷移 SQL 中產生 `VARCHAR(320)`，而不是 provider 預設的文字型別。`price Decimal @db.Decimal(10, 2)` 確保金錢以剛好兩位小數、最多十位有效數字儲存，單獨的 `Decimal` 視乎 provider 預設未必保證這點。`createdAt DateTime @db.Timestamptz(3)` 要求 Postgres 提供時區感知、毫秒精度的時間戳。`id String @id @default(uuid()) @db.Uuid` 將識別碼存成 Postgres 原生的 `uuid` 型別（16 位元組），而不是 36 字元的字串，節省空間並讓資料庫驗證格式。

為何這不止於儲存效率？因為型別帶有行為。Postgres 的 `citext` 欄位在 `WHERE` 子句和唯一索引中會以大小寫不敏感方式比較，所以 email 欄位上的 `@db.Citext` 意味著 `WHERE email = 'A@B.com'` 會匹配 `'a@b.com'`，你不需要在每個查詢上加 `mode: 'insensitive'`。`timestamptz` 欄位儲存絕對時刻，而單純的 `timestamp` 不會——選擇 `@db.Timestamptz` 還是 `@db.Timestamp`，就是「數值能否在伺服器時區改變後仍然正確」與「數值會靜靜偏移」之間的分別。`numeric(10,2)` 欄位會在資料庫邊界四捨五入，在寫入時就抓到錯誤，而不是等到出報表時。

代價是可攜性。`@db.Uuid` 只存在於有 UUID 型別的 provider；`@db.Citext` 是 Postgres 專屬（來自擴充套件）；`@db.TinyInt` 在 MySQL 和 SQL Server 上行為不同。你一使用原生型別屬性，就將 schema 綁定到單一資料庫。這通常沒問題——多數專案不會換資料庫——但這是一個決定，不是預設值，應該是有意識的決定。`prisma validate` 會告訴你某個屬性是否不支援你的 provider，而 `prisma migrate dev` 會大聲失敗，而不是靜靜產生錯誤的欄位型別。

還有一個相關陷阱：原生型別會影響*內省*。如果你對現有資料庫執行 `prisma db pull`，Prisma 會讀取實際欄位型別，並將 `@db` 屬性寫入你的 schema 以保留它們。如果你之後因為覺得礙眼而移除這些屬性，下一次遷移就會嘗試將欄位改成 provider 的預設型別——在大表上可能是破壞性變更。請將 `@db` 屬性視為「資料庫實際內容」的關鍵文件，切勿在整理 schema 時隨手刪除。

## Key Takeaway

`@db` native type attributes let you pin fields to exact database types for precision, behaviour and storage efficiency, at the cost of portability — and they are load-bearing when your schema came from introspection.

## Related Concepts
- Native Database Types
- Schema Introspection

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema Field] --> B[Plain Scalar Type]
    A --> C[db Native Attribute]
    B --> D[Provider Default Mapping]
    C --> E[Explicit Database Type]
    E --> F[Length And Precision]
    E --> G[Case Insensitivity]
    E --> H[Timezone Awareness]
    D --> I[Migration SQL]
    E --> I
    I --> J[Database Behaviour]
```
