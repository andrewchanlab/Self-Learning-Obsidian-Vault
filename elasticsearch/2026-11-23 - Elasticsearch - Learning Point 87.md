---
title: "2026-11-23 - Elasticsearch - Learning Point 87"
tags:
  - learning
  - elasticsearch
created: 2026-11-23
---

# The `terms` Lookup and Enrich Processor: Joining Data Without Joining

## English

Elasticsearch has no joins in the SQL sense, so a natural question is how to filter documents by a list that lives elsewhere — for example, "show me orders from any customer on this blocklist." The `terms` query has a `lookup` form that solves exactly this. Instead of embedding a thousand IDs in your query body, you point the query at an index, a document ID, and a path inside that document, and Elasticsearch fetches the list server-side at query time. The lookup index must have a single shard, because the coordinating node has to read the term list from one place.

This is a genuine join-like capability, but a narrow one. The fetched list is loaded into memory on the coordinating node and then broadcast in the query to every shard that needs it. That means the list must be small — thousands of terms, not millions. If the list grows large, the query becomes slow and memory-hungry, and you would be better off denormalising the flag onto the documents themselves at index time.

The enrich processor attacks the same problem from the write side. You define an enrich policy that names a source index, a match field, and the fields to copy. When the policy is executed, Elasticsearch runs a query over the source index and builds a lookup map stored in a dedicated enrich index. Then, in an ingest pipeline, the enrich processor matches each incoming document against that map and appends the relevant fields before indexing. The result is a denormalised document that already carries the joined data, so queries stay simple and fast.

The trade-off is freshness. The enrich index is a snapshot of the source at the moment the policy was executed. If the source data changes, the enriched documents do not update until you re-execute the policy and reindex the affected documents. This is the same fundamental bargain as any denormalisation: you pay at write time and at refresh time to keep reads cheap. For reference data that changes slowly — country codes, product categories, customer tiers — this is an excellent deal. For data that changes every minute, it is a trap.

A useful way to think about it: the `terms` lookup is a query-time join for small lists, and the enrich processor is an index-time join for large mappings. Choosing between them is really a question of which side of the read/write divide you want to pay on, and how stale your joined data is allowed to be.

## 中文

Elasticsearch 沒有 SQL 意義上的 join，所以一個自然的問題是：如何用一份存在別處的清單來過濾文件？例如「給我看封鎖名單上任何客戶的訂單」。`terms` 查詢有一個 `lookup` 形式正好解決這件事。你不必在查詢主體中嵌入一千個 ID，而是把查詢指向一個索引、一個文件 ID，以及該文件內的一條路徑，Elasticsearch 會在查詢時於伺服器端抓取這份清單。這個 lookup 索引必須只有一個分片，因為協調節點必須從單一位置讀取詞項清單。

這確實是一種類似 join 的能力，但範圍很窄。抓回來的清單會載入協調節點的記憶體，然後隨查詢廣播到每個需要它的分片。這意味著清單必須細小——幾千個詞項，而不是幾百萬個。如果清單變大，查詢就會變慢且耗記憶體，這時你最好在索引時把這個標記反正規化到文件本身。

enrich processor 則從寫入那一邊處理同一個問題。你定義一個 enrich policy，指定來源索引、比對欄位，以及要複製的欄位。當 policy 執行時，Elasticsearch 會對來源索引跑一次查詢，建立一份 lookup 對照表，存放在專用的 enrich 索引中。然後在 ingest pipeline 裡，enrich processor 會把每份傳入的文件與該對照表比對，並在索引前附加相關欄位。結果是一份已經帶有 join 資料的反正規化文件，查詢因此保持簡單快捷。

代價是新鮮度。enrich 索引是 policy 執行那一刻來源資料的快照。如果來源資料改變，已 enrich 的文件不會更新，除非你重新執行 policy 並重新索引受影響的文件。這與任何反正規化一樣，是同一種根本取捨：你在寫入時和刷新時付出代價，換取便宜許多的讀取。對於變化緩慢的參考資料——國別代碼、產品類別、客戶等級——這是一筆極好的交易。對於每分鐘都在變的資料，這就是陷阱。

一個有用的思考方式：`terms` lookup 是針對小清單的查詢時 join，而 enrich processor 是針對大型對應關係的索引時 join。在兩者之間選擇，其實就是問自己想在讀取與寫入這條分界線的哪一邊付費，以及你容許 join 進來的資料有多陳舊。

## Key Takeaway

Use the `terms` lookup for small query-time lists and the enrich processor for large index-time mappings, remembering that enrich data is a snapshot that goes stale until the policy is re-executed.

## Related Concepts
- Parent-Child, Nested, and Denormalisation: Modelling Relationships in a Document Store
- Ingest Node vs Logstash: Where Data Gets Shaped Before Indexing

## Diagram
```mermaid
flowchart TD
    A[Query with terms lookup] --> B[Coordinating node reads term list]
    B --> C[Lookup index single shard]
    C --> D[List loaded into memory]
    D --> E[List broadcast to shards]
    E --> F[Shards filter documents]
    G[Large list] --> H[Denormalise at index time]
    F --> H
```
