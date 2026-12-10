---
title: "2026-12-06 - Elasticsearch - Learning Point 127"
tags:
  - learning
  - elasticsearch
created: 2026-12-06
---

# Indexing Is Not Committing: Refresh, Flush, and the Three Places Your Data Can Be

## English

When you send a document to Elasticsearch and get back a 201, the document is durable but not yet searchable. Those are two different promises, and conflating them is the source of a whole class of confusing bugs. At any moment, a document can be in one of three places: in the in-memory buffer of the shard, in the translog on disk, or in a Lucene segment on disk. Understanding which is which tells you why a freshly indexed document does not appear in a search, why a crash does not lose it, and why your disk fills up in bursts rather than smoothly.

The write path is roughly this. The coordinating node routes the document to the primary shard. The primary validates it, indexes it into an in-memory buffer (which is not searchable), and appends the operation to the translog, a write-ahead log on disk. It then forwards the operation to each replica, which does the same. Once the replicas acknowledge, the primary returns success to the client. At this point the document is durable: if the node crashes, the translog is replayed on restart and the document is recovered. But it is not searchable, because the in-memory buffer has not been turned into a segment.

A refresh is what makes the buffer searchable. By default Elasticsearch refreshes every shard once per second, which means the buffer is written out as a new Lucene segment, the segment is opened for search, and the buffer is cleared. This is why Elasticsearch is called near-real-time rather than real-time: there is a window, up to about a second, where a document is durable but invisible to search. If you need a write to be immediately searchable, you can pass `refresh=true` or `refresh=wait_for` on the indexing request, but doing this on every write is expensive because each refresh creates a small segment that must later be merged.

A flush is a different operation. It does not make anything more searchable than a refresh already did; instead it commits the Lucene index to disk (fsyncs the segments) and trims the translog, discarding the parts that are now safely represented in segments. Flushes happen automatically based on translog size and age, and you rarely need to trigger them manually. Confusing refresh with flush is common: refresh is about visibility, flush is about durability and translog cleanup.

Segments accumulate. Each refresh creates one, and Lucene's merge policy periodically combines small segments into larger ones in the background, physically deleting documents that were marked deleted (which is what an update or delete actually does, since segments are immutable). This merging is why indexing throughput is not constant: a burst of small segments triggers merges, which consume disk I/O and CPU. If you index a large batch and then wonder why the cluster gets slow minutes later, the answer is usually merges catching up, not the indexing itself.

## 中文

當你把一份檔案送進 Elasticsearch 並收到 201，那份檔案是持久化的，但還不能被搜尋。這是兩個不同的承諾，把它們混為一談就會產生一整類令人困惑的 bug。在任何一刻，一份檔案可能位在三個地方之一：分片的記憶體內緩衝區、磁碟上的 translog，或磁碟上的 Lucene 段（segment）。搞清楚哪個是哪個，你就能明白為什麼剛索引的檔案搜尋不到、為什麼當機不會遺失它，以及為什麼你的磁碟是陣發性地被填滿，而不是平順地增長。

寫入路徑大致如此。協調節點把檔案路由到主分片。主分片驗證它、把它索引進記憶體內緩衝區（此時尚不可搜尋），並把操作附加到 translog，那是一份磁碟上的預寫日誌（write-ahead log）。接著它把操作轉發給每個副本，副本也做同樣的事。等副本都確認後，主分片才向客戶端回報成功。此時檔案已持久化：若節點當機，重啟時會重播 translog，檔案得以還原。但它仍不可搜尋，因為記憶體內緩衝區還沒被變成段。

Refresh 才是讓緩衝區可被搜尋的動作。Elasticsearch 預設每秒對每個分片 refresh 一次，意思是緩衝區被寫成一個新的 Lucene 段、該段被開啟供搜尋、緩衝區被清空。這就是為什麼 Elasticsearch 被稱為準即時（near-real-time）而非即時：存在一個視窗，最長約一秒，檔案已持久化但對搜尋不可見。如果你需要某次寫入立即可搜尋，可以在索引請求上帶 `refresh=true` 或 `refresh=wait_for`，但對每次寫入都這麼做很昂貴，因為每次 refresh 都會產生一個之後必須合併的小段。

Flush 是另一回事。它不會讓任何東西比 refresh 已經做到的更可搜尋；它做的是把 Lucene 索引提交到磁碟（對段做 fsync）並修剪 translog，丟棄那些現在已安全地被段所代表的部分。Flush 會依 translog 的大小與年齡自動發生，你很少需要手動觸發。把 refresh 與 flush 搞混很常見：refresh 關乎可見性，flush 關乎永續性與 translog 清理。

段會累積。每次 refresh 產生一個，而 Lucene 的合併策略會定期在背景把小段併成大段，並實際刪除被標記為刪除的檔案（更新與刪除實際上就是這樣做的，因為段是不可變的）。這個合併過程就是為什麼索引吞吐量不是恆定的：一陣小段會觸發合併，吃掉磁碟 I/O 與 CPU。如果你索引了一大批資料，然後幾分鐘後納悶叢集為何變慢，答案通常是合併在追進度，而不是索引本身。

## Key Takeaway

A 201 means durable, not searchable; refresh controls visibility, flush controls durability and translog cleanup, and segment merges are the hidden background cost of both.

## Related Concepts
- Refresh and Translog
- Segment Merging

## Diagram
```mermaid
flowchart TD
    A[Client Sends Document] --> B[Primary Shard Routes]
    B --> C[In Memory Buffer]
    B --> D[Translog On Disk]
    C --> E[Refresh Creates Segment]
    D --> F[Replay On Crash]
    E --> G[Searchable Segment]
    F --> G
    B --> H[Replica Shards Ack]
    H --> A
```
