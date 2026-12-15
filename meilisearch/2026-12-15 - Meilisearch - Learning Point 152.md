---
title: "2026-12-15 - Meilisearch - Learning Point 152"
tags:
  - learning
  - meilisearch
created: 2026-12-15
---

# Test-Time Is Not Production-Time: Load Testing a Search Index With Realistic Query Traffic

## English

A search index that answers your ten favourite queries in two milliseconds tells you almost nothing about how it behaves under real traffic. Search load is unusually skewed: a small set of head queries arrive hundreds of times per second, while a long tail of unique queries each arrive once. A load test that samples queries uniformly from a log will therefore under-represent the hot queries that actually dominate your CPU, and a test that only fires the same query repeatedly will under-represent the cache misses and the long, expensive multi-word queries that hurt you in practice.

Build your test set from three buckets. First, the head: the top few hundred queries by frequency, replayed at the proportion they occur in production. Second, the tail: a random sample of unique queries, which is where the interesting ranking work and the worst-case filter combinations live. Third, the adversarial bucket: empty queries, one-character prefixes, queries with wildcards or deep pagination offsets, and filters on attributes with high cardinality. The third bucket usually reveals the cliff, because a single expensive request type repeated concurrently can saturate the indexing and search threads that share the same machine.

Measure with the right instrument. Percentiles matter far more than averages: a p50 of 3 ms with a p99 of 400 ms is a completely different product from a p50 of 10 ms with a p99 of 15 ms, even though the averages look similar. Track throughput alongside latency, because a system that degrades gracefully by queueing requests will show flat latency and falling throughput until it collapses. Also watch the task queue during the test: if your load generator is also writing documents, you are measuring contention between indexing and searching, which is a real production condition but must be deliberate rather than accidental.

Finally, remember that a load test is a statement about one configuration on one machine with one dataset. Record all three alongside the numbers, because changing the number of searchable attributes, the size of documents, or the memory available to the process will move the results substantially. Treat the test as a regression baseline rather than an absolute verdict: rerun it after every settings change, and treat a sudden shift in the tail latency as a signal that something in your query patterns or your data shape has changed.

## 中文

一個搜尋索引若能以兩毫秒回答你最愛的那十條查詢，其實幾乎不能說明它在真實流量下的表現。搜尋流量分佈極度傾斜：少數熱門查詢（head queries）每秒湧入數百次，而長尾（tail）中大量獨一無二的查詢則各只出現一次。因此，若負載測試只是從查詢日誌中均勻抽樣，就會低估真正主導 CPU 的那些熱門查詢；而若測試只是反覆發出同一條查詢，又會低估快取未命中（cache miss）以及那些又長又貴的多詞查詢所帶來的實際痛楚。

建議把測試集分成三個桶。第一是熱門桶：按生產環境中的出現比例，重播頻率最高的數百條查詢。第二是長尾桶：隨機抽取獨一無二的查詢，最有意思的排序工作與最惡劣的過濾條件組合都在這裡。第三是對抗桶：空查詢、單字元字首、帶萬用字元或深層分頁偏移量的查詢，以及在基數（cardinality）極高的屬性上做過濾。第三個桶通常會揭露那道懸崖，因為同一種昂貴請求型別一旦並發重複，就足以飽和共用同一臺機器的索引執行緒與搜尋執行緒。

要用對的量測工具。百分位數遠比平均值重要：p50 為 3 毫秒而 p99 為 400 毫秒的產品，跟 p50 為 10 毫秒而 p99 為 15 毫秒的產品，是截然不同的兩種東西，儘管平均值看起來差不多。同時要並列觀察吞吐量與延遲，因為一個懂得以排隊方式優雅降級的系統，會呈現延遲持平而吞吐量下滑的形態，直到徹底崩潰為止。測試期間也要盯住任務佇列（task queue）：如果你的負載產生器同時在寫入檔案，你量到的其實是索引與搜尋之間的競爭——這在生產環境確實存在，但必須是刻意為之，而非無意造成。

最後要記得，一次負載測試只是關於「某一組設定、某一臺機器、某一份資料集」的陳述。務必把這三者與數字一併記錄，因為可搜尋屬性的數量、檔案的大小、或行程可用的記憶體一旦改變，結果就會明顯移動。請把測試當成回歸基準（regression baseline）而非絕對判決：每次改動設定後都重跑一次，並把尾部延遲的突然位移視為訊號，代表你的查詢模式或資料形狀已經變了。

## Key Takeaway

Load test search with head, tail, and adversarial query buckets, and judge the result by tail percentiles and throughput rather than averages.

## Related Concepts
- Query-Time Cost Model
- Search as a Product Surface: Latency Budgets and Perceived Speed

## Diagram
```mermaid
flowchart TD
    A[Real Traffic Skew] --> B[Head Queries]
    A --> C[Tail Queries]
    A --> D[Adversarial Queries]
    B --> E[Mixed Load Test]
    C --> E
    D --> E
    E --> F[Percentiles And Throughput]
    F --> G[Reveal Saturation Cliff]
```
