---
title: "2026-12-14 - Prisma - Learning Point 149"
tags:
  - learning
  - prisma
created: 2026-12-14
---

# The `where` Clause and Index Selectivity: Making the Database Work Less

## English

Prisma's `where` clause feels declarative: you describe the rows you want, and the client translates that into SQL. But the database does not read your intent — it reads your plan. Whether a `findMany` takes two milliseconds or two minutes is decided almost entirely by whether an index exists that matches the shape of your filter, and by how selective that index is. Understanding this is the difference between an ORM that feels magical and one that feels like a trap.

Selectivity is the fraction of rows a condition eliminates. A filter like `where: { email: 'a@b.com' }` on a unique column is maximally selective: at most one row matches, and a B-tree index on `email` finds it in a handful of page reads. A filter like `where: { status: 'active' }` on a column where ninety percent of rows are active is barely selective at all: an index on `status` will match almost every row, and the planner may reasonably decide to ignore the index and do a sequential scan instead, because reading the whole table is cheaper than chasing pointers for nearly every row. The same `where` clause, on a different data distribution, can produce completely different performance.

This is why composite indexes matter. If your query is `where: { tenantId: 42, status: 'active' }`, an index on `(tenantId, status)` lets the database jump straight to one tenant's active rows, which might be a tiny slice of a huge table. The order of columns in the index matters: the leftmost column should be the one that narrows the search most, or the one that appears in every query. Prisma lets you declare these with `@@index([tenantId, status])` in the schema, and the migration will create the index in the database. What Prisma cannot do is decide for you which index to create — that requires knowing your query patterns and your data distribution.

The `where` clause also has shapes that quietly defeat indexes. Wrapping a column in a function — `where: { name: { contains: 'foo' } }` on a case-sensitive column — often forces a scan, because the database cannot use a plain B-tree index for a substring match. Using `mode: 'insensitive'` in PostgreSQL typically translates to `ILIKE`, which also cannot use a normal index unless you have created a trigram or expression index. Negation (`NOT`) and `OR` across different columns are similarly hard for the planner to optimise, because each branch may need a different access path. These are not bugs; they are the cost of expressing a filter that does not map cleanly onto an index.

The practical discipline is to read your query as the database would. For each `where` clause, ask: which column narrows the result set most? Is there an index whose leftmost columns match that filter? Does the filter wrap the column in a function, or use a substring match, or an `OR`? If the answer to the last question is yes, expect a scan and plan accordingly — either add the right index type, or accept the cost and paginate. Prisma will happily send the query either way; the database is the one that has to do the work.

## 中文

Prisma 的 `where` 子句感覺很宣告式：你描述你想要的列，client 把它翻譯成 SQL。但資料庫讀的不是你的意圖，而是你的執行計畫（plan）。一個 `findMany` 是花兩毫秒還是兩分鐘，幾乎完全取決於有沒有一個索引符合你過濾條件的形狀，以及那個索引的選擇性（selectivity）有多高。理解這件事，就是「ORM 感覺很神奇」和「ORM 感覺像陷阱」之間的差別。

選擇性，指的是一個條件能排除掉多少比例的行。像 `where: { email: 'a@b.com' }` 這種在唯一欄位上的過濾，選擇性最高：最多只會有一列符合，`email` 上的 B-tree 索引只要幾次頁面讀取就能找到它。但像 `where: { status: 'active' }`，若該欄位有九成的列都是 active，那選擇性就低得可憐：`status` 上的索引幾乎會命中每一列，規劃器很可能會合理地決定忽略索引、改用循序掃描（sequential scan），因為讀完整張表比為幾乎每一列去追指標還便宜。同一個 `where` 子句，在不同的資料分布下，效能可以天差地遠。

這就是複合索引（composite index）重要的原因。如果你的查詢是 `where: { tenantId: 42, status: 'active' }`，那麼 `(tenantId, status)` 上的索引可以讓資料庫直接跳到某個租戶的 active 列，那可能只是巨大資料表裡的一小塊。索引中欄位的順序很重要：最左邊的欄位應該是最能縮小搜尋範圍的，或者是在每個查詢裡都會出現的。Prisma 讓你在 schema 裡用 `@@index([tenantId, status])` 宣告這些索引，遷移會負責在資料庫裡建立它。Prisma 做不到的，是替你決定該建哪個索引——那需要你了解自己的查詢模式和資料分布。

`where` 子句也有一些會悄悄讓索引失效的形狀。把欄位包在函式裡——例如在大小寫敏感的欄位上用 `where: { name: { contains: 'foo' } }`——通常會強迫掃描，因為資料庫無法用單純的 B-tree 索引做子字串比對。在 PostgreSQL 裡用 `mode: 'insensitive'` 通常會翻成 `ILIKE`，除非你建了 trigram 或表達式索引，否則也用不上普通索引。否定（`NOT`）以及跨不同欄位的 `OR`，對規劃器來說同樣難以最佳化，因為每個分支可能需要不同的存取路徑。這些不是 bug，而是表達一個無法乾淨對應到索引的過濾條件時所付的代價。

實務上的紀律，是用資料庫的角度去讀你的查詢。對每個 `where` 子句問自己：哪個欄位最能縮小結果集？有沒有哪個索引的最左欄位符合這個過濾？這個過濾是否把欄位包在函式裡、用了子字串比對、或用了 `OR`？如果最後一題答案是「是」，就預期會掃描，並據此規劃——要嘛加上正確型別的索引，要嘛接受成本並做好分頁。Prisma 兩種情況都會照樣送出查詢；真正要幹活的是資料庫。

## Key Takeaway

A `where` clause is only as fast as the index that matches its shape — selectivity, column order, and whether you wrap the column in a function decide whether the database reads a few pages or the whole table.

## Related Concepts
- Index selectivity
- Query planner

## Diagram
```mermaid
flowchart TD
    A[Prisma where clause] --> B[Generated SQL filter]
    B --> C[Query planner]
    C --> D{Index matches filter}
    D -->|yes| E[Index scan]
    D -->|no| F[Sequential scan]
    E --> G[Few page reads]
    F --> H[Many page reads]
    C --> I[Selectivity estimate]
```
