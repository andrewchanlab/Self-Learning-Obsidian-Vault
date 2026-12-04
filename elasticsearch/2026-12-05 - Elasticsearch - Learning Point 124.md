---
title: "2026-12-05 - Elasticsearch - Learning Point 124"
tags:
  - learning
  - elasticsearch
created: 2026-12-05
---

# When the Cluster Is Slow and Nothing Is Wrong: Reading Latency as a Queue

## English

A team adds a dashboard. Searches get slower. They add another dashboard. Searches get slower still. Nothing in the cluster is red, CPU is not pegged, disk is not full, and the slow log shows queries that individually take 20 milliseconds. Yet p99 latency has gone from 50ms to 400ms. The instinct is to blame the query, but the query did not change. What changed is how many of them are in flight at once, and that is a queueing problem, not a query problem.

Every search request lands in a search thread pool on each node it touches. That pool has a bounded number of threads and a bounded queue. When requests arrive faster than threads can retire them, they wait in the queue, and waiting time is invisible to the query itself — the query's own execution is still 20ms, but it spent 300ms sitting in line first. This is why per-query timing looks fine while user-facing latency collapses. Little's Law is the mental model: the average number of requests in the system equals arrival rate times average time in system. If arrival rate doubles and service capacity is fixed, time in system must double, no matter how efficient each query is.

The practical consequence is that adding more concurrent users, or more parallel dashboard widgets, or a client that retries aggressively, all push the same queue. Retries are especially cruel: a client that times out at 1 second and retries triples the load on a system that was already saturated, which makes everything slower, which causes more timeouts. This is a retry storm, and it is one of the most common ways a healthy cluster is brought down by its own clients. The fix is not a faster query; it is a bounded client with jittered backoff and a circuit breaker.

The second lever is the shape of the work. A single search that fans out to 30 shards occupies a thread on each of those shards' nodes for the duration, so shard count multiplies concurrency pressure. A terms aggregation over a high-cardinality field holds memory and CPU longer than a simple match. A wildcard query that scans everything occupies a thread for far longer than a term lookup. So the number that matters is not 'queries per second' but 'thread-seconds per second', and it is driven by both the rate and the cost of each request.

What you actually do about it: measure the thread pool's active, queue and rejected counters rather than guessing; cap the number of concurrent searches your client will issue; use a search timeout so that a runaway query releases its thread instead of holding it forever; and consider whether a dashboard that refreshes every 5 seconds needs to hit the cluster every 5 seconds, or whether a slightly stale cached result would do. The lesson is that latency in a distributed search system is a property of the whole pipeline — client concurrency, queue depth, shard fan-out and per-query cost — and optimising only the query is optimising the smallest term in the equation.

## 中文

有個團隊加咗個 dashboard。搜尋變慢。佢哋再加多個 dashboard。搜尋再慢啲。Cluster 冇紅燈，CPU 冇爆，磁碟冇滿，而 slow log 顯示每個查詢單獨都係 20 毫秒。但 p99 延遲由 50ms 升到 400ms。本能反應係怪個查詢，但個查詢根本冇變。變嘅係同一時間有幾多個查詢喺度飛，而呢個係排隊問題，唔係查詢問題。

每一個搜尋請求都會落喺佢掂到嘅每個節點上面嘅 search thread pool。嗰個 pool 有有限嘅 thread 數同有限嘅 queue。當請求到達嘅速度快過 thread 完成佢哋嘅速度，佢哋就會喺 queue 度等，而等待時間對查詢本身係隱形嘅——查詢自己嘅執行仲係 20ms，但佢之前喺條龍度坐咗 300ms。呢個就係點解逐個查詢計時睇落冇事，但使用者感受到嘅延遲崩潰。Little's Law 就係個心智模型：系統入面平均請求數等於到達率乘以平均停留時間。如果到達率加倍而服務能力固定，停留時間就一定要加倍，無論每個查詢幾咁有效率。

實際後果係：加多啲並發使用者、加多啲並行嘅 dashboard widget，或者一個好積極重試嘅 client，全部都推同一條 queue。重試尤其殘酷：一個 1 秒 timeout 就重試嘅 client，會令一個本來已經飽和嘅系統負載變三倍，令所有嘢更慢，從而引發更多 timeout。呢個就係重試風暴（retry storm），亦係健康 cluster 被自己嘅 client 拖垮最常見嘅方式之一。解法唔係更快嘅查詢；而係一個有界、帶抖動退避（jittered backoff）同斷路器（circuit breaker）嘅 client。

第二個槓桿係工作量嘅形狀。一個 fan out 去 30 個 shard 嘅搜尋，會喺嗰 30 個 shard 所屬節點上面各佔一個 thread，直到完成為止，所以 shard 數會乘大並發壓力。一個喺高基數（high-cardinality）欄位上嘅 terms aggregation，會比一個簡單 match 揸住記憶體同 CPU 更耐。一個掃曬所有嘢嘅 wildcard 查詢，會比一個 term lookup 佔用 thread 長好多。所以重要嘅數字唔係「每秒幾多個查詢」，而係「每秒幾多 thread-秒」，而佢係由每個請求嘅速率同成本一齊驅動。

你實際上要做嘅係：量度 thread pool 嘅 active、queue 同 rejected 計數器，而唔係靠估；為你 client 會發出嘅並發搜尋數設上限；用 search timeout，令一個失控嘅查詢釋放佢個 thread 而唔係永遠揸住；同埋諗下一個每 5 秒重新整理嘅 dashboard 係咪真係需要每 5 秒打一次 cluster，抑或一個稍為過時嘅快取結果就夠。教訓係：分散式搜尋系統嘅延遲係整條管道嘅性質——client 並發、queue 深度、shard fan-out 同逐個查詢成本——而只係最佳化個查詢，就係最佳化條方程式入面最細嗰項。

## Key Takeaway

Slow search is usually a queueing problem, not a query problem — track thread-pool queue depth and thread-seconds per second, cap client concurrency, and remember that retries make a saturated system worse.

## Related Concepts
- Thread Pool Backpressure
- Little's Law

## Diagram
```mermaid
flowchart TD
    A[Clients and Dashboards] --> B[Search Request Arrives]
    B --> C[Search Thread Pool]
    C --> D[Threads Busy]
    C --> E[Bounded Queue]
    E --> F[Wait Time Invisible]
    F --> G[Latency Rises]
    D --> G
    G --> H[Aggressive Retries]
    H --> B
```
