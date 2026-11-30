---
title: "2026-11-25 - Prisma - Learning Point 92"
tags:
  - learning
  - prisma
created: 2026-11-25
---

# What Prisma Does Not Validate: Constraints, Checks and the Gaps Between Schema and Database

## English

It is tempting to assume that because the Prisma schema declares a field as `String` with `@db.VarChar(50)`, the database will reject anything longer than fifty characters. Sometimes it will; often it will not, and the difference depends entirely on what the migration actually emitted as SQL. Prisma's schema language describes a logical model; the database enforces a physical one. Where the two diverge, the database wins at runtime and Prisma wins at compile time — and the gap between those two victories is where production incidents live.

Consider a few concrete cases. Prisma's `String` maps to `text` in PostgreSQL by default, which has no length limit; only if you annotate `@db.VarChar(50)` does the DDL carry a length, and only then does the database refuse a 51-character string. An `Int` in Prisma maps to a 32-bit integer in PostgreSQL, so a value beyond roughly 2.1 billion is out of range — and Prisma catches that client-side, raising a P2023 ('Value out of range for the type') before the number ever reaches the database. A P2020 is the database-level version of the same condition, but the client does not simply pass an out-of-range JavaScript number through and let the database reject it. A `Decimal` field has a precision and scale, and Prisma does not leave them to the database: the default PostgreSQL mapping for `Decimal` is `decimal(65,30)`, and the client sends values with that precision, which may not be what your finance team assumed. And `enum` values are enforced by a PostgreSQL enum type, but only if the migration created one — SQLite, for instance, has no native enum, so `Enum` maps to `TEXT` there and the database does not enforce the values at all. The docs are explicit that invalid values are not caught when you write them: they cause Prisma Client queries to fail at runtime when they are read back, and raw SQL can insert anything.

Beyond types, there are constraints Prisma's schema language simply cannot express. Check constraints — 'price must be positive', 'end_date must be after start_date' — have no first-class Prisma syntax; you add them by editing the migration SQL by hand, and because Prisma's introspection and Migrate do not model check constraints at all, they are not guaranteed to survive an introspection-driven migration or a table recreation — the safe practice is to manage them explicitly in a custom migration. Exclusion constraints and deferrable foreign keys are in the same category. Partial unique indexes, however, are not: Prisma supports them natively through the `where` argument on `@unique`/`@@unique`/`@@index` (behind the `partialIndexes` preview feature), on PostgreSQL, SQLite, SQL Server and CockroachDB. The remaining gaps are not oversights so much as a deliberate boundary: Prisma models the portable subset, and the portable subset is smaller than what any one database offers.

The practical consequence is a two-layer validation story that you should design on purpose. The first layer is the client: TypeScript types catch shape errors at compile time, and a validation library such as Zod catches bad values at the request boundary before they reach Prisma at all. The second layer is the database: `NOT NULL`, `UNIQUE`, foreign keys, check constraints and column types catch anything that slipped past the first layer, including writes from other services, from migration scripts, and from a human with a SQL prompt at 2am. Neither layer is redundant. The client layer gives good error messages to users; the database layer gives an invariant that survives every code path.

A useful habit is to read the generated migration SQL for every schema change, not just to run it. Ask: did this emit a `NOT NULL`? Did it create the unique index I expected, or did it silently skip because of duplicate rows? Did it widen a `varchar` or narrow it? Prisma will warn you when a migration is destructive, but it cannot warn you about a constraint you forgot to write, because it never knew you wanted it. The schema is a contract with your team; the DDL is the contract with the database, and only one of those is enforced when the request arrives.

## 中文

人很容易假設：既然 Prisma schema 把某欄位宣告為 `String` 並加上 `@db.VarChar(50)`，資料庫就會拒絕超過五十個字元的內容。有時會，但很多時候不會，差別完全取決於那次遷移實際發出了什麼 SQL。Prisma 的 schema 語言描述的是一個邏輯模型；資料庫執行的是物理模型。當兩者分歧，執行時資料庫贏，編譯時 Prisma 贏——而這兩個勝利之間的縫隙，正是生產事故的溫床。

