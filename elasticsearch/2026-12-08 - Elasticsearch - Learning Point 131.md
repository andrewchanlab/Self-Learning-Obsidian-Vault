---
title: "2026-12-08 - Elasticsearch - Learning Point 131"
tags:
  - learning
  - elasticsearch
created: 2026-12-08
---

# The `terms` Query on a Keyword Field Is Not a Text Search

## English

A very common beginner mistake is to write a `terms` query against a `text` field and expect it to behave like a filter on the whole value. It does not. A `text` field is passed through an analyzer at index time, which lowercases, splits on whitespace, and may stem or remove stop words. The result is a set of tokens, and `terms` matches against those tokens, not against the original string. So if you index "New York" into a `text` field with the standard analyzer, the terms stored are `new` and `york`. A `terms` query with the value "New York" will not match because that exact token does not exist. A `terms` query with "new" will match, which is almost never what the user meant.

The fix is to use `keyword` for exact-value filtering. A `keyword` field is not analyzed: the entire string is stored as a single token, preserving case, spaces, and punctuation. `terms` against `keyword` then behaves like SQL `IN`: it matches documents whose whole field value equals one of the listed strings. This is why multi-field mappings (`text` plus a `.keyword` sub-field) are so common: the `text` version serves relevance-ranked search, and the `.keyword` version serves exact filtering, sorting, and aggregations.

There is a subtlety with case sensitivity. `keyword` fields are case-sensitive by default. "Apple" and "apple" are different tokens. If your data has inconsistent casing, either normalise it at index time with an ingest pipeline, or add a `normalizer` to the `keyword` mapping that lowercases values. A normalizer is to `keyword` what an analyzer is to `text`, but it can only do character-level transformations, not tokenization, because `keyword` has exactly one token.

A related trap is that `terms` on a `text` field can still return surprising matches. If the analyzer stems aggressively, "running" may be indexed as "run", so a `terms` query for "run" will match documents containing "running". This is not wrong, but it means the query is really operating on analyzed tokens, not on what the user typed. When debugging, the `_analyze` API is the fastest way to see exactly which tokens exist for a given field and value.

The mental model: `match` queries are for `text` fields and go through the analyzer at query time; `term` and `terms` queries are for `keyword`, numeric, date, and other exact-value fields and bypass analysis entirely. Mixing them up produces either zero results or quietly wrong ones, and neither failure is loud. Treat the field type as a contract that dictates which query family you are allowed to use.

## 中文

一個非常常見的初學者錯誤，就是對 `text` 欄位寫 `terms` 查詢，並期望它像對整個值做過濾一樣運作。它不會。`text` 欄位在索引時會經過分析器（analyzer），分析器會轉小寫、按空白切分，也可能做詞幹化（stemming）或移除停用詞（stop words）。結果是一組 token，而 `terms` 是對這些 token 做匹配，不是對原始字串。所以如果你把「New York」用標準分析器索引進 `text` 欄位，實際儲存的 term 是 `new` 和 `york`。用「New York」這個值去下 `terms` 查詢不會匹配，因為這個完整的 token 根本不存在。用「new」去查則會匹配，但這幾乎永遠不是使用者想要的意思。

解法是用 `keyword` 來做精確值過濾。`keyword` 欄位不做分析：整個字串被存成單一 token，保留大小寫、空格與標點。對 `keyword` 下 `terms` 就等同於 SQL 的 `IN`：它匹配整個欄位值等於清單中任一字串的文件。這就是為什麼多欄位映射（`text` 加 `.keyword` 子欄位）如此常見：`text` 版本服務於相關性排序的搜尋，`.keyword` 版本則服務於精確過濾、排序與聚合。

有一個大小寫的細節。`keyword` 欄位預設區分大小寫。「Apple」與「apple」是不同的 token。如果你的資料大小寫不一致，可以在索引時用 ingest pipeline 正規化，或在 `keyword` 映射上加一個 `normalizer` 把值轉小寫。normalizer 對 `keyword` 的關係，就像 analyzer 對 `text` 的關係，但它只能做字元層級的轉換，不能做分詞，因為 `keyword` 恰好只有一個 token。

另一個相關的陷阱是：對 `text` 欄位下 `terms` 仍可能回傳出人意料的匹配。如果分析器做很積極的詞幹化，「running」可能被索引成「run」，所以用「run」下 `terms` 會匹配到含「running」的文件。這不算錯，但代表查詢真正操作的是分析後的 token，而不是使用者輸入的字面。除錯時，`_analyze` API 是查看某欄位某值實際存在哪些 token 最快的方法。

心智模型：`match` 查詢是給 `text` 欄位用的，查詢時會再走一次分析器；`term` 與 `terms` 查詢是給 `keyword`、數值、日期等精確值欄位用的，完全跳過分析。把兩者搞混，結果不是零筆，就是悄悄錯誤的結果，而兩種失敗都不會發出明顯聲響。把欄位型別當成一份契約，它規定了你被允許使用哪一個查詢家族。

## Key Takeaway

Use `match` for analyzed `text` fields and `term`/`terms` for exact-value `keyword` fields — the field type dictates the query family, and mixing them fails quietly.

## Related Concepts
- Analyzer Pipeline
- Mappings, text vs keyword

## Diagram
```mermaid
flowchart TD
    A[Input String New York] --> B{Field Type}
    B -->|text| C[Analyzer runs]
    C --> D[Tokens new york]
    D --> E[terms query matches tokens only]
    B -->|keyword| F[Single token New York]
    F --> G[terms query matches whole value]
    E --> H[Wrong or surprising results]
    G --> I[Exact filter like SQL IN]
```
