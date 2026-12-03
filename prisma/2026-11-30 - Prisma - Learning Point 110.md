---
title: "2026-11-30 - Prisma - Learning Point 110"
tags:
  - learning
  - prisma
created: 2026-11-30
---

# Prisma's `where` Clause and the Difference Between Filtering and Fetching

## English

A common beginner mental model is that `findMany({ where: ... })` fetches rows and then filters them in JavaScript. It does not. The `where` object is compiled into a SQL `WHERE` clause and sent to the database, which means the database decides which rows exist before any of them travel over the wire. This distinction matters enormously: filtering one million rows down to ten in the database is cheap; fetching one million rows and discarding 999,990 in Node is catastrophic.

The `where` object is really a small expression language. Keys map to fields, values map to either an exact match or a nested operator object such as `{ contains: 'x' }`, `{ gt: 5 }`, `{ in: [1, 2, 3] }` or `{ not: null }`. You can combine several fields at the top level, and Prisma treats them as an implicit AND. For OR logic you use the `OR` array, and for negation you use `NOT`. These compose arbitrarily, so `{ OR: [{ a: 1 }, { AND: [{ b: 2 }, { c: { not: null } }] }] }` is a valid, if unreadable, filter.

Relation filters are where the language gets interesting. You can filter parents by the shape of their children, for example users who have at least one published post, using `some`, `every` or `none`. Under the hood these become `EXISTS` or `NOT EXISTS` subqueries, which the database can often optimise well. This is much better than fetching all users and all posts and joining them in memory.

A subtle trap: `where` filters rows, but it does not shape the columns that come back. If you only need two fields, add a `select`; otherwise you fetch every column of every matching row. Filtering and projecting are separate concerns, and conflating them is one of the most common causes of slow endpoints in Prisma applications.

Finally, remember that `where` is only as good as the indexes underneath it. Prisma will happily compile a filter on an unindexed column, and the database will happily perform a full table scan. Reading the generated SQL and checking the query plan is the only reliable way to know whether your elegant filter is fast or quietly expensive.

## 中文

很多初學者的心智模型是：`findMany({ where: ... })` 先把資料列抓回來，然後在 JavaScript 裡過濾。事實並非如此。`where` 物件會被編譯成 SQL 的 `WHERE` 子句送到資料庫，也就是說，資料庫在你任何一筆資料經過網絡之前，就已經決定哪些資料列存在。這個差別極其重要：在資料庫裡把一百萬行過濾成十行很便宜；把一百萬行抓回 Node 再丟掉 999,990 行則是災難。

`where` 物件其實是一門小型表達式語言。鍵對應欄位，值則對應精確匹配，或是一個巢狀的運算子物件，例如 `{ contains: 'x' }`、`{ gt: 5 }`、`{ in: [1, 2, 3] }` 或 `{ not: null }`。你可以在頂層同時寫多個欄位，Prisma 會把它們當成隱含的 AND。要 OR 邏輯就用 `OR` 陣列，要否定就用 `NOT`。這些可以任意組合，所以 `{ OR: [{ a: 1 }, { AND: [{ b: 2 }, { c: { not: null } }] }] }` 是一個合法（雖然不好讀）的過濾條件。

關聯過濾是這門語言真正有趣的地方。你可以按子資料的形狀來過濾父資料，例如用 `some`、`every` 或 `none` 找出「至少有一篇已發佈文章」的使用者。底層這些會變成 `EXISTS` 或 `NOT EXISTS` 子查詢，資料庫通常能好好優化。這比把所有使用者和所有文章抓回來、在記憶體裡自行 join 好得多。

一個微妙的陷阱：`where` 過濾的是「哪些資料列」，但它不塑造「回傳哪些欄位」。如果你只需要兩個欄位，就加上 `select`；否則你會把每一筆符合的資料列的每一個欄位都抓回來。過濾和投影是兩件不同的事，把它們混為一談，是 Prisma 應用程式慢速端點最常見的成因之一。

最後，要記住 `where` 的好壞取決於它底下的索引。Prisma 會很樂意把一個針對無索引欄位的過濾編譯出來，資料庫也會很樂意做全表掃描。閱讀生成的 SQL 並檢查查詢計劃，是唯一可靠地知道你那個優雅過濾條件究竟是快、還是悄悄很貴的方法。

## Key Takeaway

`where` compiles to SQL and runs in the database, so filtering is cheap only if indexes back it; filtering and field selection are separate jobs.

## Related Concepts
- Query plan inspection
- Index design for ORMs

## Diagram
```mermaid
flowchart TD
    A[where object in code] --> B[Prisma compiles to SQL]
    B --> C[SQL WHERE clause]
    C --> D[Database filters rows]
    D --> E[Only matching rows sent]
    E --> F[Node receives small result]
    A --> G[Nested operators and OR NOT]
    G --> C
    A --> H[Relation filters some every none]
    H --> C
    F --> I[select shapes columns]
    I --> J[Indexes make filters fast]
    J --> C
```
