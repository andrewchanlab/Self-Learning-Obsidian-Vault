---
title: "2026-12-12 - Elasticsearch - Learning Point 145"
tags:
  - learning
  - elasticsearch
created: 2026-12-12
---

# The Shard Is the Unit of Failure: Why Partial Results Are the Normal Case

## English

In a distributed search engine, a query is not executed once; it is executed once per shard copy, and the coordinating node merges the results. This means a search can succeed, fail, or partially succeed, and Elasticsearch's default behaviour is to return partial results rather than fail the whole request. When a shard times out, throws an exception, or is unavailable, the response still comes back with HTTP 200, but the `_shards` object reports `total`, `successful`, `skipped`, and `failed` counts, and a `failures` array describes what went wrong on each failed shard. If you only look at the hits, you will never notice that a third of your data was silently excluded. This is the single most common way teams misread their own search results.

The `allow_partial_search_results` parameter controls this. It defaults to true, which means a request can return partial data with a `timed_out: true` flag or a non-zero `failed` count. Setting it to false makes the request fail outright if any shard fails, which is appropriate when correctness matters more than availability — for example, a financial reconciliation query where a missing shard would produce a wrong total. The trade-off is explicit: partial results are a availability feature, not a correctness feature, and the caller must decide which it needs.

Timeouts compound the problem. A shard that does not respond within the request timeout is counted as failed, but the work it was doing is not cancelled instantly; the search thread pool on that node may still be busy. This is why a slow query can degrade the whole cluster: the coordinating node gives up, but the data node keeps churning. The `timed_out` flag in the response tells you the query exceeded its budget, but it does not tell you which shard was slow or why. That requires the search slow log or the profile API.

The practical discipline is to treat the `_shards` block as the first thing you read, not the last. A response with `successful: 4, failed: 1` is not a successful response; it is a response that is missing a quarter of the corpus. In application code, you should surface `failed > 0` as a warning, log the `failures` array, and decide whether to retry, degrade, or alert. In monitoring, you should track the rate of partial responses as a first-class metric, because a steadily rising partial-failure rate is often the earliest signal of a cluster under memory pressure or a node that is about to drop out.

There is also a subtler failure mode: a shard can succeed but return stale data. If a replica is lagging behind the primary, a query routed to the replica may not see documents that were indexed moments ago. Elasticsearch does not surface this as a failure; it is simply the near-real-time model working as designed. The lesson is that 'the query succeeded' and 'the query saw all the data' are different claims, and only the first one is guaranteed by a 200 response.

## 中文

在分散式搜尋引擎中，查詢不是執行一次，而是每個分片副本各執行一次，再由協調節點合併結果。這意味著一次搜尋可能成功、失敗或部分成功，而 Elasticsearch 的預設行為是回傳部分結果，而非讓整個請求失敗。當某個分片逾時、拋出例外或不可用時，回應仍會以 HTTP 200 回來，但 `_shards` 物件會報告 `total`、`successful`、`skipped` 和 `failed` 計數，而 `failures` 陣列描述每個失敗分片出了什麼問題。如果你只看命中結果，你永遠不會發現三分之一的資料被默默排除。這是團隊誤讀自己搜尋結果最常見的方式。

`allow_partial_search_results` 參數控制這一點。它預設為 true，表示請求可以回傳部分資料，並帶有 `timed_out: true` 旗標或非零的 `failed` 計數。設為 false 會讓請求在任何分片失敗時直接失敗，這適用於正確性比可用性更重要的情況——例如財務對帳查詢，缺少一個分片會產生錯誤的總計。取捨是明確的：部分結果是可用性功能，不是正確性功能，呼叫方必須決定它需要哪一個。

逾時會讓問題雪上加霜。在請求逾時內沒有回應的分片會被計為失敗，但它正在做的工作不會立即取消；該節點上的搜尋執行緒池可能仍在忙碌。這就是為何一個慢查詢能拖累整個叢集：協調節點放棄了，但資料節點仍在運轉。回應中的 `timed_out` 旗標告訴你查詢超出了預算，但不會告訴你哪個分片慢、為什麼慢。那需要搜尋慢日誌或 profile API。

實際的紀律是把 `_shards` 區塊當作你最先讀的東西，而非最後。一個 `successful: 4, failed: 1` 的回應不是成功的回應；它是缺少四分之一語料庫的回應。在應用程式碼中，你應該把 `failed > 0` 浮現為警告、記錄 `failures` 陣列，並決定要重試、降級還是告警。在監控中，你應該把部分回應的比率當作一等指標來追蹤，因為穩定上升的部分失敗率，往往是叢集處於記憶體壓力或某節點即將掉線的最早訊號。

還有一種更微妙的失敗模式：分片可以成功但回傳過時資料。如果副本落後於主分片，路由到該副本的查詢可能看不到片刻前才索引的文件。Elasticsearch 不會把這當作失敗浮現；這只是近即時模型按設計運作。教訓是：「查詢成功」和「查詢看到所有資料」是兩個不同的主張，而 200 回應只保證第一個。

## Key Takeaway

A 200 response only means the coordinating node got answers from some shards; the `_shards` block and `allow_partial_search_results` decide whether you are reading complete data or a silently truncated slice.

## Related Concepts
- Partial results
- Search timeouts

## Diagram
```mermaid
flowchart TD
    A[Client Query] --> B[Coordinating Node]
    B --> C[Shard Copies]
    C --> D[Shard Success]
    C --> E[Shard Failure]
    C --> F[Shard Timeout]
    D --> G[Merge Results]
    E --> G
    F --> G
    G --> H[Partial Results With Shards Object]
```
