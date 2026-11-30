---
title: "2026-11-26 - Meilisearch - Learning Point 96"
tags:
  - learning
  - meilisearch
created: 2026-11-26
---

# The Cancel and Delete Task Endpoints: Controlling Work You Already Queued

## English

Because Meilisearch processes writes asynchronously through a task queue, every mutation you send returns a task identifier rather than a completed result. That queue is not a passive log: the HTTP API exposes endpoints that let you cancel tasks, and delete a task record that has already finished. These two operations look similar but mean very different things, and confusing them is a common source of operational surprises.

Cancellation applies to tasks that are still `enqueued` *or* already `processing` — the endpoint is documented as cancelling 'enqueued and/or processing' tasks. If the worker has not picked the task up yet, it will never run; if it is already running, the cancel request is accepted but is not guaranteed to interrupt it immediately. This is genuinely useful during a large import: if you realise your batch has a bad field mapping halfway through, you can cancel the remaining tasks before they touch the index. Note that `POST /tasks/cancel` requires at least one filter — pass `?uids=…` (or `statuses`, `indexUids`, `types`, `batchUids`) — otherwise the API rejects the call with `missing_task_filters`.

Deleting a task is different. It removes the record of a finished task from the task history, which is mostly a housekeeping operation. The effect of the task on your index remains. Deleting a task does not undo it. If you added a thousand documents and then delete the task record, the documents are still in the index; you would need to delete those documents with a separate delete-documents task. Thinking of task deletion as an undo button is a category error, and it is worth internalising early.

There are also bulk controls: you can cancel multiple tasks by filter (for example, all enqueued tasks of a certain type) rather than one UID at a time. This matters when a runaway script has queued thousands of writes and you need to stop the bleeding quickly. The filter-based cancel endpoint accepts the same filter syntax used elsewhere in the API, so you can target, say, all pending document additions to a particular index UID.

A practical workflow: after issuing a large batch, poll the task statuses, and if something looks wrong, cancel by filter before the queue drains. Once tasks are finished, use the delete endpoint periodically to keep the task history from growing without bound, because task records themselves consume disk and clutter your monitoring. Cancel is a control surface; delete is a broom. Keeping them straight is the difference between stopping a mistake and merely forgetting it.

## 中文

由於 Meilisearch 透過任務佇列（task queue）非同步處理寫入，你送出的每個變更都會回傳一個任務識別碼，而不是已完成的結果。這個佇列不是被動的日誌：HTTP API 提供了端點，讓你可以取消（cancel）任務，以及刪除（delete）已經完成的任務記錄。這兩個操作看似相似，意義卻大不相同，混淆它們是操作上意外的常見來源。

取消可以套用於狀態仍然是 `enqueued` **或者**已經是 `processing` 的任務——官方文件寫的是取消「enqueued and/or processing」的任務。若工作執行緒（worker）尚未取走它，它就永遠不會執行；如果已經在處理，取消請求會被接受，但並不保證可以即時中止。這在大批匯入時確實有用：如果你匯入到一半才發現批次有錯誤的欄位對應，可以在剩餘任務碰到索引之前取消它們。另外，`POST /tasks/cancel` 至少要帶一個篩選條件（例如 `?uids=…`，或者 `statuses`、`indexUids`、`types`、`batchUids`），否則 API 會以 `missing_task_filters` 拒絕。非同步設計意味著總有一個時間窗，但那是時間窗，不是開關。

刪除任務則不同。它把已完成任務的記錄從任務歷史中移除，主要屬於日常清理。任務對索引造成的效果依然存在。刪除任務並不會撤銷它。如果你加入了一千份檔案然後刪除該任務記錄，檔案仍在索引中；你需要另一個刪除檔案的任務才能真正移除它們。把任務刪除當成復原按鈕是範疇錯誤，值得及早內化。

此外還有批次控制：你可以依篩選條件（例如某種型別的全部排隊任務）一次取消多個任務，而不必逐個 UID 處理。當一個失控的指令碼已排入數千筆寫入、你需要迅速止血時，這就很重要。以篩選條件取消的端點接受 API 其他部分使用的同一套篩選語法，因此你可以針對例如某個索引 UID 的全部待處理檔案新增任務。

實務流程：送出大批次後輪詢任務狀態，若發現不對勁，就在佇列排空之前依篩選條件取消。任務完成後，定期使用刪除端點，避免任務歷史無限增長，因為任務記錄本身會佔用磁碟並幹擾監控。取消是控制面，刪除是掃帚。分清兩者，就是「制止錯誤」與「只是忘記錯誤」之間的差別。

## Key Takeaway

Task cancellation stops queued work before it runs, while task deletion only forgets a finished task and never undoes its effect on the index.

## Related Concepts
- The Task Queue as the Source of Truth for Writes
- Keeping the Index in Sync: Tasks, Batching, and Asynchronous Writes

## Diagram
```mermaid
flowchart TD
    A[Client sends mutation] --> B[Task queued with UID]
    B --> C[Task waiting in queue]
    C --> D{Task started processing}
    D -->|No| E[Cancel endpoint marks cancelled]
    E --> F[Task never runs]
    D -->|Yes| G[Task finishes and affects index]
    G --> H[Delete endpoint removes record only]
    H --> I[Index effect remains]
```
