---
title: "2026-11-23 - NestJS - Learning Point 86"
tags:
  - learning
  - nestjs
created: 2026-11-23
---

# Soft Delete, Pagination and the Repository Abstraction in Practice

## English

Most NestJS tutorials show a repository with `find()` and `save()`, but real applications need three things that shape how you design the data layer: soft deletes, pagination, and a stable contract between service and ORM. A soft delete means marking a row as deleted (for example setting a `deletedAt` timestamp) instead of removing it, so you keep history and can restore data. TypeORM supports this natively with `@DeleteDateColumn()`; queries then automatically exclude soft-deleted rows unless you call `withDeleted()`. Prisma has no built-in soft delete, so you implement it yourself: add a `deletedAt` column, and either filter in every query or wrap Prisma in a custom service that injects the filter. The trade-off is real: TypeORM's magic can surprise you (a raw query bypasses the filter), while Prisma's explicit approach forces you to be honest about every query.

Pagination is where abstractions leak most. Offset pagination (`skip`/`take` in TypeORM, `skip`/`take` in Prisma) is easy but degrades on large tables because the database must scan and discard rows, and results can shift when new rows are inserted between pages. Cursor pagination (also called keyset pagination) uses a stable ordering key, usually `(createdAt, id)`, and asks for rows after the last seen value. It stays fast at any depth and never duplicates or skips rows under concurrent writes, but you cannot jump to page 47 directly. Choose offset for admin tables with modest sizes and cursor for feeds, timelines, or anything that grows unbounded.

A useful pattern is to define a pagination DTO once, shared across modules, with `limit` (bounded, say 1–100), a `cursor` string, and optional filters. The service returns a shaped result: `{ items, nextCursor }`. The controller never touches the ORM. This keeps the HTTP contract stable even if you swap TypeORM for Prisma later — the controller and DTOs do not change, only the repository implementation does. That is the whole point of the repository pattern: the service depends on an interface, not on a specific ORM.

One subtlety: transactions. If a write touches two tables, wrap it in a transaction (`dataSource.transaction()` in TypeORM, `prisma.$transaction()` in Prisma). Do not pass a transaction-scoped client into a repository that expects the global one — you will silently write outside the transaction. A common fix is to pass the transaction client as an optional argument to repository methods, or to accept a callback that receives the client. Either way, the boundary must be explicit, because the ORM will not warn you.

Finally, think about soft-delete semantics for uniqueness. If `email` is unique and a user is soft-deleted, can a new user register with the same email? In Postgres you can create a partial unique index (`WHERE deleted_at IS NULL`) so only live rows are constrained. This kind of decision belongs in a migration, not in application code, and it is exactly the sort of thing a repository abstraction should hide from the service layer.

## 中文

大部分 NestJS 教學只示範 repository 的 `find()` 同 `save()`，但真實應用需要三樣嘢去塑造你點設計資料層：軟刪除、分頁，同埋 service 與 ORM 之間穩定嘅契約。軟刪除即係將一行標記為已刪除（例如設定 `deletedAt` 時間戳），而唔係真正移除，咁你就可以保留歷史、可以還原。TypeORM 原生支援，用 `@DeleteDateColumn()`；查詢會自動排除已軟刪除嘅行，除非你叫 `withDeleted()`。Prisma 冇內建軟刪除，所以要自己實現：加一個 `deletedAt` 欄位，然後要麼每個查詢都自己過濾，要麼用一個自訂 service 包住 Prisma 自動注入過濾。呢個取捨係真實存在嘅：TypeORM 嘅魔法會令你意外（raw query 會繞過過濾），而 Prisma 嘅顯式做法就逼你對每個查詢誠實。

分頁係抽象最容易漏水嘅地方。Offset 分頁（TypeORM 嘅 `skip`/`take`、Prisma 嘅 `skip`/`take`）簡單，但喺大表上會退化，因為資料庫要掃描並丟棄行，而且喺翻頁之間有新行插入時結果會位移。Cursor 分頁（又叫 keyset 分頁）用一個穩定排序鍵，通常係 `(createdAt, id)`，要求「喺最後見到嘅值之後」嘅行。佢喺任何深度都保持快，並且喺並發寫入下唔會重複或漏行，但你就唔可以直接跳去第 47 頁。管理後臺嘅表如果規模中等，用 offset 就夠；feed、時間線、或者任何無上限增長嘅嘢，就用 cursor。

一個好用嘅模式係：定義一個分頁 DTO 一次，跨模組共用，入面有 `limit`（有上限，例如 1–100）、一個 `cursor` 字串、同可選嘅過濾條件。Service 回傳一個有形狀嘅結果：`{ items, nextCursor }`。Controller 永遠唔掂 ORM。咁樣就算你日後由 TypeORM 換成 Prisma，HTTP 契約都保持穩定——controller 同 DTO 唔變，只有 repository 實現變。呢個就係 repository pattern 嘅重點：service 依賴一個介面，而唔係依賴某個特定 ORM。

有個微妙位：交易。如果一個寫入掂到兩張表，就要包喺交易入面（TypeORM 用 `dataSource.transaction()`，Prisma 用 `prisma.$transaction()`）。唔好將一個交易範圍內嘅 client 傳入一個預期用全域性 client 嘅 repository——你會喺交易之外靜靜地寫入。常見嘅修正係將交易 client 作為可選引數傳入 repository 方法，或者接受一個會收到 client 嘅 callback。無論邊種做法，邊界都要顯式，因為 ORM 唔會警告你。

最後，要諗軟刪除對唯一性嘅語義。如果 `email` 係唯一，而一個使用者被軟刪除，新使用者可唔可以用同一個 email 註冊？喺 Postgres 你可以建立一個部分唯一索引（`WHERE deleted_at IS NULL`），令只有活著嘅行受約束。呢類決定屬於 migration，唔屬於應用程式碼，而呢個正正係 repository 抽象應該對 service 層隱藏嘅嘢。

## Key Takeaway

Design your data layer around soft deletes, cursor pagination and an explicit transaction boundary so the service layer never depends on ORM quirks.

## Related Concepts
- Repository pattern
- Keyset pagination

## Diagram
```mermaid
flowchart TD
    A[Request arrives at controller] --> B[Controller parses pagination DTO]
    B --> C[Service calls repository]
    C --> D{Soft delete filter}
    D -->|active rows only| E{Pagination strategy}
    D -->|include deleted| E
    E -->|offset| F[Skip and take query]
    E -->|cursor| G[Keyset query after last key]
    F --> H[Repository returns items and nextCursor]
    G --> H
    H --> I[Service shapes result for client]
```
