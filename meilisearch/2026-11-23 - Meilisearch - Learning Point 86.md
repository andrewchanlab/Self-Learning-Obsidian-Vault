---
title: "2026-11-23 - Meilisearch - Learning Point 86"
tags:
  - learning
  - meilisearch
created: 2026-11-23
---

# Ranking Score Details: Reading Why a Hit Ranked Where It Did

## English

When you add the rankingScoreThreshold parameter or request rankingScore in the response, Meilisearch can return a numeric relevance score alongside each hit, and with showRankingScoreDetails it can break that score down rule by rule. This is the closest thing the engine has to an explain plan for relevance. Instead of guessing why document A beat document B, you can see that A won on the words rule but lost on typo count, or that a custom ranking rule about popularity finally tipped the order.

The score is computed from the ranking rules in effect, evaluated lexicographically: each rule contributes its own sub-score, and the overall score reflects how well a document satisfies the whole ordered list. Because ranking rules are applied in priority order, a tiny improvement on a higher-priority rule outweighs a large improvement on a lower one. The details object mirrors that structure, giving you per-rule values you can compare across hits in the same response.

A practical use is A/B testing relevance changes. Suppose you reorder searchableAttributes or add a new custom ranking rule. Capture a fixed set of queries, store the rankingScoreDetails for the top hits before and after, and diff them. You will see exactly which rule moved and by how much, which is far more informative than eyeballing result order. It also helps when a stakeholder insists a particular document should rank first: instead of arguing, you inspect which rule is suppressing it.

One caveat: the score is a relative, internal measure, not a probability or a percentage you should show to end users as 'relevance: 87%'. It is meaningful for comparing documents within one query and one settings configuration, but not across different queries or after a settings change. Treat it as a diagnostic instrument, like a profiler, not a product feature.

Combine it with the rankingScoreThreshold parameter to cut off weak matches: set a minimum score and Meilisearch drops hits below it, which can sharpen a noisy result list. Because the threshold is applied after scoring, it is cheap to experiment with per query without touching index settings.

## 中文

當你喺請求入面加 rankingScoreThreshold 參數，或者要求回應包含 rankingScore，Meilisearch 可以喺每個命中結果旁邊回傳一個數值相關度分數；如果再開 showRankingScoreDetails，佢仲可以將個分數逐條排名規則拆開畀你睇。呢個就係引擎最接近「相關度 explain plan」嘅嘢。你唔使再估點解文件 A 排喺文件 B 前面，你可以直接見到 A 喺 words 規則贏咗，但喺錯字數量輸咗，又或者係一條關於受歡迎程度嘅自訂排名規則最終扭轉咗次序。

個分數係根據當前生效嘅排名規則計出嚟，並且以字典序方式評估：每條規則貢獻自己嘅子分數，而整體分數反映一份文件滿足成個有序規則清單嘅程度。因為排名規則係按優先次序套用，所以喺高優先規則上面嘅少少改善，會壓過低優先規則上面嘅大幅改善。details 物件就係照住呢個結構，畀你逐條規則嘅數值，你可以喺同一個回應入面跨命中結果比較。

一個實用場景係相關度改動嘅 A/B 測試。假設你重新排過 searchableAttributes，或者加咗一條新嘅自訂排名規則。你可以準備一組固定嘅查詢，喺改動前後分別記錄頭幾名命中結果嘅 rankingScoreDetails，然後做 diff。你就會確切見到邊條規則移動咗、移動咗幾多，比單憑肉眼睇結果次序有資訊量得多。當有持份者堅持某份文件應該排第一，你亦可以唔使拗，直接檢查係邊條規則壓住佢。

有一點要留意：個分數係一個相對嘅、內部嘅度量，唔係概率，亦唔係一個你應該向終端用戶展示做「相關度：87%」嘅百分比。佢只係喺同一個查詢、同一套設定之下比較文件先有意義，跨查詢或者設定改動之後就唔可以比。當佢係一件診斷工具，好似 profiler 咁，而唔係產品功能。

配合 rankingScoreThreshold 參數，你可以切走弱匹配：設定一個最低分數，Meilisearch 就會丟棄低於門檻嘅命中結果，令嘈雜嘅結果清單更銳利。因為門檻係喺評分之後套用，所以逐個查詢試係好便宜嘅，完全唔使改索引設定。

## Key Takeaway

Ranking score details turn relevance from a black box into a per-rule breakdown you can diff, debug, and threshold against.

## Related Concepts
- Ranking rules as a lexicographic sort
- Offline relevance evaluation

## Diagram
```mermaid
flowchart TD
    A[Query and Settings] --> B[Ranking Rules Applied]
    B --> C[Score Per Rule]
    C --> D[Overall Relevance Score]
    D --> E[Ranking Score Details]
    E --> F[Compare Hits]
    F --> G[Diagnose Order]
    G --> H[Adjust Settings]
```
