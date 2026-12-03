---
title: "2026-12-03 - Elasticsearch - Learning Point 118"
tags:
  - learning
  - elasticsearch
created: 2026-12-03
---

# Pipeline Aggregations: Computing on Top of Buckets, Not Documents

## English

Most aggregations work on documents: they filter, group, or count the hits that matched your query. Pipeline aggregations are different in kind — they take the output of other aggregations as their input and compute on those results. This sounds abstract, but it unlocks a whole class of questions that are awkward or impossible to answer with bucket aggregations alone, like 'what was the moving average of daily signups over the last week' or 'what fraction of each category's revenue came from the top product in that category.'

The two main families are sibling pipelines and parent pipelines. A sibling pipeline (for example `avg_bucket`, `sum_bucket`, `derivative`, `moving_avg`) takes a list of buckets produced by a sibling aggregation and computes across them. A parent pipeline (for example `bucket_script`, `bucket_selector`, `bucket_sort`) operates inside each bucket of its parent, computing a value per bucket — often to filter buckets you do not want, or to sort them by a computed metric rather than a raw one. The distinction matters because it determines what data the pipeline can see: siblings see the full list of buckets, parents see one bucket at a time.

A concrete example makes this clearer. Suppose you have a `date_histogram` on `timestamp` with a daily interval, and inside each day a `sum` of `revenue`. A `derivative` sibling pipeline on that sum gives you the day-over-day change in revenue. A `moving_avg` gives you a smoothed trend line. A `bucket_script` parent pipeline inside each day could compute `revenue / order_count` to give average order value per day, and a `bucket_selector` could then drop any day where that value is below a threshold. None of these are expressible as a single bucket aggregation, because they all depend on values computed elsewhere in the aggregation tree.

There are real constraints. Pipeline aggregations run on the coordinating node after the reduce phase, so they see only the buckets that survived the shard merge — which means they inherit the same top-N and cardinality limits discussed elsewhere. They also cannot be used inside a `filter` aggregation in some versions, and `bucket_script` requires the referenced metrics to exist inside every bucket or it errors. The `gap_policy` parameter controls what happens when a bucket is missing a value (skip it, or insert a zero), and getting this wrong produces silently misleading trend lines.

Use pipeline aggregations when your question is about the shape of an aggregation result rather than about individual documents: trends, ratios, rankings by computed metrics, filtering buckets by derived conditions. Do not use them to compute things that could be computed at index time — a stored field beats a pipeline every time. And remember that they are a post-processing step, so they are only as accurate as the buckets fed into them.

## 中文

大多數聚合在文件上運作：它們過濾、分組或計數符合查詢的命中。Pipeline 聚合在本質上不同——它們把其他聚合的輸出當作輸入，並在那些結果上計算。這聽起來抽象，但它解鎖了一整類用桶聚合單獨處理很彆扭或根本不可能回答的問題，例如「過去一週每日註冊數的移動平均是多少」，或「每個類別的收入有多大比例來自該類別的頭號商品」。

兩大類是兄弟（sibling）pipeline 與父（parent）pipeline。兄弟 pipeline（例如 `avg_bucket`、`sum_bucket`、`derivative`、`moving_avg`）接收由兄弟聚合產生的一串桶，並跨桶計算。父 pipeline（例如 `bucket_script`、`bucket_selector`、`bucket_sort`）在其父的每個桶內運作，為每個桶計算一個值——通常用來過濾掉你不想要的桶，或按計算出的指標而非原始指標排序。這個區別很重要，因為它決定 pipeline 能看到什麼資料：兄弟看到完整的桶清單，父一次只看到一個桶。

一個具體例子讓這更清楚。假設你在 `timestamp` 上有以日為間隔的 `date_histogram`，而每天內部有一個 `revenue` 的 `sum`。對該 sum 使用 `derivative` 兄弟 pipeline，就得到營收的逐日變化。`moving_avg` 給你一條平滑的趨勢線。每天內部的 `bucket_script` 父 pipeline 可以計算 `revenue / order_count` 得出每日平均訂單價值，然後 `bucket_selector` 可以丟棄該值低於閾值的任何一天。這些都無法表達為單一桶聚合，因為它們都依賴聚合樹中其他地方計算出的值。

有真實的限制。Pipeline 聚合在 reduce 階段之後於協調節點上執行，所以它們只看得到在分片合併中倖存的桶——這意味著它們繼承了別處討論的相同 top-N 與基數限制。它們在某些版本中也無法用在 `filter` 聚合內部，而 `bucket_script` 要求被引用的指標存在於每個桶中，否則會報錯。`gap_policy` 參數控制當某個桶缺少值時會發生什麼（跳過它，或插入零），把它設錯會產生悄悄誤導的趨勢線。

當你的問題是關於聚合結果的形狀而非個別文件時，使用 pipeline 聚合：趨勢、比率、按計算指標排名、按衍生條件過濾桶。不要用它們來計算本可在索引時計算的東西——儲存的欄位永遠勝過 pipeline。並且記住它們是後處理步驟，所以它們的準確度只跟餵進去的桶一樣好。

## Key Takeaway

Pipeline aggregations compute on top of other aggregations, which is powerful but inherits every limitation of the buckets they consume.

## Related Concepts
- bucket_script and bucket_selector
- derivative and moving_avg

## Diagram
```mermaid
flowchart TD
    A[Query Hits Documents] --> B[Bucket Aggregations]
    B --> C[Daily Buckets With Sum Revenue]
    C --> D[Sibling Pipeline]
    C --> E[Parent Pipeline]
    D --> F[Compute Across Bucket List]
    E --> G[Compute Inside Each Bucket]
    F --> H[Derivative Moving Average Sum Bucket]
    G --> I[Bucket Script Selector Sort]
```
