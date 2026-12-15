---
title: "2026-12-15 - Prisma - Learning Point 151"
tags:
  - learning
  - prisma
created: 2026-12-15
---

# Prisma's Query Object: The Intermediate Representation You Never See

## English

When you call `prisma.user.findMany({ where: { email: { endsWith: '@acme.com' } }, take: 20 })`, the client does not immediately build a SQL string. It first assembles an internal document — a tree of plain objects describing the operation, the model, the filters, the selection shape, the ordering and the pagination. Think of it as a request form that gets filled in before anyone talks to the database. This intermediate representation is what the query compiler consumes: it validates the shape against your schema, resolves relations, decides which columns to select, and only then produces a query. Understanding that there is a middle layer explains several behaviours that otherwise look mysterious.

The first consequence is that errors come in two distinct flavours. A malformed call — a field name that does not exist, an operator applied to the wrong type — is rejected before any network traffic happens, because the intermediate document fails validation against the schema. A query that is perfectly valid but violates a database rule (a unique constraint, a foreign key, a check constraint) only fails after the database has spoken. If you ever wonder why a typo in a field name costs you nothing while a duplicate email costs you a round trip, this is why: one is caught on the client side of the boundary, the other on the server side.

The second consequence is that the intermediate representation is where features like result extensions and computed fields attach. When you extend the client to add a derived field, you are not editing SQL; you are registering a function that runs over the result of the query after it returns, or that contributes to the selection shape. That is why computed fields cannot be used in a `where` clause — by the time the value exists, the filtering has already happened in the database. The same logic explains why a filter on a relation's aggregate is expressed with a dedicated relation filter rather than by comparing against a computed property.

A practical way to build intuition is to turn on query logging and compare what you wrote with what came out. You will notice that `select` and `include` change the emitted SQL columns, that `take` becomes a limit, and that a nested write becomes several statements wrapped in one transaction. The mapping is rarely one-to-one, but it is always traceable. Treating the query object as a first-class idea — an explicit description of intent that is later compiled — makes the ORM feel less like magic and more like a compiler you can reason about.

## 中文

當你呼叫 `prisma.user.findMany({ where: { email: { endsWith: '@acme.com' } }, take: 20 })` 時，Client 並不會立刻組出一條 SQL 字串。它首先會組裝一份內部檔案——一棵由普通物件構成的樹，描述這次操作、涉及的模型、過濾條件、選取形狀、排序與分頁。你可以把它想像成一張在跟資料庫對話之前先填好的申請表。這份中間表示（intermediate representation）正是查詢編譯器所消費的東西：它會對照你的 schema 驗證形狀、解析關聯、決定要選哪些欄位，然後才產生查詢。明白中間有這麼一層，就能解釋很多本來看似神秘的現象。

第一個後果是：錯誤會分成兩種截然不同的型別。一個格式錯誤的呼叫——欄位名稱不存在、運運算元套用在錯誤的型別上——會在沒有任何網路流量發生之前就被拒絕，因為那份中間檔案無法透過 schema 驗證。而一個完全合法、但違反資料庫規則的查詢（唯一約束、外來鍵、檢查約束），則要等資料庫開口之後才會失敗。如果你曾疑惑為何欄位名打錯字不用付任何代價，而重複的電郵卻要花你一個來回，原因就在這裡：一個在邊界的使用者端被抓到，另一個在伺服器端被抓到。

第二個後果是：結果擴充套件與計算欄位這類功能，正是掛接在這份中間表示之上。當你擴充套件 Client 去加一個衍生欄位時，你並不是在改 SQL；你是在註冊一個函式，讓它在查詢結果返回之後對結果執行，或者讓它參與選取形狀的構成。這就解釋了為何計算欄位不能用在 `where` 子句裡——等到那個值存在的時候，過濾早已在資料庫裡完成了。同樣的邏輯也解釋了為何針對關聯聚合的過濾要用專門的關聯過濾器表達，而不是拿某個計算屬性去比較。

建立直覺的實用方法是開啟查詢日誌，把你寫的東西和吐出來的東西對照。你會留意到 `select` 與 `include` 改變了發出的 SQL 欄位、`take` 變成了 limit、而一次巢狀寫入則變成幾條語句被包在同一個交易裡。這種對應很少是一對一的，但永遠可以追溯。把查詢物件當成一個一等概念——一份明確描述意圖、之後才被編譯的說明——會讓 ORM 感覺不那麼像魔法，而更像一個你可以推理的編譯器。

## Key Takeaway

Every Prisma call is first compiled into a schema-validated intermediate query object, which is why client-side validation errors and database-side constraint errors are fundamentally different events.

## Related Concepts
- Query compilation pipeline
- Schema validation

## Diagram
```mermaid
flowchart TD
A[Prisma Client Call] --> B[Build Query Object]
B --> C[Intermediate Document]
C --> D[Validate Against Schema]
D --> E[Query Compiler]
E --> F[SQL Query]
F --> G[Database]
D --> H[Client Side Error]
G --> I[Database Error]
```
