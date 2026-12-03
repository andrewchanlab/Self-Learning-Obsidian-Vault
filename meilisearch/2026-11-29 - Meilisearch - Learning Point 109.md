---
title: "2026-11-29 - Meilisearch - Learning Point 109"
tags:
  - learning
  - meilisearch
created: 2026-11-29
---

# Query Patterns That Hurt: Wildcards, Deep Pagination, and Expensive Filters

## English

Most Meilisearch queries are cheap, but a few patterns are quietly expensive, and knowing them lets you design around them instead of discovering them in production. The first is the leading wildcard. A query like `*phone` forces the engine to consider every term that ends in `phone`, which means walking a large portion of the term dictionary rather than jumping straight to a known prefix. Trailing wildcards (`phone*`) are what the engine is built for — that is essentially how search-as-you-type works — but leading wildcards invert the data structure's advantage. If you need suffix matching, the usual fix is to store a reversed copy of the field and search on that.

The second is deep pagination. Meilisearch's `offset` and `limit` parameters look like SQL's, but the engine still has to rank candidates before it can skip them. Asking for page 500 means ranking far more hits than asking for page 1, and the cost grows with the offset. This is not unique to Meilisearch — every ranked search engine has this shape — but it is easy to forget when your UI has numbered pages. For deep traversal, cursor-based pagination or exporting results in bulk is usually the right answer, and infinite scroll that keeps `offset` small is friendlier than a page selector that lets users jump to page 900.

The third is filter combinations that cannot use an index. Meilisearch builds filterable-attribute indexes, so a filter on a declared filterable field is fast. But a filter that combines many attributes with OR, or that applies a range across a high-cardinality numeric field, can force the engine to intersect large candidate sets. The practical guidance: declare only the fields you actually filter on as filterable (each one costs memory), prefer equality and small ranges over wide ones, and test your real filter shapes rather than assuming all filters are equal.

The fourth is the very broad query. A single common word like `the` or a one-character prefix can match a huge fraction of the corpus, and the engine must rank all of it. Stop words help here, and so does requiring a minimum word length in your UI before firing a query. Firing a search on every keystroke from the first character is a common source of load that looks like a search-quality problem but is really a query-volume problem.

None of these patterns is a bug; they are the natural cost of a ranked, typo-tolerant engine. The skill is recognising which of your product's features map onto which expensive pattern, and shaping the UI and the index so that the common path stays cheap. Measure with realistic queries, watch latency by query shape rather than as a single average, and treat a slow query as a design signal rather than an engine failure.

## 中文

大多數 Meilisearch 查詢都很便宜，但有幾種模式其實悄悄很貴；認識它們，你就能在設計時繞開，而不是在生產環境才發現。第一種是前置萬用字元（leading wildcard）。像 `*phone` 這樣的查詢，會逼引擎考慮所有以 `phone` 結尾的詞項，等於要走過一大片詞典，而不是直接跳到已知的字首。後置萬用字元（`phone*`）才是引擎擅長的——搜尋即輸入（search-as-you-type）本質上就是這樣運作——但前置萬用字元把資料結構的優勢反轉了。若你確實需要字尾比對，常見解法是另外儲存一份反轉的欄位，並在該欄位上搜尋。

第二種是深層分頁（deep pagination）。Meilisearch 的 `offset` 與 `limit` 引數看起來像 SQL，但引擎仍然必須先排序候選結果，才能跳過它們。要求第 500 頁，意味著要排序遠比第 1 頁更多的命中結果，成本隨 offset 成長。這不是 Meilisearch 獨有——每個有排序的搜尋引擎都是這個形狀——但當你的介面有編號分頁時很容易忘記。要深層遍歷，遊標式分頁（cursor-based pagination）或批次匯出結果通常是正解；而讓 `offset` 保持很小的無限捲動，也比讓使用者能跳到第 900 頁的分頁選擇器友善得多。

第三種是無法用到索引的過濾組合。Meilisearch 會為可過濾屬性建立索引，所以對已宣告為可過濾欄位的過濾很快。但若過濾條件用 OR 串起許多屬性，或對高基數（high-cardinality）的數值欄位做範圍過濾，就可能逼引擎去交集龐大的候選集合。實務建議是：只把你真正會過濾的欄位宣告為可過濾（每個都要花記憶體），偏好等值與小範圍而非大範圍，並且測試你真實的過濾形狀，而不是假設所有過濾都一樣。

第四種是極度寬泛的查詢。像 `the` 這樣的常見單字，或只有一個字元的字首，可能命中語料的極大比例，而引擎必須把它們全部排序。停用詞（stop words）在這裡有幫助，在使用者介面要求最小字元數才送出查詢也有幫助。從第一個字元起、每敲一鍵就送出搜尋，是常見的負載來源，看起來像搜尋品質問題，實際上卻是查詢量問題。

這些模式都不是 bug，而是有排序、有錯字容忍的引擎的自然成本。真正的技能，是認出你產品裡哪些功能對應到哪種昂貴模式，並調整介面與索引，讓常見路徑保持便宜。用真實查詢量測，依查詢形狀觀察延遲而不是隻看單一平均值，並把慢查詢當成設計訊號，而不是引擎故障。

## Key Takeaway

A handful of query shapes — leading wildcards, deep offsets, unindexable filter combinations, and very broad terms — carry most of the cost, so design the UI and index around them.

## Related Concepts
- Query cost model
- Filterable attribute indexing

## Diagram
```mermaid
flowchart TD
    A[Query] --> B{Pattern}
    B --> C[Leading Wildcard]
    B --> D[Deep Pagination]
    B --> E[Expensive Filters]
    C --> F[Scan Term Dictionary]
    F --> G[Store Reversed Field]
    D --> H[Rank Large Candidate Set]
    H --> I[Use Cursor Pagination]
    E --> J[Intersect Large Sets]
    J --> K[Declare Few Filterable Fields]
```
