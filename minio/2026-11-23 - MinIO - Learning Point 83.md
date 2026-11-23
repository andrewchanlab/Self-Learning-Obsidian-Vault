---
title: "2026-11-23 - MinIO - Learning Point 83"
tags:
  - learning
  - minio
created: 2026-11-23
---

# The Bucket Notification Queue: Why Events Are Delivered At Least Once and Sometimes Out of Order

## English

MinIO can emit an event every time an object is created, removed, or accessed, and route those events to a target: an AMQP broker, a Kafka topic, an MQTT broker, a Redis stream, a webhook, or an S3-compatible endpoint. This is powerful — it lets you trigger thumbnailing, virus scanning, or index updates the moment a file lands — but the delivery semantics are not what most people assume. Events are delivered at least once, which means duplicates are possible, and they are not guaranteed to arrive in the order the operations happened.

Why duplicates? The event has to be written somewhere before it can be delivered. MinIO persists events to a queue on disk (in the internal metadata store) and a background process drains that queue to the configured target. If MinIO crashes after sending an event but before marking it as delivered, the event will be sent again on restart. If the target acknowledges slowly or times out, the same event may be retried. The system prefers to risk a duplicate over risking a lost event, because a lost event means an object that never gets processed and no one notices.

Why out of order? Multiple objects can be written concurrently, and the queue is drained by workers that may run in parallel. Two events for the same key — say an initial PUT and a subsequent overwrite — can be handed to different workers and reach the target in either order. Similarly, an event for a large object that finished uploading at time T might be queued behind events for smaller objects that finished later, if the queue is deep. The timestamps inside the event payload reflect when the operation happened, not when the event was delivered, so consumers should use those timestamps rather than arrival order to reason about sequence.

The practical implication is that every consumer must be idempotent. Processing the same 'object created' event twice should produce the same result as processing it once — typically by keying on the bucket, object key, version ID, and event type, and by checking whether the downstream work has already been done. A thumbnail generator that overwrites its output is naturally idempotent; a system that appends a row to a database for every event is not, and will accumulate duplicates under retry.

There is also a backpressure story. If the target is down or slow, events accumulate in the queue rather than being dropped, which is good for durability but bad for disk usage. A target that is unreachable for a long period will grow the queue until either it recovers or the disk fills. Monitoring queue depth is therefore part of operating notifications, not an afterthought. And because the queue lives on the same drives as your data, a full disk caused by a stuck notification target can affect object writes too — one more reason to alert on queue growth before it becomes a storage problem.

## 中文

MinIO 可以在每次物件被建立、移除或存取時發出事件，並把這些事件路由到某個目標：AMQP broker、Kafka topic、MQTT broker、Redis stream、webhook，或 S3 相容端點。這很強大——它讓你能在檔案落地的瞬間觸發縮圖、病毒掃描或索引更新——但投遞語意並不是大多數人以為的那樣。事件是「至少一次」投遞，意味著可能出現重複，而且不保證按操作發生的順序抵達。

為什麼會重複？事件必須先寫到某處才能投遞。MinIO 把事件持久化到磁碟上的佇列（在內部 metadata 儲存中），再由背景程式把佇列排空送到設定的目標。如果 MinIO 在送出事件之後、標記為已投遞之前當機，重啟後該事件會再送一次。如果目標確認得很慢或逾時，同一事件可能被重試。系統寧願冒重複的風險，也不願冒遺失事件的風險，因為遺失事件意味著某個物件永遠不會被處理，而且沒有人會發現。

為什麼會亂序？多個物件可以並行寫入，而佇列是由可能並行執行的工作者排空的。同一個 key 的兩個事件——比如一次初始 PUT 和之後的覆寫——可能被交給不同工作者，以任意順序抵達目標。同樣地，一個在時間 T 完成上傳的大物件事件，若佇列很深，可能排在較晚完成的小物件事件之後。事件 payload 內的時間戳反映的是操作發生的時間，而不是事件投遞的時間，所以消費者應該用那些時間戳、而不是抵達順序來判斷先後。

實務上的含意是：每個消費者都必須是冪等的（idempotent）。同一則「物件已建立」事件處理兩次，結果應與處理一次相同——通常是以 bucket、object key、version ID 和事件型別作為鍵，並檢查下游工作是否已完成。一個會覆寫輸出的縮圖產生器天生就是冪等的；一個每收到事件就往資料庫追加一列的系統則不是，在重試之下會累積重複資料。

還有一個背壓（backpressure）的故事。如果目標掛掉或很慢，事件會堆積在佇列裡而不是被丟棄，這對耐用性是好事，但對磁碟用量是壞事。目標長時間不可達會讓佇列不斷長大，直到它恢復或磁碟被塞滿。因此監控佇列深度是營運通知功能的一部分，而不是事後補救。而且因為佇列與你的資料放在同一批磁碟上，一個卡住的通知目標所造成的滿碟，也可能影響物件寫入——這是另一個要在佇列成長變成儲存問題之前就發出告警的理由。

## Key Takeaway

Bucket notifications are at-least-once and unordered, so consumers must be idempotent and should sequence work by the event's own timestamp, not by arrival order.

## Related Concepts
- Idempotency
- Backpressure and queue depth

## Diagram
```mermaid
flowchart TD
    A[Object Operation] --> B[Event Created]
    B --> C[Persist to Disk Queue]
    C --> D[Background Workers Drain Queue]
    D --> E[Deliver to Target]
    E --> F{Target Ack}
    F -->|Success| G[Mark Delivered]
    F -->|Timeout or Crash| D
    D --> H[Parallel Workers May Reorder]
```
