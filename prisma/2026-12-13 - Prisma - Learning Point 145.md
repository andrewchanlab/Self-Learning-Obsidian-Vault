---
title: "2026-12-13 - Prisma - Learning Point 145"
tags:
  - learning
  - prisma
created: 2026-12-13
---

# Prisma's `$queryRaw` Result Types: Why Raw SQL Comes Back Untyped and How to Fix It

## English

When you call `prisma.$queryRaw`, Prisma returns rows as a plain array of objects whose TypeScript type is essentially `unknown[]` unless you tell it otherwise. This is not laziness — the client has no way to know what columns your SQL string selects, because that string is opaque to the type system. The generated types come from your schema, and a raw query can select anything at all: joins across tables, computed columns, aggregate functions, `CASE` expressions. So Prisma cannot infer the shape, and it hands you the data with a type you must narrow yourself.

The idiomatic fix is the tagged-template form: `prisma.$queryRaw<Array<{ id: number; name: string }>>\`SELECT id, name FROM "User"\``. The generic parameter is a promise you make to the compiler, and it is not checked at runtime. If your SQL returns `id` as a string but you declared it as `number`, TypeScript will happily compile and your code will misbehave at the boundary where it does arithmetic. This is the same trust relationship you have with `as` casts — useful, but a place where bugs hide. The safe habit is to keep raw queries small, wrap them in a named function, and validate the result if the query is complex enough that you might have gotten the shape wrong.

A subtler issue is column naming. Postgres folds unquoted identifiers to lowercase, so `SELECT id, createdAt FROM "User"` returns a column called `createdat`, not `createdAt`. Prisma does not rename raw results for you — it passes through whatever the driver reports. The fix is to quote the identifier (`"createdAt"`) or alias it (`createdAt AS "createdAt"`). This bites people migrating from ORM-built queries, where the column names matched the schema exactly. Raw SQL means raw column names.

A third trap is type representation. `NUMERIC`/`DECIMAL` columns come back as `Prisma.Decimal` objects, not numbers, even from raw queries. `BIGINT` comes back as `BigInt`. Timestamps come back as `Date`. JSON columns come back as parsed objects. Your generic type annotation must match what the driver actually returns, not what you wish it returned. If you declare `{ total: number }` for a `SUM(...)` over a `DECIMAL` column, you will get a `Decimal` at runtime and `total + 1` will do something surprising.

Finally, `$queryRaw` and `$queryRawUnsafe` differ in one crucial way: the tagged-template form parameterises interpolated values, so `\`WHERE id = ${id}\`` becomes a bind parameter and is safe from injection. `$queryRawUnsafe` takes a plain string and does not parameterise — it is for cases where the SQL is built dynamically and you have already validated it. Prefer the tagged form almost always; reach for `$queryRawUnsafe` only when the SQL structure itself (not just values) must vary, and treat every call as a security review point.

## 中文

當你呼叫 `prisma.$queryRaw` 時，Prisma 回傳的是一個普通物件陣列，其 TypeScript 型別基本上係 `unknown[]`，除非你另外告訴它。呢個唔係偷懶——client 根本冇辦法知道你嗰句 SQL 揀咗邊啲欄位，因為嗰條字串對型別系統嚟講係不透明嘅。生成嘅型別來自你嘅 schema，而 raw query 可以揀任何嘢：跨表 join、計算欄位、聚合函數、`CASE` 表達式。所以 Prisma 推斷唔到形狀，唯有將資料交畀你，型別要你自己收窄。

慣常嘅做法係用 tagged-template 形式：`prisma.$queryRaw<Array<{ id: number; name: string }>>\`SELECT id, name FROM "User"\``。嗰個 generic 參數係你對 compiler 嘅承諾，執行時唔會檢查。如果你嘅 SQL 將 `id` 回傳做字串但你宣告做 `number`，TypeScript 會照樣編譯通過，而你嘅程式碼會喺做算術嘅邊界度出錯。呢個同你用 `as` 轉型嘅信任關係一樣——有用，但係 bug 藏身之處。安全嘅習慣係將 raw query 保持細小、包裝成有名字嘅函數，如果查詢複雜到你可能搞錯形狀，就驗證一下結果。

更微妙嘅問題係欄位命名。Postgres 會將冇引號嘅識別碼摺成細寫，所以 `SELECT id, createdAt FROM "User"` 回傳嘅欄位叫 `createdat`，唔係 `createdAt`。Prisma 唔會幫你改 raw 結果嘅名——driver 報咩就傳咩。解法係加引號（`"createdAt"`）或者用 alias（`createdAt AS "createdAt"`）。由 ORM 砌出嚟嘅查詢搬過嚟嘅人最易中招，因為嗰時欄位名同 schema 完全一致。Raw SQL 就係 raw 欄位名。

第三個陷阱係型別表示。`NUMERIC`/`DECIMAL` 欄位會以 `Prisma.Decimal` 物件回傳，唔係數字，即使係 raw query 都一樣。`BIGINT` 會以 `BigInt` 回傳。時間戳會以 `Date` 回傳。JSON 欄位會以已解析嘅物件回傳。你嘅 generic 型別標註必須符合 driver 實際回傳嘅嘢，唔係你希望佢回傳嘅嘢。如果你為 `DECIMAL` 欄位上嘅 `SUM(...)` 宣告 `{ total: number }`，執行時你會攞到 `Decimal`，而 `total + 1` 會做出令人意外嘅事。

最後，`$queryRaw` 同 `$queryRawUnsafe` 有一個關鍵分別：tagged-template 形式會將插值參數化，所以 `\`WHERE id = ${id}\`` 會變成 bind parameter，免受注入攻擊。`$queryRawUnsafe` 收純字串，唔會參數化——用於 SQL 係動態砌出、而你已經驗證過嘅情況。幾乎所有情況都應該用 tagged 形式；只有當 SQL 結構本身（唔止值）必須變化時，先至動用 `$queryRawUnsafe`，並且將每次呼叫都當成安全審查點。

## Key Takeaway

Raw SQL bypasses Prisma's type inference entirely, so the generic you supply is an unchecked promise — keep raw queries small, quote your identifiers, and match your declared types to what the driver actually returns.

## Related Concepts
- TypedSQL and Raw Queries
- Prisma's Escaping Boundary

## Diagram
```mermaid
flowchart TD
    A[Call prisma queryRaw] --> B[SQL string opaque to types]
    B --> C[Result typed unknown array]
    C --> D[Add generic type parameter]
    D --> E[Compiler trusts your shape]
    E --> F[No runtime validation]
    F --> G[Column names pass through raw]
    G --> H[Values may differ from declared type]
```
