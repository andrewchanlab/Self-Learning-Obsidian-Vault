---
title: "2026-11-21 - Elasticsearch - Learning Point 80"
tags:
  - learning
  - elasticsearch
created: 2026-11-21
---

# The Document Lifecycle: From JSON to Disk and Back Again

## English

When you send a document to Elasticsearch, it does not land directly on disk. The coordinating node first routes the request to the correct primary shard using a hash of the document's `_id` (unless you supply a custom routing value). The primary shard validates the document against the mapping and then writes it into an in-memory buffer while simultaneously appending the raw operation to a transaction log called the translog. The translog is the safety net: if the node crashes before the in-memory buffer is flushed, the translog replays the operations on restart. This is why Elasticsearch can acknowledge a write quickly without waiting for a full disk flush.

The in-memory buffer is not searchable. To make documents visible to search, Elasticsearch performs a refresh, which builds a new Lucene segment from the buffered documents and opens it for reading. By default this happens every second, which is why Elasticsearch is described as near-real-time rather than real-time. A refresh is relatively cheap because it writes to the filesystem cache rather than forcing a physical disk sync, but refreshing too often creates many small segments, and every segment carries overhead.

Segments are immutable. Once written, a segment is never modified, only replaced. Deleted documents are not removed immediately; instead a tombstone is recorded in a `.del` file and the document is skipped at query time. Updates work the same way: the old version is marked deleted and a new version is written into a fresh segment. Over time, many small segments accumulate, and a background merge process combines them into larger ones, physically discarding deleted documents. Merging is I/O-heavy, which is why indexing bursts are often followed by a merge storm.

Durability comes in two layers. The translog can be configured to `fsync` on every request, every N seconds, or not at all, trading safety for throughput. Separately, a flush operation commits the Lucene segments to disk and truncates the translog. In practice, a flush happens automatically when the translog grows past a threshold, or on a scheduled interval. Understanding this two-layer model explains a common confusion: a document can be searchable (refreshed) but not yet durable (not flushed), and vice versa.

Putting it together, a single indexed document passes through roughly this chain: coordinate, route, validate, buffer, translog, refresh into a segment, become searchable, merge, flush, and eventually be deleted by a merge or an explicit delete. Each stage has its own cost and its own failure mode. When tuning for write-heavy workloads, you are really deciding which of these stages to slow down or batch together.

## 中文

當你送一份檔案去 Elasticsearch，它唔會直接落盤。協調節點會先用檔案 `_id` 嘅雜湊值（除非你自訂 routing 值）將請求路由去正確嘅主分片。主分片會按 mapping 驗證檔案，然後寫入記憶體緩衝區，同時將原始操作追加去一個叫 translog 嘅交易日誌。Translog 就係安全網：如果節點喺記憶體緩衝區落盤之前死咗，重啟時 translog 會重播啲操作。呢個就係點解 Elasticsearch 可以快速確認寫入，而唔使等完整嘅磁碟 flush。

記憶體緩衝區係唔可以被搜尋嘅。要令檔案對搜尋可見，Elasticsearch 會做一次 refresh，由緩衝區嘅檔案建立一個新嘅 Lucene segment 並開放讀取。預設每秒發生一次，所以 Elasticsearch 被形容為準實時而唔係實時。Refresh 相對便宜，因為佢寫入檔案系統快取而唔係強製做實體磁碟同步，但 refresh 得太密會產生好多細 segment，而每個 segment 都有開銷。

Segment 係不可變嘅。一旦寫入，segment 永遠唔會被修改，只會被取代。刪除嘅檔案唔會即時移除；而係喺 `.del` 檔案記錄一個墓碑標記，查詢時跳過嗰份檔案。更新都係同一道理：舊版本標記為已刪除，新版本寫入一個新 segment。隨時間推移，好多細 segment 會累積，背景嘅 merge 程式會將佢哋合併成更大嘅，實體丟棄已刪除嘅檔案。Merge 係 I/O 密集嘅，所以索引高峰之後通常跟住一場 merge 風暴。

永續性有兩層。Translog 可以設定為每個請求都 `fsync`、每 N 秒一次、或者完全唔做，用安全換吞吐量。另外，flush 操作會將 Lucene segment 提交落盤並截斷 translog。實際上，當 translog 增長超過閾值或者按排程間隔，flush 會自動發生。明白呢個兩層模型就解釋咗一個常見嘅困惑：一份檔案可以係可搜尋（已 refresh）但未持久（未 flush），反之亦然。

綜合嚟講，一份索引咗嘅檔案大約經過呢條鏈：協調、路由、驗證、緩衝、translog、refresh 成 segment、變為可搜尋、merge、flush，最終被 merge 或明確刪除。每個階段都有自己嘅成本同失敗模式。當你為寫入密集嘅工作負載調優時，你其實係喺決定要減慢或者合併邊啲階段。

## Key Takeaway

A document becomes searchable at refresh and durable at flush, and the translog bridges the gap between them.

## Related Concepts
- Translog and durability
- Segment merging

## Diagram
```mermaid
flowchart TD
    A[Client sends JSON] --> B[Coordinating node routes by hash]
    B --> C[Primary shard validates mapping]
    C --> D[In memory buffer]
    C --> E[Translog append]
    D --> F[Refresh builds segment]
    F --> G[Segment searchable]
    G --> H[Merge combines segments]
    E --> I[Replay on restart]
```
