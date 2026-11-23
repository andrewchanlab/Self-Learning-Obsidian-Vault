---
title: "2026-11-23 - Elasticsearch - Learning Point 88"
tags:
  - learning
  - elasticsearch
created: 2026-11-23
---

# Ranking Evaluation: Judging Whether Your Search Results Are Actually Good

## English

Most teams tune relevance by eyeballing a handful of queries. This is a weak method: it is biased toward the queries you happen to remember, it cannot detect regressions, and it gives no shared vocabulary for arguing about whether a change helped. The disciplined alternative is an evaluation set: a fixed list of queries, each with a set of documents judged relevant, plus a metric that turns the ranking into a single number.

The classic metrics come from information retrieval. Precision at k asks: of the top k results, how many were relevant? Recall asks: of all relevant documents, how many did we find? Mean reciprocal rank (MRR) rewards putting the first relevant result high — it is the average of 1/rank of the first relevant hit across queries, and it is ideal for navigational queries where there is one right answer. Normalised discounted cumulative gain (NDCG) handles graded relevance — some results are perfect, some are merely okay — and discounts results lower in the list, because users rarely look past the first screen.

Elasticsearch ships tooling for this. The ranking evaluation API accepts a set of queries, each with a list of document IDs and ratings, runs them against a specified index, and returns per-query and overall `metric_score` values for the metric you choose: `precision`, `recall`, `mean_reciprocal_rank`, `dcg` (with `normalize: true` for NDCG), and `expected_reciprocal_rank`. Because it is just an API call, you can wire it into a test suite: run it before and after a mapping change or an analyzer tweak, and fail the build if the mean metric drops.

Building the judgement set is the hard part. You need queries that reflect real traffic — pull them from your search logs if you have them — and relevance labels you trust. A pragmatic approach is to start small: twenty or thirty queries with binary relevant/not-relevant labels will already catch obvious regressions. Pooling helps: run several different configurations, collect the top results from each, and have a human judge only that pooled set rather than every document in the index.

There is a subtlety worth flagging. Metrics measure your ranking against your judgements, not against user satisfaction. A high NDCG on a stale judgement set can hide the fact that user intent has shifted. Treat the evaluation set as a living artefact: revisit it when query patterns change, and treat a metric improvement as evidence rather than proof. It is the difference between tuning by anecdote and tuning by measurement.

## 中文

大多數團隊調整相關性時，只是憑眼看看幾條查詢。這是薄弱的方法：它偏向你剛好記得的那些查詢，無法偵測退步，也沒有共同語言去爭論某項改動是否有幫助。有紀律的替代方案是評估集：一份固定的查詢清單，每條查詢附上一組被判定為相關的文件，再加上一個把排名化為單一數字的指標。

經典指標來自資訊檢索。Precision at k 問的是：前 k 個結果中，有幾個相關？Recall 問的是：所有相關文件中，我們找到了多少？Mean reciprocal rank（MRR）獎勵把第一個相關結果排得高——它是各查詢中第一個相關結果排名倒數（1/rank）的平均值，非常適合只有一個正確答案的導航型查詢。Normalised discounted cumulative gain（NDCG）則處理分級相關性——有些結果完美，有些只是尚可——並且對清單較後位置的結果打折，因為用戶很少看過第一屏之後。

Elasticsearch 內建了相關工具。ranking evaluation API 接受一組查詢，每條附上文件 ID 清單與評分，對指定索引執行，然後回傳每條查詢同整體嘅 `metric_score`，指標由你揀選：`precision`、`recall`、`mean_reciprocal_rank`、`dcg`（加 `normalize: true` 就係 NDCG），以及 `expected_reciprocal_rank`。由於它只是一次 API 呼叫，你可以把它接入測試套件：在 mapping 改動或 analyzer 調整前後各跑一次，若平均指標下降就讓建置失敗。

建立判斷集才是最難的部分。你需要反映真實流量的查詢——如果有搜尋日誌就從那裡抽取——以及你信得過的相關性標籤。務實的做法是從小開始：二十到三十條查詢，配上二元「相關／不相關」標籤，已經足以捕捉明顯的退步。Pooling 有幫助：用幾種不同設定各跑一次，收集各自的頂部結果，只讓人類評審那份合併後的集合，而不是索引裡的每一份文件。

有一點微妙之處值得指出。指標衡量的是你的排名相對於你的判斷，而不是相對於用戶滿意度。在過時的判斷集上取得高 NDCG，可能掩蓋了用戶意圖已經轉變的事實。把評估集視為活的產物：當查詢模式改變時重新檢視它，並把指標改善視為證據而非證明。這就是憑軼事調校與憑量度調校之間的分別。

## Key Takeaway

Replace eyeball tuning with a versioned evaluation set scored through the ranking evaluation API, using MRR for navigational queries and NDCG for graded relevance, and treat the metric as evidence rather than proof.

## Related Concepts
- How Elasticsearch Scores Relevance: TF-IDF, BM25, and the `_score` You See
- Relevance Tuning and Deep Pagination: Fuzzy Matching, Highlighting, PIT and `search_after`

## Diagram
```mermaid
flowchart TD
    A[Search Logs] --> B[Query Set]
    B --> C[Relevance Judgments]
    C --> D[Ranking Evaluation API]
    D --> E[Per Query Metrics]
    E --> F[Mean Score]
    F --> G{Regression Test}
    G -->|pass| H[Deploy Change]
    G -->|fail| I[Fix Relevance]
```
