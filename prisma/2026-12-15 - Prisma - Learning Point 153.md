---
title: "2026-12-15 - Prisma - Learning Point 153"
tags:
  - learning
  - prisma
created: 2026-12-15
---

# Reading Your Schema as a Cost Model: Indexes, Selectivity and the Queries Prisma Encourages

## English

A Prisma schema describes shapes, but it also quietly encodes cost. Every field you mark `@unique` or `@@index` becomes an index in the database; every field you leave unmarked is a column the database will have to scan to filter on. Prisma will happily generate `where: { status: 'pending' }` whether or not `status` is indexed, and it will not warn you. The ORM's job is to translate intent faithfully, not to protect you from an unindexed filter. That means the schema file is the right place to think about performance, long before you write a query.

Selectivity is the concept that makes this concrete. An index on a column with three distinct values — say, an order status of pending, shipped, cancelled — helps very little if a third of the table shares each value, because the database still has to visit a third of the rows. An index on a column with thousands of distinct values, or a composite index whose leading column is highly selective, is a different story. When you write a composite index, order matters: the database can use a leftmost prefix, so an index on `(tenantId, createdAt)` serves queries filtering by `tenantId` alone or by both, but not queries filtering by `createdAt` alone. Prisma lets you express this with `@@index([tenantId, createdAt])`, and the ordering you choose there is a performance decision, not a formatting one.

There is also a subtler point about what Prisma's query shapes encourage. A `findMany` with `include` on a to-many relation may be executed as separate queries rather than one join, depending on the relation loading strategy in play. That is often the right call — it avoids the row multiplication of a join — but the `query` load strategy issues one query per table — a second query fetching the children with the parent ids in an `IN` list — so the round-trip count stays constant at two no matter how many parents there are. N+1 only appears if you loop and query inside the loop yourself. Either way, the join column still needs an index on the foreign key side. If you have ever wondered why a page listing 50 items with their tags feels slow, the answer is frequently a missing index on the join column rather than anything Prisma did wrong.

A practical discipline is to treat every new `where`, `orderBy` and relation traversal as a claim about access patterns, and to check that claim against the schema before merging. Ask: which columns appear in the filter, in what order, and does an index exist whose leftmost prefix matches? Then confirm with the database's own tooling — `EXPLAIN` on the emitted SQL — because the planner makes the final decision and will ignore an index it judges unhelpful. The schema is your opportunity to state intent; the query planner is where that intent meets reality.

## 中文

一份 Prisma schema 描述的是形狀，但它同時也靜靜地編碼了成本。每個你標記為 `@unique` 或 `@@index` 的欄位，都會在數據庫裡變成一個索引；每個你沒有標記的欄位，都是數據庫要用來過濾時得掃描的欄。無論 `status` 有沒有索引，Prisma 都會照樣為你產生 `where: { status: 'pending' }`，而且不會警告你。ORM 的職責是忠實地翻譯意圖，而不是保護你免受未建索引的過濾條件之害。這意味著 schema 檔案才是思考效能的正確地方，遠在你寫查詢之前。

選擇性（selectivity）是讓這件事變得具體的概念。一個只有三個不同值的欄位上的索引——例如訂單狀態為待處理、已出貨、已取消——如果表中有三分之一的行共用每個值，這個索引幫助極小，因為數據庫仍然要訪問三分之一的行。一個有數千個不同值的欄位上的索引，或者一個前導欄位選擇性很高的複合索引，就完全是另一回事。寫複合索引時，次序很重要：數據庫可以使用最左前綴，所以 `(tenantId, createdAt)` 上的索引能服務只按 `tenantId` 過濾或按兩者同時過濾的查詢，但服務不了只按 `createdAt` 過濾的查詢。Prisma 讓你用 `@@index([tenantId, createdAt])` 表達這件事，而你在那裡選擇的次序是一個效能決定，不是格式決定。

還有一點更微妙，關於 Prisma 的查詢形狀鼓勵了什麼。一個帶有對多關聯 `include` 的 `findMany`，視乎當時生效的關聯載入策略，可能會以幾條獨立查詢執行，而不是一個 join。這通常是最正確的做法——它避免了 join 的行數倍增——但 `query` 載入策略係「每張表一條查詢」—— 第二條查詢用父行 id 的 `IN` 清單一次過攞晒子行 —— 所以無論父行有幾多，來回次數都恆定為兩。只有你自己喺迴圈入面逐次查詢，先會出現 N+1。無論如何，連接欄外鍵嗰邊仍然需要索引。如果你曾疑惑為何一頁列出 50 個項目連同它們的標籤會覺得慢，答案往往是連接欄上缺了索引，而不是 Prisma 做錯了什麼。

一個實用的紀律是：把每一個新的 `where`、`orderBy` 和關聯遍歷都當成關於存取模式的一項主張，並在合併之前對照 schema 檢查這項主張。問自己：過濾條件裡出現哪些欄位、以什麼次序出現、有沒有存在一個最左前綴與之匹配的索引？然後用數據庫自己的工具——對發出的 SQL 執行 `EXPLAIN`——去確認，因為規劃器才是最終決策者，它會忽略它認為無用的索引。Schema 是你表達意圖的機會；查詢規劃器則是意圖與現實相遇的地方。

## Key Takeaway

Your Prisma schema doubles as a cost model, so index declarations and the leftmost-prefix ordering of composite indexes deserve the same scrutiny as the queries that will use them.

## Related Concepts
- Index selectivity
- Composite index leftmost prefix

## Diagram
```mermaid
flowchart TD
    A[Prisma schema fields] --> B[unique or index marked]
    A --> C[unmarked column]
    B --> D[Database index created]
    C --> E[Full table scan on filter]
    D --> F[Selectivity decides benefit]
    F --> G[Composite leftmost prefix]
    D --> H[Relation foreign key index]
    H --> I[Round trips per parent]
```
