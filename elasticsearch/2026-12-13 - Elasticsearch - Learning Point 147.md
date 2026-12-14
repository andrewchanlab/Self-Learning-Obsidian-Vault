---
title: "2026-12-13 - Elasticsearch - Learning Point 147"
tags:
  - learning
  - elasticsearch
created: 2026-12-13
---

# The `_bulk` Response Is a Report Card: Reading Per-Item Status Without Guessing

## English

A bulk request returns HTTP 200 even when half its items failed. That single fact trips up more teams than almost anything else in Elasticsearch. The top-level status code only tells you the bulk request was accepted; the real story lives in the `items` array, one entry per action, each with its own `status`, `_id`, and possible `error` object. If you log only the top-level response, you will happily believe you indexed a thousand documents when you actually indexed six hundred.

Each item in `items` is a small object keyed by the action name (`index`, `create`, `update`, or `delete`). Inside you find `_index`, `_id`, `status`, and — when something went wrong — an `error` object with `type` and `reason`. A `status: 201` means created, `200` means updated or no-op, `409` means a version conflict (common with `create` or optimistic concurrency), `429` means backpressure, and `400` means the document itself was rejected — usually a mapping conflict where a string was sent to a numeric field, or a `strict` mapping rejecting an unknown field.

Different statuses call for different responses. A 429 should be retried with backoff; the cluster is asking you to slow down. A 409 on a `create` action usually means the document already exists, which may be perfectly fine — it is your idempotency guard working. A 400 on a mapping conflict will never succeed on retry; retrying it just wastes bandwidth and hides the bug. A robust bulk client inspects each item, retries only the retryable ones, and surfaces the rest to a dead-letter path or log.

There is a subtlety with `update` actions: an item can report `status: 200` with a `result` of `noop`, meaning the update matched a document but changed nothing. That is not an error, but if you expected every update to change something, a flood of `noop` results is a signal that your update script or upsert condition is wrong. Similarly, `_version` increments on every successful write, and a conflict tells you two writers raced — a clue about concurrency you would otherwise miss.

The practical pattern: parse the bulk response, group items by status, retry the 429s with exponential backoff, log the 400s with the offending document, and track counts of each category over time. Treat the bulk response as a report card, not a receipt. The health of your ingestion pipeline is written in that `items` array every single time.

## 中文

一個 bulk 請求即使有一半專案失敗，也會回傳 HTTP 200。這個簡單的事實，比 Elasticsearch 裡幾乎任何其他東西都更容易讓團隊踩坑。最上層的狀態碼只告訴你 bulk 請求被接受了；真正的故事藏在 `items` 陣列裡，每個動作一個專案，各自帶有 `status`、`_id`，以及可能的 `error` 物件。如果你只記錄最上層回應，你會開心地以為索引了一千份檔案，實際上只索引了六百份。

`items` 裡每個專案都是一個小物件，以動作名稱（`index`、`create`、`update` 或 `delete`）為鍵。裡面有 `_index`、`_id`、`status`，出錯時還有帶 `type` 與 `reason` 的 `error` 物件。`status: 201` 代表已建立，`200` 代表已更新或無變化，`409` 代表版本衝突（常見於 `create` 或樂觀並行控制），`429` 代表背壓，`400` 代表檔案本身被拒絕——通常是 mapping 衝突，例如字串被送到數值欄位，或 `strict` mapping 拒絕未知欄位。

不同狀態碼需要不同應對。429 應該以指數退避重試；叢集在請你慢下來。`create` 動作的 409 通常代表檔案已存在，這可能完全沒問題——這正是你的冪等守衛在發揮作用。mapping 衝突的 400 永遠不會因為重試而成功；重試只會浪費頻寬並掩蓋 bug。健壯的 bulk 使用者端會逐項檢查，只重試可重試的，其餘送到死信路徑或日誌。

`update` 動作有個微妙之處：專案可能回報 `status: 200` 但 `result` 是 `noop`，代表更新匹配到檔案卻沒改變任何東西。這不是錯誤，但若你預期每次更新都會改變什麼，大量 `noop` 就是訊號，說明你的更新指令碼或 upsert 條件寫錯了。同樣地，每次成功寫入 `_version` 都會遞增，衝突則告訴你有兩個寫入者競爭——這是你原本會忽略的並行線索。

實務模式：解析 bulk 回應，依狀態碼分組，對 429 以指數退避重試，把 400 連同出錯檔案記錄下來，並隨時間追蹤各類別數量。把 bulk 回應當成績單，而不是收據。你的擷取管線健康狀況，每一次都寫在那個 `items` 陣列裡。

## Key Takeaway

A bulk request's top-level 200 hides per-item failures — parse the `items` array, retry only 429s, and log 400s with the offending document.

## Related Concepts
- Bulk API contract
- Idempotency and upsert pattern

## Diagram
```mermaid
flowchart TD
    A[Bulk Request Sent] --> B[Top Level HTTP 200]
    B --> C[Inspect Items Array]
    C --> D{Per Item Status}
    D -->|201 or 200| E[Success or Noop]
    D -->|429| F[Retry With Backoff]
    D -->|409| G[Conflict Check Idempotency]
    D -->|400| H[Reject Dead Letter]
    F --> C
    G --> C
```
