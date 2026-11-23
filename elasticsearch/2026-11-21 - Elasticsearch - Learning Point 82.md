---
title: "2026-11-21 - Elasticsearch - Learning Point 82"
tags:
  - learning
  - elasticsearch
created: 2026-11-21
---

# Reading a Raw Search Response: What Every Field Is Telling You

## English

A search response from Elasticsearch looks like a wall of JSON, but every top-level key answers a specific operational question. The `took` field reports how many milliseconds the query took on the coordinating node. The `timed_out` boolean tells you whether the query hit its timeout and returned partial results. The `_shards` object breaks down `total`, `successful`, `skipped`, and `failed` counts; `skipped` is especially interesting because it means the coordinating node used a pre-filter (like a date range on a time-based index) to avoid querying shards that could not possibly match. A non-zero `failed` count with `successful` shards means you got partial results, which is a critical distinction from a total failure.

Inside `hits`, the `total` object shows how many documents matched, and its `relation` field is either `eq` (exact) or `gte` (at least). Elasticsearch stops counting precisely after a threshold (default 10,000) to avoid expensive full counts, so `gte` with a value of 10,000 means "10,000 or more, we stopped counting." If you need an exact count, use the `track_total_hits` parameter, but be aware it costs more. Each hit's `_score` is the relevance score, and its `_source` is the original document you sent, unless you filtered it with `_source` includes or excludes.

The `max_score` field at the top of `hits` is the highest score among the returned documents, which is useful for sanity-checking whether your query is discriminating at all. If every hit has the same score, your query is probably a filter or a constant-score query rather than a relevance query. The `sort` array, when present, shows the values used for sorting, which matters for pagination with `search_after` because you need those exact values to continue from where you left off.

Aggregations appear under a top-level `aggregations` key, mirroring the structure you requested. Each aggregation carries its own metadata: a `doc_count` for bucket aggregations, or `value` for metric aggregations. If you used `min_doc_count: 0` on a terms aggregation, buckets with zero documents will appear, which can be surprising. The `after_key` field in a composite aggregation tells you where to resume for pagination, and its absence means you have reached the end.

Finally, the `_shards.failed` array, when populated, contains per-shard error details with the shard index, node ID, and reason. Reading this array is often the fastest way to diagnose a query that mysteriously returns fewer results than expected. A common pattern is a query that works on most shards but fails on one due to a mapping conflict or a circuit breaker trip, and the response still looks broadly successful because `successful` is high. Treating the response as a diagnostic document rather than just a list of hits is the difference between guessing and knowing.

## 中文

Elasticsearch 嘅搜尋回應睇落好似一堵 JSON 牆，但每個頂層 key 都回答一個具體嘅運維問題。`took` 欄位報告查詢喺協調節點用咗幾多毫秒。`timed_out` 布林值話你知查詢有冇觸發超時並返回部分結果。`_shards` 物件拆解 `total`、`successful`、`skipped` 同 `failed` 計數；`skipped` 特別有趣，因為佢代表協調節點用咗預過濾（例如按時間索引嘅日期範圍）去避免查詢根本無可能匹配嘅分片。`failed` 非零而 `successful` 有值，代表你攞到部分結果，呢個同完全失敗係關鍵嘅分別。

喺 `hits` 裡面，`total` 物件顯示幾多檔案匹配，而佢嘅 `relation` 欄位係 `eq`（精確）或者 `gte`（至少）。Elasticsearch 喺超過某個閾值（預設 10,000）之後會停止精確計數，以避免昂貴嘅完整計數，所以 `gte` 配 10,000 嘅值代表「10,000 或以上，我哋停止計數」。如果你需要精確計數，用 `track_total_hits` 引數，但要留意佢成本更高。每個 hit 嘅 `_score` 係相關性分數，而 `_source` 係你送出嘅原始檔案，除非你用 `_source` includes 或 excludes 過濾咗。

`hits` 頂部嘅 `max_score` 欄位係返回檔案之中最高嘅分數，用嚟快速檢查你嘅查詢有冇任何區分能力。如果每個 hit 分數都一樣，你嘅查詢大概係 filter 或者 constant-score 查詢，而唔係相關性查詢。`sort` 陣列（如有）顯示用嚟排序嘅值，呢個對用 `search_after` 分頁好重要，因為你需要嗰啲確切嘅值去由上次停低嘅地方繼續。

聚合出現喺頂層 `aggregations` key 之下，映象你請求嘅結構。每個聚合帶有自己嘅後設資料：bucket 聚合有 `doc_count`，metric 聚合有 `value`。如果你喺 terms 聚合用咗 `min_doc_count: 0`，零檔案嘅 bucket 都會出現，呢個可能令人意外。composite 聚合嘅 `after_key` 欄位話你知喺邊度恢復分頁，佢唔存在就代表你已經到咗尾。

最後，`_shards.failed` 陣列如有內容，會包含每個分片嘅錯誤詳情，包括分片索引、節點 ID 同原因。讀呢個陣列通常係診斷查詢神秘地返回少過預期結果嘅最快方法。一個常見模式係查詢喺大部分分片都成功，但喺其中一個因為 mapping 衝突或者電路斷路器觸發而失敗，而回應因為 `successful` 高仍然睇落大致成功。將回應當成診斷檔案而唔只係一堆 hit，就係猜測同確知之間嘅分別。

## Key Takeaway

A search response is a diagnostic report: read `_shards`, `timed_out`, and `total.relation` before trusting the hits.

## Related Concepts
- Partial results and shard failures
- track_total_hits

## Diagram
```mermaid
flowchart TD
    A[Search Response JSON] --> B[took and timed_out]
    A --> C[_shards object]
    A --> D[hits object]
    C --> E[total successful skipped failed]
    E --> F[skipped means prefiltered shards]
    E --> G[failed with successful means partial results]
    D --> H[total relation eq or gte]
    D --> I[_score and _source per hit]
    D --> J[max_score and sort array]
```
