---
title: "2026-12-01 - Meilisearch - Learning Point 100"
tags:
  - learning
  - meilisearch
created: 2026-12-01
---

# The Relevance Feedback Loop: Turning Real Queries into Settings You Can Defend

## English

Relevance is not a property you configure once and forget; it is a loop you run. The loop has four stages: observe what users actually search for, measure whether the results satisfied them, hypothesise a settings change that would improve the weak cases, and verify the change against a held-out set before shipping it. Skipping any stage turns tuning into guesswork. The most common failure is skipping observation, tuning against the queries the developer happens to think of rather than the long tail of real traffic.

Observation starts with query logs. Meilisearch does not ship a built-in analytics warehouse, but you can log every query your application sends, along with the result count and which hit the user clicked, if any. From these you can derive signals: queries that return zero results (vocabulary gaps, missing synonyms, or documents that were never indexed), queries where the top result is never clicked (ranking problems), and queries that are reformulated within seconds (the first attempt failed). Each signal points at a different lever. Zero-result queries suggest synonyms, stop-word adjustments, or ingestion gaps. No-click queries suggest ranking-rule order or searchable-attribute priority. Reformulations suggest typo-tolerance thresholds or tokenisation issues.

Measurement needs a fixed yardstick, or you cannot tell improvement from noise. The standard technique is a relevance judgement set: a sample of real queries, each paired with a list of document IDs marked as relevant or not, ideally graded by how relevant. You then run those queries against your index and compute a ranking metric. A simple and widely used one is precision at k: of the top k results, what fraction are judged relevant. A more forgiving one is recall at k: of all judged-relevant documents, what fraction appears in the top k. Keep the judgement set out of the tuning loop; tune on one half, verify on the other, or you will overfit to the sample.

Hypothesis and verification are where discipline matters. Change one setting at a time: reorder ranking rules, promote a searchable attribute, add a synonym, adjust typo tolerance, add a custom ranking rule tied to a business signal like recency or popularity. Re-run the judgement set and compare the metric to the baseline. If the metric improves on the tuning half but degrades on the held-out half, you have overfit and should discard the change. If it improves on both, ship it. Record every experiment with its date, the settings diff, and the metric delta, because relevance work is cumulative and you will want to know why a setting exists six months later.

Finally, close the loop by feeding production behaviour back in. Click-through rates, dwell time, and zero-result rates are noisy but honest signals that your judgement set cannot capture. Watch them after each change, and treat a sudden drop as a regression even if your offline metric improved. The goal is not a perfect offline score but a system that gets measurably better at answering the queries your users actually type, and that requires both the offline yardstick and the online feedback to stay honest.

## 中文

相關性不是設定一次就遺忘的屬性，而是一個你要持續跑的迴圈。這個迴圈有四個階段：觀察使用者實際搜尋什麼、衡量結果是否令他們滿意、假設某個設定變更能改善弱案例、並在出貨前用保留集驗證該變更。跳過任一階段，調校就變成猜測。最常見的失敗是跳過觀察，針對開發者剛好想到的查詢調校，而不是真實流量的長尾。

觀察從查詢日誌開始。Meilisearch 本身不附內建的分析倉儲，但你可以記錄應用程式送出的每一個查詢，連同結果數與使用者點了哪一筆命中（若有）。從這些可推導出訊號：回傳零結果的查詢（詞彙缺口、缺少同義詞，或從未索引的文件）、第一筆結果從未被點的查詢（排序問題）、以及幾秒內就被改寫的查詢（第一次嘗試失敗）。每個訊號指向不同的槓桿。零結果查詢指向同義詞、停用詞調整或匯入缺口。無點擊查詢指向排序規則順序或可搜尋屬性優先序。改寫則指向錯字容忍門檻或切詞問題。

衡量需要固定的量尺，否則你分不出改善與雜訊。標準技巧是相關性判斷集：抽樣真實查詢，每個搭配一份文件 ID 清單、標記為相關或不相關，最好再依相關程度分級。然後對你的索引跑這些查詢並計算排序指標。簡單且廣用的是 precision at k：前 k 筆結果中，被判定相關的比例。較寬容的是 recall at k：所有被判定相關的文件中，有多少出現在前 k 筆。把判斷集留在調校迴圈之外；一半用來調、另一半用來驗，否則你會對樣本過擬合。

假設與驗證是紀律所在。一次只改一個設定：重排排序規則、提升某個可搜尋屬性、加入同義詞、調整錯字容忍、加入綁定業務訊號（如新近度或熱門度）的自訂排序規則。重跑判斷集，把指標與基準線比較。若指標在調校那一半改善、在保留那一半退步，就是過擬合，應丟棄該變更。若兩邊都改善，就出貨。把每個實驗連同日期、設定差異與指標變化記錄下來，因為相關性工作是累積的，半年後你會想知道某個設定為何存在。

最後，把生產行為回饋進來以閉環。點擊率、停留時間與零結果率是有雜訊但誠實的訊號，是判斷集捕捉不到的。每次變更後觀察它們，即使離線指標改善，若它們突然下滑也應視為回歸。目標不是完美的離線分數，而是一個能可衡量地更善於回答使用者真正輸入之查詢的系統，而這需要離線量尺與線上回饋兩者才能保持誠實。

## Key Takeaway

Treat relevance as a four-stage loop of observe, measure, hypothesise, and verify against a held-out judgement set, then confirm with production click signals.

## Related Concepts
- Measuring Search Quality: Offline Evaluation and Relevance Judgement
- Search Analytics: Turning Query Logs into a Relevance Feedback Loop

## Diagram
```mermaid
flowchart TD
    A[Observe Real Queries] --> B[Measure Satisfaction Signals]
    B --> C[Build Judgement Set]
    C --> D[Hypothesise Settings Change]
    D --> E[Verify Against Held Out Set]
    E --> F{Improved}
    F -->|yes| G[Ship Settings]
    F -->|no| D
    G --> A
```
