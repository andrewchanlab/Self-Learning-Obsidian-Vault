---
title: "2026-12-11 - Elasticsearch - Learning Point 142"
tags:
  - learning
  - elasticsearch
created: 2026-12-11
---

# Same Field, Different Jobs: How Doc Values, Norms, and Stored Fields Divide the Work

## English

A single field in Elasticsearch is not stored once. Depending on its mapping, it may be represented in several distinct structures, each serving a different job. The inverted index maps terms to the documents containing them — that is what makes `match` queries fast. Doc values are a columnar, on-disk structure that maps documents to their field values — that is what makes sorting, aggregations, and scripting efficient. Norms store per-document length and boost information used by scoring. Stored fields hold the original values for fields you asked to store explicitly, and `_source` holds the entire original JSON document. These are not redundant copies; they are different access patterns optimised for different operations.

An analogy: think of a book. The index at the back tells you which pages mention a word — that is the inverted index. A separate table of contents organised by chapter tells you what is on each page in order — that is doc values. A summary column noting how long each chapter is (used to weight relevance) is norms. The original manuscript is `_source`. If you only had the index, you could find pages mentioning a word but could not sort them or count per-chapter totals efficiently. If you only had doc values, you could sort and aggregate but not search by term. Elasticsearch keeps multiple structures because different queries need different views.

This is why mapping choices have consequences beyond storage. Setting `doc_values: false` on a field saves disk but makes it unusable for sorting and aggregations. Disabling norms (`norms: false`) saves memory and disk but removes length normalisation from scoring — fine for filter-only fields, dangerous for fields you rank on. Turning off the inverted index (`index: false`) means the field can be retrieved and aggregated but never searched by term. Each toggle is a trade: you are choosing which structures exist, and therefore which operations are cheap and which become impossible.

A common misconception is that `_source` is the document. It is not. `_source` is the original JSON you sent; the actual searchable content lives in the inverted index, doc values, and stored fields. If you disable `_source`, you can still search and aggregate, but you cannot reindex without reconstructing the document from stored fields, and you cannot use update-by-query the same way. Conversely, if you enable `store: true` on a field, you get a separate stored copy that can be retrieved with `stored_fields` even when `_source` is disabled. Understanding which structure serves which operation is what turns mapping from a checklist into an engineering decision.

## 中文

Elasticsearch 中的同一個欄位並不是只存一份。視它的 mapping 而定，它可能出現在好幾種不同的結構中，每一種負責不同的工作。倒排索引把詞項對應到包含它們的文件——這讓 `match` 查詢變快。Doc values 是一種欄式（columnar）、存在磁碟上的結構，把文件對應到它們的欄位值——這讓排序、聚合與腳本執行更有效率。Norms 儲存每份文件的長度與 boost 資訊，供評分使用。Stored fields 保存你明確要求儲存的欄位原始值，而 `_source` 保存整份原始 JSON 文件。這些不是冗餘的副本，而是針對不同操作最佳化的不同存取模式。

打個比方：想像一本書。書末的索引告訴你哪些頁面提到某個詞——那就是倒排索引。另一份按章節排列的目錄告訴你每頁依序有什麼——那就是 doc values。一欄註記每章有多長的摘要（用來加權相關性）就是 norms。原始手稿就是 `_source`。如果你只有索引，你能找到提到某詞的頁面，卻無法有效率地排序或統計每章總量。如果你只有 doc values，你能排序與聚合，卻無法按詞搜尋。Elasticsearch 保留多種結構，因為不同的查詢需要不同的視圖。

這就是為何 mapping 的選擇影響的不只是儲存。在欄位上設 `doc_values: false` 能省磁碟，卻讓它不能用於排序與聚合。關閉 norms（`norms: false`）能省記憶體與磁碟，卻移除了評分中的長度正規化——對只做過濾的欄位沒問題，對你要排序相關性的欄位則很危險。關掉倒排索引（`index: false`）意味著該欄位可以取出、可以聚合，卻永遠不能按詞搜尋。每個開關都是一種取捨：你是在選擇哪些結構存在，因而決定哪些操作便宜、哪些變得不可能。

一個常見的誤解是以為 `_source` 就是文件。它並不是。`_source` 是你送出的原始 JSON；真正可搜尋的內容存在於倒排索引、doc values 與 stored fields 中。如果你停用 `_source`，你仍然可以搜尋與聚合，但無法在不從 stored fields 重建文件的情況下重新索引，也無法用同樣的方式做 update-by-query。反過來說，如果你在某欄位設 `store: true`，你會得到一份獨立的儲存副本，即使 `_source` 被停用也能用 `stored_fields` 取出。理解哪個結構服務哪個操作，正是把 mapping 從一張檢查清單變成工程決策的關鍵。

## Key Takeaway

Each field may live in several structures — inverted index, doc values, norms, stored fields, _source — and every mapping toggle decides which operations stay cheap and which become impossible.

## Related Concepts
- Doc Values and Sorting
- Norms and Relevance Scoring

## Diagram
```mermaid
flowchart TD
    A[Single Field] --> B[Inverted Index]
    A --> C[Doc Values]
    A --> D[Norms]
    A --> E[Stored Fields]
    A --> F[Source JSON]
    B --> G[Term Search]
    C --> H[Sort and Aggregate]
    D --> I[Scoring]
    E --> J[Retrieval]
    F --> J
```
