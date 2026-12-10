---
title: "2026-12-08 - Elasticsearch - Learning Point 132"
tags:
  - learning
  - elasticsearch
created: 2026-12-08
---

# Why `from` and `size` Break Down After Page 100

## English

The simplest way to paginate search results is `from` and `size`: skip the first N hits and return the next M. This works fine for the first few pages, but it degrades sharply as `from` grows. The reason is that every shard must still find, score, and sort its top `from + size` hits before the coordinating node can merge them. If you ask for `from=10000, size=20`, each shard has to produce its best 10020 documents, ship them to the coordinator, and the coordinator then discards the first 10000 after merging. The work done to find those discarded hits is not free, and with many shards it multiplies.

Elasticsearch guards against this with `index.max_result_window`, which defaults to 10000. Any request where `from + size` exceeds that limit is rejected. The limit exists because the cost of deep pagination is roughly linear in `from` per shard, and with, say, 20 shards, a `from=10000` request is asking the cluster to sort 200,000 candidate documents to return 20. Memory and CPU usage spike, and the request may time out or trigger circuit breakers.

For deep pagination, `search_after` is the recommended alternative. You sort results by a stable, unique key (often a timestamp plus a tiebreaker field), and each request passes the sort values of the last hit from the previous page. The next request then asks for documents strictly after that point, so every shard can seek directly and return only `size` documents. Cost per page stays roughly constant regardless of depth. The trade-off: you cannot jump to an arbitrary page number, only walk forward sequentially.

A related tool is the point-in-time (PIT) API. Because the index keeps changing between requests, `search_after` alone can miss or duplicate documents if new data arrives mid-walk. A PIT freezes a consistent view of the index at a moment in time, and `search_after` runs against that frozen view. The PIT is held open for a configured keep-alive, then released automatically. This combination is the correct pattern for exporting large result sets, processing all matching documents, or building infinite-scroll UIs.

A common real-world case is an export button that pulls "all matching documents" into a CSV. Reaching for `from`/`size` in a loop is the wrong instinct: it will hit the window limit, get slower with each page, and may return inconsistent results if the index changes during the export. The right pattern is a PIT plus `search_after` plus a `_shard_doc` tiebreaker sort. The mental model is that pagination by offset is a scan-and-discard operation, while pagination by cursor is a seek operation, and only the second stays flat as you go deeper.

## 中文

分頁搜尋結果最簡單的方式是 `from` 與 `size`：跳過前 N 筆、回傳接下來 M 筆。前幾頁沒問題，但 `from` 一變大就急劇退化。原因是每個分片仍然必須先找出、評分並排序它自己的前 `from + size` 筆，協調節點才能合併。若你要求 `from=10000, size=20`，每個分片都要產出它最好的 10020 份檔案，送到協調節點，協調節點合併後再丟掉前 10000 筆。為了找出那些最終被丟棄的結果所花的工作不是免費的，分片一多就成倍放大。

Elasticsearch 用 `index.max_result_window` 擋住這件事，預設是 10000。任何 `from + size` 超過此上限的請求都會被拒絕。這個限制存在，是因為深分頁的成本大約與每分片的 `from` 成正比；假設有 20 個分片，一個 `from=10000` 的請求等於要叢集排序 200,000 份候選檔案，只為了回傳 20 筆。記憶體與 CPU 會飆升，請求可能逾時或觸發斷路器（circuit breaker）。

深分頁建議改用 `search_after`。你用一個穩定且唯一的鍵排序（通常是時間戳加一個打破平手的欄位），每次請求帶入上一頁最後一筆的排序值。下一個請求就只要求嚴格排在該點之後的檔案，於是每個分片可以直接定位、只回傳 `size` 筆。無論多深，每頁成本大致固定。代價是：你不能跳到任意頁碼，只能循序往前。

相關工具是 point-in-time（PIT）API。由於兩次請求之間索引一直在變，單靠 `search_after` 若中途有新資料進來，可能漏掉或重複檔案。PIT 在某一刻凍結索引的一致檢視，`search_after` 就對這個凍結檢視執行。PIT 會依設定的 keep-alive 保持開啟，之後自動釋放。這個組合是匯出大量結果、處理所有匹配檔案、或建立無限捲動介面的正確模式。

一個常見的真實案例是「匯出全部符合檔案到 CSV」的按鈕。用迴圈反覆呼叫 `from`/`size` 是錯的直覺：會撞到視窗上限、每頁越來越慢，而且若匯出期間索引變動，結果可能不一致。正確模式是 PIT 加 `search_after`，再加 `_shard_doc` 作為打破平手的排序。心智模型是：以 offset 分頁是「掃描再丟棄」的操作，以遊標分頁是「定位」的操作，只有後者在往深處走時成本維持平坦。

## Key Takeaway

Offset pagination is scan-and-discard and breaks past the result window; cursor pagination with PIT and `search_after` is seek-and-return and stays flat at any depth.

## Related Concepts
- Scroll, search_after, and PIT
- Deep Pagination and Relevance Tuning

## Diagram
```mermaid
flowchart TD
    A[Client sends from and size] --> B[Coordinator forwards to every shard]
    B --> C[Each shard finds top from plus size hits]
    C --> D[Each shard scores and sorts candidates]
    D --> E[Shards ship hits to coordinator]
    E --> F[Coordinator merges and discards first from]
    F --> G[Cost grows linearly with from]
    G --> H[Max result window rejects deep pages]
```
