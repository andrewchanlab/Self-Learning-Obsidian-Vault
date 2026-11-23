---
title: "2026-11-19 - Elasticsearch - Learning Point 75"
tags:
  - learning
  - elasticsearch
created: 2026-11-19
---

# Index Shrinking and Splitting: Reshaping Shards Without Reindexing

## English

Shard count is one of the most consequential decisions you make when creating an index, and it is also one of the easiest to get wrong. Too many shards means per-shard overhead — each shard is a Lucene index with its own file handles, memory structures, and segment bookkeeping — and a query that fans out to hundreds of tiny shards pays coordination cost that dwarfs the actual work. Too few shards means each one grows beyond the comfortable range and loses the parallelism that made Elasticsearch fast in the first place. The usual advice is to start with a small number of shards and grow, but growth traditionally meant reindexing into a new index with a different shard count, which is expensive and requires downtime or careful alias swapping.

Elasticsearch offers two APIs that reshape an existing index's shard layout without reindexing the documents: split and shrink. The split API takes an index and produces a new index with more primary shards, each containing a subset of the original shards' data. The shrink API goes the other way: it produces a new index with fewer primary shards, each holding the merged contents of several original shards. Both work at the Lucene level by hard-linking or copying segment files and then rewriting metadata, which is dramatically faster than re-reading and re-indexing every document. The catch is that both operations require the source index to be read-only for the duration: you must set index.blocks.write to true, run the operation, and then swap an alias to point at the new index.

The rules around split are the ones people trip over. The number of primary shards in the target must be a multiple of the source's primary shard count, and the routing factor is the multiplier. You cannot split a 5-shard index into 7 shards; you can split it into 10, 15, 20, and so on. The reason is that splitting works by taking each original shard and dividing its hash space into N pieces, so the target count has to be an integer multiple. Shrink has a similar constraint in reverse: the target primary shard count must be a factor of the source count. A 12-shard index can shrink to 6, 4, 3, 2, or 1, but not to 5. Shrinking adds one more precondition on top of the read-only requirement: all primary shards for the index must reside on the same node, which in practice means you often use the index.routing.allocation.require._name setting to pin the index to a single node first. Splitting has no such co-location rule; instead it requires a green cluster health, a target index name that does not already exist, and enough free disk on the node handling the split for a second copy of the existing index.

A realistic workflow looks like this. You have an index `logs-2024` with 24 shards that turned out to be oversized for its data volume. You want 6 shards. First you set the index to read-only: PUT /logs-2024/_settings { "index.blocks.write": true }. Then you pin it to one node so all shards co-locate. Then you call POST /logs-2024/_shrink/logs-2024-shrunk with a body specifying the target settings, including "index.number_of_shards": 6. Elasticsearch creates the new index and hard-links the segment files into the new layout. Finally you swap an alias from the old index to the new one, verify, and delete the old index. The whole thing can take minutes instead of hours, and the documents are never re-analyzed.

Why does this matter beyond convenience? Because shard count is not a one-time decision — it is a decision you revisit as data volumes change, and the ability to reshape cheaply changes how you plan. A common pattern is to start with a modest shard count, monitor shard size, and shrink or split as the data tells you what it needs. It also matters for time-based indices: a daily index that starts small might need to be split as it grows, or a weekly index that accumulated too much might need to be shrunk. The APIs let you treat shard count as a tunable parameter rather than a permanent commitment, which is a meaningful shift in how you think about index design.

## 中文

分片數量是你在建立索引時所做最具影響力的決定之一，也是最容易做錯的之一。分片太多意味著每個分片的額外開銷——每個分片都是一個 Lucene 索引，有自己的檔案句柄、記憶體結構與段書籤——而一個扇出到數百個小分片的查詢，所付出的協調成本會遠超過實際工作。分片太少則每個分片成長到舒適範圍之外，失去讓 Elasticsearch 一開始就快的平行性。通常的建議是從少量分片開始再成長，但成長傳統上意味著要重建索引到分片數不同的新索引，這既昂貴又需要停機或小心地切換別名。

Elasticsearch 提供兩個 API，可以在不重建索引文件的情況下重塑現有索引的分片佈局：split 與 shrink。split API 接收一個索引，產生一個主分片更多的新索引，每個新分片包含原始分片資料的子集。shrink API 則相反：產生主分片更少的新索引，每個新分片持有數個原始分片合併後的內容。兩者都在 Lucene 層級運作，透過硬連結或複製段檔案再重寫中介資料，這比重新讀取並重建索引每個文件快得多。代價是兩個操作都要求來源索引在期間為唯讀：你必須把 index.blocks.write 設為 true，執行操作，然後切換別名指向新索引。

split 的規則是人們最容易踩到的。目標的主分片數必須是來源主分片數的倍數，而路由因子就是那個乘數。你不能把 5 分片的索引 split 成 7 分片；你可以 split 成 10、15、20 等等。原因是 split 的運作方式是取每個原始分片，把它的雜湊空間切成 N 份，所以目標數量必須是整數倍。shrink 則有反向的類似限制：目標主分片數必須是來源數的因數。一個 12 分片的索引可以 shrink 成 6、4、3、2 或 1，但不能是 5。shrink 除了唯讀要求之外還多一項前提：該索引的所有主分片必須位於同一節點，實務上這通常意味著你先用 index.routing.allocation.require._name 設定把索引釘在單一節點上。split 則沒有這個同址規則；它要求叢集健康狀態為綠色、目標索引名稱尚不存在，以及執行 split 的節點有足夠空閒磁碟容納該索引的第二份複本。

一個實際的工作流程長這樣。你有一個索引 `logs-2024` 有 24 個分片，結果對它的資料量來說太大了。你想要 6 個分片。首先把索引設為唯讀：PUT /logs-2024/_settings { "index.blocks.write": true }。然後釘到一個節點讓所有分片同址。接著呼叫 POST /logs-2024/_shrink/logs-2024-shrunk，body 指定目標設定，包括 "index.number_of_shards": 6。Elasticsearch 建立新索引，並把段檔案硬連結到新佈局。最後把別名從舊索引切換到新索引，驗證，再刪除舊索引。整個過程可能只需幾分鐘而非數小時，而且文件從不被重新分析。

為什麼這除了方便之外還重要？因為分片數不是一次性決定——它是隨著資料量變化而重新檢視的決定，而能便宜地重塑改變了你規劃的方式。常見的模式是從適度的分片數開始，監控分片大小，再依資料所告訴你的需求 shrink 或 split。這對時間型索引也重要：一個從小型開始的每日索引可能隨成長需要 split，或一個累積過多的每週索引可能需要 shrink。這些 API 讓你把分片數視為可調參數而非永久承諾，這是思考索引設計方式上的有意義轉變。

## Key Takeaway

Split and shrink reshape an index's shard count at the Lucene segment level, letting you treat shard count as a tunable parameter rather than a permanent commitment — at the cost of a brief read-only window and strict divisibility rules.

## Related Concepts
- Index Sorting and Shard Sizing: The Physical Layout You Choose Up Front
- Index Aliases and Zero-Downtime Reindexing

## Diagram
```mermaid
flowchart TD
    A[Source Index Read Only] --> B{Reshape Choice}
    B --> C[Split API]
    B --> D[Shrink API]
    C --> E[More Primary Shards]
    D --> F[Fewer Primary Shards]
    E --> G[New Index Built From Segments]
    F --> G
    G --> H[Alias Swap To New Index]
```
