---
title: "2026-11-29 - Elasticsearch - Learning Point 108"
tags:
  - learning
  - elasticsearch
created: 2026-11-29
---

# The Cost of a Field, Revisited: How Doc Values, Norms, and Index Options Add Up

## English

A field in Elasticsearch is not one structure — it is several, and each one costs disk, memory, or CPU. Understanding what each structure is for lets you decide which fields deserve which treatment. The inverted index (the term-to-document map) is what makes full-text search fast, but it only exists for fields you actually search on. The `.doc_values` structure (a columnar, on-disk, per-document store) is what makes sorting, aggregations, and scripting fast, and it is enabled by default on almost every field type. Norms (small per-document byte arrays that store field length for scoring) exist only on scored text fields. `index_options` controls how much positional information the inverted index retains — `docs` stores only which documents contain a term, `freqs` adds term frequency, `positions` adds where in the document the term appears (needed for phrase queries), and `offsets` adds character offsets (needed for highlighting).

The practical consequence: a field you only ever filter on does not need norms, does not need positions, and may not even need doc values if you never sort or aggregate on it. Disabling these is not premature optimisation — it is hygiene. A `keyword` field used only in `term` filters can set `norms: false` (saves a byte per document per field) and `doc_values: false` (saves the columnar store entirely, at the cost of not being sortable). A `text` field used only for `match` queries but never for highlighting can set `index_options: freqs` to skip storing positions, roughly halving its index size in many corpora. These add up: on a 100-million-document index, a single byte per document per field is 100 MB.

The subtler cost is the one you cannot see: field count itself. Every field in the mapping adds entries to the cluster state, to the per-shard field infos, and to the memory footprint of every query that touches the index. This is why the mapping explosion problem (thousands of dynamic fields from unstructured JSON) is so damaging — even fields you never query make every other query slightly more expensive. The fix is to disable dynamic mapping on untrusted sources, or set `dynamic: false` so unknown fields are stored in `_source` but not indexed.

A worked example: a log index with `message` (text, searched and highlighted), `level` (keyword, filtered only), `timestamp` (date, sorted and range-filtered), and `host` (keyword, aggregated only). Sensible settings: `message` keeps default text settings but sets `index_options: positions` only if highlighting is needed; `level` sets `norms: false` and `doc_values: false`; `timestamp` keeps doc values (needed for sorting and range queries); `host` keeps doc values (needed for aggregation) but sets `norms: false`. Total saving is modest per document but compounds across billions.

The general principle is that every structure you enable is a promise to keep it up to date on every write. If you are not keeping that promise by using the structure at query time, you are paying for nothing. Audit your mappings quarterly: for each field, ask which query types touch it, and whether the structures that support those types are the only ones enabled. This is the cheapest performance work in Elasticsearch because it costs no cluster downtime — just a reindex when you are ready.

## 中文

Elasticsearch 裡的一個欄位不是單一結構 — 它是好幾個結構，每一個都消耗磁碟、記憶體或 CPU。理解每個結構的用途，你才能決定哪些欄位值得哪種待遇。倒排索引（詞項到文件的映射）是全文搜尋快速的關鍵，但它只存在於你真正會搜尋的欄位上。`.doc_values` 結構（一個列式、存於磁碟、按文件組織的儲存）是排序、聚合和腳本快速的關鍵，而且幾乎所有欄位類型都預設啟用它。Norms（儲存欄位長度供評分用的小型每文件位元組陣列）只存在於會被評分的 text 欄位上。`index_options` 控制倒排索引保留多少位置資訊 — `docs` 只存哪些文件含有某詞項，`freqs` 加上詞頻，`positions` 加上詞項在文件中的位置（片語查詢需要），`offsets` 再加上字元位移（highlighting 需要）。

實務上的後果是：一個你只用來過濾的欄位，不需要 norms、不需要 positions，如果你從不對它排序或聚合，甚至可能不需要 doc values。關掉這些不是過早優化 — 而是衛生習慣。一個只用在 `term` 過濾的 `keyword` 欄位可以設 `norms: false`（每文件每欄位省一個位元組）和 `doc_values: false`（整個列式儲存都省掉，代價是無法排序）。一個只用於 `match` 查詢、從不 highlight 的 `text` 欄位可以設 `index_options: freqs` 來跳過儲存位置，在許多語料上索引大小約可減半。這些會累積：在一億份文件的索引上，每文件每欄位一個位元組就是 100 MB。

更隱微的成本是你看不見的：欄位數量本身。mapping 裡的每個欄位都會為 cluster state、每個分片的 field infos，以及每個觸及該索引的查詢的記憶體足跡增加條目。這就是為什麼 mapping 爆炸問題（來自非結構化 JSON 的數千個動態欄位）如此具破壞性 — 即使是你從不查詢的欄位，也會讓其他每個查詢稍微更貴。解法是在不可信來源上停用動態 mapping，或設 `dynamic: false`，讓未知欄位存進 `_source` 但不被索引。

一個實例：一個日誌索引有 `message`（text，會被搜尋和 highlight）、`level`（keyword，只過濾）、`timestamp`（date，排序和範圍過濾）、`host`（keyword，只聚合）。合理的設定是：`message` 保留預設 text 設定，但只在需要 highlight 時設 `index_options: positions`；`level` 設 `norms: false` 和 `doc_values: false`；`timestamp` 保留 doc values（排序和範圍查詢需要）；`host` 保留 doc values（聚合需要）但設 `norms: false`。每份文件省下的量不大，但在數十億份文件上會複合放大。

一般原則是：你啟用的每個結構，都是對「每次寫入都要維護它」的承諾。如果你查詢時沒用到那個結構，就沒在兌現承諾，等於白付錢。每季審計一次 mapping：對每個欄位問，哪些查詢類型會碰到它，支撐那些類型的結構是不是唯一被啟用的。這是 Elasticsearch 裡最便宜的效能工作，因為它不需要叢集停機 — 只要在準備好時 reindex 一次。

## Key Takeaway

Each field carries several optional structures (norms, doc values, positions, offsets), and every one you leave enabled is a per-write cost you should be able to justify at query time.

## Related Concepts
- index_options and norms
- mapping explosion

## Diagram
```mermaid
flowchart TD
    A[Field in Mapping] --> B[Inverted Index]
    A --> C[Doc Values]
    A --> D[Norms]
    A --> E[Index Options]
    B --> F[Full Text Search Fast]
    C --> G[Sort Aggregate Script Fast]
    D --> H[Scoring Field Length]
    E --> I[Positions Freqs Offsets]
    F --> J[Disk Memory CPU Cost]
    G --> J
    H --> J
    I --> J
```
