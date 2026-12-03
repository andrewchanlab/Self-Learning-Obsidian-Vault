---
title: "2026-12-03 - Elasticsearch - Learning Point 117"
tags:
  - learning
  - elasticsearch
created: 2026-12-03
---

# The `terms` Aggregation Has a Secret Ceiling: Why Top-N Is Not a Full Count

## English

The `terms` aggregation looks like a straightforward 'group by': give it a field, get back buckets of values with document counts. But there is a subtlety that trips up almost everyone the first time they use it on a high-cardinality field. By default, each shard does not send back every bucket it produced. It sends back only the top N buckets by document count, where N is governed by the `shard_size` parameter (which defaults to a multiple of the requested `size`). The coordinating node then merges these per-shard top-N lists and trims to the final `size`.

This design exists because a shard could produce millions of distinct terms, and shipping all of them across the network would be catastrophic. The catch is that a term which is globally popular might not be in the top N of any single shard. Imagine a product name that appears 1000 times across the cluster, but is spread so evenly that on each of 10 shards it ranks 15th — if `shard_size` is 10, that term never reaches the coordinating node, and your 'top 10 products' report silently omits it. This is the classic 'doc_count_error_upper_bound' problem, and the aggregation response actually reports that error bound in its output.

The fix is to raise `shard_size`, which tells each shard to send more candidates than the final answer needs. A common heuristic is `shard_size = size * 1.5 + 10`, but the honest approach is to inspect `doc_count_error_upper_bound` in the response: if it is zero, your answer is exact; if it is nonzero, some bucket may be missing or undercounted. For truly exact results on small cardinality, you can set `shard_size` high enough that every shard returns every bucket, but this is only affordable when the number of distinct terms is genuinely small.

There is a second, quieter issue: `sum_other_doc_count` in the response tells you how many documents fell into buckets that were not returned. If that number is large, your 'top 10' is a tiny slice of a long tail, and any conclusion you draw about the whole dataset from those ten buckets is suspect. A dashboard that shows 'top 10 error messages' where `sum_other_doc_count` is 90% of the total is telling you almost nothing about what is actually happening.

Use `terms` aggregations when the cardinality is bounded and you genuinely want the head of the distribution. Use `cardinality` when you want the count of distinct values. Use a composite aggregation when you need to paginate through all buckets systematically. And always read `doc_count_error_upper_bound` and `sum_other_doc_count` — they are the aggregation telling you how much it is hiding.

## 中文

`terms` 聚合看起來像直截了當的「group by」：給它一個欄位，回傳值分桶與文件計數。但有一個微妙之處，幾乎每個人第一次在高基數欄位上使用時都會踩到。預設情況下，每個分片不會回傳它產生的每一個桶。它只回傳按文件計數排名前 N 的桶，其中 N 由 `shard_size` 參數控制（預設為所請求 `size` 的倍數）。協調節點接著合併這些各分片的前 N 清單，並裁剪到最終的 `size`。

這個設計存在的原因是：一個分片可能產生數百萬個不同的詞項，把全部透過網路傳輸會是災難性的。問題在於：一個全域熱門的詞項可能不在任何單一分片的前 N 之中。想像一個商品名稱在整個叢集出現 1000 次，但分佈得太均勻，以致在 10 個分片的每一個上都排第 15 名——如果 `shard_size` 是 10，這個詞項永遠不會到達協調節點，你的「前 10 大商品」報表就悄悄漏掉它。這就是經典的 `doc_count_error_upper_bound` 問題，而聚合回應實際上會在輸出中報告那個誤差界限。

修正方法是提高 `shard_size`，告訴每個分片送出比最終答案所需更多的候選。常見的經驗法則是 `shard_size = size * 1.5 + 10`，但誠實的做法是檢查回應中的 `doc_count_error_upper_bound`：若為零，你的答案是精確的；若非零，某個桶可能遺漏或被少算。對於小基數要得到真正精確的結果，你可以把 `shard_size` 設得足夠高，讓每個分片回傳每一個桶，但只有在不同詞項數量確實很小時才負擔得起。

還有第二個更安靜的問題：回應中的 `sum_other_doc_count` 告訴你有多少文件落入未被回傳的桶中。如果那個數字很大，你的「前 10 大」只是長尾的一小片，而你從那十個桶對整個資料集下的任何結論都值得懷疑。一個顯示「前 10 大錯誤訊息」但 `sum_other_doc_count` 佔總數 90% 的儀表板，其實幾乎沒告訴你實際發生了什麼事。

當基數有界且你真心想要分佈的頭部時，使用 `terms` 聚合。當你想要不同值的計數時，使用 `cardinality`。當你需要系統性地分頁瀏覽所有桶時，使用 composite 聚合。並且永遠閱讀 `doc_count_error_upper_bound` 與 `sum_other_doc_count`——它們是聚合在告訴你它藏了多少東西。

## Key Takeaway

A terms aggregation is a per-shard top-N merge, so always read doc_count_error_upper_bound and sum_other_doc_count before trusting the buckets.

## Related Concepts
- shard_size parameter
- Composite aggregation for pagination

## Diagram
```mermaid
flowchart TD
    A[Query terms aggregation] --> B[Each shard builds buckets]
    B --> C[Shard keeps top N by count]
    C --> D[Shard sends top N to coordinator]
    D --> E[Coordinator merges candidates]
    E --> F[Trim to final size]
    F --> G[Return buckets and error bound]
    G --> H[Raise shard size if bound nonzero]
```