看幾個具體例子。Prisma 的 `String` 在 PostgreSQL 預設對應 `text`，沒有長度限制；只有你加上 `@db.VarChar(50)`，DDL 才帶長度，也只有那時資料庫才會拒絕五十一個字元的字串。Prisma 的 `Int` 在 PostgreSQL 對應 32 位元整數，所以超過約二十一億嘅值就超出範圍——而 Prisma 會喺 client 端捉到，拋出 P2023（'Value out of range for the type'），個數字根本未去到資料庫。P2020 就係同一情況喺資料庫層嘅版本，但 Prisma Client 唔會單純咁放個超出範圍嘅 JavaScript 數字過去等資料庫拒絕。`Decimal` 欄位有精度同小數位，而 Prisma 唔會將佢哋留畀資料庫：`Decimal` 喺 PostgreSQL 嘅預設映射係 `decimal(65,30)`，client 會以嗰個精度傳送數值，而那未必係財務團隊所假設嘅。`enum` 值由 PostgreSQL 嘅 enum 型別強制執行，但前提係遷移真係建立咗佢——例如 SQLite 冇原生 enum，喺嗰度 `Enum` 會映射成 `TEXT`，資料庫完全唔強制取值。官方文件講得好清楚：非法值唔會喺寫入時被捉，而係喺讀返時令 Prisma Client 查詢喺 runtime 失敗，而 raw SQL 可以插入任何嘢。

除了型別之外，仲有一啲約束係 Prisma schema 語言根本無法表達嘅。Check constraint——「價格必須為正」、「end_date 必須晚於 start_date」——冇第一級嘅 Prisma 語法；你只能手動編輯遷移 SQL 來加入，而且因為 Prisma 嘅 introspection 同 Migrate 完全唔會為 check constraint 建模，所以佢哋並唔保證可以喺一次由 introspection 驅動嘅遷移或者一次重建表之後存活落去——穩陣嘅做法係喺自訂遷移入面明確管理佢哋。Exclusion constraint 同可延遲的外來鍵都屬於同一類。不過部分唯一索引（只套用於 `deleted_at` 為 null 嘅嗰啲列嘅唯一索引）唔係：Prisma 係原生支援嘅，靠 `@unique`/`@@unique`/`@@index` 上嘅 `where` 參數（需要 `partialIndexes` preview feature），支援 PostgreSQL、SQLite、SQL Server 同 CockroachDB。餘低嘅缺口與其說是疏漏，不如說是刻意的邊界：Prisma 建模的是可移植的子集，而可移植的子集永遠比任何單一資料庫提供的功能要小。

實際後果是：你應該刻意設計一個兩層驗證的故事。第一層是 client：TypeScript 型別在編譯期捕捉形狀錯誤，而像 Zod 這類驗證函式庫在請求邊界捕捉壞值，讓它們根本到不了 Prisma。第二層是資料庫：`NOT NULL`、`UNIQUE`、外來鍵、check constraint 與欄位型別，會攔下任何溜過第一層的寫入，包括來自其他服務、來自遷移指令碼、以及來自凌晨兩點某個人在 SQL 提示字元前手動輸入的寫入。兩層都不多餘。client 層給使用者好的錯誤訊息；資料庫層給出一個能存活於所有程式路徑的不變數。

一個有用的習慣是：每次 schema 變更都去讀產生的遷移 SQL，而不只是執行它。問問自己：這次有沒有發出 `NOT NULL`？有沒有建立我預期的唯一索引，還是因為有重複列而被悄悄跳過？它是把 `varchar` 加寬還是收窄？Prisma 在遷移具破壞性時會警告你，但它無法警告你一個你忘了寫的約束，因為它從不知道你想要它。Schema 是你與團隊的契約；DDL 是你與資料庫的契約，而請求到達時，只有其中一份會被強制執行。

## Key Takeaway

Prisma's schema is a logical model, not a constraint language — read the generated SQL and add the check constraints, exclusion constraints and column types the database must actually enforce (partial indexes, note, you can declare natively with `where`).

## Related Concepts
- Check constraints and exclusion constraints (partial indexes are native via `where`)
- Defence in depth with Zod and database constraints

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema] --> B[Migration SQL]
    B --> C[Database DDL]
    A --> D[Prisma Client Types]
    D --> E[Compile Time Accept]
    C --> F[Runtime Enforce]
    E --> G[Gap]
    F --> G
    G --> H[Production Incident]
```
