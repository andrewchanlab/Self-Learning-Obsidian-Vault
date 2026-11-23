---
title: "2026-11-19 - Elasticsearch - Learning Point 76"
tags:
  - learning
  - elasticsearch
created: 2026-11-19
---

# Indexing Pressure and Circuit Breakers: How Elasticsearch Protects Itself

## English

A search cluster under load can fail in ways that look mysterious from the outside: writes start getting rejected, queries return partial results, and nodes seem to disappear from the cluster. In many cases these are not bugs but deliberate self-protection mechanisms kicking in. Elasticsearch runs inside a JVM with a fixed heap, and every shard, segment, query, and aggregation consumes some of that heap. If a single request could allocate unbounded memory, one bad query could take down an entire node and cascade into a cluster-wide outage. The circuit breakers exist to prevent exactly that: they estimate the memory a request will need before executing it, and if the estimate would push the node past a threshold, they reject the request with an error instead of letting it proceed.

The most important circuit breaker is the parent one, which watches overall heap usage. Its default limit is 95% of the JVM heap; when exceeded, further requests are rejected. Below it sit specialised breakers: the field data breaker (default 40% of heap) guards the memory used by field data for sorting and aggregations on text fields; the request breaker (default 60%) estimates the memory needed to hold the structures built during a single request; the in-flight requests breaker (default 100%) limits the total memory of all currently executing requests; there is no separate "accounting" breaker — segment memory is accounted inside the parent breaker. The other documented breakers are the script breaker (default 150%), the EQL sequence query breaker (50%) and the trained model breaker (50%). Each breaker has its own limit and its own error message, which is why reading the error text matters — it tells you which one tripped.

A related but distinct mechanism is indexing pressure, introduced to protect against write-side overload. When a node is receiving more indexing work than it can absorb, the memory used by in-flight indexing operations can grow without bound. Indexing pressure tracks this and applies backpressure: once a configurable limit is reached, the node starts rejecting new indexing requests with a specific error, and the coordinating node can retry or return the rejection to the client. This is why a bulk request under heavy load may come back with a 429 Too Many Requests or an es_rejected_execution_exception, even though the cluster is technically healthy. The rejection is the system telling you to slow down, not a sign that something is broken.

Thread pool rejections are the third layer. Elasticsearch uses bounded queues for its thread pools, and when a queue fills up, new tasks are rejected rather than queued indefinitely. The search thread pool and the write thread pool each have their own sizes and queue capacities; there is no separate bulk thread pool in current Elasticsearch, because bulk requests run on the write pool, with write_coordination handling bulk coordination. A common operational surprise is seeing search rejections while CPU looks fine — the queue is full because requests are arriving faster than they can be processed, not because any single request is slow. The fix is usually to reduce concurrency at the client, add capacity, or investigate why requests are taking longer than expected. Tuning queue sizes upward is almost always the wrong response; it just delays the rejection and increases latency for everyone.

Putting it together: circuit breakers protect memory, indexing pressure protects the write path, and thread pool rejections protect CPU and queue depth. Together they form a layered defence that keeps a struggling cluster from collapsing entirely. The practical lesson is to treat rejections as signals rather than failures. When you see a circuit breaker error, look at which breaker tripped and what query or aggregation triggered it. When you see indexing pressure, look at your bulk sizes and refresh intervals. When you see thread pool rejections, look at client concurrency and query latency. Each error message is the cluster telling you precisely which resource it is running out of, and the correct response is almost always to reduce demand or add capacity, not to raise the limits.

## 中文

一個承受負載的搜尋叢集可能以從外部看來神秘的方式失敗：寫入開始被拒絕、查詢回傳部分結果、節點似乎從叢集中消失。在許多情況下這些不是 bug，而是刻意的自我保護機制啟動了。Elasticsearch 在固定堆積的 JVM 內執行，每個分片、段、查詢與聚合都會消耗其中一些堆積。如果單一請求能無界地配置記憶體，一個壞查詢就可能拖垮整個節點並連鎖成叢集級中斷。斷路器正是為了防止這種情況而存在：它們在執行請求前估算請求所需的記憶體，如果估算會讓節點超過閾值，就以錯誤拒絕該請求，而不是讓它繼續。

