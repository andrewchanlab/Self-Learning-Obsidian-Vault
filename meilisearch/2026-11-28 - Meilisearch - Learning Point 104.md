---
title: "2026-11-28 - Meilisearch - Learning Point 104"
tags:
  - learning
  - meilisearch
created: 2026-11-28
---

# Why Search Results Change When You Change Nothing

## English

A search engine that returns the same query in a different order on Tuesday than it did on Monday feels broken, but there are real, mechanical reasons this happens. The first is that Meilisearch's index is a living structure: when you add, update, or delete documents, the internal inverted index is rebuilt in pieces, and the ranking of a hit depends on statistics computed across the whole corpus. Term frequencies, document frequencies, and the number of documents in the index all feed into relevance scoring. Add one document that mentions your query term and the relative weight of that term across the corpus shifts slightly, which can flip the order of two close-scoring hits. This is not a bug; it is the same behaviour you get in any statistical ranking system. The lesson is that relevance is a property of the whole collection, not of a single document in isolation.

The second reason is subtler and more operational. Meilisearch processes writes asynchronously through a task queue, and different task types (document additions, settings updates, index swaps) land in a defined order. If you change a searchable-attribute order and then add documents in the same batch, the exact moment a query sees the new settings versus the new documents can vary depending on how the queue drains. A query fired during a settings update may hit a partially applied state. Understanding that writes are eventual and that settings changes are themselves queued operations explains most of the 'it changed on its own' reports.

The third reason is that the ranking rules themselves are lexicographic: words, typo, proximity, attribute, sort, exactness. That means a tiny change in one criterion cascades. If a document gains a typo-free match for a query term, it jumps ahead of a document that previously won on proximity. The cascade is deterministic given the same data, but the data is rarely the same between two moments in a real system. If you want to reproduce a result, you need the exact document set, the exact settings, and the exact index state, which is why dumps and snapshots exist.

The practical takeaway is to treat search results as a function of (query, documents, settings, index state), not as a constant. When a result surprises you, the diagnostic question is not 'why is the engine wrong' but 'what changed in one of those four inputs'. Logging the task UID alongside query results, and pinning a snapshot for regression testing, turns a mystery into a diff. This mindset is what separates teams that debug search quickly from teams that blame the engine.

## 中文

同一個查詢，星期二同星期一嘅排序唔同，感覺好似壞咗，但其實有實實在在嘅機械原因。第一個原因係：Meilisearch 嘅索引係一個活嘅結構。你新增、更新或者刪除檔案嗰陣，內部嘅倒排索引會分塊重建，而一個搜尋結果嘅排名，取決於喺整個語料庫上面計出嚟嘅統計數字。詞頻（term frequency）、檔案頻率（document frequency），同埋索引入面檔案嘅總數，全部都會餵入相關性評分。你加多一份檔案，而佢提到你查詢嘅詞，嗰個詞喺整個語料庫嘅相對權重就會輕微移動，足以令兩個分數接近嘅結果調換位置。呢個唔係 bug；任何統計式排名系統都會有同樣行為。教訓係：相關性係整個集合嘅屬性，唔係單一檔案自己嘅屬性。

第二個原因更微妙、更偏向運維。Meilisearch 透過任務佇列（task queue）非同步處理寫入，而唔同型別嘅任務（新增檔案、更新設定、交換索引）會按既定次序落地。如果你喺同一批次入面改咗可搜尋屬性嘅次序，又加咗檔案，咁一個查詢幾時見到新設定、幾時見到新檔案，就會隨住佇列點樣排空而有出入。喺設定更新途中發出嘅查詢，可能撞正一個只應用咗一半嘅狀態。明白寫入係最終一致（eventual），而設定變更本身都係排隊操作，就解釋得曬大部分「佢自己變咗」嘅報告。

第三個原因係：排名規則本身係字典序（lexicographic）嘅——words、typo、proximity、attribute、sort、exactness。即係話，任何一個準則嘅微小變化都會層層傳遞。如果一份檔案對某個查詢詞多咗一個無錯字嘅匹配，佢就會跳過之前靠 proximity 贏嘅檔案。喺同一份資料之下，呢個層層傳遞係確定性嘅，但喺真實系統入面，資料好少會喺兩個時刻之間完全一樣。如果你想重現某個結果，你需要完全一樣嘅檔案集、完全一樣嘅設定，同埋完全一樣嘅索引狀態——呢個就係 dump 同 snapshot 存在嘅原因。

實際嘅結論係：要將搜尋結果視為（查詢、檔案、設定、索引狀態）嘅函式，而唔係一個常數。當結果令你意外，診斷問題唔應該係「點解個引擎錯」，而係「呢四個輸入入面，邊個變咗」。將任務 UID 同查詢結果一齊記錄，再釘住一個 snapshot 做回歸測試，就可以將謎團變成一份 diff。呢種心態，就係分辨到邊啲團隊可以快速 debug 搜尋、邊啲團隊只會賴引擎嘅關鍵。

## Key Takeaway

Search results are a function of query, documents, settings, and index state; when they surprise you, diff those four inputs instead of blaming the engine.

## Related Concepts
- Lexicographic ranking rules
- Eventual consistency of writes

## Diagram
```mermaid
flowchart TD
    A[Document Write] --> B[Task Queue]
    B --> C[Index Rebuild]
    C --> D[Corpus Statistics Shift]
    D --> E[Relevance Scores Change]
    B --> F[Settings Update]
    F --> G[Partial Applied State]
    G --> E
    E --> H[Result Order Flips]
```
