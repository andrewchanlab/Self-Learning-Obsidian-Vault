---
title: "2026-11-20 - Meilisearch - Learning Point 79"
tags:
  - learning
  - meilisearch
created: 2026-11-20
---

# What Search Cannot Do: Exact Arithmetic, Transactions, and Joins

## English

A search engine is a retrieval system, not a database, and the fastest way to get into trouble with Meilisearch is to ask it to be one. The clearest example is exact aggregation. If you need 'the sum of all order totals for customers in this region last quarter', a search index is the wrong tool: it stores documents optimised for finding, not for scanning and accumulating. Meilisearch can filter and facet, which gives you counts of matching documents per facet value, but it is not a general-purpose analytics engine and it will not compute arbitrary sums, averages, or joins across indexes. Those belong in your transactional database or a warehouse.

The second boundary is transactional consistency. Writes in Meilisearch are asynchronous: you submit a document, receive a task identifier, and the change becomes visible later. There is no multi-document transaction that either fully commits or fully rolls back across several indexes. If your application logic requires 'debit this account and credit that one, or neither', that logic must live in a system with real transactions. Meilisearch is a derived view of your data, a projection built for retrieval, and derived views are allowed to lag briefly behind the source of truth.

The third boundary is relational queries. There are no joins. If a product document needs its seller's name and rating, you denormalise: embed those fields into the product document at indexing time. This is a deliberate trade. Denormalisation makes each document larger and means updates to a seller's name must be propagated to every product document that references it, but it makes retrieval a single lookup instead of a join. The design question shifts from 'how do I normalise this schema?' to 'what does a single search result need to display, and can I afford to duplicate that?'

A fourth, softer boundary is authorisation. Search engines are not row-level security systems. You can filter results by an attribute, and you can restrict which attributes are returned, but the filtering logic is something your application constructs. If a user must never see another tenant's documents, the safe pattern is to scope queries by a tenant identifier that the server injects, never one the client supplies. Treat the search index as a read model that your API layer mediates, not as a database the client queries directly with its own credentials.

The productive framing is to ask what the search index is for: answering 'which documents are relevant to this text, filtered this way, ordered that way, fast'. Everything else — money, inventory counts, permission graphs, referential integrity — stays in the system of record. A search index that knows its place is a joy to operate; one that has been promoted to source of truth becomes a slow, eventually-consistent database with poor guarantees and no transactions.

## 中文

搜尋引擎是檢索系統，不是資料庫，而讓 Meilisearch 出問題最快的方式，就是要求它當資料庫。最清楚的例子是精確聚合。如果你需要「本區客戶上一季所有訂單金額的總和」，搜尋索引就是錯的工具：它儲存的是為「尋找」而最佳化的檔案，不是為「掃描並累加」而設計。Meilisearch 可以過濾與分面，這會給你每個分面值底下符合檔案的數量，但它不是通用分析引擎，也不會替你計算任意的加總、平均，或跨索引的 join。那些工作屬於你的交易式資料庫或資料倉儲。

第二條界線是交易一致性。Meilisearch 的寫入是非同步的：你提交一份檔案、收到一個任務識別碼，而變更稍後才會可見。它沒有跨多個索引、要嘛全部提交要嘛全部回滾的多檔案交易。如果你的應用邏輯要求「從這個帳戶扣款、給那個帳戶入帳，否則兩者都不做」，那段邏輯必須活在一個有真正交易的系統裡。Meilisearch 是你資料的衍生檢視（derived view），一個為檢索而建的投影，而衍生檢視本來就允許短暫落後於真實來源。

第三條界線是關聯式查詢。這裡沒有 join。如果一份商品檔案需要賣家的名稱與評分，你就做反正規化（denormalise）：在索引時把那些欄位嵌進商品檔案裡。這是刻意的取捨。反正規化讓每份檔案變大，也意味著賣家改名時必須傳播到每一份引用它的商品檔案，但它讓檢索變成一次查詢，而不是一次 join。設計問題因此從「我該如何正規化這個結構？」轉變成「單一搜尋結果需要顯示什麼，而我能負擔複製那份資料嗎？」

第四條較軟的界線是授權。搜尋引擎不是列級安全（row-level security）系統。你可以用某個屬性過濾結果，也可以限制哪些屬性被回傳，但過濾邏輯是你的應用程式自己組出來的。如果某位使用者絕不能看到另一個租戶的檔案，安全的模式是用伺服器注入的租戶識別碼來限定查詢範圍，絕不用客戶端提供的識別碼。把搜尋索引當成由你的 API 層中介的讀取模型，而不是讓客戶端用自己的憑證直接查詢的資料庫。

有生產力的框架是問：這個搜尋索引是為了什麼？答案是「哪些檔案與這段文字相關、以這種方式過濾、以那種方式排序，而且要快」。其他一切——金錢、庫存數量、許可權圖、參照完整性——都留在真實來源系統裡。一個知道自己定位的搜尋索引，操作起來是種享受；一個被升格為真實來源的搜尋索引，則會變成一個緩慢、最終一致、保證薄弱、又沒有交易的資料庫。

## Key Takeaway

Meilisearch is a derived read model for retrieval, so exact aggregation, multi-document transactions, joins, and row-level authorisation all belong in the system of record rather than in the index.

## Related Concepts
- Denormalisation for search
- Derived read models

## Diagram
```mermaid
flowchart TD
    A[Application Logic] --> B{Operation Type}
    B --> C[Exact Aggregation]
    B --> D[Transactional Consistency]
    B --> E[Relational Query]
    C --> F[Transactional Database or Warehouse]
    D --> F
    E --> G[Denormalise Fields at Indexing]
    G --> H[Meilisearch Retrieval]
```
