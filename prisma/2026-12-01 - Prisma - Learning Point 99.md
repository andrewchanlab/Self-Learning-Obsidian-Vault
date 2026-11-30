---
title: "2026-12-01 - Prisma - Learning Point 99"
tags:
  - learning
  - prisma
created: 2026-12-01
---

# Using Prisma as a Library, Not a Framework: Where It Belongs in Your Code

## English

It is easy to drift into treating Prisma as the centre of the application. A route handler imports `prisma` directly, builds a query inline, and returns the result. That works until the same query is needed in a background job, a CLI script, or a test, and now the query is copy-pasted in three places. The alternative is to treat Prisma as a library: one module owns the client, exposes functions that return domain-shaped data, and everything else calls those functions. The ORM becomes an implementation detail rather than the shape of your code.

A useful pattern is a thin repository layer, not because repositories are fashionable but because they give you a seam. A function like `getActiveSubscriptions(userId)` can internally use `prisma.subscription.findMany` with the right `where` and `select`, and callers never see Prisma types. This pays off in three concrete ways. First, when a query needs a raw SQL rewrite for performance, callers are unaffected. Second, tests can substitute a fake repository without spinning up a database for every unit test. Third, the return type can be a plain domain object, decoupled from the generated Prisma types, so a schema change does not ripple through the whole codebase.

That last point deserves care. Prisma's generated types are excellent for the layer that talks to the database, but leaking them upward couples your business logic to the schema. A `User` type from Prisma includes every column, including ones you never want to expose. Mapping to a smaller domain type at the repository boundary is a small cost that prevents accidental exposure and makes refactoring the schema less frightening. It also forces you to decide which fields you actually need, which usually improves the query itself.

The transaction boundary is the trickiest part of this layering. If a business operation needs two repository calls to be atomic, the repository functions must accept a transaction client so they can join the same transaction. A common signature is `fn(tx: Prisma.TransactionClient, ...args)`, with a convenience wrapper that passes the global client when no transaction is active. This keeps atomicity explicit and stops a stray import of the global client from silently escaping the transaction. It is a small amount of plumbing that prevents a whole class of consistency bugs.

None of this is Prisma-specific advice; it is the general shape of keeping a database library at arm's length. The reason it matters here is that Prisma's ergonomics are so good that it invites direct use everywhere. Resisting that invitation in the places that matter — transactions, domain types, and test seams — is what makes the codebase survive a schema change or a performance crisis without a rewrite.

## 中文

很容易不小心把 Prisma 當成應用程式的中心。路由處理器直接 import `prisma`、在裡面即時組出查詢、回傳結果。這在只有一處使用時沒問題，直到同一個查詢在背景任務、CLI 腳本或測試裡也需要，於是查詢被複製到三個地方。替代做法是把 Prisma 當成函式庫：由一個模組擁有 client、對外暴露回傳領域形狀資料的函式，其他一切呼叫這些函式。ORM 於是變成實作細節，而不是你程式碼的形狀。

一個有用的模式是薄薄的 repository 層，不是因為 repository 很時髦，而是因為它給你一個接縫。像 `getActiveSubscriptions(userId)` 這樣的函式，內部可以用正確的 `where` 與 `select` 呼叫 `prisma.subscription.findMany`，而呼叫者從不看見 Prisma 型別。這在三個具體面向上有回報。第一，當某查詢為了效能需要改寫成原生 SQL，呼叫者不受影響。第二，測試可以替換成假的 repository，不必為每個單元測試啟動資料庫。第三，回傳型別可以是純粹的領域物件，與產生的 Prisma 型別解耦，所以 schema 變更不會漣漪到整個程式庫。

最後一點值得謹慎處理。Prisma 產生的型別對於與資料庫對話的那一層非常出色，但把它們往上洩漏，會讓你的業務邏輯與 schema 耦合。Prisma 的 `User` 型別包含每一欄，包括你從不想曝露的那些。在 repository 邊界映射成更小的領域型別，是一點小成本，卻能防止意外曝露，也讓重構 schema 不那麼可怕。它同時強迫你決定實際需要哪些欄位，而這通常會改善查詢本身。

交易邊界是這層分層中最棘手的一環。如果一個業務操作需要兩個 repository 呼叫保持原子性，這些 repository 函式必須接受交易 client，才能加入同一個交易。常見的簽名是 `fn(tx: Prisma.TransactionClient, ...args)`，並搭配一個便利包裝，在沒有進行中交易時傳入全域 client。這讓原子性保持明確，也阻止不小心 import 全域 client 的程式碼悄悄逃出交易。這是一點點管線工程，卻能防止一整類一致性 bug。

這些都不是 Prisma 專屬的建議，而是把資料庫函式庫保持在手臂長度之外的一般形狀。在這裡特別重要的原因是，Prisma 的人體工學太好，以至於它到處邀請你直接使用。在真正要緊的地方——交易、領域型別、測試接縫——抵抗這個邀請，正是讓程式庫能撐過一次 schema 變更或效能危機而不必重寫的關鍵。

## Key Takeaway

Keep Prisma at arm's length behind a thin repository layer so schema changes, transaction boundaries, and tests stay manageable.

## Related Concepts
- Where Prisma fits in a layered architecture
- The Prisma Client lifecycle

## Diagram
```mermaid
flowchart TD
    A[Route Handler] --> B[Repository Functions]
    C[Background Job] --> B
    D[CLI Script] --> B
    E[Test] --> B
    B --> F[Prisma Client]
    F --> G[Database]
    B --> H[Domain Types]
```
