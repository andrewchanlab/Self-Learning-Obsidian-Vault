---
title: "2026-12-09 - Elasticsearch - Learning Point 136"
tags:
  - learning
  - elasticsearch
created: 2026-12-09
---

# The Index Has a Memory: Why Deleted Documents Still Cost You

## English

When you delete a document or update one (which is really a delete plus an insert), the document is not immediately removed from disk. Instead, Elasticsearch marks it as deleted in a special bitset associated with the segment, and the segment continues to exist with a 'live/deleted' ratio. Searches skip deleted documents, but the segment still occupies disk and still has to be read, merged, and managed. This is why a cluster that has been heavily updated can have far more disk usage than the number of live documents suggests.

The mechanism that cleans this up is the merge process. When segments are merged, deleted documents are dropped: only live documents are written into the new segment. So deletes are eventually reclaimed, but not immediately, and not for free. Merging is I/O-intensive, and Elasticsearch throttles it to avoid saturating disk. On a write-heavy index with frequent updates, merge pressure can become the dominant cost, and the 'deleted documents' metric in `_cat/indices` or `_nodes/stats` becomes a leading indicator of trouble.

This has several practical consequences. First, if you delete a large fraction of an index, the disk space is not reclaimed until a merge happens; you can force it with `_forcemerge`, but that is expensive and should be done during low-traffic windows, and only on indices that are no longer being written to. Forcing a merge on an active index causes a huge amount of I/O and can stall indexing for a long time. Second, if you update documents frequently (for example, a status field that changes often), you accumulate deleted documents fast, and the index can bloat. The fix is often to model the data differently — use a separate index for the changing part, or accept that the index is append-only and derive state at query time.

Third, deleted documents still count toward the segment's memory footprint during search, because the bitset and the segment structures are loaded. A segment with 90% deleted documents still costs roughly the same to search as one with 0% deleted, until it is merged away. This is why 'delete and reindex' is a common maintenance pattern: it produces clean segments with no deleted documents, at the cost of a full rebuild.

Finally, the `_cat/indices` API exposes `docs.deleted` per index, and `_nodes/stats` exposes merge activity. Watching these two numbers together tells you whether your index is quietly accumulating garbage. A steadily rising `docs.deleted` with low merge activity is a signal that merges are being throttled or that the index is receiving more updates than the merge policy can keep up with. The right response is usually to reduce update frequency, not to force a merge.

## 中文

當你刪除一份文件或更新一份文件（更新其實是刪除加插入），該文件不會立即從磁碟移除。相反，Elasticsearch 會在與該段關聯的一個特殊位元集中把它標記為已刪除，而該段繼續存在，帶著一個「存活／已刪除」比例。搜尋會跳過已刪除文件，但該段仍佔用磁碟、仍要被讀取、合併與管理。這就是為何一個被大量更新的叢集，磁碟用量可能遠高於存活文件數量所暗示的。

清理這個問題的機制是合併流程。當段被合併時，已刪除文件會被丟棄：只有存活文件會被寫入新段。所以刪除最終會被回收，但不是立即，也不是免費。合併是 I/O 密集的，Elasticsearch 會節流它以免飽和磁碟。在寫入密集、頻繁更新的索引上，合併壓力可以成為主要成本，而 `_cat/indices` 或 `_nodes/stats` 中的「已刪除文件」指標就成為問題的領先指標。

這有幾個實務後果。第一，若你刪除索引的一大部分，磁碟空間不會被回收，直到合併發生；你可以用 `_forcemerge` 強制它，但那很昂貴，應在低流量時段做，且只對不再寫入的索引做。對活躍索引強制合併會造成大量 I/O，並可能長時間卡住索引。第二，若你頻繁更新文件（例如一個經常變化的狀態欄位），你會快速累積已刪除文件，索引可能膨脹。解法往往是換一種資料建模——把變化的部分放到獨立索引，或接受該索引是只追加的，在查詢時推導狀態。

第三，已刪除文件在搜尋時仍計入該段的記憶體足跡，因為位元集與段結構會被載入。一個 90% 已刪除的段，在合併掉之前，搜尋成本大致與 0% 已刪除的段相同。這就是為何「刪除並重建索引」是常見的維護模式：它產生沒有已刪除文件的乾淨段，代價是完整重建。

最後，`_cat/indices` API 會顯示每個索引的 `docs.deleted`，而 `_nodes/stats` 會顯示合併活動。一起觀察這兩個數字，就能看出你的索引是否在悄悄累積垃圾。`docs.deleted` 穩步上升而合併活動偏低，是合併被節流、或索引收到的更新超出合併策略能跟上的訊號。正確的回應通常是降低更新頻率，而不是強制合併。

## Key Takeaway

Deletes and updates leave tombstones in segments until a merge reclaims them — watch docs.deleted and merge activity, and prefer reindexing over force-merging active indices.

## Related Concepts
- segment merging
- forcemerge

## Diagram
```mermaid
flowchart TD
    A[Delete or Update Doc] --> B[Mark Deleted in Bitset]
    B --> C[Segment Keeps Disk and Live Deleted Ratio]
    C --> D[Searches Skip Deleted Docs]
    C --> E[Merge Process Runs]
    E --> F[Deleted Docs Dropped]
    F --> G[Only Live Docs Rewritten]
    G --> H[Disk Space Reclaimed]
    E --> I[Merge I O Throttled]
```
