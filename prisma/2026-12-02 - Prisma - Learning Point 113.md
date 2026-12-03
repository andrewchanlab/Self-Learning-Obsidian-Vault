---
title: "2026-12-02 - Prisma - Learning Point 113"
tags:
  - learning
  - prisma
created: 2026-12-02
---

# Multi-Tenancy Patterns: One Schema, Many Customers

## English

Multi-tenancy means one deployed application serves many customers whose data must never leak into each other's queries. Prisma does not ship a built-in tenancy feature, but its schema and client give you two broad strategies, each with real trade-offs. The first is row-level tenancy: every table carries a `tenantId` column, and every query filters on it. The second is database-per-tenant: each customer gets its own database and its own client instance. Choosing between them is an architectural decision, not a Prisma setting.

Row-level tenancy is the common default because it is cheap to operate. Your schema stays single, migrations apply once, and a new customer is just a new row. The danger is that the filter is a convention, not an enforcement — a single `findMany()` missing its `where: { tenantId }` returns another customer's rows. Prisma's type system cannot catch this, because the column is optional in the filter like any other. Teams mitigate it by wrapping the client with `$extends`, producing a scoped client whose query methods inject the tenant filter automatically, and by forbidding direct use of the unscoped client outside a narrow data-access layer. This is the pattern that makes tenancy a property of the code rather than the discipline of the reviewer.

Database-per-tenant is heavier but isolates failures completely. A slow query for one customer cannot starve another's connections, a migration can be rolled out to a single tenant first, and a data-deletion request becomes dropping a database rather than a careful cascade. The cost is operational: you must manage hundreds or thousands of connection strings, run migrations across all of them, and handle the routing logic that maps an incoming request to the right client. Prisma supports this by letting you construct `PrismaClient` with an explicit `datasources` URL per tenant, but the client instance itself is not free — each holds a connection pool, so you usually cache instances rather than creating one per request.

A middle path is schema-per-tenant in databases that support schemas (Postgres, for example), where a tenant's tables live in a named schema. Prisma's `?schema=` parameter in the connection URL can point at different schemas, so the same generated client can serve different tenants by varying the URL. This gives stronger isolation than row-level filtering without the full cost of separate databases, at the price of more migration complexity.

Whichever you choose, the decision shapes everything downstream: how you audit access, how you back up and restore, how you onboard and offboard customers, and how you test. Prisma gives you the primitives — scoped clients, per-instance datasources, connection URL parameters — but the tenancy model is yours to design and enforce.

## 中文

多租戶是指一個部署的應用服務眾多客戶，而他們的資料絕不能洩漏到彼此的查詢中。Prisma 沒有內建租戶功能，但它的 schema 與 client 提供兩大策略，各有真實的取捨。第一種是行級租戶：每張表都帶一個 `tenantId` 欄位，每個查詢都依它過濾。第二種是一租戶一資料庫：每個客戶有自己的資料庫與自己的 client 例項。兩者之間的選擇是架構決策，不是 Prisma 的設定項。

行級租戶是常見的預設，因為營運成本低。schema 保持單一、遷移只跑一次、新客戶就只是一列新資料。危險在於過濾是慣例而非強制——一個漏了 `where: { tenantId }` 的 `findMany()` 就會回傳別的客戶的資料列。Prisma 的型別系統抓不到這點，因為該欄位在過濾條件中就像其他欄位一樣是選填的。團隊的緩解方式是用 `$extends` 包裝 client，產生一個作用域化的 client，其查詢方法會自動注入租戶過濾，並禁止在狹窄的資料存取層之外直接使用未作用域化的 client。這正是讓租戶成為程式碼屬性、而非審查者紀律的模式。

一租戶一資料庫較重，但能完全隔離故障。某客戶的慢查詢不會耗盡別人的連線、遷移可以先對單一租戶推出、資料刪除請求變成砍掉一個資料庫，而非小心翼翼的串聯刪除。代價是營運：你必須管理數百或數千條連線字串、對全部執行遷移、並處理把進來的請求對應到正確 client 的路由邏輯。Prisma 支援這點，方式是讓你為每個租戶以明確的 `datasources` URL 建構 `PrismaClient`，但 client 例項本身不是免費的——每個都持有連線池，所以你通常會快取例項，而不是每個請求建一個。

中間路線是在支援 schema 的資料庫（例如 Postgres）中做一租戶一 schema，租戶的表活在一個具名 schema 裡。Prisma 連線 URL 中的 `?schema=` 引數可以指向不同 schema，所以同一份產生的 client 只要改變 URL 就能服務不同租戶。這比行級過濾隔離更強，又不必付出獨立資料庫的全部成本，代價是遷移更複雜。

無論選哪一種，這個決定都會形塑下游一切：如何稽核存取、如何備份與還原、如何讓客戶上線與下線、以及如何測試。Prisma 給你的是原語——作用域化 client、每例項 datasource、連線 URL 引數——但租戶模型要由你設計與強制。

## Key Takeaway

Prisma gives you the building blocks for tenancy, but isolation is a design decision you must enforce in code, not a flag you turn on.

## Related Concepts
- Scoped Clients
- Connection Pooling

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B{Tenancy Strategy}
    B --> C[Row Level Tenancy]
    B --> D[Database Per Tenant]
    C --> E[Single Schema With tenantId Column]
    E --> F[Scoped Client Via extends]
    F --> G[Tenant Filter Injected Automatically]
    D --> H[Separate Database And Client Per Tenant]
    H --> I[Routing Maps Request To Client]
```
