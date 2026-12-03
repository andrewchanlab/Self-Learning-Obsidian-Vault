---
title: "2026-11-28 - Prisma - Learning Point 104"
tags:
  - learning
  - prisma
created: 2026-11-28
---

# Scoped Clients: Using `$extends` to Enforce Tenancy and Audit Rules Once

## English

Most real applications have rules that apply to every query on a model: "every read of `Invoice` must be scoped to the current tenant", "every write to `AuditLog` must stamp the acting user", "every query on `Patient` must exclude records the caller is not cleared for". Implementing these at each call site is a bug factory — one forgotten `where: { tenantId }` and you have a cross-tenant data leak. Prisma's client extensions (`$extends`) give you a place to encode these rules once, producing a derived client that behaves like the original but with the invariant baked in.

The mechanism is a query extension. You supply a function that receives `{ model, operation, args, query }` and returns a promise; you can inspect and rewrite `args` before calling `query(args)`, and you can post-process the result. A tenancy extension typically checks `model` against a set of tenant-scoped models and, for read operations, injects `args.where = { ...args.where, tenantId: currentTenant }`. For writes it injects `args.data = { ...args.data, tenantId: currentTenant }`. Because the extension wraps the query rather than the model method, it applies uniformly to `findMany`, `findFirst`, `update`, `count`, aggregates and nested reads, which is exactly what you want.

There are sharp edges worth knowing. Extensions compose in order, so if you stack a soft-delete extension and a tenancy extension, the order determines whether the tenant filter sees the soft-delete filter's injected `deletedAt: null` (usually harmless, but worth reasoning about). Extensions do not automatically apply to `$queryRaw` or `$executeRaw`, so raw SQL bypasses your invariants — that is a footgun and a reason to keep raw queries rare and reviewed. And `$extends` returns a new client object; the original is unchanged, which is good for isolation but means you must thread the scoped client through your code rather than relying on a global singleton.

A common pattern is to build the scoped client per request: read the tenant from the authenticated session, call `basePrisma.$extends(tenantExtension(tenantId))`, and put that client on the request context. Downstream code then simply calls `ctx.db.invoice.findMany()` and cannot forget the filter. For audit stamping, an extension can rewrite `create` and `update` args to include `createdBy` / `updatedBy`, and even push a row into an audit table — though for the audit row itself you may prefer an explicit call, since doing it inside an extension hides a write inside a read-shaped API.

Extensions are not a security boundary in the way row-level security in the database is: a determined developer can still call the base client, and a bug in the extension applies everywhere at once. Treat them as a strong default plus a code-review rule ("never import the base client outside the factory"), and consider database-level row security as defence in depth for the highest-risk tables. The value is that the invariant is written once, tested once, and visible in one file instead of scattered across hundreds of call sites.

## 中文

大多數真實應用都有適用於某個 model 上每一次查詢的規則：「每一次讀取 `Invoice` 都必須限定在目前的租戶」、「每一次寫入 `AuditLog` 都必須蓋上操作使用者」、「每一次查詢 `Patient` 都必須排除呼叫者無權存取的記錄」。在每個呼叫點實作這些規則是 bug 工廠——只要漏掉一個 `where: { tenantId }`，你就會有跨租戶的資料外洩。Prisma 的 client extension（`$extends`）給你一個地方，把這些規則一次編碼進去，產生一個衍生 client，行為跟原本一樣，但把不變數烘焙在裡面。

機制是 query extension。你提供一個函式，它收到 `{ model, operation, args, query }` 並回傳一個 promise；你可以在呼叫 `query(args)` 之前檢查並改寫 `args`，也可以後處理結果。租戶 extension 通常會拿 `model` 去比對一組受租戶限制的 model，對於讀取操作注入 `args.where = { ...args.where, tenantId: currentTenant }`；對於寫入則注入 `args.data = { ...args.data, tenantId: currentTenant }`。因為 extension 包住的是查詢本身而不是 model 方法，它會一致地套用到 `findMany`、`findFirst`、`update`、`count`、aggregate 以及巢狀讀取，這正是你要的。

有幾個尖角值得知道。Extension 會依序組合，所以如果你疊了一個 soft-delete extension 和一個租戶 extension，順序會決定租戶篩選是否看得到 soft-delete 注入的 `deletedAt: null`（通常無害，但值得想清楚）。Extension 不會自動套用到 `$queryRaw` 或 `$executeRaw`，所以原生 SQL 會繞過你的不變數——這是一把會打到自己腳的槍，也是把原生查詢保持稀少並經過審查的理由。而且 `$extends` 會回傳一個新的 client 物件；原本的不變，這對隔離很好，但意味著你必須把 scoped client 傳遞到你的程式各處，而不能依賴全域單例。

一個常見做法是每個請求建立一個 scoped client：從已驗證的 session 讀出租戶，呼叫 `basePrisma.$extends(tenantExtension(tenantId))`，把那個 client 放到請求 context 上。下游程式碼就只要呼叫 `ctx.db.invoice.findMany()`，不可能忘記篩選。至於稽核蓋章，extension 可以改寫 `create` 和 `update` 的 args 以包含 `createdBy` / `updatedBy`，甚至可以推一列進稽核表——不過稽核列本身你也許偏好用明確的呼叫，因為在 extension 裡做這件事，等於在一個看起來像讀取的 API 裡藏了一個寫入。

Extension 不是像資料庫的 row-level security 那樣的安全邊界：有心的開發者仍然可以呼叫 base client，而 extension 裡的一個 bug 會一次套用到所有地方。把它們當作強力的預設加上一條 code review 規則（「工廠之外永遠不要 import base client」），並考慮把資料庫層級的 row security 當作最高風險資料表的縱深防禦。價值在於：不變數只寫一次、只測一次，而且集中在一個檔案裡，而不是散落在數百個呼叫點。

## Key Takeaway

Query extensions let you bake cross-cutting invariants like tenancy and audit stamping into a derived client, so they are written once and cannot be forgotten — but they are a strong default, not a security boundary.

## Related Concepts
- Row-level security
- Multi-tenant architecture

## Diagram
```mermaid
flowchart TD
    A[Call site query] --> B[Extended client]
    B --> C[Query extension]
    C --> D[Inspect model and operation]
    D --> E[Rewrite args with tenant filter]
    E --> F[Call query args]
    F --> G[Post process result]
    G --> H[Return to caller]
```
