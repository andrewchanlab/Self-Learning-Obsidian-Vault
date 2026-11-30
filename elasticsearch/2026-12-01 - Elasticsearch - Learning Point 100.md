---
title: "2026-12-01 - Elasticsearch - Learning Point 100"
tags:
  - learning
  - elasticsearch
created: 2026-12-01
---

# Indexing a Stream of Events: The `_id` Decision and Why It Shapes Everything Downstream

## English

When you index a document, you either supply an `_id` or let Elasticsearch generate one. That single choice ripples through write throughput, update semantics, and even how you reason about duplicates. Generated ids are URL-safe, roughly 20 characters, and derived from a time-based UUID scheme, which means they are monotonically increasing and therefore cluster nicely in the Lucene segment structure. Supplying your own id means the engine must check whether a document with that id already exists, which requires a lookup that can touch disk. For bulk ingestion of millions of events, letting the engine generate ids is meaningfully faster than supplying sequential or random ones.

The trade-off is idempotency. If a producer retries a bulk request after a network timeout, generated ids create duplicate documents, because the retry has no way to say "this is the same event as before". Supplying a natural id, such as an event UUID or a composite of `device_id` plus `timestamp`, makes retries safe: the second write overwrites the first rather than duplicating it. This is the classic at-least-once delivery problem, and the `_id` is where you solve it. If your pipeline cannot tolerate duplicates, you must supply an id and accept the small write cost.

There is a third path that many teams miss: use the `create` op type in the Bulk API instead of `index`. `create` fails with a version conflict if the id already exists, which turns duplicate detection into an explicit signal rather than a silent overwrite. Combined with a natural id, this gives you exactly-once semantics at the document level, at the cost of handling the per-item errors that the bulk response reports. The bulk response is per-item for a reason: some operations succeed and some fail, and you must inspect each result rather than trusting the top-level status.

Updates deserve a warning here. Elasticsearch documents are immutable; an update is implemented as a delete followed by an insert of the new version, with the old version marked deleted in the segment and cleaned up later by merges. So "updating" a high-churn document repeatedly is expensive: it generates garbage that merge has to reclaim. If your events are append-only, prefer indexing new documents with new ids and querying the latest with a sort or a terms aggregation, rather than mutating a single document in place. The document model rewards append-only thinking.

Finally, the `_id` is stored and indexed, and it participates in routing when you do not supply a routing value. That means a poorly chosen id, such as a low-cardinality value like a status string, will route many documents to the same shard and create a hot spot. High-entropy ids distribute evenly. The id is not a throwaway field; it is a routing key, a duplicate-detection key, and a write-path cost, all at once. Choose it with the same care you give your mappings.

## 中文

當你索引一份文件，你要麼自己提供 `_id`，要麼讓 Elasticsearch 產生一個。這一個選擇會一路影響寫入吞吐量、更新語意，甚至你思考重複資料的方式。自動產生的 id 是 URL 安全的、大約 20 個字元，來自一套以時間為基礎的 UUID 方案，因此是單調遞增的，在 Lucene 的 segment 結構裡能漂亮地聚在一起。自己提供 id 則意味著引擎必須檢查該 id 的文件是否已存在，這需要一次可能觸及磁碟的查詢。對於數百萬筆事件的批量匯入，讓引擎產生 id 明顯比提供連續或隨機的 id 更快。

取捨在於冪等性。如果生產者在網路逾時後重試一個 bulk 請求，自動產生的 id 會造成重複文件，因為重試沒辦法說「這跟之前是同一個事件」。提供自然 id，例如事件 UUID 或 `device_id` 加 `timestamp` 的組合，就讓重試變得安全：第二次寫入會覆蓋第一次，而不是複製它。這就是經典的至少一次投遞問題，而 `_id` 就是你解決它的地方。如果你的管線不能容忍重複，你就必須提供 id，並接受那一點寫入成本。

還有第三條許多團隊忽略的路：在 Bulk API 裡用 `create` 操作類型，而不是 `index`。如果 id 已存在，`create` 會以版本衝突失敗，把重複偵測變成一個明確的訊號，而不是默默覆蓋。搭配自然 id，這在文件層級給你正好一次的語意，代價是要處理 bulk 回應所回報的逐項錯誤。bulk 回應之所以是逐項的，是有原因的：有些操作成功、有些失敗，你必須檢查每一筆結果，而不是相信最上層的狀態。

更新在這裡值得一個警告。Elasticsearch 的文件是不可變的；一次更新實作上是刪除舊版本再插入新版本，舊版本在 segment 裡被標記為已刪除，之後由合併清理。所以反覆「更新」一份高變動的文件很貴：它產生垃圾，合併必須回收。如果你的事件是只追加的，寧可索引帶新 id 的新文件，並用排序或 terms 聚合查詢最新的一筆，而不是就地變更單一文件。文件模型獎勵只追加的思維。

最後，`_id` 會被儲存也會被索引，而且當你沒有提供 routing 值時，它會參與路由。這意味著一個選得不好的 id，例如像狀態字串這種低基數的值，會把許多文件路由到同一個分片，造成熱點。高熵的 id 則會均勻分布。id 不是一個可以隨便丟掉的欄位；它同時是路由鍵、重複偵測鍵，也是寫入路徑的成本。選擇它時，要給你跟 mapping 一樣的用心。

## Key Takeaway

The `_id` you choose decides write speed, retry safety, and shard routing, so treat it as a design decision rather than a detail.

## Related Concepts
- Bulk API and partial failures
- Routing and shard hotspots

## Diagram
```mermaid
flowchart TD
    A[Index a document] --> B{Supply an _id}
    B -->|No| C[Engine generates time based id]
    B -->|Yes| D[Engine looks up existing id]
    C --> E[Fast writes but retries duplicate]
    D --> F[Safe retries but slower writes]
    F --> G[Use create op type]
    G --> H[Conflict signals duplicates]
    E --> I[Inspect per item bulk response]
    H --> I
```
