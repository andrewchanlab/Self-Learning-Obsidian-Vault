---
title: "2026-12-10 - Meilisearch - Learning Point 139"
tags:
  - learning
  - meilisearch
created: 2026-12-10
---

# Idempotent Ingestion: Designing a Write Path That Survives Retries

## English

Real ingestion pipelines fail: a network blip, a timeout, a process crash mid-batch. When that happens, the natural instinct is to retry — but retrying a Meilisearch write without thinking about idempotency is how you get duplicate work, confusing task histories, and occasionally wrong data. The good news is that Meilisearch's document endpoint is fundamentally an upsert keyed on the primary key: adding a document whose primary key already exists replaces the existing record rather than creating a second one. That makes plain document adds naturally idempotent in terms of final state — running the same batch twice leaves the index the same as running it once. The catch is that the second run is not free: it still enqueues tasks, still consumes indexing CPU, and still shows up in the task queue. For small retries this is fine; for a pipeline that retries a million-document batch on every timeout, it is wasteful and can create a thundering-herd effect on the indexing engine. A more careful design assigns each logical write a stable identity at the source — typically the primary key plus a monotonically increasing version or updated-at timestamp — and uses that to decide whether a retry is needed at all. If the source of truth says document 42 is at version 7 and the index already has version 7, skip the write. This is the classic idempotency-key pattern applied to search: the key is the document identity, the version is the guard. Partial updates (the update endpoint, which merges fields into an existing document) complicate this, because applying the same partial update twice is usually harmless but applying two different partial updates out of order can leave a document in a state neither update intended. The safe rule is to make each partial update self-contained and commutative where possible, or to route all writes for a given document through a single ordered channel. Finally, remember that a retry after an unknown outcome must first ask the engine what actually happened: querying the task history for the original taskUid tells you whether the write landed before the timeout, so you can avoid blindly re-submitting. Idempotent ingestion is less about the engine and more about the discipline you wrap around it.

## 中文

真實的資料匯入管線是會失敗的：網路抖一下、逾時、行程在批次中途崩潰。這時自然的本能就是重試——但在沒有考慮冪等性（idempotency）的情況下重試 Meilisearch 的寫入，正是你得到重複工作、令人困惑的 task 歷史，偶爾還有錯誤資料的原因。好訊息是，Meilisearch 的檔案端點本質上就是以主鍵為依據的 upsert：新增一份主鍵已存在的檔案，會取代既有紀錄，而不是多建一筆。這讓單純的新增檔案在「最終狀態」上天然具備冪等性——同一批次跑兩次，索引的結果跟跑一次一樣。但代價是第二次並非免費：它照樣會排入 task、照樣消耗索引 CPU、照樣出現在 task 佇列裡。小規模重試無所謂；但若管線每次逾時就把上百萬份檔案的批次重跑一遍，就很浪費，還可能在索引引擎上造成「驚群效應」（thundering herd）。更謹慎的設計，是在來源端就為每一筆邏輯寫入指定一個穩定的身分——通常是主鍵加上單調遞增的版本號或 updated-at 時間戳——並用它來判斷到底需不需要重試。如果真實來源說檔案 42 在版本 7，而索引裡已經是版本 7，那就跳過這次寫入。這就是把經典的「冪等鍵」模式套用到搜尋上：鍵是檔案身分，版本是守門員。部分更新（update 端點，把欄位合併進既有檔案）會讓事情變複雜，因為同一個部分更新套用兩次通常無害，但兩個不同的部分更新若順序顛倒，可能讓檔案停在兩個更新都沒打算造成的狀態。安全的原則是：盡量讓每個部分更新自成一體、可交換（commutative），或者讓同一份檔案的所有寫入都走同一條有序通道。最後要記得：結果不明的重試，必須先問引擎到底發生了什麼——查詢原本那個 taskUid 的 task 歷史，就能知道寫入在逾時前有沒有落地，從而避免盲目重送。冪等匯入與其說靠引擎，不如說靠你包在引擎外面的紀律。

## Key Takeaway

Document adds are naturally idempotent in final state thanks to primary-key upserts, but a robust pipeline still needs stable versions and task-history checks to avoid wasteful or out-of-order retries.

## Related Concepts
- The Document Endpoint as a Bulk Tool: Upserts, Deletes, and Partial Updates
- Document IDs as the Merge Key: Upserts, Partial Updates, and the Cost of Getting It Wrong

## Diagram
```mermaid
flowchart TD
    A[Batch Write Fails] --> B[Retry With Idempotency Key]
    B --> C{Primary Key Plus Version}
    C -->|Same Version| D[Skip Write]
    C -->|Newer Version| E[Upsert Document]
    E --> F[Enqueue Task]
    F --> G[Index Final State]
    D --> G
    B --> H[Partial Update Self Contained]
    H --> G
```
