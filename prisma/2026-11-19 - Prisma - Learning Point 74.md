---
title: "2026-11-19 - Prisma - Learning Point 74"
tags:
  - learning
  - prisma
created: 2026-11-19
---

# Prisma's `$extends` Result Extensions: Computing Fields Without Leaving the Query

## English

A common shape in application code is: fetch a row, then compute a derived field in JavaScript, then return it to the caller. For example, you fetch a `User` with `firstName` and `lastName` and then build `displayName` in a mapper function. This works, but it means every call site must remember to run the mapper, and the type of the object changes between the database layer and the API layer. Prisma's client extensions — specifically `result` extensions inside `$extends` — let you attach that computation to the client itself, so `prisma.user.findMany()` returns objects that already include `displayName`, with the TypeScript type updated accordingly. The computation still runs in JavaScript, not in SQL, but it becomes part of the client's contract.

A result extension is declared with a `result` block keyed by model name, and inside it a `computed` object whose keys become new field names. Each computed field is a function receiving the row (typed as the model's payload) and returning a value. Because the extension is applied at `$extends` time, the returned client is a new type: `const xprisma = prisma.$extends({...})` and `xprisma.user.findMany()` is typed with the extra fields, while the original `prisma` is untouched. This is the key mental model — extensions do not mutate the base client, they produce a derived client whose type is the base type plus your additions. You can chain multiple `$extends` calls and the types compose.

The trade-off is important to understand. Client-side computed fields are not queryable: you cannot put `displayName` inside a `where` or `orderBy`, because the database has never heard of it. Prisma rejects a `where` on such a field at the type level, which is a good guardrail but can surprise people who assume extensions are like SQL views. They are not — they are a post-processing layer. If you need to filter or sort on a derived value, you have three options: a real column (possibly maintained by a trigger or by your application), a raw SQL query, or a database-level computed field. Since Prisma 6.2 the schema supports `@@computed` fields, which are real SQL expressions evaluated by the database — and those *are* queryable in `where` and `orderBy`.

There is also a performance consideration. Computed fields run once per returned row, in JavaScript, after the query resolves. For a `findMany` returning ten thousand rows, that is ten thousand function calls — usually cheap, but not free, and it happens on every query that selects the field. Because result extensions are applied lazily, the computation only runs if the field is present in the result (either by default selection or because you asked for it), so the cost is tied to what you actually select. If a computation is expensive — say, formatting a large nested structure — consider whether it belongs in a `select` with a narrower shape, or in a separate mapping step at the boundary of your application.

A practical use case is redaction and shaping for API responses: masking an email, formatting a `Decimal` into a display string, or collapsing a relation into a summary. Another is convenience: a `fullName` field that saves every call site from repeating a template literal. The rule of thumb is to use result extensions for presentation-shaped, cheap, non-queryable derivations, and to keep anything that must be filtered, sorted, or aggregated in the database where the query planner can help. Extensions are a way to make the client smarter about the shape of your data, not a way to move computation into the database.

## 中文

應用程式碼中常見的形狀是：取出一列資料，然後在 JavaScript 中計算一個衍生欄位，再回傳給呼叫方。例如你取出一個帶有 `firstName` 和 `lastName` 的 `User`，然後在對映函式中組出 `displayName`。這可行，但意味著每個呼叫點都必須記得執行該對映函式，而且物件型別在資料庫層與 API 層之間會改變。Prisma 的 client extensions —— 具體來說是 `$extends` 內的 `result` extension —— 讓你把這個計算附加到 client 本身，於是 `prisma.user.findMany()` 回傳的物件已包含 `displayName`，TypeScript 型別也相應更新。計算仍然在 JavaScript 中執行，而非在 SQL 中，但它成為 client 契約的一部分。

result extension 以模型名稱為鍵的 `result` 區塊宣告，裡面有一個 `computed` 物件，其鍵會成為新的欄位名稱。每個 computed 欄位是一個函式，接收該列（型別為該模型的 payload）並回傳一個值。因為 extension 是在 `$extends` 時套用，回傳的 client 是一個新型別：`const xprisma = prisma.$extends({...})`，而 `xprisma.user.findMany()` 的型別帶有額外欄位，原本的 `prisma` 則不受影響。這是關鍵的心智模型 —— extension 不會改動基礎 client，而是產生一個衍生 client，其型別是基礎型別加上你的新增。你可以串接多個 `$extends` 呼叫，型別會組合起來。

這個取捨很重要，必須理解。客戶端側的 computed 欄位不可查詢：你不能把 `displayName` 放進 `where` 或 `orderBy`，因為資料庫從未聽過它。Prisma 會在型別層面拒絕在這類欄位上使用 `where`，這是很好的護欄，但會令那些以為 extension 等同 SQL view 的人吃驚。它們不是 —— 它們是後處理層。如果你需要按衍生值篩選或排序，你有三個選項：一個真實欄位（可能由 trigger 或應用程式維護）、一段 raw SQL 查詢，或資料庫層級的 computed field。自 Prisma 6.2 起，schema 支援 `@@computed` 欄位，那是由資料庫求值的真正 SQL 運算式 —— 而這些*是*可以在 `where` 與 `orderBy` 中查詢的。

還有一個效能考量。Computed 欄位在查詢解析後，於 JavaScript 中對每個回傳的列執行一次。對於回傳一萬列的 `findMany`，那就是一萬次函式呼叫 —— 通常便宜，但並非免費，而且每次選取該欄位的查詢都會發生。因為 result extension 是惰性套用，只有在欄位出現在結果中時（無論是預設選取還是你主動要求）計算才會執行，所以成本與你實際選取的內容掛鉤。如果某個計算很昂貴 —— 比如格式化一個大型巢狀結構 —— 請考慮它是否應該放在形狀更窄的 `select` 中，或放在應用程式邊界的一個獨立對映步驟。

一個實用場景是為 API 回應做遮蔽與塑形：遮蔽電郵、把 `Decimal` 格式化為顯示字串，或把一個關聯壓縮成摘要。另一個是便利性：一個 `fullName` 欄位，讓每個呼叫點不必重複樣板字串。經驗法則是：把 result extension 用於呈現導向、便宜、不可查詢的衍生值；任何必須被篩選、排序或聚合的東西，都留在資料庫中，讓查詢規劃器幫忙。Extension 是讓 client 更瞭解你資料形狀的方法，而不是把計算搬進資料庫的方法。

## Key Takeaway

Result extensions attach computed, non-queryable fields to a derived client type — great for presentation shaping, useless for `where` or `orderBy`.

## Related Concepts
- Prisma `$extends` client extensions
- Presentation vs persistence layers

## Diagram
```mermaid
flowchart TD
    A[Base prisma client] --> B[Call extends with result block]
    B --> C[Derived xprisma client]
    C --> D[findMany returns rows]
    D --> E[Computed fields run in JS]
    E --> F[Objects include displayName]
    F --> G[Types include new fields]
    G --> H[Not usable in where or orderBy]
```
