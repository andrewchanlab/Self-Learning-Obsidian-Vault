---
title: "2026-11-26 - Prisma - Learning Point 94"
tags:
  - learning
  - prisma
created: 2026-11-26
---

# Why Prisma's Type Safety Stops at the Database Border

## English

Prisma Client gives you types that feel like a tight contract: if the schema says a column is non-nullable String, TypeScript will refuse to let you pass null. But that contract lives in the generated TypeScript, not in the database itself. The database enforces whatever constraints actually exist in the underlying DDL — NOT NULL, CHECK, FOREIGN KEY, UNIQUE — and those are a different, older, and often stricter set. This gap matters because the two layers can silently disagree. A column can be nullable in Postgres but marked required in the Prisma schema (a common result of introspection being edited by hand), and Prisma will happily hand you a string type while the row returns null at runtime. The reverse also happens: a database CHECK constraint could reject a value that Prisma's types consider perfectly valid.

The key mental model is that Prisma's types describe what the schema file says, not what the database will accept. When you call `prisma.user.create({ data: { email: 123 } })`, TypeScript catches the type error before the query runs. But when you call `prisma.user.create({ data: { email: 'not-an-email' } })`, TypeScript is satisfied — there is no format validation in the type layer. If the database has a CHECK constraint enforcing a format, the query fails at runtime with a Prisma error (a CHECK-constraint violation usually surfaces as P2004, 'A constraint failed on the database', wrapped in a PrismaClientKnownRequestError; note that P2000 means the value was too long for the column, not that a constraint failed). If it does not, the bad data is stored and you find out months later.

A second subtlety is that types are generated from the schema file, and the schema file can drift from the real database. If someone runs raw SQL against production to add a column, or drops a constraint, Prisma's types remain unchanged until you run `prisma db pull` and regenerate the client. Until then, your editor is confidently lying to you. This is why teams treat the schema file as the source of truth and forbid direct DDL changes outside migrations — not because Prisma is fragile, but because any type system that is generated from a file is only as accurate as the file.

The practical takeaway is to think of Prisma's types as a fast, cheap first line of defence, and the database constraints as the last line. Both should be present. Use Prisma's schema for shape (which fields exist, which are optional, what relations look like), and use database constraints for invariants you actually care about (uniqueness, referential integrity, value ranges). Validation libraries like Zod fill the gap in between — they check things like email format or string length that neither Prisma's types nor most database schemas enforce by default. When the three layers agree, you get fast feedback in the editor, correct rejections at the API boundary, and a database that refuses to accept nonsense even if a bug slips through.

## 中文

Prisma Client 提供嘅型別睇落好似一份嚴密嘅合約：如果 schema 寫明某欄係不可為 null 嘅 String，TypeScript 就唔會俾你傳 null 入去。但呢份合約住喺生成出嚟嘅 TypeScript 裡面，唔係住喺數據庫本身。數據庫執行嘅係底層 DDL 真正存在嘅約束——NOT NULL、CHECK、FOREIGN KEY、UNIQUE——呢啲係另一套、更古老、而且通常更嚴格嘅規則。呢個落差好重要，因為兩層可以靜靜雞唔一致。一個欄位喺 Postgres 可以係 nullable，但喺 Prisma schema 被標成 required（好多時係 introspect 之後人手改壞咗），Prisma 會好開心咁俾個 string 型別你，但執行時行返嚟係 null。反過嚟亦一樣：數據庫嘅 CHECK 約束可以拒絕一個 Prisma 型別認為完全合法嘅值。

最關鍵嘅心智模型係：Prisma 嘅型別描述嘅係 schema 檔案講咗啲乜，唔係數據庫會接受啲乜。當你寫 `prisma.user.create({ data: { email: 123 } })`，TypeScript 喺查詢發出之前就捉到型別錯誤。但當你寫 `prisma.user.create({ data: { email: 'not-an-email' } })`，TypeScript 完全收貨——型別層根本冇格式驗證。如果數據庫有 CHECK 約束強制格式，查詢會喺執行時失敗，拋出 Prisma 錯誤（CHECK 約束違反通常會以 P2004「A constraint failed on the database」出現，包裝喺 PrismaClientKnownRequestError 入面；注意 P2000 係指「值超過欄位長度限制」，唔係約束違反）。如果冇，壞資料就會入咗去，你幾個月後才發現。

第二個微妙之處係：型別係由 schema 檔案生成，而 schema 檔案可以同真實數據庫脫節。如果有人直接對生產庫行 raw SQL 加咗個欄位，或者刪咗個約束，Prisma 嘅型別會一直唔變，直到你行 `prisma db pull` 再重新生成 client。喺嗰之前，你個編輯器係理直氣壯咁講大話。呢個就係點解團隊當 schema 檔案係唯一真相來源，禁止喺 migration 以外直接改 DDL——唔係因為 Prisma 脆弱，而係因為任何由檔案生成嘅型別系統，準確度只等於個檔案。

實用嘅結論係：把 Prisma 嘅型別當成快速、便宜嘅第一道防線，數據庫約束就係最後一道防線。兩者都應該存在。用 Prisma schema 管形狀（有咩欄位、邊啲 optional、relation 係點），用數據庫約束管你真正在乎嘅不變量（唯一性、參照完整性、值域）。好似 Zod 咁嘅驗證庫就填中間嗰浸——佢檢查 email 格式、字串長度呢啲 Prisma 型別同大部分數據庫 schema 預設都唔會管嘅嘢。當三層一致嘅時候，你就會有編輯器嘅即時回饋、API 邊界嘅正確拒絕，同埋一個就算有 bug 漏咗都唔會收垃圾嘅數據庫。

## Key Takeaway

Prisma's generated types describe your schema file, not your database; treat them as a fast first check and rely on real database constraints for invariants you cannot afford to break.

## Related Concepts
- Prisma's Type-Level Guarantees Are Not Database Guarantees
- What Prisma Does Not Validate: Constraints, Checks and the Gaps Between Schema and Database

## Diagram
```mermaid
flowchart TD
    A[Prisma schema file] --> B[Generated TypeScript types]
    A --> C[Database DDL constraints]
    B --> D[Compile time type check]
    C --> E[Runtime database check]
    D --> F[Query sent to database]
    F --> E
    E --> G[Data stored or error]
    H[Raw SQL changes] --> C
    H --> I[Schema drift until db pull]
```
