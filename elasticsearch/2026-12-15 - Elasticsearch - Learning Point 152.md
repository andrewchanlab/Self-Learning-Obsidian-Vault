---
title: "2026-12-15 - Elasticsearch - Learning Point 152"
tags:
  - learning
  - elasticsearch
created: 2026-12-15
---

# The Histogram Aggregation: Bucketing Time and Numbers Without Losing the Edges

## English

Most people reach for `date_histogram` and `histogram`, drop them into a query, and get a chart. What they rarely notice is that these aggregations are not just group-bys — they are *arithmetic grids* laid over your data. A `histogram` with `interval: 10` creates buckets at 0, 10, 20, 30 and so on, aligned to zero by default, and every document is snapped to the floor of the bucket it lands in. That snapping is the whole trick, and it is also where surprises live: a value of 19.99 belongs to the [10, 20) bucket, not the [20, 30) bucket, and the bucket key reported back is 10, not 19.99. The same idea applies to `date_histogram`, where `fixed_interval: 1h` means literally 3,600,000 milliseconds of wall-clock time, while `calendar_interval: 1d` means a calendar day — which is 23 or 25 hours twice a year in most time zones. That distinction between fixed and calendar intervals is the single most common source of off-by-one-bucket confusion in dashboards.

A second subtlety is that buckets are generated for every slot in the range, even empty ones. If you ask for an hourly histogram over 30 days, you get 720 buckets, and most of them may be empty. There is a `min_doc_count` parameter (default 0 for histograms, which is why you see gaps filled in) and an `extended_bounds` setting that forces the grid to extend to a fixed start and end regardless of what data exists. Without `extended_bounds`, the range is derived from the actual minimum and maximum values, which means your chart's x-axis silently changes shape as data arrives. Setting explicit bounds is what makes two dashboards comparable.

Ordering matters more than it looks. Histograms are returned sorted by bucket key, ascending by key *value* — numeric or chronological, so `"10"` sorts after `"9"` rather than before it. If you want the busiest buckets first, you add an `order` clause on a sub-aggregation, but be aware that ordering by a metric sub-aggregation forces the coordinating node to compute every bucket before it can sort, which is a real cost on high-cardinality fields. Offset and timezone settings exist for the same reason: `time_zone` shifts the calendar boundaries, and `offset` shifts the grid origin so a histogram can start at 5 instead of 0.

The practical lesson is to think of these aggregations as *bins you define*, not as groupings the data hands you. Choose the interval based on the question, not on the data's granularity. If you want "how many orders per day, per region," a `date_histogram` with a `terms` sub-aggregation on region gives you a grid of cells; the empty cells are information too, telling you where no orders happened. And if a bucket count explodes — say, a histogram over a field with a huge range and a tiny interval — the request will fail once the bucket count exceeds `search.max_buckets` (a dynamic cluster setting whose default is 65,536) with a `too_many_buckets_exception`, because every bucket costs memory on the coordinating node.

Finally, remember that histograms aggregate over *documents that matched*, so filters applied before the aggregation change the grid's extent unless you pin it with `extended_bounds`. This is why the same aggregation can look wildly different between a filtered and an unfiltered query. Treat the bounds as part of the query's contract, and your charts will stop jumping around when someone adds a filter.

## 中文

大部分人一看到 `date_histogram` 或 `histogram`，就直接把它丟進查詢裡畫圖。但很少人注意到，這些聚合不只是 group-by —— 它們是鋪在資料上的*算術網格*。一個 `interval: 10` 的 `histogram` 會在 0、10、20、30 等位置建立桶（bucket），預設對齊零點，每份文件都會被吸附到它所落入那個桶的下界。這個吸附動作就是整個技巧的核心，也是驚喜的來源：數值 19.99 屬於 [10, 20) 這個桶，而不是 [20, 30)，而回傳的桶鍵是 10，不是 19.99。同樣的概念適用於 `date_histogram`：`fixed_interval: 1h` 指的是實實在在的 3,600,000 毫秒牆上時鐘時間，而 `calendar_interval: 1d` 指的是一個日曆日 —— 在多數時區裡，一年有兩天會是 23 或 25 小時。固定間隔與日曆間隔的這個區別，是儀表板上最常見的「桶對不上」錯誤來源。

第二個微妙之處是：範圍內的每一個格子都會產生桶，包括空的。如果你要一份涵蓋 30 天的每小時直方圖，你會得到 720 個桶，其中大部分可能是空的。有一個 `min_doc_count` 參數（直方圖預設為 0，所以空隙會被填上），還有一個 `extended_bounds` 設定，可以強制網格延伸到固定的起點與終點，不管實際上有沒有資料。沒有 `extended_bounds` 的話，範圍是由實際的最小值與最大值推導出來的，這意味著你的圖表 x 軸會隨著資料進來而悄悄改變形狀。設定明確的邊界，才能讓兩個儀表板可以互相比較。

排序比表面上看起來更重要。直方圖回傳時按桶鍵排序，是按鍵*值*升冪 —— 即數值或時間先後，所以 `"10"` 排喺 `"9"` 之後，而唔係之前。如果你想要最繁忙的桶排最前面，你要在子聚合上加一個 `order` 子句，但要注意：按某個度量（metric）子聚合排序，會強迫協調節點先算完所有桶才能排序，在高基數欄位上這是實實在在的成本。`offset` 和 `timezone` 設定的存在也是同樣道理：`time_zone` 會移動日曆的邊界，`offset` 會移動網格的起點，讓直方圖可以從 5 開始而不是 0。

實際的教訓是：把這些聚合想成*由你定義的箱子*，而不是資料自動交給你的分組。間隔要根據問題來選，而不是根據資料的粒度。如果你想知道「每天每個地區有多少訂單」，一個 `date_histogram` 加上對地區的 `terms` 子聚合，會給你一張格子表；空格子也是資訊，它告訴你哪裡沒有訂單。如果桶的數量爆炸了 —— 例如對一個範圍極大、間隔極小的欄位做直方圖 —— 當桶數超過 `search.max_buckets`（動態叢集設定，預設 65,536），請求會以 `too_many_buckets_exception` 失敗，因為每個桶都要在協調節點上佔用記憶體。

最後，要記得直方圖是對*命中的文件*做聚合，所以在聚合之前套用的篩選條件會改變網格的範圍，除非你用 `extended_bounds` 把它釘住。這就是為什麼同一個聚合在有篩選和沒篩選的查詢之間，看起來會天差地別。把邊界當成查詢契約的一部分，你的圖表就不會因為有人加了個篩選而跳來跳去。

## Key Takeaway

Histogram and date_histogram aggregations are arithmetic grids you define, so pin their bounds and choose fixed versus calendar intervals deliberately.

## Related Concepts
- Bucketing aggregations
- Date math and time zones

## Diagram
```mermaid
flowchart TD
    A[Query histogram aggregation] --> B[Define arithmetic grid origin step]
    B --> C[Snap each document to bucket floor]
    C --> D[Bucket key is grid value]
    D --> E[Empty buckets generated min_doc_count]
    E --> F[Extended bounds fix axis range]
    F --> G[Fixed vs calendar interval choice]
    G --> H[Sorted by bucket key]
```