最重要的斷路器是父斷路器，它監看整體堆積使用量。預設上限是 JVM 堆積的 95%；超過時，後續請求被拒絕。在它之下是專門化的斷路器：field data 斷路器（預設堆積的 40%）守護文字欄位上排序與聚合所用的 field data 記憶體；request 斷路器（預設 60%）估算單一請求期間建立結構所需的記憶體；in-flight requests 斷路器（預設 100%）限制所有目前執行中請求的總記憶體；並沒有獨立的「accounting 斷路器」——Lucene 段的記憶體是計入父斷路器的。其他有文件的斷路器還包括 script 斷路器（預設 150%）、EQL sequence query 斷路器（50%）與 trained model 斷路器（50%）。每個斷路器有自己的上限與自己的錯誤訊息，這就是為什麼讀錯誤文字很重要——它告訴你是哪一個觸發了。

一個相關但不同的機制是 indexing pressure（索引壓力），用來防止寫入端過載。當節點收到的索引工作超過它能吸收的量，進行中索引操作所用的記憶體可能無界增長。indexing pressure 追蹤這點並施加背壓：一旦達到可設定的上限，節點開始以特定錯誤拒絕新的索引請求，協調節點可以重試或把拒絕回傳給客戶端。這就是為什麼在重負載下一個 bulk 請求可能回傳 429 Too Many Requests 或 es_rejected_execution_exception，即使叢集技術上健康。拒絕是系統在告訴你要慢下來，不是有東西壞了的徵兆。

執行緒池拒絕是第三層。Elasticsearch 為其執行緒池使用有界佇列，當佇列填滿，新任務被拒絕而非無限期排隊。搜尋執行緒池與寫入執行緒池各有自己的大小與佇列容量；現行 Elasticsearch 並沒有獨立的 bulk 執行緒池，因為 bulk 請求是在寫入執行緒池上執行的，由 write_coordination 負責 bulk 的協調。一個常見的營運意外是看到搜尋拒絕而 CPU 看起來正常——佇列滿了是因為請求到達速度超過處理速度，不是因為任何單一請求很慢。修正通常是降低客戶端並行度、增加容量，或調查為什麼請求比預期久。把佇列大小調高幾乎總是錯誤的回應；它只是延後拒絕並增加所有人的延遲。

綜合起來：斷路器保護記憶體，indexing pressure 保護寫入路徑，執行緒池拒絕保護 CPU 與佇列深度。它們一起形成分層防禦，讓掙扎中的叢集不至於完全崩潰。實務教訓是把拒絕當成訊號而非失敗。當你看到斷路器錯誤，看是哪個斷路器觸發以及是什麼查詢或聚合引發它。當你看到 indexing pressure，看你的 bulk 大小與 refresh 間隔。當你看到執行緒池拒絕，看客戶端並行度與查詢延遲。每個錯誤訊息都是叢集在精確告訴你哪個資源快用盡了，而正確的回應幾乎總是降低需求或增加容量，而不是調高上限。

## Key Takeaway

Circuit breakers, indexing pressure, and thread pool rejections are layered self-protection mechanisms whose error messages tell you exactly which resource is exhausted — treat them as signals to reduce demand, not as bugs to suppress by raising limits.

## Related Concepts
- The Bulk API Contract: Batching, Partial Failures, and Backpressure
- Indexing Throughput: Why Bulk Size, Threads, and Refresh Interval Fight Each Other

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Estimate memory]
    B --> C{Parent breaker 95 percent}
    C -->|Exceeded| D[Reject request]
    C -->|OK| E{Specialised breakers}
    E -->|Field data 40| D
    E -->|Request 60| D
    E -->|In flight 100| D
    E -->|OK| F[Execute request]
    F --> G[Indexing pressure]
    G -->|Overload| D
```
