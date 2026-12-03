---
title: "2026-11-27 - Meilisearch - Learning Point 103"
tags:
  - learning
  - meilisearch
created: 2026-11-27
---

# Index Stats as a Capacity Signal: Documents, Fields, and Average Size

## English

The stats endpoint looks like a vanity dashboard — a document count, a list of fields with their distribution, maybe an average document size — but read carefully it is a capacity and health instrument. For any index, Meilisearch reports the number of documents, whether the index is currently indexing, the distribution of field values by type (how many documents have a string in this field, how many have a number, how many have null), and an average document size in bytes. Each of those numbers answers a different operational question, and none of them are visible from the search response itself.

The field distribution is the most underrated of these. Suppose you have a 「price」 field and the distribution shows that 30% of documents have a number there while 70% have null. That tells you immediately that any filter like price < 100 will silently exclude most of your catalogue, and it explains why a faceted count on price looks suspiciously small. Similarly, if a field you believe is a string turns out to be represented as a number in a subset of documents, filters may behave in ways you did not predict, because the engine's handling of numeric versus string values differs. Reading the distribution is a fast way to catch schema drift that accumulated through months of bulk imports.

Average document size is the other quietly useful figure. Meilisearch stores documents in a way that keeps them memory-mapped and fast to read, but larger documents mean more bytes per hit, more work during indexing, and more pressure on the memory budget. If average size creeps up over time — because someone started storing full article bodies or base64 images in a searchable field — you will feel it as slower indexing and heavier memory use long before you can articulate why. Watching this number across releases of your data pipeline is a simple early warning.

The document count itself is worth treating with suspicion in one specific way: it counts documents, not distinct primary keys in the sense of a relational table, and after deletions the on-disk footprint does not shrink immediately because deleted data is reclaimed later. So a stats reading of 「10,000 documents」 after a large delete tells you the logical count, not the physical size. Pair it with disk and memory monitoring rather than assuming the two move together.

Finally, stats are per-index and cheap to fetch, which makes them a reasonable thing to poll from a health check or a dashboard, but they are not a substitute for the task queue when you need to know whether a write has landed. Stats tell you what the index contains now; the task queue tells you what has been accepted and what has completed. Using the two together — stats for shape, tasks for progress — gives you a much clearer picture than either alone.

## 中文

stats 端點看起來像一個虛榮的儀表板——文件數量、欄位清單及其分佈，也許還有平均文件大小——但仔細閱讀，它其實是一件容量與健康狀況的工具。對任何索引，Meilisearch 都會報告文件數量、索引目前是否正在建立、各欄位值按類型的分佈（多少文件在此欄位有字串、多少有數字、多少為 null），以及以位元組計的平均文件大小。每一個數字都回答不同的營運問題，而且它們都無法從搜尋回應本身看出來。

欄位分佈是其中最被低估的。假設你有一個「price」欄位，分佈顯示 30% 的文件在此有數字，而 70% 是 null。這立刻告訴你：任何像 price < 100 的過濾都會悄悄排除你目錄的大部分，也解釋了為何 price 上的分面計數看起來小得可疑。同樣地，若一個你以為是字串的欄位，在一部分文件中其實以數字表示，過濾的行為可能與你預期不同，因為引擎處理數值與字串的方式有別。閱讀分佈是快速捕捉經多月批量匯入累積而成的結構漂移的方法。

平均文件大小是另一個靜靜有用的數字。Meilisearch 儲存文件的方式令它們保持記憶體映射、讀取快速，但更大的文件意味著每條命中更多位元組、建立索引時更多工作，以及對記憶體預算更大壓力。若平均大小隨時間慢慢上升——因為有人開始把完整文章正文或 base64 圖片放進可搜尋欄位——你會先感受到索引變慢、記憶體使用變重，遠早於你能說出原因。在資料管線的各個版本之間觀察這個數字，是簡單的早期預警。

文件數量本身有一種情況值得懷疑：它數的是文件，而不是關聯式資料表意義下的不同主鍵；而且在刪除之後，磁碟佔用不會立即縮小，因為被刪除的資料是稍後才回收的。所以一次大量刪除之後，stats 顯示「10,000 份文件」告訴你的是邏輯數量，而非實體大小。請把它與磁碟和記憶體監控配對來看，而不是假設兩者同步變動。

最後，stats 是按索引計算且取得成本低，所以從健康檢查或儀表板輪詢它是合理的，但當你需要知道一次寫入是否已落地時，它不能取代任務佇列。Stats 告訴你索引現在包含什麼；任務佇列告訴你什麼已被接受、什麼已完成。兩者並用——stats 看形狀，任務看進度——比單用任何一個都清晰得多。

## Key Takeaway

The stats endpoint is a capacity and schema-drift instrument: field distributions reveal silent filter exclusions, average document size warns of creeping bloat, and document counts are logical, not physical.

## Related Concepts
- Index statistics and the admin surface
- Memory budgeting: how Meilisearch uses RAM

## Diagram
```mermaid
flowchart TD
    A[Stats Endpoint] --> B[Document Count]
    A --> C[Indexing Status]
    A --> D[Field Distribution]
    A --> E[Average Document Size]
    D --> F[Detect Nulls]
    D --> G[Detect Schema Drift]
    E --> H[Watch Memory and Indexing Pressure]
```
