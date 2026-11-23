---
title: "2026-11-19 - Prisma - Learning Point 73"
tags:
  - learning
  - prisma
created: 2026-11-19
---

# Prisma's Null Semantics: Three-Valued Logic and the `null` Filter Traps

## English

SQL does not have a boolean world with two values; it has three: true, false and unknown. Any comparison against NULL yields unknown, and `WHERE` only keeps rows where the predicate is true, so `WHERE email = NULL` returns nothing at all — you must write `WHERE email IS NULL`. Prisma inherits this, but it gives you a friendlier surface that hides the trap only partly. In Prisma Client, `where: { email: null }` is translated into `IS NULL`, so writing `null` as a filter value does the right thing. The confusion starts when you want the opposite: `where: { NOT: { email: null } }` looks like it should mean "email is not null", but the generated SQL is `NOT (email IS NULL)`, which is fine — however `where: { email: { not: null } }` on a nullable field is a different code path and is worth checking in the query log rather than assuming.

The deeper trap is comparisons on nullable columns. Suppose `score` is `Int?` and you write `where: { score: { gt: 10 } }`. Rows where `score` is NULL evaluate `NULL > 10` to unknown, so they are silently dropped — which is usually what you want, but if you then compute an average in JavaScript over the returned rows, you have quietly changed the population you are averaging. The same happens with `notIn`, `lt`, and `equals` on nullable fields. Prisma's type system will not warn you, because from TypeScript's point of view `score` is either `number` or `null` and both are legal inputs to `gt`.

A second subtlety is that Prisma distinguishes between `null` and `undefined` in filter objects. Passing `undefined` for a field means "do not filter on this field at all" — it is as if the key were absent. Passing `null` means "match rows where this column is NULL". This is enormously convenient for building dynamic filters, because you can spread an object of optional conditions and any `undefined` values simply disappear. But it also means a bug where a variable should have been `null` but is `undefined` will produce a query that matches everything instead of nothing, and vice versa. When a filter feels like it is being ignored, log the actual argument object before it hits the client.

Sorting has its own NULL story. Different databases disagree about where NULLs sort: PostgreSQL treats NULL as larger than any value by default (so `ORDER BY score DESC` puts NULLs first, `ASC` puts them last), while MySQL and SQLite place NULLs first in ascending order. Prisma exposes `nulls: 'first' | 'last'` in `orderBy` for databases that support it, but not every connector does, so a pagination query that relies on NULL ordering can behave differently across your dev SQLite file and your production PostgreSQL instance. If stable pagination matters, exclude NULLs with an explicit filter rather than depending on sort order.

Finally, remember that `NULL` in SQL is not the empty string and not zero. A `String?` column containing `''` is not null, and `where: { name: { equals: '' } }` will match it while `where: { name: null }` will not. Prisma does not normalise these for you. The practical rule: whenever a field is optional in your schema, decide explicitly at the query site whether you mean "any value", "a value", or "no value", and write the filter that says so — then read the generated SQL once to confirm it says what you meant.

## 中文

SQL 並不是一個只有真與假的布林世界，而是三值：true、false 和 unknown。任何與 NULL 的比較都會得出 unknown，而 `WHERE` 只保留判斷結果為 true 的列，所以 `WHERE email = NULL` 一行都拿不到 —— 你必須寫 `WHERE email IS NULL`。Prisma 繼承了這個行為，但它提供的介面較友善，只把陷阱藏起一部分。在 Prisma Client 裡，`where: { email: null }` 會被翻譯成 `IS NULL`，所以把 `null` 當作篩選值來寫是正確做法。混淆始於你想要相反結果的時候：`where: { NOT: { email: null } }` 看起來應該代表「email 不是 null」，產生的 SQL 是 `NOT (email IS NULL)`，這沒有問題；但在可為 null 的欄位上，`where: { email: { not: null } }` 走的是另一條程式路徑，值得查看查詢日誌確認，而不是憑假設。

更深的陷阱在於可為 null 欄位上的比較。假設 `score` 是 `Int?`，你寫 `where: { score: { gt: 10 } }`。`score` 為 NULL 的列會令 `NULL > 10` 得出 unknown，於是它們被靜靜丟棄 —— 這通常正是你想要的，但如果你之後在 JavaScript 中對回傳的列計算平均值，你已經悄悄改變了被平均的母體。`notIn`、`lt`，以及可為 null 欄位上的 `equals` 都有同樣情況。Prisma 的型別系統不會警告你，因為從 TypeScript 的角度看，`score` 要麼是 `number` 要麼是 `null`，兩者都是 `gt` 的合法輸入。

第二個微妙之處，是 Prisma 在篩選物件中區分 `null` 與 `undefined`。為某欄位傳入 `undefined` 代表「完全不要用這個欄位篩選」—— 等同於該鍵不存在。傳入 `null` 則代表「匹配此欄位為 NULL 的列」。這對於建立動態篩選極為方便，因為你可以展開一個包含可選條件的物件，任何 `undefined` 值都會自然消失。但這也意味著：如果某個變數本應是 `null` 卻成了 `undefined`，產生的查詢會匹配全部而非零列，反之亦然。當你覺得某個篩選好像被忽略了，請在參數進入 client 之前先把實際的參數物件記錄下來。

排序也有它自己的 NULL 故事。不同資料庫對 NULL 排序位置的看法不一致：PostgreSQL 預設把 NULL 視為比任何值都大（所以 `ORDER BY score DESC` 會把 NULL 排在最前，`ASC` 則排在最後），而 MySQL 與 SQLite 在升序時把 NULL 排在最前。Prisma 在支援的資料庫上於 `orderBy` 提供 `nulls: 'first' | 'last'`，但並非每個 connector 都支援，所以依賴 NULL 排序的分頁查詢，在你的開發用 SQLite 檔案與正式環境 PostgreSQL 上可能行為不同。若穩定分頁很重要，請用明確的篩選排除 NULL，而不是依賴排序結果。

最後，記住 SQL 中的 `NULL` 既不是空字串也不是零。一個 `String?` 欄位存著 `''` 並不是 null，`where: { name: { equals: '' } }` 會匹配它，而 `where: { name: null }` 不會。Prisma 不會幫你正規化這些。實用原則：每當 schema 中某欄位是可選的，就在查詢處明確決定你指的是「任何值」、「有值」還是「無值」，並寫出相應的篩選 —— 然後查看一次產生的 SQL，確認它說的就是你的意思。

## Key Takeaway

NULL in Prisma means three-valued SQL logic leaking through a friendly API: `null` filters match `IS NULL`, `undefined` filters vanish, and comparisons silently drop NULL rows.

## Related Concepts
- SQL three-valued logic
- Prisma `where` filter operators

## Diagram
```mermaid
flowchart TD
    A[Filter value in Prisma where] --> B{Value type}
    B --> C[undefined means skip field]
    B --> D[null means IS NULL]
    B --> E[Comparison like gt or lt]
    E --> F[SQL compares against NULL]
    F --> G[Result unknown dropped by WHERE]
    C --> H[No filter applied]
    D --> H
    G --> H
```
