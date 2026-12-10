---
title: "2026-12-09 - Prisma - Learning Point 135"
tags:
  - learning
  - prisma
created: 2026-12-09
---

# Where the Schema Ends and the Database Begins: The Trust Boundary

## English

A Prisma schema looks like a complete description of your data. It declares fields, types, nullability, defaults, uniqueness and relations. It is tempting to read it as a specification the database is guaranteed to enforce. But the schema is a contract between you and Prisma's tooling, and the database is a separate contract between you and the storage engine. Most of the time they agree, because Prisma generates the DDL that creates the tables. But the agreement is not automatic, and the places where they diverge are exactly where production bugs live.

Consider a `String` field. In your schema it is a string. In Postgres it might be `text`, `varchar(255)` or `char(10)`, depending on `@db` native type attributes. If you declare `varchar(255)` and your application writes a 300-character string, Prisma's client-side types will happily accept it — TypeScript has no notion of length — and the database will reject it with an error that surfaces at runtime, not at compile time. The same is true of numeric precision: a `Decimal` field with a `@db.Decimal(10, 2)` annotation will round or reject values that exceed its precision, and your TypeScript types will not warn you. The schema tells you the shape; the database enforces the limits, and those limits are often invisible in the TypeScript layer.

Defaults are another quiet divergence. A `@default(now())` in the schema does not mean Prisma sets the value on every insert. It means the generated DDL includes a database-level default, and Prisma may or may not send an explicit value depending on the call. If you use `create` without specifying the field, Prisma often lets the database apply the default and reads it back. But if you use `createMany` or a raw insert, the behaviour can differ. Understanding which side owns the default is important when you are debugging why a timestamp is slightly off or why a counter starts at the wrong number.

Constraints are the biggest gap. Prisma's schema language supports primary keys, unique constraints and foreign keys, and it can express referential actions like `onDelete: Cascade`. It does not express check constraints, exclusion constraints, partial indexes or triggers. If your database has a check like `price >= 0`, Prisma does not know about it, will not validate it in the client, and will surface the violation as a generic database error. This is not a flaw in Prisma; it is a boundary. The ORM models the parts of the schema it can express in its DSL, and the database enforces everything else. The practical consequence is that your application must be prepared for database errors that the type system never warned you about.

The right mental model is a two-layer contract. The Prisma schema is the layer your editor, your types and your generated client understand. The database is the layer that actually stores bytes and enforces invariants. When they agree, everything is smooth. When they diverge — because you added a constraint by hand, because a migration was applied out of band, because a native type has limits the DSL does not capture — the database wins, and your job is to make sure the failure is visible and handled rather than silent and mysterious. Reading your migration SQL, not just your schema, is how you keep the two layers in view.

## 中文

一個 Prisma schema 看起來像是你資料的完整描述。它宣告欄位、型別、可空性、預設值、唯一性與關聯。很容易把它讀成資料庫保證會強制執行的規格。但 schema 是你與 Prisma 工具之間的契約，而資料庫則是你與儲存引擎之間的另一份契約。大多數時候它們一致，因為 Prisma 會產生建立資料表的 DDL。但這種一致並非自動的，而它們分歧的地方，正是生產環境 bug 所在之處。

考慮一個 `String` 欄位。在你的 schema 裡它是一個字串。在 Postgres 裡它可能是 `text`、`varchar(255)` 或 `char(10)`，取決於 `@db` 原生型別屬性。如果你宣告 `varchar(255)`，而你的應用程式寫入一個 300 字元的字串，Prisma 的客戶端型別會樂意接受它——TypeScript 沒有長度的概念——而資料庫會以一個在執行階段才浮現、而非編譯階段的錯誤拒絕它。數值精度也是如此：一個帶有 `@db.Decimal(10, 2)` 標註的 `Decimal` 欄位會四捨五入或拒絕超出其精度的數值，而你的 TypeScript 型別不會警告你。schema 告訴你形狀；資料庫強制執行限制，而那些限制在 TypeScript 層往往是看不見的。

預設值是另一個安靜的分歧點。schema 裡的 `@default(now())` 並不代表 Prisma 在每次插入時都設定該值。它代表生成的 DDL 包含一個資料庫層級的預設值，而 Prisma 可能會或可能不會送出明確的值，取決於呼叫方式。如果你使用 `create` 而沒有指定該欄位，Prisma 通常會讓資料庫套用預設值並讀回。但如果你使用 `createMany` 或原始插入，行為可能不同。當你在除錯為什麼時間戳記略有偏差、或為什麼計數器從錯誤的數字開始時，理解哪一方擁有預設值是重要的。

約束是最大的缺口。Prisma 的 schema 語言支援主鍵、唯一約束與外來鍵，也能表達像 `onDelete: Cascade` 這樣的參照動作。它並不表達 check 約束、排除約束、部分索引或觸發器。如果你的資料庫有像 `price >= 0` 這樣的 check，Prisma 並不知道它，不會在客戶端驗證它，並會把違反情況以一個通用的資料庫錯誤呈現。這不是 Prisma 的缺陷；這是一道邊界。ORM 為它能在其 DSL 裡表達的 schema 部分建模，而資料庫強制執行其他一切。實際後果是，你的應用程式必須準備好面對型別系統從未警告你的資料庫錯誤。

正確的心智模型是一份兩層契約。Prisma schema 是你的編輯器、你的型別與你生成的客戶端所理解的那一層。資料庫是實際儲存位元組並強制執行不變數的那一層。當它們一致時，一切順暢。當它們分歧時——因為你手動加了約束、因為某個遷移被帶外套用、因為某個原生型別有 DSL 未捕捉到的限制——資料庫勝出，而你的工作是確保失敗是可見且被處理的，而不是沉默且神秘的。閱讀你的遷移 SQL，而不只是你的 schema，就是讓這兩層都保持在視野裡的方法。

## Key Takeaway

The Prisma schema is a contract with the tooling, not with the storage engine — the database enforces limits, constraints and defaults that your TypeScript types never see, so read the migration SQL as well as the schema.

## Related Concepts
- Check Constraints
- Database DDL

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema] --> B[Generated DDL]
    B --> C[Database Tables]
    A --> D[TypeScript Types]
    D --> E[Client Accepts Value]
    C --> F[Database Enforces Limits]
    E --> G[Runtime Mismatch]
    F --> G
    G --> H[Production Bugs]
```
