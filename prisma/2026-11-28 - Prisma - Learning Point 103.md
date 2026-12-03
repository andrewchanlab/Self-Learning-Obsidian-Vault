---
title: "2026-11-28 - Prisma - Learning Point 103"
tags:
  - learning
  - prisma
created: 2026-11-28
---

# Prisma's Data Model vs Your Domain Model: The Translation Layer You Write Yourself

## English

A Prisma model is a description of a table, not a description of your application's idea of a thing. The difference sounds philosophical until you hit it: a `User` row with `email`, `passwordHash` and `deletedAt` is a database record, but the `User` your API returns probably has no password hash, has a computed `displayName`, and may not exist at all if `deletedAt` is set. Prisma will happily hand you the raw row; deciding what the domain object looks like is your job. This is the classic repository or mapper pattern, and Prisma does not impose it — it just makes the temptation to skip it very strong, because the generated types are so convenient that people pass `Prisma.UserGetPayload<...>` straight into their controllers and call it a day.

The cost of skipping the layer shows up in two places. First, schema changes leak outward: rename a column with `@map` and your API response shape changes; add an internal `internalNotes` field and it appears in your JSON unless every `select` remembers to exclude it. Second, business rules that are not expressible in SQL ("an order is 'overdue' if it is unpaid and more than 14 days old, unless the customer is on a payment plan") have nowhere to live except scattered across query call sites. A thin mapper function per aggregate — `toOrderDto(row)` — gives those rules a home and keeps the Prisma types at the boundary.

A practical pattern is to keep the Prisma Client usage inside a data-access module and export plain TypeScript types that you own. The mapper can do the boring work: flatten `row.customer.name` into `customerName`, convert `Prisma.Decimal` to a string, turn `Date` into an ISO string, drop `passwordHash`. Then your service layer and your tests speak the domain language, and the ORM is an implementation detail you can swap or mock. The mapper is also the natural place to attach `@map`-style translation for legacy column names, so the rest of the codebase never sees `usr_eml_addr`.

One subtle benefit: mappers make `select` and `include` decisions explicit. If `toOrderDto` needs `customer.name`, the query that feeds it must select `customer: { select: { name: true } }`. This turns over-fetching from an invisible habit into a visible dependency, and it makes the cost of adding a field to a response obvious in code review. It also means the DTO shape is the contract, not the schema — so a migration that adds a column does not automatically change your API.

The trade-off is boilerplate, and it is real. For a small internal tool, passing Prisma rows around is fine. The rule of thumb: as soon as the same model is read by more than one consumer (an HTTP handler, a background job, a report), or as soon as a field exists that should never leave the server, write the mapper. It is cheaper to add it on day one than to retrofit it after a leak.

## 中文

Prisma 的 model 是資料表的描述，不是你的應用程式對某個「東西」的理解。這個差別聽起來很哲學，直到你撞上它為止：一筆 `User` 資料有 `email`、`passwordHash`、`deletedAt`，那是資料庫記錄；但你的 API 回傳的 `User` 大概沒有密碼雜湊、有一個計算出來的 `displayName`，而且如果 `deletedAt` 有值，它可能根本不存在。Prisma 會很樂意把原始資料列交給你；決定領域物件長什麼樣子是你的工作。這就是經典的 repository 或 mapper 模式，Prisma 不會強迫你這樣做——它只是讓「跳過這一層」的誘惑非常大，因為生成的型別太方便，以至於很多人直接把 `Prisma.UserGetPayload<...>` 傳進 controller，然後就收工了。

跳過這一層的代價會出現在兩個地方。第一，schema 的變動會往外漏：用 `@map` 改一個欄位名稱，你的 API 回應形狀就跟著變；加一個內部的 `internalNotes` 欄位，除非每個 `select` 都記得排除，否則它就會出現在 JSON 裡。第二，無法用 SQL 表達的商業規則（「一張訂單在未付款且超過 14 天時算逾期，除非客戶在分期付款方案中」）無處可放，只能散落在各個查詢呼叫點。每個 aggregate 一個薄薄的 mapper 函式——`toOrderDto(row)`——就給了這些規則一個家，並把 Prisma 的型別留在邊界上。

一個實用的做法是把 Prisma Client 的使用關在 data-access 模組裡，並匯出你自己擁有的純 TypeScript 型別。mapper 可以做那些無聊的工作：把 `row.customer.name` 攤平成 `customerName`、把 `Prisma.Decimal` 轉成字串、把 `Date` 轉成 ISO 字串、丟掉 `passwordHash`。這麼一來，你的 service 層和測試就用領域語言說話，而 ORM 只是一個你可以替換或 mock 的實作細節。mapper 也是處理舊有欄位名稱翻譯的自然場所，讓程式庫其餘部分永遠不會看到 `usr_eml_addr` 這種東西。

一個微妙的好處是：mapper 讓 `select` 和 `include` 的決定變得明確。如果 `toOrderDto` 需要 `customer.name`，餵給它的查詢就必須 select `customer: { select: { name: true } }`。這把「過度抓取」從一個看不見的習慣，變成一個看得見的依賴，也讓「在回應裡加一個欄位」的成本在 code review 時顯而易見。它同時也意味著 DTO 的形狀才是契約，而不是 schema——所以一個新增欄位的 migration 不會自動改變你的 API。

取捨是樣板程式碼，而且這是真的。對小型內部工具來說，直接傳 Prisma 的資料列沒問題。經驗法則是：一旦同一個 model 被超過一個消費者讀取（HTTP handler、背景工作、報表），或者一旦存在一個永遠不該離開伺服器的欄位，就寫 mapper。第一天就加上它，比事後補救便宜得多。

## Key Takeaway

Prisma models describe tables, not your domain; a thin mapper layer keeps schema changes from leaking into your API and gives business rules a home.

## Related Concepts
- Repository pattern
- Data Transfer Objects

## Diagram
```mermaid
flowchart TD
    DB[Database Table] --> PC[Prisma Client Row]
    PC --> DA[Data Access Module]
    DA --> MAP[Mapper Function]
    MAP --> DOM[Domain Object]
    DOM --> SVC[Service Layer]
    SVC --> API[API Response]
    MAP --> RULES[Business Rules]
```
