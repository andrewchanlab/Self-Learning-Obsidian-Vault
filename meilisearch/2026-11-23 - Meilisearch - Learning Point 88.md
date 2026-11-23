---
title: "2026-11-23 - Meilisearch - Learning Point 88"
tags:
  - learning
  - meilisearch
created: 2026-11-23
---

# Index Swaps in Practice: Atomic Cutover Without Downtime

## English

Changing an index's settings is usually cheap, but some changes force a full reindex: altering the primary key, restructuring documents, or moving to a new schema. In a live system you cannot afford to serve half-old, half-new results while a reindex runs. Meilisearch's swapIndexes operation is the answer: you build a fresh index alongside the live one, then swap them atomically in a single task, so every subsequent query hits the new index and no query ever sees a partially built one.

The mechanics are simple but the discipline matters. You create a new index with a temporary UID, import all documents, apply the new settings, and wait for the task queue to drain. Then you issue a swap between the live UID and the temporary UID. The swap is itself a task, so it is queued and executed in order; once it completes, the two indexes have exchanged identities. The old data now lives under the temporary UID and can be deleted or kept as a rollback.

Because swaps go through the task queue, they inherit its ordering guarantees. If you enqueue a swap and then a document addition to the live UID, the addition lands on whichever index holds that UID after the swap. That is a sharp edge: you must pause writes to the live UID, or route them to the new index, for the duration of the cutover. A common pattern is to build the new index, drain the queue, swap, then resume writes to the now-live UID.

Rollback is the same operation in reverse. If the new index turns out to have worse relevance or a bug, you swap back, and the old data is still there because you kept it. This is why keeping the pre-swap index around for a while is worth the disk: it converts a catastrophic reindex into a two-second undo. Retention is a policy decision, but a safe default is to keep the previous index until you have validated the new one in production for a defined window.

One practical detail: index UIDs are what your application code and API keys reference, so a swap is invisible to clients as long as they query by UID. That is the whole point. Your search frontend keeps calling the same endpoint with the same index name, and the engine quietly serves different data. This makes swaps a general-purpose deployment primitive for search, not just an emergency tool, and it pairs naturally with blue-green deployment habits you may already use for application servers.

## 中文

改索引設定通常好便宜，但有啲改動會強制完整重建索引：改主鍵、重組文件結構，或者搬去新 schema。喺一個線上系統，你唔可以喺重建期間一半舊一半新咁服務結果。Meilisearch 嘅 swapIndexes 操作就係答案：你喺線上索引旁邊起一個全新索引，然後喺單一個 task 入面原子咁交換佢哋，之後每個查詢都打中新索引，而任何查詢都唔會見到一個起咗一半嘅索引。

機制好簡單，但紀律好重要。你用一個臨時 UID 建立新索引、匯入所有文件、套用新設定，然後等 task queue 排清。之後你就喺線上 UID 同臨時 UID 之間發出一個 swap。個 swap 本身係一個 task，所以佢會被排隊並按次序執行；一旦完成，兩個索引就交換咗身份。舊資料而家住喺臨時 UID 之下，可以刪除或者留低做回滾。

因為 swap 係經 task queue 走，佢繼承咗佢嘅次序保證。如果你排咗一個 swap，然後再排一個對線上 UID 嘅文件新增，個新增會落喺 swap 之後持有該 UID 嘅索引上面。呢個係一個利角：你必須喺 cutover 期間暫停對線上 UID 嘅寫入，或者將寫入路由去新索引。一個常見模式係：起新索引、排清 queue、swap、然後恢復對而家係線上嘅 UID 寫入。

回滾就係同一個操作反過來做。如果新索引相關度差咗或者有 bug，你就 swap 返轉頭，而舊資料仲喺度，因為你保留咗佢。呢個就係點解將 swap 前嘅索引留一段時間係值得用嗰啲磁碟：佢將一場災難性重建變成兩秒鐘嘅 undo。保留幾耐係政策決定，但一個安全預設係：保留上一個索引，直到你喺生產環境驗證新索引一段定義好嘅時間為止。

一個實務細節：你嘅應用程式碼同 API key 參照嘅係索引 UID，所以只要客戶端用 UID 查詢，swap 對佢哋就係隱形。呢個正正係重點。你嘅搜尋前端繼續用同一個索引名打同一個 endpoint，而引擎靜靜雞服務唔同嘅資料。咁樣 swap 就成為搜尋嘅通用部署原語，唔止係緊急工具，亦自然配合你可能已經喺應用伺服器用緊嘅藍綠部署習慣。

## Key Takeaway

Swapping indexes is an atomic, queue-ordered cutover primitive that turns a risky reindex into a reversible deployment step.

## Related Concepts
- Blue-green reindexing with index UIDs
- The task queue as the source of truth for writes

## Diagram
```mermaid
flowchart TD
    A[Create temp index] --> B[Import all documents]
    B --> C[Apply new settings]
    C --> D[Wait for queue drain]
    D --> E[Pause writes to live]
    E --> F[Swap live and temp]
    F --> G[Resume writes to live]
    G --> H[Keep old index for rollback]
```
