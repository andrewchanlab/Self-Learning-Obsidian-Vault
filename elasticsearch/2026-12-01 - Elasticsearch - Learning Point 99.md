---
title: "2026-12-01 - Elasticsearch - Learning Point 99"
tags:
  - learning
  - elasticsearch
created: 2026-12-01
---

# The `track_total_hits` Setting: Why Your Hit Count Is a Lie (and How to Fix It)

## English

Every search response contains a `hits.total` object, and most people read it as the number of matching documents. That is not what it is by default. Since Elasticsearch 7.0, `track_total_hits` defaults to `10000`, meaning the engine stops counting once it has found ten thousand matches and reports `"value": 10000, "relation": "gte"`. The `relation` field is the honest part: `gte` means "at least this many", while `eq` means "exactly this many". A dashboard that prints `hits.total.value` without checking `relation` will confidently display 10,000 results for a query that actually matched two million.

The reason for the cap is cost. Counting every match requires visiting every matching document on every shard, which defeats the early-termination optimisations that make top-N search fast. A normal search only needs the best ten or twenty documents, so each shard can stop scanning once it has enough competitive candidates. Asking for an exact total forces every shard to enumerate everything, which on a large index can turn a fifty-millisecond query into a multi-second one. The default is a deliberate trade: cheap counts that are usually right, with an explicit signal when they are not.

You have three options. Leave the default and always check `relation` in your UI, showing "10,000+" instead of "10,000". Set `"track_total_hits": true` when you genuinely need the exact number, accepting the cost. Or set an integer threshold, such as `"track_total_hits": 100000`, which tells the engine to count exactly up to that number and then fall back to `gte`. The integer form is often the best compromise: pagination widgets usually only care about exactness in the first few thousand results, and beyond that a `gte` marker is fine.

There is a subtlety with sorting and pagination. If you sort by a field other than relevance and use `from`/`size` deep into the result set, the engine still needs to know how many documents precede your window, so the counting work happens anyway. This is one reason deep pagination is expensive regardless of `track_total_hits`. The setting controls the reported total, not the internal work required to place your window correctly. Confusing the two leads to tuning that does not help.

A practical habit: log the `relation` field alongside the count in any monitoring or analytics pipeline. If you see `gte` on a query where the exact number matters, that is a signal to raise the threshold or restructure the query. And in the UI, never render `hits.total.value` as a bare integer without qualification. The difference between "10,000 results" and "10,000+ results" is small in pixels and enormous in trust.

## 中文

每個搜尋回應都包含一個 `hits.total` 物件，而多數人會把它讀成符合條件的文件數量。但預設情況下，它並不是這個意思。自 Elasticsearch 7.0 起，`track_total_hits` 預設為 `10000`，意思是引擎一旦找到一萬筆符合項就停止計數，並回報 `"value": 10000, "relation": "gte"`。`relation` 欄位才是誠實的部分：`gte` 表示「至少這麼多」，而 `eq` 表示「正好這麼多」。一個只印出 `hits.total.value` 卻不檢查 `relation` 的儀表板，會很有自信地為一個實際符合兩百萬筆的查詢顯示 10,000 筆結果。

設上限的原因是成本。要計算每一筆符合項，就必須在每個分片上拜訪每一份符合的文件，這會破壞讓 top-N 搜尋變快的提前終止最佳化。一般的搜尋只需要最好的十或二十份文件，所以每個分片一旦有足夠具競爭力的候選，就可以停止掃描。要求精確總數則迫使每個分片列舉所有東西，在大索引上可能把五十毫秒的查詢變成好幾秒。預設值是一個刻意的取捨：便宜的計數，通常正確，而在不正確時給你明確的訊號。

你有三個選項。保留預設值，並在 UI 裡永遠檢查 `relation`，顯示「10,000+」而不是「10,000」。當你真的需要精確數字時，設 `"track_total_hits": true`，並接受成本。或者設一個整數門檻，例如 `"track_total_hits": 100000`，告訴引擎精確計數到那個數字為止，之後退回 `gte`。整數形式往往是最好的折衷：分頁元件通常只在意前幾千筆結果的精確性，超過之後一個 `gte` 標記就夠了。

排序與分頁有個微妙之處。如果你按關聯度以外的欄位排序，並用 `from`/`size` 深入到結果集很後面，引擎仍然需要知道有多少文件排在你的視窗之前，所以計數工作還是會發生。這是深度分頁無論 `track_total_hits` 設什麼都很貴的原因之一。這個設定控制的是回報的總數，而不是正確放置你的視窗所需的內部工作。把兩者混淆，會導致調校了卻沒幫助。

一個實用習慣：在任何監控或分析管線裡，把 `relation` 欄位跟計數一起記錄下來。如果你在一個精確數字很重要的查詢上看到 `gte`，那就是提高門檻或重構查詢的訊號。而在 UI 裡，永遠不要把 `hits.total.value` 當成一個赤裸的整數來呈現。在像素上，「10,000 筆結果」和「10,000+ 筆結果」差別很小；在信任上，差別卻極大。

## Key Takeaway

`hits.total` is capped at 10,000 by default and reports `relation: gte` when truncated, so always check `relation` and choose `track_total_hits` deliberately.

## Related Concepts
- Deep pagination and search_after
- Query cost and early termination

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B{track_total_hits setting}
    B --> C[Default 10000]
    B --> D[True exact]
    B --> E[Integer threshold]
    C --> F[Counts up to 10000 then stops]
    D --> G[Visits every match on every shard]
    E --> H[Counts exactly up to threshold then gte]
    F --> I[relation gte or eq]
    G --> I
    H --> I
    I --> J[UI must check relation]
```
