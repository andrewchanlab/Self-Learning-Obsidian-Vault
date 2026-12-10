---
title: "2026-12-06 - Elasticsearch - Learning Point 126"
tags:
  - learning
  - elasticsearch
created: 2026-12-06
---

# Reading a Search Response Like an Engineer: took, timed_out, and the Shard Failures You Skipped

## English

A search response is not just a list of hits. It is a small report about how the cluster answered you, and most people read only the `hits.hits` array and ignore the rest. The top-level object contains `took` (milliseconds the coordinating node spent, from receiving the request to sending the response), `timed_out` (a boolean), `_shards` (with `total`, `successful`, `skipped`, and `failed`), and `hits.total`, which is itself an object with a `value` and a `relation` field. Each of these is a signal, and ignoring them is how you end up shipping a feature that silently returns partial results.

The `_shards` block is the one to check first. `total` is how many shard copies the query targeted. `successful` is how many returned. `skipped` is how many the coordinating node decided it did not need to hit, usually because a pre-filter or a `preference` allowed it to skip a copy that would have returned the same data. `failed` is the number that did not return, and if it is greater than zero there will be a `failures` array with the reason for each, typically a `reason.type` such as `search_phase_execution_exception` or a circuit breaker. A response with `failed: 1` and `successful: 4` is a partial result, and by default Elasticsearch will still return HTTP 200 with whatever the surviving shards produced.

The `timed_out` flag is not the same as your HTTP client timing out. It means the coordinating node gave up waiting for shards after the `timeout` parameter (default is no timeout for the search phase, but you can set one) and returned what it had. `took` is the time the coordinating node measured, and it does not include network time to your client or time spent in your application parsing the JSON. Comparing `took` against your own end-to-end latency tells you whether the cluster or the network is the bottleneck.

The `hits.total` object deserves special attention. By default Elasticsearch tracks total hits accurately up to 10,000. Beyond that, `value` becomes 10000 and `relation` becomes `gte`, which means 'at least this many'. If you display 'about 10,000 results' when there are actually three million, that is not a bug in Elasticsearch; it is the `track_total_hits` default doing exactly what it was designed to do, and you fix it by setting `track_total_hits: true` (accurate but slower) or a specific number.

Finally, `_source` is only present if you asked for it, and `fields` is only present if you used the `fields` parameter. If you see documents without the content you expected, check whether a `_source` filter or a `stored_fields` setting excluded it. Reading the full response, not just the hits, is the difference between debugging a search feature and guessing at it.

## 中文

搜尋回應不只是命中清單。它是一份關於叢集如何回答你的小型報告，而大多數人只讀 `hits.hits` 陣列，其餘一概忽略。最上層的物件包含 `took`（協調節點所花的毫秒數，從收到請求到送出回應）、`timed_out`（布林值）、`_shards`（內含 `total`、`successful`、`skipped`、`failed`），以及 `hits.total`，後者本身是一個帶有 `value` 與 `relation` 欄位的物件。每一個都是訊號，忽略它們就是讓自己上線一個會悄悄回傳部分結果的功能。

`_shards` 區塊是最該先看的。`total` 是這次查詢鎖定了多少份分片副本。`successful` 是其中有多少份回了答案。`skipped` 是協調節點判斷不需要去碰的份數，通常是因為某個前置過濾或 `preference` 讓它可以跳過一份會回傳相同資料的副本。`failed` 是沒能回傳的份數，只要大於零，就會有一個 `failures` 陣列列出每一份的原因，通常是 `reason.type`，例如 `search_phase_execution_exception` 或電路斷路器（circuit breaker）。一份 `failed: 1`、`successful: 4` 的回應就是部分結果，而 Elasticsearch 預設仍會用存活分片所產出的內容回傳 HTTP 200。

`timed_out` 旗標與你的 HTTP 客戶端逾時不是同一回事。它代表協調節點在 `timeout` 參數之後（搜尋階段預設不設逾時，但你可以設定）放棄等待分片，把手上的結果先回傳。`took` 是協調節點自己量到的時間，不含到你客戶端的網路時間，也不含應用程式解析 JSON 的時間。把 `took` 與你自己的端到端延遲相比，就能判斷瓶頸在叢集還是在網路。

`hits.total` 這個物件值得特別留意。Elasticsearch 預設只精確追蹤到 10,000 筆命中；超過之後，`value` 會變成 10000，`relation` 會變成 `gte`，意思是「至少這麼多」。如果你在明明有三百萬筆時顯示「約 10,000 筆結果」，那不是 Elasticsearch 的 bug，而是 `track_total_hits` 預設值正在做它被設計來做的事；解法是把它設成 `track_total_hits: true`（精確但較慢），或設成某個具體數字。

最後，`_source` 只在你要求時才會出現，`fields` 也只在你使用 `fields` 參數時才會出現。如果你看到文件少了預期的內容，先檢查是不是 `_source` 過濾或 `stored_fields` 設定把它排除了。讀完整份回應、而不是只讀命中，就是除錯搜尋功能與憑空猜測之間的差別。

## Key Takeaway

The `_shards` block, `timed_out`, `took`, and the `hits.total.relation` field are the response's honest report about partial results and truncated counts; read them before trusting the hits.

## Related Concepts
- Partial Results
- track_total_hits

## Diagram
```mermaid
flowchart TD
    A[Search Response Received] --> B[Read took]
    A --> C[Read timed_out]
    A --> D[Read _shards]
    A --> E[Read hits total]
    D --> F[Check failed Count]
    F --> G[Failed Greater Than Zero]
    G --> H[Partial Results Returned]
    C --> H
    B --> H
```
