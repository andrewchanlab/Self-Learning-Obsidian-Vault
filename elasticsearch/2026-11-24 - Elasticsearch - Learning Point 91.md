---
title: "2026-11-24 - Elasticsearch - Learning Point 91"
tags:
  - learning
  - elasticsearch
created: 2026-11-24
---

# The Reindex Tax: Why Changing Your Mind About a Mapping Is So Expensive

## English

In a relational database, adding a column is cheap: `ALTER TABLE` runs in seconds because the new column is just null for existing rows. In Elasticsearch, changing a mapping is closer to rewriting the entire table, because the mapping describes how each field was physically written into the inverted index. If you indexed a field as `text` with the standard analyzer and later decide you want it as `keyword`, the tokens in the index are wrong — they have been lowercased, split on whitespace, and stripped of punctuation. There is no way to undo that transformation in place. You have to read the original documents and write them again through a new analyzer. That is what `_reindex` does.

The mechanics matter. `_reindex` takes a source index and a destination index, reads each document from `_source` (the original JSON you sent in), and reindexes it into the target. It does not copy segments or files — it re-parses the JSON and rebuilds the inverted index field by field, using the destination's mapping and analyzers. This means reindex is CPU-heavy, I/O-heavy, and slow: it is essentially a full re-ingest at the speed of your bulk indexing pipeline. A 100 GB index might take hours. During that time the source index must stay online for reads, and you must decide whether to keep writing to it (in which case you need to capture those writes and replay them, or accept that the new index is a snapshot).

The standard pattern for a zero-downtime migration goes like this. First, create the new index with the correct mapping, using a name that includes a version — `products_v2`. Second, run `_reindex` from `products_v1` to `products_v2`, using `wait_for_completion=false` so it returns a task ID you can poll. Third, while it runs, keep writing to `products_v1` (via an alias) and also write to a small side index that captures the changes. Fourth, when reindex finishes, replay the side index into `products_v2`, or run a second `_reindex` over the time window with a query filter. Fifth, atomically swap the alias from `products_v1` to `products_v2`. The old index stays around as a rollback option until you are confident.

The reason this is expensive is not laziness in the design — it is the price of the inverted index. Every field you change requires re-tokenising text, rebuilding term dictionaries, recomputing doc values, and rewriting segments. If you change the analyzer for a `text` field, every token in every document for that field must be regenerated. If you change a field from `keyword` to `text`, the doc values layout changes. If you add a new field with a `copy_to`, every document needs that field populated. There is no incremental path for most of these, because the index was built assuming one shape and you are asking for another.

The practical lesson is to spend more time on mapping design up front than feels necessary. Ask: will I ever need to sort or aggregate on this field? Then it needs `keyword` or `doc_values`. Will I ever need phrase queries or highlighting? Then it needs positions and offsets, which cost disk. Will the text need stemming, synonyms, or language-specific analysis? Then the analyzer choice is baked in from day one. The cost of a wrong mapping is not measured in the seconds it takes to write `PUT /index/_mapping` — it is measured in the hours of reindex time, the disk space for a second copy, and the operational risk of running a migration while traffic continues. Treat mapping changes as schema migrations, not as casual edits.

## 中文

在關聯式資料庫裡，加一個欄位很便宜：`ALTER TABLE` 幾秒就跑完，因為新欄位對既有資料列來說就是 null。在 Elasticsearch 裡，改 mapping 更像是把整張表重寫一遍，因為 mapping 描述的是每個欄位當初如何被實際寫進倒排索引。如果你把一個欄位索引成用 standard analyzer 的 `text`，後來又想要它是 `keyword`，索引裡的 token 就是錯的——它們已經被轉小寫、被空白切開、被去掉標點。那個轉換沒辦法原地還原。你必須讀出原始文件，用新的 analyzer 再寫一次。這就是 `_reindex` 做的事。

機制本身很重要。`_reindex` 拿一個來源 index 和一個目的 index，從 `_source`（你當初送進去的原始 JSON）讀出每份文件，再把它 reindex 進目標。它不會複製 segment 或檔案——它重新解析 JSON，用目的端的 mapping 和 analyzer 逐欄位重建倒排索引。這意味著 reindex 是 CPU 密集、I/O 密集、而且慢的：它本質上就是一次全量重新 ingest，速度取決於你的 bulk 索引管線。一個 100 GB 的 index 可能要花好幾個小時。在那段時間裡，來源 index 必須保持線上供讀取，而你得決定是否繼續寫入它（若是，你需要捕捉那些寫入並重放，或接受新 index 只是一個快照）。

零停機遷移的標準模式是這樣。第一，用正確的 mapping 建立新 index，名字帶版本——`products_v2`。第二，從 `products_v1` 到 `products_v2` 跑 `_reindex`，用 `wait_for_completion=false` 讓它回傳一個你可以輪詢的 task ID。第三，它跑的同時，繼續寫入 `products_v1`（透過 alias），同時也寫進一個捕捉變動的小型側邊 index。第四，reindex 完成時，把側邊 index 重放進 `products_v2`，或用帶 query filter 的時間窗再跑一次 `_reindex`。第五，原子性地把 alias 從 `products_v1` 換到 `products_v2`。舊 index 留著當回滾選項，直到你有信心為止。

這件事之所以貴，不是設計偷懶——那是倒排索引的代價。你改的每個欄位都需要重新 tokenise 文字、重建 term dictionary、重算 doc values、重寫 segment。如果你改了一個 `text` 欄位的 analyzer，該欄位在每份文件裡的每個 token 都必須重新產生。如果你把一個欄位從 `keyword` 改成 `text`，doc values 的佈局就變了。如果你用 `copy_to` 加了一個新欄位，每份文件都需要把那個欄位填起來。這些大多沒有增量路徑，因為索引當初是假設某一種形狀建起來的，而你現在要求另一種。

實務上的教訓是：在 mapping 設計上花的時間，要比你覺得需要的更多。問自己：我以後會不會需要對這個欄位排序或聚合？那它就需要 `keyword` 或 `doc_values`。我以後會不會需要片語查詢或 highlighting？那它就需要位置和偏移，而那要花磁碟。文字會不會需要 stemming、同義詞或特定語言的分析？那 analyzer 的選擇從第一天就定死了。錯誤 mapping 的代價，不是用寫 `PUT /index/_mapping` 的那幾秒來衡量——而是用 reindex 的數小時、第二份副本的磁碟空間，以及在流量持續時跑遷移的營運風險來衡量。把 mapping 的變更當成 schema migration，而不是隨手編輯。

## Key Takeaway

Changing a mapping means rebuilding the inverted index from `_source`, so treat mapping design as a schema migration you plan once and pay for rarely.

## Related Concepts
- _reindex API
- Zero-downtime alias swap

## Diagram
```mermaid
flowchart TD
    A[Source index mapping] --> B[Reindex task]
    B --> C[Read document source JSON]
    C --> D[Parse JSON fields]
    D --> E[Apply destination analyzers]
    E --> F[Rebuild inverted index]
    F --> G[Destination index]
    B --> H[Source stays online for reads]
```
