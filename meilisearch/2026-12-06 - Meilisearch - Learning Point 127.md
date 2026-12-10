---
title: "2026-12-06 - Meilisearch - Learning Point 127"
tags:
  - learning
  - meilisearch
created: 2026-12-06
---

# Reading a Meilisearch Task: The Anatomy of an Async Write

## English

Every write to Meilisearch — adding documents, updating settings, deleting an index, swapping indexes — returns a task object rather than the result itself. The HTTP response to a write is typically a 202 Accepted with a body containing a `taskUid` and a status of `enqueued`. That single fact changes how you write client code: you cannot assume that because the POST returned, the data is searchable. The task then moves through `enqueued` → `processing` → `succeeded` or `failed`, and only at `succeeded` is the change visible to search. This is why the pattern "write then immediately query" can look flaky in tests: you are racing the queue.

The task object is rich enough to be a debugging tool. It carries the task `uid`, the `type` (for example `documentAdditionOrUpdate`, `settingsUpdate`, `indexSwap`), the target `indexUid`, a `status`, timestamps for `enqueuedAt`, `startedAt`, and `finishedAt`, and a `details` object describing what was touched (how many documents received, which settings changed). When a task fails, the `error` object tells you the error `code`, `message`, `type`, and `link` to documentation — this is often more informative than the HTTP error you would get from a synchronous API, because the failure happened deep in the indexing engine, not at the HTTP layer.

You have two ways to wait. The simplest is to poll the task endpoint with the `taskUid` until status is terminal. The more efficient way is the wait-for-task behavior offered by official SDKs, which polls with backoff for you, or the `waitForTask` helper in some clients. At the HTTP level, the endpoints are `GET /tasks/{uid}` for a single task and `GET /tasks` for a list, which supports filtering by status, type, or index — useful for building a dashboard or for asserting in a test that no tasks are stuck. Because the queue is the source of truth for writes, a task that is `enqueued` for a long time usually means an earlier long-running task is blocking it: the queue processes tasks in order, and one slow settings update delays everything behind it.

A practical implication is batching. If you send a thousand individual document additions, you create a thousand tasks, each with its own overhead. Sending documents in batches creates fewer, larger tasks that the engine can process more efficiently. Similarly, if you need a sequence of operations to be visible together, enqueue them and wait on the last one — but understand that ordering within the queue is the guarantee, not simultaneity.

Think of the task queue as a receipt printer at a busy counter. The receipt says your order was taken; it does not say your food is ready. Reading the receipt (the task object) tells you what you ordered, when it was accepted, and — eventually — whether the kitchen succeeded or failed and why. Good client code treats the receipt as the interface, waits for the terminal state when it matters, and never assumes that a returned 202 means the search index has already changed.

## 中文

每一次對 Meilisearch 的寫入——新增檔案、更新設定、刪除索引、交換索引——回傳的都是一個任務物件，而不是結果本身。寫入的 HTTP 回應通常是 202 Accepted，body 裡有 `taskUid`，狀態為 `enqueued`。單單這件事就改變了你寫客戶端程式的方式：你不能假設 POST 回來了，資料就能被搜尋。任務接著會經過 `enqueued` → `processing` → `succeeded` 或 `failed`，只有在 `succeeded` 時，變更才對搜尋可見。這就是為什麼「寫入後立刻查詢」在測試裡看起來時好時壞：你在跟佇列賽跑。

任務物件資訊豐富到可以當除錯工具。它帶有任務 `uid`、`type`（例如 `documentAdditionOrUpdate`、`settingsUpdate`、`indexSwap`）、目標 `indexUid`、`status`、`enqueuedAt`、`startedAt`、`finishedAt` 等時間戳，以及一個 `details` 物件描述動了什麼（收到幾份檔案、哪些設定被改）。當任務失敗時，`error` 物件會告訴你錯誤 `code`、`message`、`type`，以及指向檔案的 `link`——這往往比同步 API 會給你的 HTTP 錯誤更有用，因為失敗發生在索引引擎深處，而不是在 HTTP 層。

你有兩種等待方式。最簡單的是用 `taskUid` 輪詢任務端點，直到狀態進入終態。更有效率的是官方 SDK 提供的 wait-for-task 行為，它幫你帶退避地輪詢，或某些客戶端中的 `waitForTask` 輔助函式。在 HTTP 層面，端點是 `GET /tasks/{uid}` 取單一任務、`GET /tasks` 取列表，後者支援依狀態、型別或索引過濾——對建儀錶板或在測試中斷言沒有任務卡住很有用。因為佇列是寫入的真相來源，一個長時間停在 `enqueued` 的任務通常意味著前面有個長時間執行的任務在擋它：佇列依序處理任務，一個慢的設定更新會延遲它後面的一切。

一個實務上的推論是批次化。如果你送出上千筆個別的檔案新增，你就建立上千個任務，每個都有自己的開銷。把檔案分批送出會建立較少、較大的任務，引擎能更有效率地處理。同樣地，如果你需要一連串操作一起可見，就把它們排入佇列並等待最後一個——但要理解，佇列保證的是順序，不是同時性。

把任務佇列想成忙碌櫃檯上的收據印表機。收據說你的訂單已被接下；它沒說你的餐點好了。讀收據（任務物件）會告訴你點了什麼、何時被接受，以及——最終——廚房是成功還是失敗、為什麼。好的客戶端程式碼把收據當成介面，在重要時等待終態，並且從不假設回傳的 202 代表搜尋索引已經改變。

## Key Takeaway

Every write returns a task receipt, not a result; poll or wait for the terminal status before assuming the change is searchable, and batch to keep the queue short.

## Related Concepts
- The task queue as source of truth
- Read-your-writes and eventual visibility

## Diagram
```mermaid
flowchart TD
    A[Client sends write request] --> B[HTTP 202 Accepted]
    B --> C[Task object returned with taskUid and enqueued status]
    C --> D[Task status enqueued]
    D --> E[Task status processing]
    E --> F[Task status succeeded]
    E --> G[Task status failed]
    F --> H[Change visible to search]
    G --> I[Error object with code message type link]
    C --> J[Poll GET tasks uid or waitForTask]
    J --> E
```
