---
title: "2026-11-25 - Elasticsearch - Learning Point 93"
tags:
  - learning
  - elasticsearch
created: 2026-11-25
---

# Field Data and Doc Values: Two Structures, Two Directions

## English

A search engine has to answer two very different questions: "which documents contain this term?" and "what is this term's value in this document?" The inverted index answers the first brilliantly — it maps term to document list — but it is terrible at the second, because to find a document's value for a field you would have to walk the term dictionary. Sorting, aggregating, and scripting all need the second question answered fast, so Elasticsearch maintains a second structure called doc values.

Doc values are columnar: for each field, a contiguous block on disk holding the value per document in document-ID order. Columnar layout means a sort or an aggregation can stream through one field's values sequentially without touching the rest of the document — exactly what you want when you compute a terms aggregation over a million documents. Doc values are built at index time, written to disk, and memory-mapped (or read through the OS page cache) at query time. They are the reason aggregations are fast and also the reason they cost disk: every `keyword` and numeric field you index adds a doc-values column, even if you never aggregate it. Setting `doc_values: false` on a field you only ever filter on saves that space.

`text` fields are the exception: they are analysed into many tokens, so a columnar per-document value makes little sense. If you try to sort or aggregate on a `text` field you get an error telling you to enable fielddata. Fielddata is the old mechanism — it builds an in-memory, uninverted structure per shard on first use, and it is famously expensive: it can consume heap proportional to the number of unique terms times documents. By default the fielddata cache size is unbounded, so it simply keeps growing until it reaches the fielddata circuit breaker limit; once that breaker trips, further requests that would grow the cache are rejected rather than served, and you have to clear the cache yourself (for example `POST /_cache/clear?fielddata=true`). Setting `indices.fielddata.cache.size` gives the cache a limit so it can evict least-recently-used entries instead. On a large index, enabling fielddata on a high-cardinality text field is one of the fastest ways to take down a node.

The modern advice is simple: if you need to sort or aggregate, use a `keyword` sub-field via `fields` (multi-fields) rather than enabling fielddata. You get doc values, you get exact matching, and you keep the analysed `text` field for relevance scoring. The only genuine use case for fielddata is aggregating on analysed tokens — for example, counting how often each stemmed word appears — and even then, a dedicated `keyword` field populated at ingest is usually cheaper and more predictable.

A useful mental model: the inverted index is the index you search with, doc values are the columns you analyse with, and fielddata is the emergency in-memory fallback you should treat as a red flag in a mapping review. When a cluster is running out of heap and the logs mention fielddata, the fix is almost never to raise the heap limit — it is to change which field you are aggregating on.

## 中文

搜尋引擎要回答兩種截然不同的問題：「哪些文件含有這個詞？」和「這份文件裡這個詞的值是甚麼？」倒排索引極擅長回答第一個——它把詞映射到文件清單——但對第二個卻很糟糕，因為要找出某份文件在某欄位的值，你得走遍整個詞典。排序、聚合和腳本都需要第二個問題被快速回答，所以 Elasticsearch 維護了第二種結構，叫 doc values。

Doc values 是列式的：對每個欄位，磁碟上一塊連續區域，按文件 ID 順序存放每份文件的值。列式佈局意味著排序或聚合可以順序掃過單一欄位的值，而不必碰文件的其他部分——這正是你在上百萬份文件上做 terms 聚合時想要的。Doc values 在索引時建立、寫到磁碟，查詢時以記憶體映射（或經作業系統頁快取）讀取。它們是聚合之所以快的理由，也是聚合之所以佔磁碟的理由：每個你索引的 `keyword` 和數值欄位都會加一列 doc values，即使你從不聚合它。對只會用來過濾的欄位設 `doc_values: false` 就能省下這塊空間。

`text` 欄位是例外：它們被分析成許多詞元，所以按文件存一個列式值沒多大意義。如果你試圖對 `text` 欄位排序或聚合，會收到錯誤，叫你去啟用 fielddata。Fielddata 是舊機制——首次使用時為每個分片在記憶體中建立一個「反轉回來」的結構，而且出名地昂貴：它可以消耗與「唯一詞數 × 文件數」成正比的堆積。預設情況下 fielddata 快取大小是無上限的，因此它會一路成長，直到觸及 fielddata 斷路器的上限；斷路器一旦跳脫，之後任何會讓快取繼續膨脹的請求都會被拒絕而不是被服務，你必須自己清空快取（例如 `POST /_cache/clear?fielddata=true`）。若設定 `indices.fielddata.cache.size`，快取就有上限，可以改為驅逐最久未使用的項目。在大索引上對高基數的 text 欄位啟用 fielddata，是讓節點最快倒下的方法之一。

現代的建議很簡單：需要排序或聚合就用 `fields`（多欄位）加一個 `keyword` 子欄位，而不是啟用 fielddata。你得到 doc values、得到精確匹配，還保留了被分析的 `text` 欄位做相關性評分。Fielddata 唯一真正的用途是對已分析的詞元做聚合——例如統計每個詞幹出現多少次——即使如此，在攝入時填充一個專用 `keyword` 欄位通常更便宜也更可預測。

一個好用的心智模型：倒排索引是你用來搜尋的索引，doc values 是你用來分析的欄，fielddata 則是應急用的記憶體後備，在 mapping 審查時應該當作紅旗。當叢集堆積耗盡而日誌提到 fielddata，解法幾乎從來不是調高堆積上限——而是改變你聚合的欄位。

## Key Takeaway

Doc values serve sorting and aggregation column-wise; fielddata is an expensive in-memory fallback for analysed text that a mapping review should treat as a warning sign.

## Related Concepts
- Shard-Level Caching
- Text Analysis in Practice

## Diagram
```mermaid
flowchart TD
    Q1[Query Which documents contain term] --> INV[Inverted Index term to document list]
    Q2[Query What is value in document] --> DV[Doc Values columnar per document]
    DV --> SORT[Fast Sorting]
    DV --> AGG[Fast Aggregations]
    DV --> SCRIPT[Fast Scripting]
    TEXT[Text Field Analysed] --> FD[Fielddata in memory per shard]
    FD --> COST[Heap Cost and Circuit Breaker]
```
