---
title: "2026-11-27 - Elasticsearch - Learning Point 101"
tags:
  - learning
  - elasticsearch
created: 2026-11-27
---

# The `function_score` Query: When Relevance Needs a Second Opinion

## English

BM25 is a general-purpose relevance formula: it rewards term frequency, discounts very common terms through inverse document frequency, and normalises for field length. That is a reasonable default, but it knows nothing about your business. A product that is in stock, a document that was updated yesterday, a record that belongs to the user's own team — BM25 cannot see any of that. The `function_score` query exists to let you multiply, add to, or replace the BM25 score with numbers you supply, while still using the normal query matching machinery to decide which documents are candidates in the first place.

The structure has three layers. First, a `query` block selects and scores the candidate documents the usual way. Second, one or more `functions` each compute a modifier value — from a field value (`field_value_factor`), from a decay curve over a numeric or date field (`gauss`, `linear`, `exp`), from a random seed (`random_score`), or from a script (`script_score`). Third, a `score_mode` decides how the functions combine with each other (multiply, sum, max, min, first) and a `boost_mode` decides how the combined function result combines with the original query score (multiply, replace, sum, avg, max, min). Getting these two modes right is where most bugs live: forgetting that the default `boost_mode` is `multiply` means a function returning 0 zeroes out every score.

Decay functions are the most underused part. A `gauss` decay over a `publish_date` field lets you say: documents published today keep their full score, documents a week old lose half, documents a month old are effectively ignored — all expressed as `origin`, `scale`, `offset`, and `decay` parameters. This is how you implement "recency matters" without rewriting your queries every day. It is a smooth, tunable curve rather than a hard filter, which matters because a hard filter on date creates cliffs where one hour of difference flips a result out entirely.

A word of caution: `function_score` computes per hit on the coordinating node during the fetch-and-score phase, and script-based functions are the most expensive because they execute the Painless interpreter for every candidate document. If a function only depends on the document, prefer `field_value_factor` or a decay function — they read doc values directly and avoid scripting. And if you find yourself writing long scripts inside `function_score`, consider whether the value should be computed at index time into a numeric field instead; that is the classic index-time versus query-time trade.

Finally, `function_score` interacts awkwardly with `boost_mode: replace` when you also want filters. A common pattern is to wrap the whole thing in `constant_score` with a `filter` when scoring is irrelevant, and only reach for `function_score` when you genuinely need the blended number. Test with `explain: true` on a handful of documents: the explanation tree shows the BM25 component, each function's contribution, and the final combination, which is usually the fastest way to see why a document ranked where it did.

## 中文

BM25 是一條通用嘅相關度公式：佢獎勵詞頻（term frequency），用逆文件頻率（inverse document frequency）壓低太常見嘅詞，再按欄位長度做正規化。呢個預設值算合理，但佢完全唔識你嘅業務。一件有現貨嘅商品、一份琴日更新過嘅檔案、一筆屬於使用者自己團隊嘅紀錄——BM25 全部睇唔到。`function_score` 查詢就係為咗讓你用自己提供嘅數字去乘、加或者取代 BM25 分數，同時保留原本嘅查詢匹配機制去決定邊啲檔案先係候選。

結構分三層。第一，`query` 區塊用平常方式揀出候選檔案並評分。第二，一個或多個 `functions` 各自計出一個修飾值——可以嚟自欄位值（`field_value_factor`）、嚟自數值或日期欄位上嘅衰減曲線（`gauss`、`linear`、`exp`）、嚟自隨機種子（`random_score`），或者嚟自指令碼（`script_score`）。第三，`score_mode` 決定各個 function 之間點樣合併（multiply、sum、max、min、first），而 `boost_mode` 決定合併後嘅結果點樣同原本嘅查詢分數結合（multiply、replace、sum、avg、max、min）。大部分 bug 都係喺呢兩個 mode 度：唔記得 `boost_mode` 預設係 `multiply`，就會出現某個 function 回傳 0、結果所有分數都變零嘅情況。

衰減函式（decay function）係最被低估嘅一部分。喺 `publish_date` 欄位上用 `gauss` 衰減，你就可以講：今日釋出嘅檔案保留全部分數，一星期前嘅跌一半，一個月前嘅基本上忽略——全部用 `origin`、`scale`、`offset`、`decay` 四個參數列達。呢個就係「新鮮度重要」嘅實現方式，唔需要每日改寫查詢。佢係一條平滑、可調嘅曲線，而唔係硬性過濾，呢點好重要，因為按日期硬過濾會造成懸崖效應，差一個鐘就成條結果跌出嚟。

要小心：`function_score` 係喺協調節點嘅 fetch-and-score 階段逐個 hit 計算，而指令碼式 function 最貴，因為佢要為每個候選檔案執行 Painless 解譯器。如果個 function 只係取決於檔案本身，優先揀 `field_value_factor` 或衰減函式——佢哋直接讀 doc values，避開指令碼。如果你發現自己喺 `function_score` 入面寫長指令碼，諗嚇呢個值係咪應該喺索引時就計好、寫入一個數值欄位；呢個就係典型嘅索引時 vs 查詢時取捨。

最後，`function_score` 同 `boost_mode: replace` 一齊用、又想加 filter 嘅時候會幾尷尬。常見做法係：評分唔重要時，用 `constant_score` 包住 `filter`；只有真正需要混合數字時先用 `function_score`。用 `explain: true` 喺幾份檔案上測試：解釋樹會顯示 BM25 部分、每個 function 嘅貢獻、以及最終合併結果，通常係睇得快知道某份檔案點解排喺嗰個位嘅方法。

## Key Takeaway

Use function_score when relevance needs business signals BM25 cannot see, and always check score_mode and boost_mode because the defaults multiply everything together.

## Related Concepts
- BM25 and relevance scoring
- Index-time vs query-time cost

## Diagram
```mermaid
flowchart TD
    A[Query selects candidates and BM25 score] --> B[Functions compute modifier values]
    B --> C[score_mode combines functions]
    C --> D[boost_mode merges with BM25]
    D --> E[Final ranked results]
    B --> F[field_value_factor]
    B --> G[decay gauss linear exp]
    B --> H[random_score or script_score]
```
