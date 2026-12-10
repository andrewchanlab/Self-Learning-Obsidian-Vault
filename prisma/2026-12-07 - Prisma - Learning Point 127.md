---
title: "2026-12-07 - Prisma - Learning Point 127"
tags:
  - learning
  - prisma
created: 2026-12-07
---

# Prisma's `$use` Middleware vs `$extends`: Two Eras of Customisation

## English

Prisma Client has shipped two different mechanisms for intercepting queries, and understanding why one replaced the other teaches you a lot about how ORMs evolve. The older mechanism is `$use`, a method that takes a middleware function receiving `(params, next)` — you inspect `params.model`, `params.action` and `params.args`, optionally rewrite them, then call `next(params)` to continue the chain. This was Prisma's original answer to "how do I add logging, soft-delete filtering, or audit timestamps without touching every call site?" It works, but it has structural problems: middleware runs for every query including internal ones, it is not type-aware (the `params` object is loosely typed, so you lose the very type safety Prisma is famous for), and stacking many middlewares makes ordering ambiguous and debugging painful.

The newer mechanism is `$extends`, introduced as the client extensions system. It comes in several flavours: `$extends({ query: { ... } })` for wrapping query execution, `$extends({ result: { ... } })` for computing fields on results, `$extends({ model: { ... } })` for adding custom methods to a model, and `$extends({ client: { ... } })` for adding methods to the client itself. Crucially, query extensions receive a typed `query` argument where each model's operations are individually typed, and the result of an extension is a *new* client object rather than a mutation of the original. That last detail matters: extensions are composable and side-effect-free, so you can build a base client, derive an `withSoftDelete` client from it, and derive a `withAudit` client from that, all without the derived clients interfering with each other.

A concrete comparison: to filter out soft-deleted rows with `$use`, you would write middleware that checks `params.action === 'findMany'` and injects `params.args.where = { ...params.args.where, deletedAt: null }`. With `$extends`, you write a query extension that does the same thing but is scoped to specific models and operations, and the resulting client's types reflect that the extension exists. The extension approach also lets you return a modified *result* — for example, mapping a `Decimal` field to a plain number for a specific API surface — which `$use` cannot do cleanly because it only sees query params, not results.

The practical guidance is: if you find a codebase still using `$use`, it is likely older than the extensions API, and migration is worth considering. The migration is usually mechanical — logging middleware becomes a query extension, computed-field middleware becomes a result extension — but the payoff is real: typed arguments, composable clients, and no more wondering whether middleware A ran before middleware B. The one thing `$use` can do that extensions cannot is intercept *every* operation including raw queries at a single choke point; if you genuinely need that, `$use` remains available, but treat it as the escape hatch rather than the default.

One subtlety worth flagging: extensions create new client instances, and each instance carries its own internal state. If you derive a client inside a request handler, you are paying a small allocation cost per request; the common pattern is to derive once at module load and export the extended client. Also, extended clients can be extended further, but the type of the result grows with each layer, and very deep chains can slow down your editor's IntelliSense. Two or three layers is fine; ten is a smell that you should consolidate into a single extension.

## 中文

Prisma Client 先後提供過兩套攔截查詢的機制，理解為何新的一套取代舊的一套，會令你更明白 ORM 是如何演進的。舊機制是 `$use`，它接收一個 middleware 函式，該函式收到 `(params, next)`——你可以檢視 `params.model`、`params.action` 和 `params.args`，選擇性地改寫它們，然後呼叫 `next(params)` 繼續執行鏈。這是 Prisma 最初對「我如何在不改動每個呼叫點的情況下加入日誌、軟刪除過濾或審計時間戳？」這個問題的答案。它行得通，但有結構性問題：middleware 會對每個查詢執行（包括內部查詢），它不具型別感知（`params` 物件型別寬鬆，於是你失去了 Prisma 最著名的型別安全），而且疊加多個 middleware 會令執行順序含糊、除錯痛苦。

較新的機制是 `$extends`，屬於 client extensions 系統。它有幾種形式：`$extends({ query: { ... } })` 用來包裝查詢執行，`$extends({ result: { ... } })` 用來在結果上計算欄位，`$extends({ model: { ... } })` 用來為某個 model 加入自訂方法，`$extends({ client: { ... } })` 用來為 client 本身加入方法。關鍵在於，query extension 收到的 `query` 引數是有型別的，每個 model 的操作都獨立有型別，而 extension 的結果是一個*新*的 client 物件，而不是改動原本的 client。最後這點很重要：extension 可組合且無副作用，所以你可以建立一個基礎 client，從它衍生出 `withSoftDelete` client，再從中衍生出 `withAudit` client，全部互不幹擾。

具體比較：用 `$use` 過濾軟刪除的資料列，你會寫 middleware 檢查 `params.action === 'findMany'`，然後注入 `params.args.where = { ...params.args.where, deletedAt: null }`。用 `$extends`，你寫一個 query extension 做同一件事，但可限定於特定 model 和操作，而且衍生出來的 client 型別會反映這個 extension 的存在。extension 方法亦讓你可以回傳修改過的*結果*——例如為某個 API 介面把 `Decimal` 欄位對映成普通數字——這是 `$use` 做不到的，因為它只看得到查詢引數，看不到結果。

實務指引是：如果你發現某個程式碼庫仍用 `$use`，它很可能比 extensions API 更舊，值得考慮遷移。遷移通常很機械化——日誌 middleware 變成 query extension，計算欄位 middleware 變成 result extension——但回報很實在：有型別的引數、可組合的 client，不必再猜 middleware A 是否先於 B 執行。`$use` 唯一做得到而 extension 做不到的，是在單一樽頸點攔截*所有*操作，包括原始查詢；如果你真的需要，`$use` 仍然可用，但應視它為逃生門而非預設做法。

一點值得注意的細節：extension 會建立新的 client 例項，每個例項都有自己的內部狀態。如果你在 request handler 內衍生 client，每個請求都要付一點分配成本；常見做法是在模組載入時衍生一次然後匯出該延伸 client。另外，延伸過的 client 可以再延伸，但結果型別會隨每層增長，太深的鏈會拖慢編輯器的 IntelliSense。兩三層沒問題；十層就是一個訊號，提示你應該整合成單一 extension。

## Key Takeaway

`$use` middleware is the legacy interception mechanism with loose typing and global reach, while `$extends` is the typed, composable replacement — prefer extensions and treat `$use` as an escape hatch.

## Related Concepts
- Client Extensions
- Query Middleware

## Diagram
```mermaid
flowchart TD
    A[Start with base Prisma Client] --> B[Choose customisation mechanism]
    B --> C[Old way use middleware]
    B --> D[New way extends client]
    C --> E[params and next loosely typed]
    E --> F[Mutates single client chain]
    D --> G[Typed query per model]
    G --> H[Returns new derived client]
    H --> I[Composable and side effect free]
```
