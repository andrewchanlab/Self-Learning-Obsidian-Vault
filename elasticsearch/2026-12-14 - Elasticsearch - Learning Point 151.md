---
title: "2026-12-14 - Elasticsearch - Learning Point 151"
tags:
  - learning
  - elasticsearch
created: 2026-12-14
---

# The `_field_usage_stats` API and Field-Level Visibility: Knowing Which Fields Earn Their Keep

## English

Every field you add to a mapping costs something: index space, doc values memory, norms, indexing CPU, and — most subtly — the risk of mapping explosion when dynamic mapping is left on. But once a field is in production, how do you know whether anyone is actually querying it? Elasticsearch provides an API called `_field_usage_stats` (a technical preview through the 8.x line, generally available in current releases) that reports, per index and per field, how often that field has been used since tracking began — the response carries a `tracking_started_at_millis` timestamp for when the tracking window opened. It is a rough instrument — the counters reset on restart and are per-node — but it is the closest thing to a usage audit that the cluster can give you.

The response breaks usage down by the data structure that was touched: an `any` counter, plus counters for `inverted_index` (with sub-counts for terms, postings, proximity, positions, term frequencies, offsets and payloads), `stored_fields`, `doc_values`, `points`, `norms`, `term_vectors` and `knn_vectors`; a separate `search` bucket covers usage in search requests. If you run `GET /my-index/_field_usage_stats` and see that `legacy_status_code` has an `any` count of zero after six months, that is strong evidence that the field is dead weight — it is being indexed on every write, stored in doc values, and never read. That is exactly the kind of signal that justifies a reindex to remove it. Conversely, if a field you assumed was cold is being hit constantly in aggregations, you may want to reconsider its mapping (for example, whether it should be a `keyword` with doc values rather than something heavier).

The API is not a substitute for application-side instrumentation. It cannot tell you which user or which service made the query, and it cannot tell you why a field was queried — only that it was. It also cannot see queries that were rewritten or fields accessed only through runtime fields, and it will not capture usage from before the tracking window opened. So the right way to use it is as a coarse, cluster-side sanity check that complements whatever metrics your application already emits. If your app logs every search request, you have better data than this API; if you have no idea what your cluster is doing, this API is a good starting point.

There is a deeper lesson here about schema governance. Fields in Elasticsearch are not free, and the cost is not just disk — it is also the cognitive cost of a mapping nobody understands, and the operational cost of a reindex when you eventually decide to remove them. A periodic review of field usage, whether via `_field_usage_stats` or your own logs, turns mapping decisions from one-time choices into something you can actually revisit with evidence. That is the difference between a schema that grows by accretion and one that is maintained.

A practical workflow: snapshot the `_field_usage_stats` output monthly, diff it against the previous month, and flag fields that have had zero usage across the whole period. Combine that with the field's index size (visible from the `_disk_usage` API) to prioritise which fields are worth removing first. The fields that are both unused and expensive are the obvious candidates for a reindex, and doing this before the mapping becomes entrenched is much cheaper than doing it after.

## 中文

你在 mapping 中加入的每一個欄位都有代價：索引空間、doc values 記憶體、norms、索引 CPU，還有最隱微的——當 dynamic mapping 開著時，mapping 爆炸的風險。但一個欄位一旦上了生產環境，你怎麼知道到底有沒有人真的在查它？Elasticsearch 提供了一個叫 `_field_usage_stats` 的 API（在較新版本可用），它會按索引和欄位報告：自節點啟動以來，該欄位在查詢、aggregation 和排序中被使用了多少次。它是一個粗略的工具——計數器在重啟後會歸零，而且是按節點計算的——但它是叢集能給你的、最接近使用情況審計的東西。

回應會按被觸及的資料結構細分使用情況：一個 `any` 計數，加上 `inverted_index`（內含 terms、postings、proximity、positions、term frequencies、offsets、payloads 等子計數）、`stored_fields`、`doc_values`、`points`、`norms`、`term_vectors` 與 `knn_vectors` 的計數。如果你執行 `GET /my-index/_field_usage_stats`，發現 `legacy_status_code` 在六個月後 `any` 仍然是零，那就是很強的證據，說明這個欄位是死重量——每次寫入都在索引它、存在 doc values 裡，卻從來沒有人讀。這正是值得做一次 reindex 去移除它的信號。反過來說，如果你以為很冷的欄位其實在 aggregation 中被頻繁命中，你也許要重新考慮它的 mapping（例如它是否應該是帶 doc values 的 `keyword`，而不是更重的東西）。

這個 API 不能取代應用程式端的 instrumentation。它不能告訴你哪個使用者或哪個服務發出了查詢，也不能告訴你為甚麼某欄位被查——只知道它被查了。它也看不到被重寫過的查詢，或者只透過 runtime fields 存取的欄位，而且不會捕捉節點啟動之前發生的使用。所以正確的用法，是把它當作叢集端的粗略 sanity check，用來補充你應用程式已經發出的指標。如果你的應用程式記錄了每一個搜尋請求，你手上的資料比這個 API 更好；如果你完全不知道叢集在做甚麼，這個 API 是一個不錯的起點。

這裡有一個關於 schema 治理的更深層教訓。Elasticsearch 裡的欄位不是免費的，而代價不只是磁碟——還包括一個沒有人明白的 mapping 所帶來的心智成本，以及你最終決定移除它們時 reindex 的營運成本。定期檢視欄位使用情況，無論是透過 `_field_usage_stats` 還是你自己的日誌，都會把 mapping 決策由一次性的選擇，變成你可以用證據重新審視的東西。這就是一個靠不斷累積而增長的 schema，與一個被維護的 schema 之間的分別。

一個實用的工作流程：每月為 `_field_usage_stats` 的輸出做一次快照，與上一個月做 diff，標記出整段期間零使用的欄位。把這個與欄位的索引大小（可從 `_disk_usage` API 看到）結合，去排定哪些欄位值得優先移除。既未被使用又昂貴的欄位，就是 reindex 的明顯候選；而在 mapping 根深蒂固之前做這件事，比之後才做便宜得多。

## Key Takeaway

`_field_usage_stats` turns schema maintenance from guesswork into evidence, letting you find and retire fields that cost index space but are never queried.

## Related Concepts
- Mapping explosion
- The `_disk_usage` API

## Diagram
```mermaid
flowchart TD
    A[Mapping Adds Field] --> B[Index Space Doc Values CPU]
    B --> C[Field In Production]
    C --> D[Run Field Usage Stats API]
    D --> E[Counts Per Field]
    E --> F[Zero Usage Dead Field]
    E --> G[High Usage Hot Field]
    F --> H[Reindex To Remove]
    G --> I[Reconsider Mapping]
```
