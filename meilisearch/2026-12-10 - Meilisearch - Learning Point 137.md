---
title: "2026-12-10 - Meilisearch - Learning Point 137"
tags:
  - learning
  - meilisearch
created: 2026-12-10
---

# Read Consistency in Practice: Waiting on Tasks Before You Read

## English

Because every write in Meilisearch is asynchronous, the moment you receive an HTTP 202 from a document-add or settings-update call, the engine has only accepted your request into a queue — nothing has been indexed yet. The response body contains a taskUid, and that identifier is your handle on the work. To make a write visible to search, you must poll the task endpoint (GET /tasks/{uid}) until its status moves from enqueued to processing to succeeded. Only after succeeded can a subsequent search be guaranteed to see the new document. This is the practical meaning of read-your-writes: it is not a property the engine gives you for free, but a discipline you implement at the call site. A common pattern is a small helper that submits a write, captures the taskUid, and then polls with a short backoff (say every 50–200 ms) until the task reaches a terminal state, returning the result or throwing on failure. In tests, this helper is what makes assertions deterministic instead of flaky. In production, it is what lets a UI say 'saved and searchable' honestly rather than optimistically. Note the subtlety: a batch of writes submitted together may be processed as separate tasks, so waiting on one taskUid does not wait on the others. If you need a whole batch visible, collect all the taskUids and wait for the last one, or use the batch's task list. Equally, a settings change followed by a document add are independent tasks; the order in which they land is not guaranteed by submission order alone. The safe rule is: if a read depends on a write, wait for the write's task before reading. If a read does not depend on a write, do not wait — that is the whole point of the async design, and blocking on tasks unnecessarily turns a fast engine into a slow one.

## 中文

因為 Meilisearch 的每一次寫入都是非同步的，所以當你呼叫新增文件或更新設定，並收到 HTTP 202 的那一刻，引擎其實只是把你的請求放進了佇列——還沒有任何東西被索引。回應內容裡有一個 taskUid，那個識別碼就是你掌握這份工作的把手。要讓寫入對搜尋可見，你必須輪詢 task 端點（GET /tasks/{uid}），直到它的狀態由 enqueued 變成 processing，再變成 succeeded。只有在 succeeded 之後，後續的搜尋才保證看得到新文件。這就是「讀到自己所寫」（read-your-writes）的實際含義：它不是引擎免費送給你的性質，而是你在呼叫端要落實的紀律。常見做法是寫一個小幫手：送出寫入、記下 taskUid，然後以短暫的退避（例如每 50 至 200 毫秒一次）輪詢，直到 task 到達終止狀態，成功就回傳結果，失敗就拋出錯誤。在測試裡，這個幫手讓斷言變得確定，而不是時好時壞。在生產環境裡，它讓介面能誠實地說「已儲存且可搜尋」，而不是憑樂觀猜測。這裡有個微妙之處：一起送出的多筆寫入，可能會被當成各自獨立的 task 處理，所以只等一個 taskUid 並不等於等到了其他幾筆。若你需要整批都可見，就要收集所有 taskUid，並等到最後一個完成，或者查看該批次的 task 清單。同樣地，一次設定變更與一次新增文件是彼此獨立的 task，它們落地的先後並不單由送出順序保證。安全的原則是：如果某次讀取依賴某次寫入，就先等那次寫入的 task；如果讀取不依賴寫入，就不要等——非同步設計的意義正在於此，無謂地卡在 task 上，只會把一個快速的引擎變成一個慢吞吞的引擎。

## Key Takeaway

Treat the taskUid as the receipt for a write: if a read depends on that write, poll the task to a terminal state before reading, and never assume submission order equals completion order.

## Related Concepts
- The Task Queue as the Source of Truth for Writes
- When Search Must Be Consistent: Read-Your-Writes, Task Waiting, and the UX of Eventual Visibility

## Diagram
```mermaid
flowchart TD
    A[Submit write request] --> B[HTTP 202 with taskUid]
    B --> C[Poll GET tasks uid]
    C --> D{Status succeeded}
    D -->|No| C
    D -->|Yes| E[Search sees new data]
    B --> F[Batch writes separate tasks]
    F --> G[Collect all taskUids]
    G --> H[Wait for last task]
```
