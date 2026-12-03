---
title: "2026-12-04 - Elasticsearch - Learning Point 121"
tags:
  - learning
  - elasticsearch
created: 2026-12-04
---

# The `missing` Aggregation and the Empty Bucket: Counting What Is Not There

## English

Aggregations are built to count things that exist — documents in a bucket, values in a field, terms in a set. But a surprising amount of analytics is about what is absent: how many orders have no shipping address, how many users never logged in, how many products have no category assigned. Elasticsearch's `missing` aggregation exists precisely for this. It creates a bucket containing all documents where the aggregated field has no value at all — not null, not empty string, but genuinely absent from the document or set to `null`. `{"aggs": {"no_category": {"missing": {"field": "category"}}}}` returns a single bucket whose `doc_count` is the number of documents lacking that field.

The subtlety that trips people up is what 'missing' means. A field with an empty string `""` is not missing. A field with an empty array `[]` is not missing. A field explicitly set to `null` is missing, because Elasticsearch does not index nulls — a null value produces no term in the inverted index, so as far as the index is concerned, the field is absent. This is consistent with how the `exists` query behaves, and the two are designed to agree: `{"exists": {"field": "category"}}` matches exactly the documents that the `missing` aggregation does not count. If you need to treat empty strings as missing, you must normalise at ingest time — for example with a `script` processor or by omitting the field entirely when the value is empty.

The `missing` aggregation becomes far more useful when combined with sub-aggregations. You can ask, of the documents missing a category, how are they distributed by source system? `{"aggs": {"no_category": {"missing": {"field": "category"}, "aggs": {"by_source": {"terms": {"field": "source"}}}}}}`. This turns a simple count into a diagnostic: not just '5000 documents have no category' but '4800 of them came from the legacy importer'. That kind of breakdown is what makes the `missing` aggregation worth reaching for rather than just running a `must_not` exists query and counting hits. The aggregation runs in a single pass alongside other aggregations, while a separate query is a whole additional round trip.

A related pattern is the `filter` aggregation with an `exists` clause, which lets you build both 'has' and 'has not' buckets in one request. `{"aggs": {"with_category": {"filter": {"exists": {"field": "category"}}}, "without_category": {"filter": {"bool": {"must_not": {"exists": {"field": "category"}}}}}}}` gives you two counts side by side. This is often clearer than the `missing` aggregation because the intent is explicit in the filter, and it composes naturally with other filters — for example, restricting both buckets to documents created in the last day. The `missing` aggregation is simpler when you only need the absent count, but the `filter` aggregation is more flexible when you are building a dashboard with multiple related counts.

One caveat: aggregating on a `text` field is not allowed by default, because aggregations need doc values and `text` fields do not have them (they have an inverted index instead). If you try to run a `missing` aggregation on a `text` field, you will get an error telling you to enable fielddata, which is almost always the wrong answer because fielddata is expensive and loads the whole field into heap. The right fix is to add a `keyword` sub-field via multi-fields and aggregate on that. The `missing` aggregation will then work correctly, and it will correctly count documents where the `keyword` sub-field has no value — which, for a document that has the `text` field but an empty string, is the same as counting documents with an empty string. This is a good reminder that 'missing' is defined by the index, not by what you think the document contains.

## 中文

聚合是為了計算「存在的東西」而生的——桶中的文件、欄位中的值、集合中的詞項。但出乎意料地，很多分析其實是關於「不存在的東西」：多少訂單沒有收貨地址、多少使用者從未登入、多少產品沒有分類。Elasticsearch 的 `missing` 聚合正是為此存在。它建立一個桶，裝著所有被聚合欄位完全沒有值的文件——不是 null、不是空字串，而是文件中真的不存在、或設為 `null`。`{"aggs": {"no_category": {"missing": {"field": "category"}}}}` 回傳單一桶，其 `doc_count` 就是缺少該欄位的文件數。

讓人踩坑的微妙之處在於「missing」到底是什麼意思。欄位值是空字串 `""` 不算 missing。空陣列 `[]` 不算 missing。明確設為 `null` 的欄位算 missing，因為 Elasticsearch 不索引 null——null 值在倒排索引中不產生任何詞項，所以對索引而言，該欄位就是不存在。這與 `exists` 查詢的行為一致，兩者本來就設計成互相吻合：`{"exists": {"field": "category"}}` 匹配的，正好就是 `missing` 聚合不計入的那些文件。若你要把空字串也視為 missing，必須在索引時正規化——例如用 `script` processor，或在值為空時乾脆省略該欄位。

`missing` 聚合在搭配子聚合時有用得多。你可以問：在缺少分類的文件中，它們按來源系統如何分佈？`{"aggs": {"no_category": {"missing": {"field": "category"}, "aggs": {"by_source": {"terms": {"field": "source"}}}}}}`。這把單純的計數變成診斷：不只是「5000 份文件沒有分類」，而是「其中 4800 份來自舊版匯入器」。這種細分正是 `missing` 聚合值得使用、而不是只跑一個 `must_not` exists 查詢數命中數的原因。聚合與其他聚合同趟執行，而另外一個查詢則是多一整個來回。

一個相關的模式是搭配 `exists` 子句的 `filter` 聚合，讓你在同一個請求中同時建立「有」和「沒有」兩個桶。`{"aggs": {"with_category": {"filter": {"exists": {"field": "category"}}}, "without_category": {"filter": {"bool": {"must_not": {"exists": {"field": "category"}}}}}}}` 給你兩個並排的計數。這通常比 `missing` 聚合更清楚，因為意圖明確寫在 filter 裡，而且能自然與其他 filter 組合——例如把兩個桶都限制在最近一天建立的文件。當你只需要缺失計數時，`missing` 聚合較簡單；但當你在建一個含多個相關計數的儀表板時，`filter` 聚合更有彈性。

一個提醒：預設不允許對 `text` 欄位做聚合，因為聚合需要 doc values，而 `text` 欄位沒有 doc values（它有的是倒排索引）。若你試圖對 `text` 欄位跑 `missing` 聚合，會得到一個錯誤，要你啟用 fielddata——這幾乎總是錯的答案，因為 fielddata 很昂貴，會把整個欄位載入堆積記憶體。正確的修法是透過 multi-fields 加一個 `keyword` 子欄位，再對它聚合。`missing` 聚合就會正常運作，也會正確計入 `keyword` 子欄位沒有值的文件——而對於一份有 `text` 欄位但值為空字串的文件來說，這就等於計入空字串的文件。這正好提醒我們：「missing」是由索引定義的，不是由你以為文件裡有什麼定義的。

## Key Takeaway

The `missing` aggregation counts documents where a field is genuinely absent from the index, and pairing it with sub-aggregations turns a bare count into a diagnostic breakdown.

## Related Concepts
- exists query
- filter aggregation

## Diagram
```mermaid
flowchart TD
    A[Documents] --> B{Field category present}
    B --> C[Indexed term]
    B --> D[No term in index]
    D --> E[missing aggregation bucket]
    E --> F[doc_count of absent docs]
    E --> G[Sub aggregation by source]
    C --> H[exists query matches]
    D --> H
```
