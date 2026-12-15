---
title: "2026-12-14 - Elasticsearch - Learning Point 149"
tags:
  - learning
  - elasticsearch
created: 2026-12-14
---

# The `search_as_you_type` Field Type: Built-In Autocomplete Without a Suggester

## English

Most people reach for the completion suggester when they need autocomplete, but Elasticsearch also ships a field type called `search_as_you_type` that solves a related problem in a completely different way. When you map a field as `search_as_you_type`, the analyzer at index time produces not just the normal tokens but also a chain of n-gram sub-tokens: for the text "quick brown fox", the root field indexes the ordinary tokens `quick`, `brown` and `fox`; the `_2gram` sub-field indexes the two-word shingles `quick brown` and `brown fox`; the `_3gram` sub-field indexes `quick brown fox`; and the separate `_index_prefix` sub-field additionally indexes prefixes of the trailing shingle tokens — for `quick brown fox` that means prefixes of `brown fox` and of `fox` — even though those do not appear as terms in the `_3gram` sub-field. The result is that a query for a partial word like `quic` or a partial phrase like `quick bro` can match as a normal `match` or `match_phrase_prefix` query without any special suggester machinery.

The key difference from the completion suggester is that the completion suggester is a dedicated data structure — a finite-state transducer stored in a separate in-memory structure — optimised for fast prefix lookups and returning whole documents, but it does not rank results by relevance the way normal queries do. `search_as_you_type` instead lets you stay inside the ordinary query DSL: you can combine the prefix match with filters, boosts, `function_score`, or aggregations, and you get normal BM25 scoring over the generated shingles. It is not a fast dedicated structure; it is just a clever mapping that makes ordinary search behave like autocomplete.

A typical mapping looks like this: `"title": { "type": "search_as_you_type", "max_shingle_size": 3 }`. Under the hood this expands into several sub-fields: `title`, `title._2gram`, `title._3gram`, and `title._index_prefix`. That means the same source text is stored multiple times in the index, which increases index size and indexing cost. The `_index_prefix` sub-field specifically stores prefixes of the trailing shingle tokens, which is what makes prefix matching on the final word work smoothly while you are still typing. A prefix query against the root field or any sub-field is rewritten into a term query on `_index_prefix`, which is why it is cheaper than a prefix query on an ordinary text field.

To query it you normally use a `multi_match` query of type `bool_prefix` against the field and its sub-fields, for example `{ "multi_match": { "query": "quick bro", "type": "bool_prefix", "fields": ["title", "title._2gram", "title._3gram"] } }`. The `bool_prefix` type treats the last token in the query as a prefix and the earlier tokens as exact terms, which is exactly the semantics you want for typeahead. If you just used a plain `match` query, the final partial word would not match until it was complete.

When should you use which? Use the completion suggester when you need very low-latency suggestions over a potentially huge vocabulary (millions of unique completions) and you can accept its ranking model. Use `search_as_you_type` when you want autocomplete behaviour that is fully integrated with relevance scoring, filters, and aggregations, and when the field cardinality is moderate. The trade-off is real: `search_as_you_type` costs more in index size and refresh work, while the completion suggester costs more in memory and is harder to combine with other query features.

## 中文

大部分人一講到自動完成（autocomplete），第一時間會想到 completion suggester；但 Elasticsearch 其實還內建了一種叫 `search_as_you_type` 的欄位類型，用完全不同的方法去解決相關問題。當你把欄位映射為 `search_as_you_type`，索引時的分析器除了產生正常 token 之外，還會產生一串 n-gram 子 token：例如文字「quick brown fox」，root 欄位索引的是一般詞元 `quick`、`brown` 與 `fox`；`_2gram` 子欄位索引兩個詞的 shingle `quick brown` 與 `brown fox`；`_3gram` 子欄位索引 `quick brown fox`；獨立的 `_index_prefix` 子欄位還會額外索引尾部 shingle 詞元的前綴——對 `quick brown fox` 而言，就是 `brown fox` 與 `fox` 的前綴——即使它們並不是 `_3gram` 子欄位中的詞。結果就是：查詢像 `quic` 這種未完成的字，或者 `quick bro` 這種未完成的短語，都可以用普通的 `match` 或 `match_phrase_prefix` 查詢命中，完全不需要任何 suggester 的特別機制。

與 completion suggester 最關鍵的分別，在於 completion suggester 是一個專用的資料結構——一個存在獨立記憶體結構內的有限狀態轉換器（finite-state transducer）——專門為快速前綴查詢而設，但它不會像正常查詢那樣按相關性排序。相反，`search_as_you_type` 讓你留在普通的 query DSL 之內：你可以把前綴匹配與 filter、boost、`function_score` 或 aggregation 結合，並且對產生的 shingle 得到正常的 BM25 評分。它不是一個快速的專用結構；它只是一個聰明的 mapping，令普通搜尋表現得像自動完成。

典型的 mapping 長這樣：`"title": { "type": "search_as_you_type", "max_shingle_size": 3 }`。底層它會展開成幾個子欄位：`title`、`title._2gram`、`title._3gram` 和 `title._index_prefix`。這意味著同一段原始文字會在索引內被儲存多次，令索引大小和索引成本都上升。`_index_prefix` 子欄位專門儲存尾部 shingle 詞元的前綴，這正是令你還在打字時、最後一個字的前綴匹配可以順暢運作的原因。針對 root 欄位或任何子欄位的前綴查詢，都會被改寫成對 `_index_prefix` 的 term query，因此比對普通文字欄位做前綴查詢更省。

查詢時你通常會用 `bool_prefix` 類型的 `multi_match` 查詢，針對該欄位及其子欄位，例如 `{ "multi_match": { "query": "quick bro", "type": "bool_prefix", "fields": ["title", "title._2gram", "title._3gram"] } }`。`bool_prefix` 類型會把查詢中最後一個 token 當作前綴、較早的 token 當作完整詞語，這正是 typeahead 想要的語意。如果你只用普通的 `match` 查詢，最後那個未完成的字要等到完整輸入才會命中。

甚麼時候用哪一個？當你需要對可能極大的詞彙表（數以百萬計的獨特完成詞）提供超低延遲的建議，而你又可以接受它的排序模型時，就用 completion suggester。當你想要一個與相關性評分、filter 和 aggregation 完全整合的自動完成行為，而欄位的基數（cardinality）又不算太高時，就用 `search_as_you_type`。這個取捨是真實的：`search_as_you_type` 在索引大小和 refresh 工作上代價更高，而 completion suggester 就在記憶體上代價更高，而且更難與其他查詢功能結合。

## Key Takeaway

`search_as_you_type` gives you autocomplete inside the normal query DSL by expanding one field into shingle and prefix sub-fields, trading index size for relevance-aware typeahead.

## Related Concepts
- Completion suggester
- Edge n-grams and shingles

## Diagram
```mermaid
flowchart TD
    A[Source text quick brown fox] --> B[search_as_you_type mapping]
    B --> C[Shingles up to max_shingle_size]
    C --> D[quick brown fox shingles]
    D --> E[Edge ngram prefixes]
    E --> F[Multiple subfields stored]
    F --> G[Ordinary match query]
    G --> H[BM25 scored autocomplete results]
```
