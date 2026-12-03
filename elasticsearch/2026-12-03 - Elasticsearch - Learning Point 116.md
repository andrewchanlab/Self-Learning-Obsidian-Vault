---
title: "2026-12-03 - Elasticsearch - Learning Point 116"
tags:
  - learning
  - elasticsearch
created: 2026-12-03
---

# The Cardinality Aggregation: Counting Distinct Values Without Counting Them All

## English

The `cardinality` aggregation answers a deceptively simple question: how many distinct values does this field have? The naive answer would require the coordinating node to collect every unique value from every matching document, sort them, and deduplicate — a process whose memory cost grows linearly with the number of distinct values. On a field like `user_id` across a billion documents, that is simply not feasible. Elasticsearch instead uses a probabilistic sketch called HyperLogLog++, which stores a fixed-size structure (roughly a few kilobytes per shard, regardless of how many values it sees) and estimates the count from statistical properties of hashed values.

The trick works because of how hashing distributes values. If you hash every distinct value into a uniformly random bit string, then the longest run of leading zeros you observe tells you something about how many values you have seen: seeing a run of ten zeros is rare, so if you see one, you have probably looked at around 2^10 values. HyperLogLog refines this by keeping many independent registers, each tracking its own longest run, and combining them with a harmonic mean. The result is an estimate with a predictable error rate rather than an exact count.

The `precision_threshold` parameter is the knob you turn. It caps how many distinct values the algorithm tracks exactly before switching to estimation, and it maps to a known relative error — smaller thresholds use less memory but give looser estimates. The critical mental model is that this error is not a bug; it is the price of constant memory. If you need exact distinct counts for a small set of known values, a `terms` aggregation with a `size` cap is exact and cheap. If you need approximate counts over high-cardinality fields, `cardinality` is the only sane option.

A subtle consequence: cardinality estimates are not additive across shards in a naive way, but the algorithm is designed so that merging sketches from multiple shards produces the same quality of estimate as if you had processed everything in one place. This is why it scales horizontally. The trade-off you accept is that two queries with the same data might return slightly different numbers if the underlying data changes between them, and you cannot reliably ask 'which specific values were counted.'

In practice, treat cardinality as a dashboard metric, not an accounting ledger. Use it for 'how many unique visitors today,' 'how many distinct error codes,' or 'how many unique products were viewed.' Do not use it to decide whether a user is in a set, to deduplicate records, or to bill customers. And always remember that the precision threshold is per-query, so raising it in a hot dashboard query raises memory pressure on every shard simultaneously.

## 中文

「cardinality」聚合回答一個看似簡單的問題：這個欄位有多少個不同的值？天真的答案需要協調節點從每個符合文件收集所有唯一值、排序、去重——這個過程的記憶體成本會隨不同值的數量線性增長。在橫跨十億份文件的 `user_id` 欄位上，這根本不可行。Elasticsearch 改用一種稱為 HyperLogLog++ 的概率草圖（probabilistic sketch），它儲存固定大小的結構（每個分片大約幾 KB，無論看到多少值），並從雜湊值的統計特性估算數量。

這個技巧之所以奏效，在於雜湊如何分佈數值。如果你把每個不同的值雜湊成均勻隨機的位元串，那麼你觀察到的最長前導零序列就透露了你大概看過多少個值：看到連續十個零很罕見，所以如果你看到一次，你大概已經看過約 2^10 個值。HyperLogLog 透過維護許多獨立的暫存器（每個追蹤自己的最長序列）並以調和平均數組合它們來精煉這個方法。結果是一個帶有可預測誤差率的估算值，而非精確計數。

`precision_threshold` 參數就是你要調的旋鈕。它限制演算法在切換到估算之前精確追蹤多少個不同值，並對應到一個已知的相對誤差——較小的閾值使用較少記憶體但給出較寬鬆的估算。關鍵的心智模型是：這個誤差不是 bug，而是換取固定記憶體的代價。如果你需要對一小組已知值做精確的不同值計數，帶 `size` 上限的 `terms` 聚合是精確且便宜的。如果你需要對高基數（high-cardinality）欄位做近似計數，`cardinality` 是唯一理智的選擇。

一個微妙的後果：cardinality 估算值並非以天真方式跨分片相加，但演算法被設計成合併多個分片的草圖所產生的估算品質，與你在單一位置處理全部資料相同。這就是它能水平擴展的原因。你接受的取捨是：同一份資料的兩次查詢若底層資料在期間變動，可能回傳略有不同的數字，而且你無法可靠地問「哪些具體值被計入了」。

實務上，把 cardinality 當作儀表板指標，而非會計帳簿。用它來回答「今天有多少獨立訪客」、「有多少不同的錯誤碼」或「有多少獨特商品被瀏覽」。不要用它來判斷某使用者是否在集合中、去重記錄或向客戶收費。並且永遠記住 precision threshold 是每次查詢的設定，所以在熱門儀表板查詢中提高它，會同時提高每個分片的記憶體壓力。

## Key Takeaway

Cardinality trades exactness for constant memory using HyperLogLog++, so treat it as a dashboard estimate, never as an accounting fact.

## Related Concepts
- HyperLogLog++ sketch
- Aggregation accuracy vs memory

## Diagram
```mermaid
flowchart TD
    A[Distinct values requested] --> B[Hash each value]
    B --> C[Split into registers]
    C --> D[Track longest zero run]
    D --> E[Combine with harmonic mean]
    E --> F[Estimate count]
    F --> G[Apply precision threshold]
    G --> H[Return approximate count]
```
