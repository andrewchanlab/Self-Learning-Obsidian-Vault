---
title: "2026-12-01 - Meilisearch - Learning Point 99"
tags:
  - learning
  - meilisearch
created: 2026-12-01
---

# Why Meilisearch Is Not a Database: Joins, Transactions, and Aggregations It Cannot Do

## English

A search engine and a relational database look superficially similar: both store records, both answer queries, both have indexes. But they are optimised for opposite workloads, and confusing them is the most common source of architectural pain when adopting Meilisearch. A relational database is built around correctness guarantees for arbitrary queries: joins across tables, multi-statement transactions with rollback, aggregate functions like SUM and GROUP BY, and strict consistency. Meilisearch is built around one query shape: given a short text string, return the most relevant documents, fast. Everything else is secondary or absent.

Consider joins. In SQL you can ask for orders joined to customers joined to products, and the database will assemble the answer at query time. Meilisearch has no join operation. If your search results need to show a customer's name alongside an order, you must denormalise: embed the customer name inside the order document at write time. This is not a limitation to work around grudgingly; it is the design. Denormalised documents are what make single-pass retrieval possible. The cost is that when a customer renames themselves, you must re-index every order document that carries the old name, which is a write-amplification problem you have to plan for.

Transactions are another gap. Meilisearch processes writes as tasks, and while each task is applied atomically, there is no way to say "apply these five changes or none of them" across multiple tasks. If you need a multi-step update that must be all-or-nothing, you have to build that coordination in your application, typically by making the write idempotent and retryable, or by staging data elsewhere and doing a single bulk write. Similarly, there are no foreign keys: nothing stops you from indexing an order that references a customer that does not exist.

Aggregations are a subtler case. Meilisearch can compute facets, which are counts of documents per value of a filterable attribute, and that covers a lot of what people want from GROUP BY. But it cannot compute sums, averages, percentiles, or arbitrary expressions over numeric fields. If your UI needs "average order value across the current result set," you either compute it in your application after fetching the hits, or you precompute it into a document field at write time. Facets are counts, not arithmetic.

The right architecture almost always pairs the two. The database remains the source of truth: it holds the canonical records, enforces constraints, and handles transactions. Meilisearch holds a derived, denormalised projection of that data, optimised for retrieval. When the database changes, a pipeline pushes the change into Meilisearch. When a user searches, the fast projection answers, and the application may then fetch full records from the database by primary key for detail views. Treating Meilisearch as a cache-like read model rather than a second database keeps the boundaries clean and prevents the classic mistake of trying to store authoritative state in a search index.

## 中文

搜尋引擎和關聯式資料庫表面上很像：兩者都儲存紀錄、都回答查詢、都有索引。但它們是為相反的工作負載而最佳化的，把它們混為一談是採用 Meilisearch 時最常見的架構痛點來源。關聯式資料庫圍繞著「對任意查詢提供正確性保證」而建：跨資料表 join、可回滾的多語句交易、SUM 與 GROUP BY 等聚合函式，以及嚴格一致性。Meilisearch 則圍繞一種查詢形狀而建：給定一段短文字，快速回傳最相關的文件。其他一切都要嘛次要、要嘛不存在。

先看 join。在 SQL 裡你可以要求把訂單 join 客戶再 join 產品，資料庫會在查詢時組裝答案。Meilisearch 沒有 join 操作。如果你的搜尋結果需要在訂單旁顯示客戶姓名，你必須反正規化：在寫入時把客戶姓名嵌進訂單文件裡。這不是要勉強繞過的缺陷，而是設計本身。反正規化的文件正是讓單趟檢索成為可能的原因。代價是：當客戶改名，你必須重新索引每一份帶著舊名字的訂單文件，這是你在規劃時必須考慮的寫入放大問題。

交易是另一個缺口。Meilisearch 把寫入當任務處理，每個任務雖是原子套用，但你無法跨多個任務說「這五個變更要嘛全套用、要嘛全不套用」。如果你需要全有或全無的多步驟更新，你得在應用程式裡建立協調機制，通常是讓寫入冪等且可重試，或先把資料暫存在別處、再做單次大量寫入。同樣地，它沒有外鍵：沒有東西阻止你索引一筆指向不存在客戶的訂單。

聚合是更微妙的情況。Meilisearch 能計算 facet，也就是每個可過濾屬性值的文件計數，這涵蓋了很多人想從 GROUP BY 得到的東西。但它無法對數值欄位計算總和、平均、百分位或任意運算式。如果你的介面需要「目前結果集裡的平均訂單金額」，你要嘛在取得命中結果後於應用程式計算，要嘛在寫入時預先算好放進文件欄位。facet 是計數，不是算術。

正確的架構幾乎總是兩者並用。資料庫仍是真實來源：它持有正規紀錄、強制約束、處理交易。Meilisearch 持有由此衍生的、反正規化的投影，為檢索而最佳化。資料庫變更時，管線把變更推進 Meilisearch。使用者搜尋時，快速的投影負責回答，應用程式之後可依主鍵從資料庫取回完整紀錄做詳情頁。把 Meilisearch 當成類快取的讀取模型、而不是第二個資料庫，能讓邊界保持乾淨，避免把權威狀態存進搜尋索引這個經典錯誤。

## Key Takeaway

Meilisearch is a denormalised read model, not a database: it cannot join, transact across tasks, or do arithmetic aggregation, so it must sit beside your source of truth rather than replace it.

## Related Concepts
- Shaping Documents for Search: Denormalisation as a Design Choice
- What Search Cannot Do: Exact Arithmetic, Transactions, and Joins

## Diagram
```mermaid
flowchart TD
    A[Client query needs order and customer name] --> B{Query type}
    B -->|Text search| C[Meilisearch returns documents fast]
    B -->|Relational join| D[Meilisearch has no joins]
    D --> E[Denormalise at write time]
    E --> F[Embed customer name in order document]
    F --> G[Customer renames]
    G --> H[Reindex every order document]
    C --> I[Single pass retrieval]
```
