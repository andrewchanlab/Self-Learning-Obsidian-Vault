---
title: "2026-12-11 - Elasticsearch - Learning Point 141"
tags:
  - learning
  - elasticsearch
created: 2026-12-11
---

# The Shard Is a Searcher, Not a Table: Thinking in Searcher Lifecycles

## English

It is tempting to imagine a shard as a table that queries read from. In reality, a shard is a Lucene index plus a sequence of searchers. Each refresh opens a new searcher over the current set of segments; the old searcher stays alive until its in-flight queries finish, then it is closed. This is why a query that started before a refresh can still see the old data even after new documents have been indexed. Elasticsearch does not mutate data under a running query — it swaps in a new view. That design is what makes concurrent search safe without locking, but it also means a long-running query holds an old searcher (and its segment files) open, delaying file cleanup.

Searchers are reference-counted. Every query that touches a shard increments a reference on the searcher it uses; when the query completes, the reference is released. Only when the count drops to zero can the searcher be closed and its files potentially deleted during a merge. This is exactly why a slow query, a scroll, or an open point-in-time (PIT) can keep old segment files alive on disk. If you open a PIT and forget to close it, you are pinning segments. The cluster will happily keep those files around because a live reader still references them. Watching disk usage grow while `_cat/segments` shows old segments is often a sign of long-lived readers.

The point-in-time API makes this lifecycle explicit. When you open a PIT, Elasticsearch freezes a view of the shards at that moment. Subsequent refreshes do not affect the PIT; it keeps referencing the searchers it captured. That is what allows consistent deep pagination with `search_after`: every page reads the same frozen view, so results do not shift as new documents arrive. Closing the PIT releases those references and lets the segments be reclaimed. The same principle explains scroll contexts: a scroll is essentially a long-lived snapshot of searchers, and an abandoned scroll is a resource leak.

Understanding searchers also clarifies why refresh interval matters for more than visibility. A short refresh interval creates many small segments and many searcher swaps; each swap has a cost, and each old searcher lingers until its queries drain. Under heavy query load with a very short refresh interval, you can accumulate searchers faster than they retire. The practical lesson: refresh is not free, and the cost is not just the segment write — it is the searcher churn that follows. Tuning refresh upward during heavy indexing is not only about write throughput; it is about keeping the searcher lifecycle calm.

## 中文

我們很容易把分片想像成一張讓查詢讀取的資料表。實際上，一個分片是一個 Lucene 索引，外加一連串的 searcher（搜尋器）。每次 refresh 都會在當前的 segment 集合上開啟一個新的 searcher；舊的 searcher 會一直存活到它正在處理的查詢結束，然後才被關閉。這就是為何一個在 refresh 之前開始的查詢，即使新文件已經索引進去，仍然看得到舊資料。Elasticsearch 不會在執行中的查詢底下改動資料——它會換上一個新的視圖。這個設計讓並行搜尋不需鎖就能安全，但也意味著一個長時間執行的查詢會釘住舊的 searcher（連同它的 segment 檔案），延後檔案清理。

Searcher 採用引用計數（reference counting）。每個碰到分片的查詢都會對它使用的 searcher 增加一個引用；查詢完成時釋放。只有當計數歸零，searcher 才能被關閉，它的檔案也才可能在合併時被刪除。這正是為何一個慢查詢、一個 scroll、或一個開啟中的 point-in-time（PIT）能讓舊 segment 檔案一直留在磁碟上。如果你開了 PIT 卻忘了關，你就是在釘住 segment。叢集會很樂意保留那些檔案，因為還有活的讀取者引用它們。當磁碟用量持續成長、而 `_cat/segments` 顯示舊 segment 還在時，通常就是有長壽讀取者的徵兆。

Point-in-time API 把這個生命週期顯式化。當你開啟 PIT，Elasticsearch 會凍結那一刻的分片視圖。之後的 refresh 不會影響 PIT；它持續引用它捕捉到的那些 searcher。這正是讓 `search_after` 能做出一致性深度分頁的原因：每一頁都讀取同一個凍結視圖，所以結果不會因為新文件進來而位移。關閉 PIT 會釋放這些引用，讓 segment 可以被回收。同樣的原理也解釋了 scroll context：scroll 本質上就是一組長壽的 searcher 快照，而被遺棄的 scroll 就是一種資源洩漏。

理解 searcher 也能釐清為何 refresh 間隔的意義遠不止於可見性。短的 refresh 間隔會產生許多小 segment 與許多 searcher 替換；每次替換都有成本，每個舊 searcher 都會逗留到它的查詢排空為止。在查詢負載很重、refresh 間隔又極短的情況下，searcher 累積的速度可能快過它們退休的速度。實務上的教訓是：refresh 不是免費的，而成本不只是 segment 寫入——還包括隨之而來的 searcher 替換潮。在大量索引期間把 refresh 調長，不只是為了寫入吞吐量，也是為了讓 searcher 的生命週期保持平靜。

## Key Takeaway

A shard is a chain of immutable searchers, so long-running queries, scrolls, and PITs pin old segments and delay disk reclamation.

## Related Concepts
- Point-in-Time API
- Segment Lifecycle and Merging

## Diagram
```mermaid
flowchart TD
    A[Index Refresh] --> B[New Searcher Opened]
    B --> C[Query Arrives]
    C --> D[Reference Count Incremented]
    D --> E[Query Reads Old View]
    E --> F[Reference Count Released]
    F --> G{Count Zero}
    G --> H[Searcher Closed Files Reclaimed]
```
