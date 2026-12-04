---
title: "2026-12-05 - Meilisearch - Learning Point 123"
tags:
  - learning
  - meilisearch
created: 2026-12-05
---

# Settings Changes and Their Hidden Reindex Cost

## English

A common mental model is that 'settings' are cheap metadata and 'documents' are the expensive part — but in Meilisearch the truth is subtler. Some settings are pure query-time switches that take effect almost instantly, while others force the engine to rebuild part of the index from scratch. Knowing which is which prevents nasty surprises on a large index, where a single settings change can trigger minutes of background work and a temporary spike in disk usage.

The cheap category is narrow but real: changes to the ranking rule order, and changes to the displayed attributes, take effect without a full reindex, because the engine only has to reinterpret documents it already has. Ranking rule order in particular is a genuine query-time switch, so you can tune relevance on a live index without downtime — you are adjusting how the existing index is read, not how it was built.

The expensive category is much larger than intuition suggests. Meilisearch's own documentation lists the settings that trigger a full reindex of every document: searchable attributes, filterable attributes, sortable attributes, stop words, synonyms, typo tolerance, embedder configuration, the dictionary, proximity precision, separator tokens, non-separator tokens and word position. Changing any of these queues a reindex task that reprocesses every document, which means CPU time proportional to document count, extra disk space while the new structures are built, and a task that can take a long time on millions of documents. The task queue will report progress, but your search results may be stale until the reindex completes. The intuition to correct here is the one that says 'stop words and synonyms are just query-time filters' — no, stop words are removed from the index itself, so changing the list forces the whole corpus to be processed again.

The practical discipline is to treat settings like schema migrations: batch them, test them on a copy, and avoid flipping them in a tight loop in production. A useful habit is to keep a record of which settings you changed and when, because a reindex triggered by an innocuous-looking toggle can explain a sudden drop in search latency or a disk-space alert. If you need to experiment freely, spin up a second index, load a sample of documents, and tune there — then apply the final settings to the real index once. This separation of 'playground' from 'production' is the same idea as blue-green deployment, applied to configuration rather than code.

## 中文

一個常見的心智模型是：「設定」是便宜的元資料，「文件」才是昂貴的部分——但在 Meilisearch 中，真相更微妙。有些設定是純粹的查詢期開關，幾乎即時生效；另一些則會強迫引擎從頭重建索引的一部分。知道哪個是哪個，可以避免在大索引上遇到討厭的意外——在那裡，單一次設定變更就可能觸發數分鐘的背景工作，並讓磁碟用量暫時飆升。

便宜的一類範圍其實很窄但真實：排名規則次序的變更，以及顯示欄位（displayed attributes）的變更，都不需要完整重新索引，因為引擎只需重新詮釋已經存在的文件。特別是排名規則次序是真正的查詢期開關，所以你可以不停機地線上調校相關性——你調整的是既有索引「如何被讀取」，而不是它「如何被建構」。

昂貴的一類則比直覺所預期的大得多。Meilisearch 官方文件列出了會觸發全部文件重新索引的設定：searchable attributes、filterable attributes、sortable attributes、停用詞、同義詞、錯字容忍設定、embedder 設定、dictionary、proximity precision、分隔詞元（separator tokens）、非分隔詞元以及 word position。改動其中任何一項，都會排入一個重新索引任務，重新處理每一份文件，這意味著與文件數量成正比的 CPU 時間、建構新結構期間的額外磁碟空間，以及在數百萬份文件上可能耗時很久的任務。任務佇列會回報進度，但在重新索引完成之前，你的搜尋結果可能仍是舊的。這裡需要修正的直覺，正是「停用詞與同義詞只是查詢期的篩選器」——不是的，停用詞是會從索引本身移除的，所以改動清單會強迫整個語料庫重新處理一次。

實際的紀律是把設定當成結構遷移（schema migration）來看待：把它們批次處理、在副本上測試，並避免在生產環境中密集地反覆切換。一個有用的習慣是記錄你改了哪些設定、何時改的，因為一個看似無害的切換所觸發的重新索引，可以解釋搜尋延遲突然下降或磁碟空間警報。若你需要自由實驗，就開一個第二索引、載入樣本文件、在那裡調校——然後把最終設定一次套用到真正的索引。這種把「遊樂場」與「生產」分開的做法，與藍綠部署（blue-green deployment）是同一個概念，只是套用在設定而非程式碼上。

## Key Takeaway

Some index settings are cheap query-time switches while others trigger a full reindex, so treat settings changes like schema migrations and test them on a copy first.

## Related Concepts
- Index Settings That Change Results Without Reindexing
- Index Settings as a Versioned Configuration Object

## Diagram
```mermaid
flowchart TD
    A[Settings Change] --> B{Query Time Only}
    B -->|yes| C[Cheap Setting]
    C --> D[Next Search Uses New Setting]
    B -->|no| E[Index Structure Change]
    E --> F[Queued Reindex Task]
    F --> G[Reprocess All Documents]
    G --> H[New Index Ready]
```
