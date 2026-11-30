---
title: "2026-11-25 - Elasticsearch - Learning Point 94"
tags:
  - learning
  - elasticsearch
created: 2026-11-25
---

# Cluster-Level Search Settings: Timeouts, Batched Reduce, and Max Result Window

## English

Some of the most consequential search behaviour is configured not per query but at the cluster or index level, and it is easy to never notice these knobs until something breaks. Four deserve attention: `search.default_search_timeout` (a cluster setting), `search.max_buckets` (a cluster setting, default 65,536 aggregation buckets per response), `index.max_terms_count` (an index setting, default 65,536 terms in a terms query), and `index.max_result_window` (an index setting, default 10,000). Each exists to stop one client from consuming the whole cluster.

`search.default_search_timeout` sets a fallback timeout applied when a request does not specify one; its default is `-1`, meaning searches do not time out by default. It is worth being precise about the two timeout behaviours, because they differ. A `timeout` given in the request is per shard: when it is exceeded, Elasticsearch stops waiting, returns partial results with `timed_out: true` and a `_shards` block showing failures. The cluster-wide `search.default_search_timeout` works differently — the search request is cancelled through the task cancellation API rather than returning partial results. That partial-results contract matters either way: a dashboard that ignores `timed_out` can display a confidently wrong number. The related `search.default_allow_partial_results` setting controls whether partial results are returned at all when shards fail; setting it to false turns a silent degradation into a visible error, which is often what you want for correctness-critical reports.

`index.max_result_window` defaults to 10000 and governs how deep `from` + `size` pagination can go. It is not an arbitrary limit: to return results 9000–9010, each shard must hold the top 9010 hits in memory, sort them, and send them to the coordinating node, which merges them. Deep pagination therefore costs memory proportional to `from + size` on every shard. Raising the window is possible but rarely the right answer — `search_after` with a point-in-time (PIT) or a stable sort key is the supported way to walk deep into a result set without that quadratic cost.

Batched reduce is a subtler knob. When a query fans out to many shards, the coordinating node must merge their results. The `batched_reduce_size` parameter sets how many shard results are merged at once on the coordinating node (default 512); lowering it reduces peak memory during the reduce phase at the cost of more merge rounds. On clusters with hundreds of shards per query, tuning this can be the difference between a successful aggregation and a coordinating-node circuit breaker trip. Note that it is a per-request search parameter, not a node or cluster setting — you pass it in the search request body for the queries that need it.

A practical habit: treat cluster settings as part of your system's contract, not as trivia. Record which ones you changed, why, and what symptom prompted the change. Most "the search is slow" incidents trace back to a query shape that a sensible default was quietly protecting you from — and the moment someone raises the limit, the protection is gone.

## 中文

有些影響最大的搜尋行為不是按查詢設定，而是在叢集或索引層級設定，而且很容易一直沒注意到這些旋鈕，直到出事為止。有四個值得留意：`search.default_search_timeout`（叢集層級設定）、`search.max_buckets`（叢集層級設定，預設每次回應 65,536 個聚合桶）、`index.max_terms_count`（索引層級設定，terms 查詢預設 65,536 個詞）、以及 `index.max_result_window`（索引層級設定，預設 10,000）。每一個的存在都是為了阻止單一客戶端耗盡整個叢集。

`search.default_search_timeout` 設定當請求沒指定逾時時所套用的備援逾時；它的預設值是 `-1`，代表搜尋預設不會逾時。這裡值得把兩種逾時行為說清楚，因為它們並不同。請求中自帶的 `timeout` 是「以分片為單位」：一旦超過，Elasticsearch 停止等待，回傳部分結果，帶著 `timed_out: true` 和顯示失敗的 `_shards` 區塊。而叢集層級的 `search.default_search_timeout` 運作方式不同——搜尋請求會透過任務取消 API 被取消，而不是回傳部分結果。無論哪一種，這份「部分結果」契約都很重要：忽略 `timed_out` 的儀錶板可能自信地顯示錯誤數字。相關的 `search.default_allow_partial_results` 設定控制分片失敗時是否回傳部分結果；設為 false 會把默默降級變成看得見的錯誤，對講求正確性的報表而言往往正是你要的。

`index.max_result_window` 預設為 10000，管的是 `from` + `size` 分頁能挖多深。這不是任意限制：要回傳第 9000 到 9010 筆，每個分片必須在記憶體中持有前 9010 筆命中、排序後送到協調節點合併。因此深分頁的成本與每個分片上的 `from + size` 成正比。調高視窗可行，但很少是正解——用 `search_after` 配合時間點（PIT）或穩定的排序鍵，才是官方支援的深挖結果集方式，可避開這種平方級成本。

批次歸併（batched reduce）是更微妙的旋鈕。查詢扇出到許多分片時，協調節點必須合併它們的結果。`batched_reduce_size` 參數設定協調節點一次合併多少個分片結果（預設 512）；調低可降低歸併階段的峰值記憶體，代價是更多回合。在每次查詢涉及數百分片的叢集上，調整這個可能就是聚合成功與協調節點斷路器跳脫之間的分別。注意它是「每次請求」的搜尋參數，不是節點層級或叢集層級設定——你要在需要它的查詢請求主體裡傳入。

一個實用習慣：把叢集設定當作系統契約的一部分，而不是冷知識。記錄你改了哪些、為甚麼改、甚麼症狀促使你改。大多數「搜尋很慢」的事故，都追溯到某種查詢形狀——本來有個合理的預設值在默默保護你——而一旦有人調高上限，那層保護就消失了。

## Key Takeaway

Cluster-level search limits exist to protect the cluster from one expensive query, so change them deliberately and record the symptom that justified each change.

## Related Concepts
- Reading Failures Honestly
- The Search Thread Pool

## Diagram
```mermaid
flowchart TD
    A[Client Search Request] --> B{Timeout Specified}
    B -->|No| C[Apply default search timeout]
    B -->|Yes| D[Use query timeout]
    C --> E[Fan out to shards]
    D --> E
    E --> F[Coordinating node merges shards]
    F --> G{Timeout hit}
    G -->|Request timeout| H[Partial results with timed out true]
    G -->|Cluster default timeout| J[Task cancelled via task cancellation API]
```
