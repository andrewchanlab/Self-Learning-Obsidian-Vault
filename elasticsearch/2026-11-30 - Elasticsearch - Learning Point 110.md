---
title: "2026-11-30 - Elasticsearch - Learning Point 110"
tags:
  - learning
  - elasticsearch
created: 2026-11-30
---

# Stored Fields, Doc Values, and _source: Three Copies of the Same Truth

## English

Every Elasticsearch document is, in a sense, stored several times over, and each copy answers a different question. The `_source` field holds the original JSON you sent, byte for byte. Stored fields (`store: true` on a field) hold individually retrievable values that can be fetched without parsing the whole document. Doc values are a columnar, on-disk structure built at index time that lets the engine look up a field's value for a given document quickly — this is what powers sorting, aggregations, and scripting on field values. And the inverted index maps terms back to documents, which is what powers full-text search. Four structures, four jobs.

The reason for this redundancy is that search engines need to answer two opposite questions. "Which documents contain the term 'distributed'?" is a forward question answered by the inverted index. "What is the value of `price` in document 42?" is a backward question answered by doc values. Trying to answer the backward question from the inverted index would mean walking every term in the index — catastrophically slow. That is why `text` fields, which are analysed into many tokens, do not get doc values by default: the value of the original string is ambiguous once tokenised. `keyword` fields do get doc values, because one document has exactly one keyword value.

A concrete example: a `keyword` field `country` with a value `"Japan"` costs a small entry in the inverted index (term `Japan` → doc 42) plus a small entry in doc values (doc 42 → `Japan`). An aggregation `terms` on `country` reads doc values sequentially, which is fast and cache-friendly. A `text` field `description` with a long paragraph costs many postings in the inverted index but no doc values, so you cannot sort on it or aggregate on it directly — you would need a `.keyword` sub-field (a multi-field) to get that ability back.

`_source` is the most expensive of the four. It is a single compressed blob per document stored in a separate segment file. It exists so that you can retrieve the original document, reindex it, or update it — because updates in Elasticsearch are really delete-and-reinsert, the engine needs the original JSON to build the new document. Disabling `_source` saves disk but breaks `_update`, `_reindex`, and `_reindex`-based recovery. Most clusters should leave it on.

The practical lesson: 'indexed' and 'stored' are not the same thing. `index: true` means the field is searchable via the inverted index. `doc_values: true` (the default for most non-text types) means it is sortable and aggregatable. `store: true` means the individual value can be fetched without loading `_source`. `_source` is the original document. When you wonder why a field 'costs so much', the answer is usually that it is paying for all four at once — and the fix is to turn off the ones you do not need, field by field.

## 中文

每個 Elasticsearch 文件，某種意義上都被儲存了好幾次，而每一份副本回答的是不同的問題。`_source` 欄位保存你送進來的原始 JSON，一位元組不差。儲存欄位（欄位上設 `store: true`）保存可個別取回的數值，不必解析整份文件就能拿到。Doc values 是索引時建立的、存在磁碟上的欄式結構，讓引擎能快速查出某份文件在某欄位的值——排序、聚合、以及對欄位值的腳本運算，靠的就是它。而倒排索引把詞彙對應回文件，這是全文搜尋的動力來源。四種結構，四種職責。

這種冗餘存在的原因是：搜尋引擎要回答兩個方向相反的問題。「哪些文件含有『分散式』這個詞？」是正向問題，由倒排索引回答。「文件 42 的 `price` 值是多少？」是反向問題，由 doc values 回答。若想用倒排索引回答反向問題，就得走訪索引裡每一個詞——慢得災難性。這就是為什麼 `text` 欄位（會被分析成許多 token）預設沒有 doc values：字串一旦被切成 token，原始值就變得有歧義。`keyword` 欄位則有 doc values，因為一份文件在一個 keyword 欄位上恰好只有一個值。

具體例子：`keyword` 欄位 `country` 值為 `"Japan"`，在倒排索引裡佔一小筆（詞 `Japan` → 文件 42），在 doc values 裡也佔一小筆（文件 42 → `Japan`）。對 `country` 做 `terms` 聚合時，引擎順序讀取 doc values，速度快且對快取友善。`text` 欄位 `description` 存一整段文字，在倒排索引裡佔很多 posting，卻沒有 doc values，所以你無法直接對它排序或聚合——你得靠一個 `.keyword` 子欄位（multi-field）把這個能力要回來。

`_source` 是四者中最貴的。它是每份文件一個壓縮過的 blob，存在獨立的 segment 檔案裡。它存在的理由，是讓你能取回原始文件、重建索引、或更新文件——因為 Elasticsearch 的更新其實是刪除再插入，引擎需要原始 JSON 才能組出新的文件。關掉 `_source` 能省磁碟，但會弄壞 `_update`、`_reindex`，以及依賴 `_reindex` 的復原流程。大多數叢集應該讓它開著。

實務上的教訓是：「已索引」和「已儲存」不是同一件事。`index: true` 表示該欄位可透過倒排索引搜尋。`doc_values: true`（對大多數非 text 型別是預設）表示可排序、可聚合。`store: true` 表示可以不載入 `_source` 就取出個別值。`_source` 是原始文件。當你納悶某個欄位「為什麼這麼貴」，答案通常是它同時付了這四份錢——而解法是逐欄位關掉你不需要的那幾份。

## Key Takeaway

A field's cost is the sum of the structures it feeds — inverted index, doc values, stored fields, and _source — and you can turn each one off individually.

## Related Concepts
- Inverted index
- Doc values

## Diagram
```mermaid
flowchart TD
    A[Original JSON] --> B[_source]
    A --> C[Stored Fields]
    A --> D[Inverted Index]
    A --> E[Doc Values]
    D --> F[Full Text Search]
    E --> G[Sorting Aggregations Scripts]
    C --> H[Single Field Retrieval]
    B --> H
```
