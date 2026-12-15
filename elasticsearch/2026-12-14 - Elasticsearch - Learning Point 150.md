---
title: "2026-12-14 - Elasticsearch - Learning Point 150"
tags:
  - learning
  - elasticsearch
created: 2026-12-14
---

# The `_terms_enum` API: Listing What Actually Exists in a Field

## English

Suppose you are building a filter UI and you want to show the user a list of every distinct value that exists in a `keyword` field — every category, every tag, every status. The obvious tool is the `terms` aggregation, but the `terms` aggregation has two well-known limitations: it returns only the top N buckets by document count (default size 10), and it builds those buckets by scanning and counting across every matching document. For a field with millions of distinct values, that is expensive, and you still only see the popular ones. The `_terms_enum` API exists to solve exactly this problem: it walks the actual term dictionary of the field and returns terms that exist, in sorted order, without counting documents at all.

A call looks like `GET /my-index/_terms_enum` with a body such as `{ "field": "category", "string": "elec", "size": 20 }`. The `string` parameter is a prefix filter — only terms starting with `elec` are returned — and the results come back in lexicographic order along with a `complete` flag. That flag is false when the enumeration was cut short by a timeout (the default is one second) or by a node error, in which case the returned terms should be treated as approximate. The documented causes are exactly those two; a `size` limit simply returns fewer terms. Because it reads from the term dictionary rather than from the inverted lists, it is dramatically cheaper than a `terms` aggregation over the same field, and it can return rare values that a top-N aggregation would never surface.

The mechanism behind it is worth understanding. Every `keyword` field in Lucene has a term dictionary — a sorted structure (typically an FST plus a block-based term index) mapping each distinct term to its postings list. The `_terms_enum` API performs an ordered scan over this dictionary using the `string` as a seek point, so the cost is roughly proportional to the number of terms matched, not the number of documents. This is why it is so fast even on enormous indices: it never touches the postings lists, only the dictionary keys.

There are important limitations. `_terms_enum` only works on fields that are indexed as `keyword`, `constant_keyword`, `flattened`, `version` or `ip` — it does not work on `text` fields, because their term dictionary contains analysed tokens rather than the original values. It also does not return document counts, so if you need to display "Electronics (1,234 items)" you still need an aggregation for the counts. And the terms it returns may include terms from documents that have been deleted, since a deleted document is only marked as deleted until the segment is merged. And it is intended for interactive enumeration, not for bulk export of every term in a huge field; the `size` parameter caps how many come back per call.

In practice the pattern is: use `_terms_enum` to populate a typeahead or filter picker with the values that genuinely exist, and use a `terms` aggregation (or a filtered count) only for the small number of values the user actually selects. This keeps the expensive counting work proportional to user interest rather than to the size of the field's vocabulary, which is a much better match for how people actually browse data.

## 中文

假設你正在建立一個篩選介面，想向使用者展示某個 `keyword` 欄位裡所有實際存在的不同值——每個分類、每個標籤、每個狀態。最直接的工具是 `terms` aggregation，但 `terms` aggregation 有兩個眾所周知的限制：它只會按文件數量回傳前 N 個 bucket（預設大小為 10），而且它要掃描並統計所有符合的文件才能建立那些 bucket。對於一個有數百萬個不同值的欄位來說，這樣做很昂貴，而且你仍然只會看到最熱門的那些。`_terms_enum` API 正是為了這個問題而存在：它直接走訪欄位真正的詞典（term dictionary），按排序回傳實際存在的詞，完全不做文件統計。

呼叫方式像這樣：`GET /my-index/_terms_enum`，body 例如 `{ "field": "category", "string": "elec", "size": 20 }`。`string` 參數是一個前綴篩選——只有以 `elec` 開頭的詞會被回傳——結果會按字典序回傳，並附帶一個 `complete` 標記。當枚舉被逾時（預設一秒）或節點錯誤中斷時，這個標記會是 false，此時回傳的詞應視為近似值。官方文件列出的成因就係這兩項；純粹撞到 `size` 上限，只是回傳較少的詞。因為它是從詞典而不是從倒排列表讀取，所以比對同一欄位做 `terms` aggregation 便宜得多，而且它可以回傳那些 top-N aggregation 永遠不會浮現的罕見值。

它背後的機制值得理解。Lucene 中每個 `keyword` 欄位都有一個詞典——一個已排序的結構（通常是 FST 加上一個以 block 為基礎的詞索引），把每個不同的詞映射到它的倒排列表（postings list）。`_terms_enum` API 以 `string` 作為尋找起點，對這個詞典做有序掃描，所以成本大致與匹配到的詞數成正比，而不是與文件數成正比。這就是為甚麼它即使在極大的索引上仍然那麼快：它從不觸碰倒排列表，只碰詞典的鍵。

它也有重要的限制。`_terms_enum` 只適用於以 `keyword`、`constant_keyword`、`flattened`、`version` 或 `ip` 索引的欄位——它不適用於 `text` 欄位，因為 `text` 欄位的詞典裝的是分析後的 token，而不是原始值。它也不會回傳文件數量，所以如果你要顯示「電子產品（1,234 件）」，你仍然需要 aggregation 來取得計數。而且它回傳的詞可能包含已刪除文件帶來的詞——文件被刪除後要到 segment 合併前才會真正標記為已刪除。而且它是為互動式枚舉而設，不是用來大量匯出一個巨大欄位裡的每一個詞；`size` 參數限制了每次回傳的數量。

在實務上，模式是這樣的：用 `_terms_enum` 去填充 typeahead 或篩選選擇器，展示真正存在的值；而只對使用者實際選中的那小撮值，才用 `terms` aggregation（或帶 filter 的 count）。這樣就令昂貴的統計工作與使用者的興趣成正比，而不是與欄位詞彙表的大小成正比——這更貼合人們實際瀏覽數據的方式。

## Key Takeaway

`_terms_enum` reads the field's term dictionary directly to list existing values cheaply, making it the right tool for filter pickers and typeahead, while `terms` aggregations remain the tool for counts.

## Related Concepts
- Term dictionary and FST
- Terms aggregation

## Diagram
```mermaid
flowchart TD
    A[User requests distinct values] --> B{Choose API}
    B --> C[Terms aggregation]
    B --> D[_terms_enum API]
    C --> E[Scan documents and count]
    E --> F[Top N buckets only]
    D --> G[Seek term dictionary with prefix]
    G --> H[Return sorted existing terms]
```
