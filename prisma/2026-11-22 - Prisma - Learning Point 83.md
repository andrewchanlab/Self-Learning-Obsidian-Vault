---
title: "2026-11-22 - Prisma - Learning Point 83"
tags:
  - learning
  - prisma
created: 2026-11-22
---

# Computed and Virtual Fields: Where Prisma Says No

## English

A common first instinct when moving from SQL to an ORM is to ask for a computed column: `fullName` as `firstName || ' ' || lastName`, or `total` as a sum of line items, selected alongside the row. Prisma's schema language deliberately has no `@computed` attribute for arbitrary expressions. You cannot declare a field whose value is derived from other fields and have Prisma generate SQL to compute it. This is a design boundary, not an oversight: Prisma's schema describes the shape of stored data, and the moment a field is not stored, the type system's guarantees (that a column exists, that it has a type, that migrations can create it) start to fray.

There are three legitimate places to put derived values, and knowing which to pick is the skill. The first is the database itself: many engines support generated columns (PostgreSQL calls them `GENERATED ALWAYS AS (...) STORED`, MySQL has both virtual and stored variants, SQL Server has computed columns). If you declare such a column in SQL and then introspect or hand-write it into the Prisma schema as an ordinary field, Prisma Client will read it like any other column — you just must never try to write to it, because the database will reject the write. Marking it as a normal `String` field and treating it as read-only by convention is the pragmatic pattern.

The second place is a Prisma Client extension. `$extends` with a `result` component lets you define computed fields that are evaluated in JavaScript after the row comes back: you get the typed row, return `{ ...row, fullName: row.firstName + ' ' + row.lastName }`, and the extended client's types reflect the new field. This is genuinely useful — no SQL change, works across all databases — but be honest about what it is: the computation happens in your process, not in the database. That means you cannot filter or sort on it in a `where` or `orderBy` clause, because the database never sees it. Pagination that depends on a computed field is a trap; pagination that depends on a stored generated column is fine.

The third place is a database view. If the derived value is complex enough to deserve its own query — an aggregation across many tables, a denormalised read model — create a view in SQL and model it in Prisma. Prisma has supported views as a preview feature and later stabilised the ability to treat them as read-only models, so you can query a view through the typed client while accepting that writes are not modelled. This is the right home for anything you would otherwise be tempted to compute in application code for performance reasons.

The unifying lesson is that "computed" is not one concept but three: stored-and-generated (database), computed-on-read-in-app (extension), and queried-from-a-view (database, read-only). Prisma refuses to blur them because each has different consequences for filtering, indexing, migrations and write safety. When you find yourself wishing for a `@computed` attribute, that wish is really a signal to decide which of the three you actually need — and usually the answer is "a generated column in the database, exposed as a plain field".

## 中文

從 SQL 轉到 ORM 時，很常見的第一個念頭就是要求一個計算欄位：`fullName` 等於 `firstName || ' ' || lastName`，或 `total` 等於各明細項的總和，並希望它跟資料列一起被選出。Prisma 的 schema 語言刻意沒有針對任意運算式的 `@computed` 屬性。你不能宣告一個由其他欄位推導出來的欄位，然後讓 Prisma 產生 SQL 去計算它。這是設計上的邊界，不是疏忽：Prisma 的 schema 描述的是「已儲存資料」的形狀，而一旦某個欄位不是儲存的，型別系統的保證（欄位存在、有型別、遷移能建立它）就開始鬆動。

要把推導值放在哪裡，有三個正當的位置，而知道該選哪一個就是功力所在。第一個是資料庫本身：許多引擎支援生成欄位（generated column，PostgreSQL 叫 `GENERATED ALWAYS AS (...) STORED`，MySQL 有 virtual 和 stored 兩種，SQL Server 有 computed column）。如果你在 SQL 裡宣告這種欄位，然後 introspect 或手寫進 Prisma schema 當成普通欄位，Prisma Client 就會像讀其他欄位一樣讀它 —— 你只是絕對不能嘗試寫入它，因為資料庫會拒絕。把它標成普通的 `String` 欄位、靠慣例當成唯讀，是務實的做法。

第二個位置是 Prisma Client 擴充（extension）。`$extends` 的 `result` 元件讓你定義在資料列回來之後、於 JavaScript 中求值的計算欄位：你拿到有型別的資料列，回傳 `{ ...row, fullName: row.firstName + ' ' + row.lastName }`，擴充後的 client 型別就會反映這個新欄位。這確實有用 —— 不用改 SQL、跨所有資料庫都行 —— 但要誠實面對它是什麼：計算是發生在你的行程（process）裡，不是資料庫裡。這表示你不能在 `where` 或 `orderBy` 裡用它篩選或排序，因為資料庫根本看不到它。依賴計算欄位的分頁是個陷阱；依賴已儲存生成欄位的分頁則沒問題。

第三個位置是資料庫檢視（view）。如果推導值複雜到值得擁有自己的查詢 —— 跨多表的聚合、反正規化的讀取模型 —— 就在 SQL 裡建立檢視，並在 Prisma 中建模。Prisma 曾以預覽功能支援檢視，後來把「當成唯讀模型來查詢」的能力穩定下來，所以你可以透過有型別的 client 查詢檢視，同時接受寫入不被建模。任何你原本會想為了效能而在應用程式碼裡計算的東西，這裡才是它該待的地方。

統一的教訓是：「計算」不是一個概念，而是三個：儲存並由資料庫生成（database）、讀取時在應用程式內計算（extension）、從檢視查詢（database，唯讀）。Prisma 拒絕把它們混為一談，因為每一個對篩選、索引、遷移和寫入安全都有不同後果。當你發現自己希望有 `@computed` 屬性時，那個願望其實是個訊號，要你決定自己真正需要三者中的哪一個 —— 而答案通常是「資料庫裡的生成欄位，當成普通欄位暴露出來」。

## Key Takeaway

Prisma has no general computed-field attribute on purpose; derived values belong in database generated columns, client-side result extensions, or read-only views, and each choice changes what you can filter and sort on.

## Related Concepts
- Database generated columns
- Prisma Client result extensions

## Diagram
```mermaid
flowchart TD
    A[Need derived value] --> B{Where to compute}
    B --> C[Database generated column]
    B --> D[Prisma Client extension]
    B --> E[Application code]
    C --> F[Introspect into schema]
    F --> G[Read only field]
    D --> H[Result component in JS]
    E --> I[Compute after query]
```
