---
title: "2026-11-24 - Elasticsearch - Learning Point 90"
tags:
  - learning
  - elasticsearch
created: 2026-11-24
---

# Joins Without Joining: Denormalisation and the Hidden Cost of Nested

## English

Relational databases let you normalise: a customer table, an order table, a foreign key, and a `JOIN` at query time. Elasticsearch has no joins. There is no query planner that will walk a foreign key, no index merge that will stitch two tables together. Everything you want to search must live inside the same document, because a document is the atomic unit of indexing and retrieval. This is not a limitation to work around — it is the design premise. Once you accept it, the whole modelling discipline changes: you denormalise at write time so that queries are simple at read time.

The simplest form of denormalisation is embedding an object. A product document contains `{ "name": "...", "price": 12.99, "brand": { "name": "Acme", "country": "DE" } }`. Searching `brand.country: DE` works because the whole object is indexed alongside the product. The catch is that an object field is flattened internally: arrays of objects lose their boundaries. If a document has `authors: [{name: "Alice", age: 40}, {name: "Bob", age: 30}]`, a query for `authors.name: Alice AND authors.age: 30` will match, even though no single author satisfies both. This is called cross-object matching, and it is the single most common source of wrong search results in Elasticsearch.

The fix is the `nested` field type. Marking `authors` as `nested` stores each object as a hidden, separate Lucene document inside the parent, and a `nested` query with `inner_hits` can then match within a single object. The cost is real: every nested object is a separate document in the underlying index, so a parent with 100 nested children becomes 101 Lucene documents. Nested queries are also slower and cannot be used with all aggregations, and you cannot sort or aggregate on nested fields without a `nested` aggregation wrapper. Nested is a scalpel, not a hammer. Use it when the boundary between objects genuinely matters — line items on an invoice where you need to match a specific SKU and a specific quantity in the same line — and use plain objects everywhere else.

The alternative to nested is the parent-child join, which keeps parent and child as separate documents linked by a `join` field. This is cheaper for updates (you can reindex a child without reindexing the parent) but much more expensive for queries (the `has_child` and `has_parent` queries are slow, and the join field is limited to one join per index). In practice, most teams use parent-child only when the child documents are large and change frequently — think a forum thread with many posts — and use nested or plain denormalised objects for everything else.

The real answer, most of the time, is to denormalise aggressively. Copy the brand name into every product document. Copy the customer's tier into every order. Duplicate data shamelessly. The cost is disk space and the need to reindex when the source of truth changes — a brand rename means reindexing every product with that brand. But the benefit is that every query becomes a single-document lookup, and single-document lookups are what Elasticsearch is built for. The trade-off to internalise: you are trading write-time complexity and storage for read-time simplicity and speed, and the trade is almost always worth it for search workloads.

## 中文

關聯式資料庫讓你正規化：一張 customer 表、一張 order 表、一個 foreign key，查詢時一個 `JOIN`。Elasticsearch 沒有 join。沒有 query planner 會去走 foreign key，沒有 index merge 會把兩張表縫在一起。你想搜尋的一切都必須住在同一份檔案裡，因為檔案是索引與檢索的原子單位。這不是一個要繞過的缺陷——這是設計前提。一旦你接受這一點，整個建模紀律就變了：你在寫入時反正規化，讓讀取時的查詢變得簡單。

反正規化最簡單的形式是嵌入物件。一份 product 檔案包含 `{ "name": "...", "price": 12.99, "brand": { "name": "Acme", "country": "DE" } }`。搜尋 `brand.country: DE` 之所以可行，是因為整個物件跟 product 一起被索引了。陷阱在於 object 欄位在內部是被攤平的：物件陣列會失去邊界。如果一份檔案有 `authors: [{name: "Alice", age: 40}, {name: "Bob", age: 30}]`，查詢 `authors.name: Alice AND authors.age: 30` 會命中，即使沒有任何單一作者同時滿足兩者。這叫 cross-object matching（跨物件匹配），是 Elasticsearch 裡錯誤搜尋結果最常見的單一來源。

解法是 `nested` 欄位型別。把 `authors` 標成 `nested`，會把每個物件存成父檔案裡一個隱藏的、獨立的 Lucene 檔案，而帶 `inner_hits` 的 `nested` 查詢就能在單一物件內匹配。代價是真的：每個 nested 物件在底層 index 裡都是一份獨立檔案，所以一個有 100 個 nested 子物件的父檔案，會變成 101 份 Lucene 檔案。Nested 查詢也比較慢，不能跟所有 aggregation 搭配使用，而且沒有 `nested` aggregation 包裝就無法對 nested 欄位排序或聚合。Nested 是手術刀，不是鐵鎚。當物件之間的邊界真的重要時才用它——例如發票上的 line item，你需要在同一行裡同時匹配某個特定 SKU 和特定數量——其他地方一律用普通物件。

Nested 的替代方案是 parent-child join，它把父與子保持為獨立檔案，用一個 `join` 欄位連起來。這對更新比較便宜（你可以 reindex 子檔案而不必 reindex 父檔案），但對查詢貴得多（`has_child` 和 `has_parent` 查詢很慢，而且 join 欄位在每個 index 只能有一個 join）。實務上，多數團隊只在子檔案很大且頻繁變動時才用 parent-child——想想一個有很多貼文的論壇主題——其他一切用 nested 或普通反正規化物件。

真正的答案，大多數時候，是狠狠地反正規化。把品牌名稱複製進每一份 product 檔案。把客戶等級複製進每一筆訂單。毫不羞愧地重複資料。代價是磁碟空間，以及當真相來源改變時需要 reindex——品牌改名意味著要把該品牌的所有 product 都 reindex 一遍。但好處是每個查詢都變成單檔案查詢，而單檔案查詢正是 Elasticsearch 賴以建立的東西。要內化的取捨是：你用寫入時的複雜度和儲存空間，換取讀取時的簡單與速度，而對搜尋工作負載而言，這筆交易幾乎總是划算的。

## Key Takeaway

Elasticsearch has no joins, so correctness and speed come from denormalising at write time; use `nested` only when per-object boundaries genuinely matter, and plain objects or copied fields everywhere else.

## Related Concepts
- Nested documents
- Denormalisation

## Diagram
```mermaid
flowchart TD
    A[Relational Tables] --> B[No Joins In Elasticsearch]
    B --> C[Denormalise At Write Time]
    C --> D[Embed Object In Document]
    D --> E[Object Field Flattened]
    E --> F[Cross Object False Match]
    F --> G[Nested Field Type]
    G --> H[Separate Lucene Docs Cost]
```
