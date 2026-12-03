---
title: "2026-11-28 - Elasticsearch - Learning Point 104"
tags:
  - learning
  - elasticsearch
created: 2026-11-28
---

# The `_explain` API and the `explain` Flag: Making the Score Argue With You

## English

You have probably stared at a search result and wondered why a document ranked above another one. The `_explain` API exists precisely to answer that: it returns the full scoring computation for a single document against a query, broken into a tree of named components. Send `GET /my-index/_explain/abc123` with a query in the body, or add `"explain": true` to a normal `_search` request to get the same tree attached to each hit under `_explanation`. Each node in that tree has a `value` (the score contribution), a `description` (a human-readable sentence like `weight(field:title in 3) [PerFieldSimilarity]`), and optionally a `details` array of child nodes. The top-level `value` is what you see as `_score`, and every number below it explains how that total was assembled.

Reading the tree from the leaves up is the trick. At the bottom you find term-level contributions: term frequency, inverse document frequency, field-length normalisation, and any boost you applied. Above them sit query-level nodes — a `sum` of clauses in a `bool` query, a `max` for `dis_max`, a `function score` wrapper, or a `constant_score` that ignores the child value entirely. If a filter clause appears in the tree with a score of zero, that is not a bug: filter context deliberately skips scoring, which is why filtering is cheaper than querying. Seeing that zero is one of the fastest ways to confirm you put a clause in the wrong context.

The most common surprises `_explain` reveals are field-length normalisation and inverse document frequency. A short `title` field scores higher for the same term than a long `body` field, because BM25 divides by a length factor — so a terse document can outrank a thorough one. Likewise, a term that appears in almost every document contributes almost nothing, because IDF shrinks as document frequency grows. Both effects are correct behaviour, but they feel wrong when you expected keyword matching to dominate. `_explain` turns that vague unease into a specific number you can argue with.

There is a cost. `_explain` runs the query just for one document and builds the whole tree, so it is slower than a normal search and should be used on a handful of IDs, not in production loops. It also only explains scoring, not filtering or aggregation — a document can be excluded by a filter and `_explain` will not tell you why, because it assumes the document already matched. For exclusion problems you want `_validate` or a manual narrowing of the query instead. Treat `_explain` as a microscope for one slide, not a survey of the whole dataset.

A practical workflow: pick two documents whose ranking you disagree with, run `_explain` on both with the same query, and diff the trees side by side. Look for which leaf contributes the largest `value` in each, and whether a `boost`, `tie_breaker`, or `function_score` node is amplifying one side. If the difference comes from IDF, the fix is usually a different field or a `constant_score` wrapper; if it comes from length normalisation, consider a `keyword` sub-field or a `copy_to` field with controlled length. The point is not to memorise the formula but to learn to read the argument the scorer is making.

## 中文

你大概試過盯著搜尋結果，心想為何某份文件排在另一份前面。`_explain` API 正是為此而設：它會針對單一份文件、相對於某條查詢，回傳完整的評分計算過程，並拆解成一個帶有具名元件的樹狀結構。你可以用 `GET /my-index/_explain/abc123` 並在 body 帶上查詢，或者在普通 `_search` 請求中加入 `"explain": true`，令每個 hit 都附上同一棵樹，放在 `_explanation` 之下。樹中每個節點都有一個 `value`（該部分對分數的貢獻）、一個 `description`（人類可讀的句子，例如 `weight(field:title in 3) [PerFieldSimilarity]`），以及可選的 `details` 子節點陣列。最頂層的 `value` 就是你看到的 `_score`，而它下面的每一個數字都在解釋這個總分是怎樣砌出來的。

訣竅是由葉子往上讀。最底層是詞項層面的貢獻：詞頻（term frequency）、逆向文件頻率（inverse document frequency）、欄位長度正規化，以及你施加的任何 boost。再上一層是查詢層面的節點 — `bool` 查詢中各子句的 `sum`、`dis_max` 的 `max`、`function score` 的包裝，或者完全無視子節點數值的 `constant_score`。如果某個 filter 子句在樹中以零分出現，那不是 bug：filter context 刻意跳過評分，這正是過濾比查詢便宜的原因。看到那個零，是確認自己把子句放錯 context 的最快方法之一。

`_explain` 最常揭露的意外，是欄位長度正規化與逆向文件頻率。同一個詞出現在短 `title` 欄位，分數會高過出現在長 `body` 欄位，因為 BM25 會除以長度因子 — 所以精簡的文件可以壓過詳盡的文件。同樣地，一個幾乎在每份文件都出現的詞，貢獻接近零，因為文件頻率越高，IDF 就越細。這兩個效果都是正確行為，但當你以為關鍵字匹配應該主導時，就會覺得不對勁。`_explain` 把這種模糊的不安，變成一個你可以據理力爭的具體數字。

代價是有的。`_explain` 只為單一文件跑一次查詢並建立整棵樹，所以比正常搜尋慢，應該只用於少量 ID，而不是在生產環境中循環呼叫。它亦只解釋評分，不解釋過濾或聚合 — 一份被 filter 排除的文件，`_explain` 不會告訴你原因，因為它假設該文件已經匹配。對於排除問題，你應該用 `_validate` 或手動收窄查詢。把 `_explain` 當成只看一張玻片的顯微鏡，而不是整個資料集的普查。

實用流程：挑兩份你認為排序不合理的文件，用同一條查詢分別跑 `_explain`，並排比對兩棵樹。看看各自哪個葉子貢獻最大的 `value`，以及是否有 `boost`、`tie_breaker` 或 `function_score` 節點放大了其中一邊。如果差異來自 IDF，修正方法通常是換欄位或用 `constant_score` 包裝；如果來自長度正規化，可以考慮加一個 `keyword` 子欄位，或用 `copy_to` 建立長度受控的欄位。重點不是背公式，而是學會讀懂評分器正在提出的論據。

## Key Takeaway

Use `_explain` on a couple of documents at a time to turn a ranking disagreement into a readable tree of score contributions you can actually fix.

## Related Concepts
- BM25 scoring
- query context vs filter context

## Diagram
```mermaid
flowchart TD
    A[Explain Request] --> B[Query Body]
    B --> C[Scoring Tree]
    C --> D[Top Level Value]
    D --> E[_score]
    C --> F[Leaf Nodes]
    F --> G[TF IDF Field Length Boost]
    C --> H[Query Level Nodes]
    H --> I[Sum Max FunctionScore ConstantScore]
    F --> J[Filter Zero Score]
```
