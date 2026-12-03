---
title: "2026-12-03 - Meilisearch - Learning Point 118"
tags:
  - learning
  - meilisearch
created: 2026-12-03
---

# Indexing Cost Is Paid at Write Time, Not Search Time

## English

One of the most useful mental models for Meilisearch is that it front-loads work. Every document you add is tokenised, normalised, stemmed where applicable, and written into the inverted index as new posting-list entries. Prefix data structures and typo-tolerance dictionaries are maintained as documents arrive. None of that happens when a user types. This is the opposite of a naive search implementation that scans documents on each query, and it explains the engine's characteristic profile: writes are relatively heavy and asynchronous, reads are extremely cheap.

The practical consequence is that the cost of a feature is decided by where it lives. Adding a new searchable attribute means every existing document must be reprocessed so that its text enters the index for that field — an expensive operation that touches the whole corpus. Changing a ranking rule, by contrast, changes only how already-indexed candidates are ordered, so it applies to subsequent searches without reprocessing documents. Similarly, filterable attributes require their own supporting structures; declaring a new one triggers a re-index of the affected data, which is why filter configuration is something to plan rather than toggle casually on a live index.

This asymmetry shapes how you design a write path. If your source of truth changes frequently — a product catalogue with live prices, an inbox with new messages — you want to batch changes rather than send one document per HTTP call. Each call enqueues a task, and the task queue is processed in order; thousands of tiny tasks create queue overhead and latency without improving throughput. Grouping updates into larger payloads, and accepting that a write becomes visible only after its task completes, is the normal operating posture. The engine is optimised for a steady stream of batches, not for synchronous read-your-write semantics.

It also shapes capacity planning. Because indexing consumes CPU and disk in bursts while search consumes very little, a single instance can serve a great many queries and still struggle during a large import. If you know a bulk load is coming, it is reasonable to expect search latency to degrade temporarily, and to schedule heavy imports away from peak traffic. Splitting read traffic from write traffic — for instance by building a new index and swapping it in — is the standard way to avoid that interference entirely.

Finally, this model tells you what not to worry about. You do not need to pre-warm caches per query shape or fear that adding a filter clause will trigger a re-index; filters are cheap at query time precisely because the structures already exist. The question to ask about any change is simply: does this alter what is stored, or only how stored things are compared? The first is a write-time cost, the second is nearly free.

## 中文

關於 Meilisearch 最有用的一個心智模型，是它把工作前置。你加入的每份檔案都會被分詞、正規化、在適用時做詞幹化，然後以新的 posting list 專案寫入倒排索引。字首資料結構與錯字容忍詞典都在檔案到達時同步維護。使用者打字的那一刻，以上全部都不會發生。這與「每次查詢都掃描檔案」的樸素搜尋實作相反，也解釋了引擎的典型特徵：寫入相對沉重且非同步，讀取極為便宜。

實際後果是：一個功能的成本，取決於它住在哪裡。新增一個可搜尋屬性，代表每份現有檔案都要重新處理，使其文字進入該欄位的索引——這是觸及整個語料庫的昂貴操作。相反，改變一條排名規則，只改變已索引候選檔案的排序方式，所以對之後的搜尋即時生效，無需重新處理檔案。同樣地，可過濾屬性需要自己的支援結構；宣告一個新的會觸發受影響資料的重新索引，這就是為何過濾設定應該事先規劃，而不是線上上索引隨手切換。

這種不對稱塑造了你設計寫入路徑的方式。如果你的真實來源頻繁變動——價格即時更新的商品目錄、不斷有新訊息的收件匣——你會想批次處理變更，而不是每份檔案發一個 HTTP 呼叫。每個呼叫都會排入一個任務，任務佇列按序處理；數千個微小任務只會帶來佇列開銷與延遲，卻不會提升吞吐量。把更新合併成較大的負載，並接受「寫入要等任務完成才可見」，就是正常的運作姿態。引擎是為穩定的一批批寫入而最佳化的，不是為同步的「寫後即讀」語意。

這也塑造容量規劃。因為建立索引會陣發性地消耗 CPU 與磁碟，而搜尋消耗極少，單一例項可以服務大量查詢，卻仍會在大型匯入期間吃力。如果你知道大批載入即將來臨，預期搜尋延遲暫時變差是合理的，並應把重型匯入安排在離峰時段。把讀取流量與寫入流量分開——例如建立新索引再交換上線——就是完全避開這種幹擾的標準做法。

最後，這個模型告訴你什麼不必擔心。你不需要為每種查詢形態預熱快取，也不必害怕加一個過濾條件會觸發重新索引；過濾在查詢時便宜，正因為結構早已存在。對任何變更只需問一個問題：它改變的是「儲存了什麼」，還是隻改變「已儲存的東西如何比較」？前者是寫入時成本，後者幾乎免費。

## Key Takeaway

Meilisearch pays for search quality at indexing time, so changes that alter what is stored are expensive reindexes while changes to ranking and filtering are nearly free at query time.

## Related Concepts
- Write-time versus read-time cost
- Batching writes in the task queue

## Diagram
```mermaid
flowchart TD
    A[Document Added] --> B[Tokenise Normalise Stem]
    B --> C[Write Inverted Index]
    C --> D[Update Prefix And Typo Structures]
    D --> E[Task Completes]
    E --> F[Search Reads Cheap]
    G[New Searchable Attribute] --> H[Reprocess Whole Corpus]
    H --> C
    I[Ranking Rule Change] --> F
```
