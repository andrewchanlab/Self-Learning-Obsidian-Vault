---
title: "2026-11-23 - Elasticsearch - Learning Point 86"
tags:
  - learning
  - elasticsearch
created: 2026-11-23
---

# The `_update` API and Update-by-Query: What Actually Happens Under the Hood

## English

A common intuition is that Elasticsearch can edit a document in place. It cannot. Because a segment file is immutable once written, an update is really a delete-mark plus a fresh index of the whole document. The `_update` API hides this by doing a read-modify-write cycle internally: it fetches `_source`, applies your partial document or script, and reindexes the result with an incremented version. That means every update pays the full cost of indexing the entire document, not just the fields you changed. If you update one field on a 10 KB document, you write 10 KB again.

The `_update` API also supports a `script` form, which lets you compute the new value server-side. This matters because it avoids a round trip: instead of fetching the document to your application, changing a counter, and sending it back, you send a Painless script like `ctx._source.views += 1`. Under concurrent writes, Elasticsearch retries the update a bounded number of times (`retry_on_conflict`) when the version check fails, so increments are usually safe — but the retry loop is not a transaction, and long scripts under heavy contention will eventually give up.

Update-by-query is a different animal entirely. It runs a search, then issues bulk updates against every matching document, and it is a long-running task you can monitor and cancel through the tasks API. It does not happen atomically. If the cluster is under pressure, some documents may fail and you get a response with counts of updated, created, deleted, and failed documents plus per-shard failures. Re-running it is usually harmless because it matches by query, but if your query depends on the field you are updating, re-running can double-apply the change.

The practical lesson is to treat updates as expensive events and design around them. For counters and view tallies, consider whether you need real-time accuracy or whether an aggregation over append-only events would do. For bulk corrections, prefer reindexing into a new index over update-by-query when the change touches most documents, because reindex writes sequentially and avoids the read-modify-write overhead per document.

Finally, remember that deleted documents are not gone immediately. They linger as tombstones until a segment merge rewrites the segment without them. This is why a workload of many small updates can inflate disk usage well beyond the logical document size until merges catch up — a detail that surprises people watching disk graphs after a big update job.

## 中文

很多人直覺以為 Elasticsearch 可以「就地」修改檔案，其實不行。因為段檔案（segment）一旦寫入就不可變，所謂更新其實是先把舊檔案標記為刪除，再把整份檔案重新索引一次。`_update` API 只是把這個「讀取—修改—寫回」的迴圈藏在內部：它先取出 `_source`，套用你給的部分檔案或指令碼，再用遞增的版本號重新索引結果。換句話說，每次更新都要付出索引整份檔案的成本，而不是隻索引你改動的那個欄位。如果你在 10 KB 的檔案上只改一個欄位，你仍然要再寫 10 KB。

`_update` API 亦支援 `script` 形式，讓你在伺服器端計算新值。這一點很重要，因為它可以省掉一次往返：與其把檔案抓回應用程式、改好計數器、再送回去，你可以直接送一段 Painless 指令碼，例如 `ctx._source.views += 1`。在並發寫入的情況下，當版本檢查失敗時，Elasticsearch 會重試有限次數（`retry_on_conflict`），所以遞增通常是安全的——但這個重試迴圈並不是交易，在高競爭下執行長時間指令碼最終仍會放棄。

Update-by-query 完全是另一回事。它先執行一次搜尋，再對每一份符合的檔案發出批次更新，而且它是一個長時間執行的任務，你可以透過 tasks API 監控和取消。它並不是原子操作。如果叢集承受壓力，部分檔案可能失敗，你會得到一份回應，包含已更新、已建立、已刪除、失敗的檔案數量，以及每個分片的失敗資訊。重跑它通常無害，因為它是按查詢比對；但如果你查詢所依賴的正是你正在更新的欄位，重跑就可能把改動重複套用一次。

實際的教訓是：把更新視為昂貴事件，並圍繞它設計。對於計數器和瀏覽次數，先問自己是否真的需要即時準確，還是對只追加的事件做聚合也可以。對於大批修正，若改動牽涉大部分檔案，寧可 reindex 到新索引，也不要 update-by-query，因為 reindex 是順序寫入，避開了每份檔案的讀取—修改—寫回開銷。

最後要記住：被刪除的檔案不會立即消失。它們會以墓碑（tombstone）形式殘留，直到段合併（merge）重寫該段並把它們排除為止。這就是為何大量小更新會令磁碟用量遠超邏輯檔案大小，直到合併追上為止——這個細節往往令人在大批更新任務後盯著磁碟圖表時大吃一驚。

## Key Takeaway

Elasticsearch never edits a document in place: `_update` is a read-modify-write that reindexes the whole document, and update-by-query is a non-atomic long-running job whose deleted originals linger on disk until merges reclaim them.

## Related Concepts
- Document Updates Are Really Deletes and Inserts: The Immutability Rule
- Segment Merges and Tombstones

## Diagram
```mermaid
flowchart TD
    A[Update request] --> B[Fetch source document]
    B --> C{Partial doc or script}
    C --> D[Apply change to source]
    D --> E[Delete mark old version]
    E --> F[Index full new document]
    F --> G{Version conflict}
    G -->|yes| B
    G -->|no| H[Acknowledge update]
```
