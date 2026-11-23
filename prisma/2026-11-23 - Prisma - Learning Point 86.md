---
title: "2026-11-23 - Prisma - Learning Point 86"
tags:
  - learning
  - prisma
created: 2026-11-23
---

# Prisma's Type-Level Guarantees Are Not Database Guarantees

## English

Prisma generates TypeScript types from your schema, and it is tempting to treat those types as a promise that the database will behave accordingly. They are not the same promise. TypeScript types are erased at runtime — they exist only to make your editor complain before you ship. The database's constraints (NOT NULL, UNIQUE, CHECK, foreign keys) are enforced every single time a row is written, regardless of which client wrote it. When these two layers disagree, the database always wins, and the failure surfaces as a runtime error that your types said could never happen.

A classic example: your schema says `email String @unique`. Prisma's types will let you pass any string. But if two concurrent requests both call `create({ data: { email: 'a@b.com' } })` at the same moment, both pass type checking, both pass Prisma's client-side validation, and one of them hits the database's unique index and throws a `P2002` error. The type system never modelled 'this value might already exist' because that is not a property of a single value — it is a property of the set of rows. Similarly, a `String` field with no `@db.VarChar(n)` maps to an unbounded text type in Postgres, so nothing stops a 10 MB string until you add a length limit. Types describe the shape of one value; constraints describe relationships between many values over time.

Another place they diverge is nullability across migrations. Suppose you add a required field `String` to a model that already has rows. Prisma Migrate will refuse or require a default, because the database cannot add a NOT NULL column to a non-empty table without a value for existing rows. But if you edit the schema without running a migration, your generated client will happily produce types that say the field is always present, while the actual table has no such column — and every query fails at runtime with a 'column does not exist' error. The types are only as truthful as the last successful migration.

The fix is to treat the schema file as the single source of truth and the generated types as a derived artifact, not the other way around. Run `prisma migrate dev` after every schema change, keep migrations in version control, and let CI run `prisma migrate deploy` against a real database before tests. If you ever find yourself editing generated types or casting with `as any` to silence a mismatch, that is a signal that the schema and the database have drifted apart. The type error is telling you something true about reality; suppressing it hides the drift rather than fixing it.

Finally, remember that Prisma types model the *shape of a query result*, not the *state of the database*. A `User` type with `email: string` says 'if a user row comes back, it has a string email' — it does not say the row exists, that the email is verified, or that it is unique. Those are invariants you enforce with database constraints, application logic, or both. Keeping that distinction clear prevents a whole category of bugs where developers trust the compiler to do the database's job.

## 中文

Prisma 會從你的 schema 生成 TypeScript 型別，而人很容易把這些型別當成「資料庫一定會照這樣做」的承諾。但它們不是同一個承諾。TypeScript 型別在執行時會被抹除——它們存在的目的，只是讓你的編輯器在你上線前先抱怨。資料庫的約束（NOT NULL、UNIQUE、CHECK、外鍵）則是在每一次寫入資料列時都被強制執行，不管是哪個 client 寫的。當這兩層不一致時，永遠是資料庫贏，而失敗會以執行時錯誤的形式出現——那個你的型別說「不可能發生」的錯誤。

經典例子：你的 schema 寫 `email String @unique`。Prisma 的型別會讓你傳入任何字串。但若兩個並行請求同時呼叫 `create({ data: { email: 'a@b.com' } })`，兩者都通過型別檢查、都通過 Prisma 的 client 端驗證，其中一個會撞上資料庫的唯一索引並拋出 `P2002` 錯誤。型別系統從未描述「這個值可能已經存在」，因為那不是單一值的屬性——那是資料列集合的屬性。同樣地，一個沒有 `@db.VarChar(n)` 的 `String` 欄位在 Postgres 上會對應到無長度上限的文字型別，所以在你加上長度限制之前，沒有東西能阻止一個 10 MB 的字串。型別描述的是單一值的形狀；約束描述的是許多值隨時間形成的關係。

另一個分歧點是跨遷移的可空性。假設你在一個已有資料列的模型上新增必填欄位 `String`。Prisma Migrate 會拒絕，或要求你提供預設值，因為資料庫無法在非空的資料表上加入 NOT NULL 欄位卻不給既有資料列一個值。但如果你改了 schema 卻沒跑遷移，生成出來的 client 會開心地產出「此欄位一定存在」的型別，而實際的資料表根本沒有這個欄位——然後每個查詢都在執行時以「欄位不存在」錯誤失敗。型別的真實程度，只等於最後一次成功遷移的程度。

解法是把 schema 檔當成唯一真相來源，把生成出來的型別當成衍生物，而不是反過來。每次改 schema 後跑 `prisma migrate dev`，把遷移檔納入版本控制，並讓 CI 在測試前對真實資料庫跑 `prisma migrate deploy`。如果你發現自己在改生成出來的型別，或用 `as any` 強制轉型來消掉不一致，那就是 schema 與資料庫已經漂移的訊號。那個型別錯誤是在告訴你某件關於現實的真話；壓掉它只是把漂移藏起來，並沒有修好。

最後，記住 Prisma 型別描述的是「查詢結果的形狀」，而不是「資料庫的狀態」。一個 `email: string` 的 `User` 型別說的是「如果有 user 資料列回來，它的 email 是字串」——它沒說這列存在、沒說 email 已驗證、也沒說它唯一。那些是你要用資料庫約束、應用邏輯或兩者一起來維護的不變式。把這個區別保持清楚，就能避免一整類「開發者以為編譯器會做資料庫的工作」的錯誤。

## Key Takeaway

Generated types describe the shape of a result, not the state of the database — constraints and migrations are what actually keep your data honest.

## Related Concepts
- Database constraints
- P2002 unique violation

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema] --> B[Generated Types]
    A --> C[Database Constraints]
    B --> D[Editor Type Check]
    D --> E[Runtime Write]
    C --> E
    E --> F{Constraint Violated}
    F --> G[Runtime Error]
    F --> H[Write Succeeds]
```
