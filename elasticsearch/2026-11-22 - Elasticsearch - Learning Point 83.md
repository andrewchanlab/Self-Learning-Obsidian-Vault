---
title: "2026-11-22 - Elasticsearch - Learning Point 83"
tags:
  - learning
  - elasticsearch
created: 2026-11-22
---

# The Multi-Search and Multi-Get APIs: Batching Reads Instead of Looping

## English

Most people interact with Elasticsearch one request at a time: send a query, wait, get results, send the next one. That works fine for a single user clicking a search box, but it collapses under fan-out workloads — a dashboard that needs ten different queries, a page that renders twenty product cards by ID, an autocomplete that fires on every keystroke. Each individual request carries fixed overhead: network round trip, request parsing, thread pool queueing, and a full cluster-level coordination cycle. If you loop over ten requests sequentially you pay that overhead ten times; if you fire them in parallel from the client you risk saturating the search thread pool and getting rejections. The `_msearch` (multi-search) and `_mget` (multi-get) APIs exist to amortise that overhead into a single round trip.

The `_msearch` API takes a newline-delimited body where each query is expressed as two lines: a header line (usually `{}` or a routing/index hint) followed by the query body itself. The `_bulk` API uses the same newline-delimited convention, so if you have ever sent a bulk request the shape will feel familiar. One important gotcha: the body must end with a trailing newline, and a malformed line in the middle of the batch can fail the whole request — so validate carefully. The response is an array of `responses`, each with its own `hits`, `took`, and `error` field, which means partial failures are visible per-query rather than as one opaque 500.

`_mget` is simpler: you send an array of `{_index, _id}` documents (or `{_id}` when the index is set in the URL) and get back an array of found documents and per-document errors. It is dramatically faster than looping GET requests because the coordinating node fans out to the relevant shards once, gathers results, and returns them together. For a page that needs twenty documents by ID, this is the difference between twenty round trips and one.

A concrete example: a product listing page renders 24 cards. Each card needs the product document plus two related queries (e.g., 'similar products' and 'reviews summary'). Naively that is 24 GET requests plus 48 search requests. With `_mget` you collapse the 24 GETs into one call, and with `_msearch` you can often collapse the 48 searches into a handful if the queries share a shape. The result is lower latency, fewer thread pool slots consumed, and a much cleaner picture in the slow logs when something goes wrong.

There are still limits. `_msearch` is not a substitute for a well-designed query — if you send 500 queries in one batch you will still hit the same shard fan-out cost, just compressed into one HTTP request. The search thread pool sees each sub-query independently, so a giant `_msearch` can still cause rejections under pressure. Use it to eliminate per-request overhead, not to hide a design problem. And remember that `_msearch` respects per-query `index` and `routing` headers, so you can mix indices in one call — useful when a dashboard aggregates across several data streams.

## 中文

大部分人與 Elasticsearch 互動時，都是一次一個請求：送出查詢、等待、取得結果、再送下一個。對單一使用者點一下搜尋框來說這沒問題，但遇到 fan-out 工作負載就會崩潰——例如一個儀表板要跑十個不同查詢、一個頁面要依 ID 渲染二十張產品卡、或是一個自動完成功能每敲一個鍵就觸發一次。每個獨立請求都帶著固定開銷：網路來回、請求解析、執行緒池排隊，以及一整套叢集層級的協調循環。若你循序迴圈十個請求，這筆開銷就要付十次；若從客戶端平行送出，又可能塞爆搜尋執行緒池而被拒絕。`_msearch`（multi-search）與 `_mget`（multi-get）API 的存在，就是把這些開銷攤平成單一次來回。

`_msearch` API 接受以換行分隔的內容，每個查詢由兩行組成：一行標頭（通常是 `{}`，或帶 routing／index 提示），接著是查詢本體。`_bulk` API 用的是同一套換行分隔慣例，所以如果你送過 bulk 請求，這個形狀會很熟悉。一個重要陷阱：內容必須以結尾換行符結束，而且中間若有一行格式錯誤，可能讓整個請求失敗——所以要小心驗證。回應是一個 `responses` 陣列，每個元素各自帶有 `hits`、`took` 與 `error` 欄位，這意味著部分失敗會逐查詢地呈現，而不是一個難以解讀的 500。

`_mget` 更簡單：你送出一個 `{_index, _id}` 文件陣列（若 index 已寫在 URL 中則只需 `{_id}`），回傳一個包含找到的文件與逐文件錯誤的陣列。它比迴圈 GET 請求快得多，因為協調節點只對相關分片 fan-out 一次、收集結果、一起回傳。對一個需要依 ID 取二十份文件的頁面來說，這是二十次來回與一次來回的差別。

具體例子：一個產品列表頁要渲染 24 張卡片。每張卡片需要產品文件，外加兩個相關查詢（例如「相似產品」與「評論摘要」）。天真做法是 24 個 GET 加 48 個搜尋請求。用 `_mget` 可以把 24 個 GET 壓成一次呼叫；用 `_msearch`，若這些查詢形狀相近，通常可以把 48 個搜尋壓成少數幾次。結果是更低的延遲、更少的執行緒池名額被佔用，而且出問題時慢日誌的畫面乾淨得多。

限制仍然存在。`_msearch` 不是設計良好查詢的替代品——若你一次送 500 個查詢，你仍會撞上同樣的分片 fan-out 成本，只是壓縮進一個 HTTP 請求裡。搜尋執行緒池會把每個子查詢獨立看待，所以一個巨大的 `_msearch` 在壓力下仍可能造成拒絕。用它來消除每次請求的開銷，而不是拿來掩蓋設計問題。另外記得 `_msearch` 尊重每個查詢的 `index` 與 `routing` 標頭，所以可以在一次呼叫中混合多個索引——當儀表板要跨多個 data stream 彙總時很有用。

## Key Takeaway

Use _msearch and _mget to collapse many small read requests into one round trip, but remember each sub-query still costs the same shard-level work — batching removes overhead, not work.

## Related Concepts
- The Bulk API Contract: Batching, Partial Failures, and Backpressure
- The Search Thread Pool: How Concurrency Limits Shape Your Query's Fate

## Diagram
```mermaid
flowchart TD
    A[Client needs many reads] --> B[Loop individual requests]
    A --> C[Batch with msearch or mget]
    B --> D[Repeated overhead and possible rejections]
    C --> E[Single round trip to coordinating node]
    E --> F[Fan out to relevant shards once]
    F --> G[Gather results into responses array]
    G --> H[Per query hits and errors visible]
```
