---
title: "2026-12-06 - Elasticsearch - Learning Point 125"
tags:
  - learning
  - elasticsearch
created: 2026-12-06
---

# The Document Is Not Your Row: Why Elasticsearch Cannot Join, and What That Forces You to Decide

## English

A relational database stores a customer once and references that customer from every order. Elasticsearch stores documents, and each document is a self-contained, immutable lump of JSON that gets indexed on its own. There is no foreign key, no join operator in the query DSL, and no server-side pointer from one document to another. This is not a missing feature waiting to be added; it is the consequence of a design where every shard must be able to answer a query without talking to any other shard, and where documents are written to immutable segments rather than updated in place. If a shard had to fetch a related document, it might live on a different node, on a different machine, and the fan-out cost would explode.

The practical result is that you must decide, before indexing, what belongs inside one document. If a product has twenty variants, you can store them as an array of objects inside the product document. That makes reading the whole product a single lookup, but it means updating one variant rewrites the entire document, and it means a query for a variant attribute can match the parent document without telling you which variant matched. The `nested` type fixes the matching problem by indexing each object as a hidden separate document with a join-like link, but it costs extra memory and makes queries slower and more complex.

A second option is parent-child, where children are separate documents linked to a parent, all forced onto the same shard via routing. This lets you update a child without rewriting the parent, but every query has to do extra work to resolve the relationship, and the whole family must fit routing constraints. A third option is denormalisation: copy the customer's name and tier into every order at index time. Reads become trivially fast and queries become simple; the price is that when a customer changes their name, you must find and rewrite every order, usually with update-by-query or a reindex.

A fourth option is to keep the join in your application: fetch orders from Elasticsearch, collect the customer IDs, then call your SQL database for the customers. This is often the right answer when the relational data changes often and is not really search data. The point is that Elasticsearch does not decide for you; it removes the option of deferring the decision to query time. The denormalisation you skip at index time is paid for later in application complexity or in stale data.

A useful way to think about it: SQL asks 'what is the normalised truth, and how do I recombine it?' Elasticsearch asks 'what questions will I ask, and what shape must one document take to answer them alone?' If you cannot answer the second question, you are not ready to design the index, and no amount of query cleverness will rescue the mapping.

## 中文

關聯式資料庫會把一位客戶只存一次，然後在每一張訂單裡引用這位客戶。Elasticsearch 存的是檔案，而每一份檔案都是一團自成一體、不可變的 JSON，各自獨立被索引。它沒有外來鍵，查詢 DSL 裡沒有 join 運運算元，也沒有任何從一份檔案指向另一份檔案的伺服器端指標。這不是一個等待被補上的缺失功能，而是設計上的必然結果：每個分片都必須能在不與其他分片溝通的情況下回答查詢，而檔案是寫進不可變的段（segment）而不是原地更新。如果某個分片必須去抓取相關檔案，那份檔案可能位在另一個節點、另一臺機器上，扇出（fan-out）的成本就會爆炸。

實務上的結果是：你必須在建立索引之前就決定什麼東西屬於同一份檔案。如果一個產品有二十個款式，你可以把它們存成產品檔案裡的一個物件陣列。這讓讀取整個產品只需一次查詢，但代價是更新其中一個款式就得重寫整份檔案，而且針對款式屬性的查詢可能會命中父檔案，卻不會告訴你是哪一個款式命中。`nested` 型別透過把每個物件索引成一份隱藏的獨立檔案、再用類似 join 的連結綁起來，解決了命中的問題，但這會多耗記憶體，也讓查詢變慢、變複雜。

第二個選項是 parent-child：子檔案是獨立檔案，透過路由強制與父檔案落在同一個分片上。這讓你更新子檔案時不必重寫父檔案，但每個查詢都要多做工去解析這層關係，而且整個家族都必須塞進路由的約束裡。第三個選項是反正規化（denormalisation）：在索引時就把客戶的姓名與等級複製進每一張訂單。讀取變得極快，查詢也變得簡單；代價是當客戶改名時，你必須找出並重寫每一張訂單，通常得靠 update-by-query 或重新索引。

第四個選項是把 join 留在應用程式裡：先從 Elasticsearch 抓訂單、收集客戶 ID，再回頭呼叫你的 SQL 資料庫拿客戶資料。當關聯資料經常變動、而且本身並不是搜尋資料時，這往往就是正確答案。重點是：Elasticsearch 不會幫你做決定，它只是拿掉了「把決定延後到查詢時再做」這個選項。你在索引時省下的反正規化，之後會在應用程式的複雜度或過期資料上付回來。

一個好用的思考方式：SQL 問的是「正規化的真相是什麼，我該如何重新組合它？」Elasticsearch 問的是「我會問哪些問題，而一份檔案要長成什麼形狀才能獨自回答它們？」如果你答不出第二個問題，你就還沒準備好設計索引，而再多的查詢技巧也救不了你的 mapping。

## Key Takeaway

Elasticsearch has no joins, so the shape of a single document is a design decision you must make before indexing, not a question you can defer to query time.

## Related Concepts
- Denormalisation
- Nested and Parent-Child

## Diagram
```mermaid
flowchart TD
    A[Document JSON] --> B[Immutable Segments]
    B --> C[Shard Answers Alone]
    C --> D[No Join Operator]
    D --> E{Decide Before Indexing}
    E --> F[Embed Objects]
    E --> G[Parent Child]
    E --> H[Denormalise Copies]
    F --> I[Rewrite Whole Document]
    G --> I
    H --> I
```
