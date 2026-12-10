---
title: "2026-12-09 - Elasticsearch - Learning Point 135"
tags:
  - learning
  - elasticsearch
created: 2026-12-09
---

# Why Sorting by a Field Changes Everything About Your Query

## English

When you sort by relevance (the default), Elasticsearch runs the full scoring pipeline: it computes BM25 for every matching document, then returns the top N by score. When you sort by a field — say `price` ascending — the scoring pipeline is skipped entirely. Documents are still matched, but `_score` becomes null (or 0, depending on version) and the engine uses doc values to sort instead. This is not a minor optimisation; it is a fundamentally different execution path, and understanding it explains a lot of surprising behaviour.

The first consequence is that sorting by a field is usually faster, because doc values are a columnar, on-disk structure designed for exactly this: reading one field's values for many documents in order. The inverted index is optimised for 'which documents contain this term', not 'what is the value of this field for each document'. Sorting by a `keyword` or numeric field uses doc values; sorting by a `text` field is not allowed by default because text fields have no doc values unless you enable `fielddata`, which builds an in-memory structure and is expensive.

The second consequence is that sorting by a field disables the `track_scores` behaviour. If you sort by `price` but still want `_score` in the response, you must set `track_scores: true`. Without it, `_score` is null and any downstream logic that relies on it — custom ranking in your application, tie-breaking by relevance, or a `function_score` — will silently misbehave. This is one of the most common sources of 'why is my score zero' confusion.

The third consequence is that sorting by a field requires the field to have doc values, and doc values are not free. Every `keyword`, numeric, date, or boolean field has doc values by default; `text` fields do not. If you find yourself needing to sort by text, the right answer is almost always a `keyword` sub-field (via multi-fields) rather than enabling fielddata. Fielddata loads the entire term dictionary into heap and is one of the classic ways to OOM a node.

The fourth consequence is that sorting by a field changes pagination semantics. With relevance sort, deep pagination is limited by `index.max_result_window` (default 10,000) because each shard must hold a priority queue of size `from + size`. With field sort, the same limit applies, but the cost profile is different: field sort can often use `search_after` more efficiently because the sort key is stable and unique (if you include a tiebreaker like `_id` or a unique field). This is why `search_after` is the recommended pattern for deep pagination when sorting by a field.

The practical takeaway is that 'sort' is not a cosmetic choice. It decides whether scoring runs at all, which structures are read, and how pagination behaves. If you need both relevance and a field sort, you have to ask for scores explicitly and accept the extra cost.

## 中文

當你按相關性排序（預設），Elasticsearch 會跑完整的評分流程：對每份命中檔案計算 BM25，然後按分數回傳前 N 名。當你按欄位排序——例如 `price` 升序——評分流程會被完全跳過。檔案仍然會被匹配，但 `_score` 變成 null（或 0，視版本而定），引擎改用 doc values 來排序。這不是小最佳化；這是根本不同的執行路徑，理解它就能解釋很多令人意外的行為。

第一個後果是：按欄位排序通常更快，因為 doc values 是為此而設的欄式、磁碟結構——按順序讀取多份檔案的同一個欄位值。倒排索引是為「哪些檔案含有這個詞」而最佳化，不是為「每份檔案的這個欄位值是什麼」而最佳化。按 `keyword` 或數值欄位排序會用 doc values；按 `text` 欄位排序預設不允許，因為 text 欄位沒有 doc values，除非你啟用 `fielddata`，那會建立記憶體結構，代價高昂。

第二個後果是：按欄位排序會停用 `track_scores` 行為。若你按 `price` 排序但仍想在回應中拿到 `_score`，你必須設 `track_scores: true`。否則 `_score` 是 null，任何依賴它的下游邏輯——應用程式的自訂排名、按相關性決勝、或 `function_score`——都會悄悄出錯。這是「為何我的分數是零」最常見的來源之一。

第三個後果是：按欄位排序要求該欄位有 doc values，而 doc values 不是免費的。每個 `keyword`、數值、日期、布林欄位預設都有 doc values；`text` 欄位沒有。若你發現自己需要按文字排序，正確答案幾乎總是用 multi-fields 建一個 `keyword` 子欄位，而不是啟用 fielddata。Fielddata 會把整個詞典載入堆記憶體，是讓節點 OOM 的經典方式之一。

第四個後果是：按欄位排序會改變分頁語意。用相關性排序時，深分頁受 `index.max_result_window`（預設 10,000）限制，因為每個分片必須維持大小為 `from + size` 的優先佇列。用欄位排序時同一個限制仍然適用，但成本輪廓不同：欄位排序通常能更有效地用 `search_after`，因為排序鍵穩定且唯一（若你加上 `_id` 或唯一欄位作決勝鍵）。這就是為何按欄位排序時，`search_after` 是深分頁的建議模式。

實務上的教訓是：「排序」不是外觀選擇。它決定評分是否執行、讀取哪些結構、以及分頁如何運作。若你同時需要相關性與欄位排序，你必須明確要求分數，並接受額外成本。

## Key Takeaway

Sorting by a field skips scoring entirely — if you still need _score, ask for it with track_scores, and prefer keyword sub-fields over fielddata for sorting text.

## Related Concepts
- doc values
- track_scores

## Diagram
```mermaid
flowchart TD
    A[Query Matches Documents] --> B{Sort Mode}
    B -->|Relevance| C[Compute BM25 Scores]
    C --> D[Return Top N By Score]
    B -->|Field| E[Skip Scoring]
    E --> F[Read Doc Values]
    F --> G[Sort By Field Value]
    G --> H[Score Null Unless Track Scores]
```
