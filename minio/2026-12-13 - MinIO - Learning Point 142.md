---
title: "2026-12-13 - MinIO - Learning Point 142"
tags:
  - learning
  - minio
created: 2026-12-13
---

# The Bucket as a Unit of Notification: Event Fan-Out, Durable Queues, and the Exactly-Once Illusion

## English

Bucket notifications look like a simple feature — point a bucket at a webhook, get a JSON blob when something happens — but the bucket-level configuration is really a small message-routing system, and understanding its shape prevents a whole class of production surprises. A notification configuration is a set of rules attached to one bucket; each rule names a target (a webhook, an AMQP, Kafka, NATS, or Redis endpoint) and a set of event types (created, removed, accessed, and their finer-grained variants). Multiple rules can match the same event, which means a single PUT can produce several deliveries to several different consumers.

The first surprise is that delivery is at-least-once, not exactly-once. MinIO persists events to an internal queue before attempting delivery, retries with backoff when a target is unreachable, and may re-deliver an event whose acknowledgement was lost. Any consumer must therefore be idempotent: key your processing on the object's key plus its version or ETag, and treat a duplicate as a no-op. Consumers that increment a counter or send an email on every event will eventually double-count.

The second surprise is ordering. Events for the same object are generally produced in the order the operations happened, but the delivery path through retries and multiple targets means the order a consumer observes is not guaranteed. A `s3:ObjectCreated:Put` followed quickly by `s3:ObjectRemoved:Delete` can arrive at your webhook in either order if the first delivery had to be retried. Design consumers to be tolerant of out-of-order state, or to reconcile by re-reading the object's current state rather than trusting the event payload alone.

The third surprise is backpressure. If a target is down for a long time, events accumulate in the internal queue; when the queue fills, MinIO has to decide what to do, and the practical answer is that events can be dropped rather than blocking writes. This is the right trade-off — you do not want object storage to stop accepting PUTs because a downstream service is unhealthy — but it means notifications are a hint, not a ledger. For anything that must not be lost, pair notifications with a periodic reconciliation sweep that lists the bucket and compares against your consumer's own state.

Finally, remember that the notification configuration is per bucket and lives with the bucket's other configuration. Copying objects between buckets does not copy the notification rules, and a bucket restored from a backup may come back without them. Keep the configuration in your infrastructure-as-code alongside the bucket definition, and treat a missing rule as a silent outage rather than a cosmetic issue.

## 中文

Bucket 通知看起來只是個簡單功能——把一個 bucket 指向某個 webhook，有事發生時就收到一段 JSON——但 bucket 層面的設定其實是一套小型的訊息路由系統，理解它的形狀可以避免一整類的生產事故。通知設定是附屬於單一 bucket 的一組規則；每條規則指定一個目標（webhook、AMQP、Kafka、NATS 或 Redis 端點）以及一組事件型別（建立、移除、存取，以及它們更細緻的變體）。多條規則可以命中同一個事件，這意味著一次 PUT 可能對好幾個不同的消費者產生好幾次投遞。

第一個意外是投遞是「至少一次」而非「恰好一次」。MinIO 在嘗試投遞之前會先把事件持久化到內部佇列，當目標不可達時會以退避方式重試，也可能重新投遞一個確認遺失的事件。因此任何消費者都必須是冪等的：以物件的 key 加上它的版本或 ETag 作為處理的鍵，並把重複視為無操作。每收到一個事件就遞增計數器或寄一封 email 的消費者，遲早會重複計算。

第二個意外是順序。同一個物件的事件一般按操作發生的順序產生，但經過重試和多目標的投遞路徑，消費者觀察到的順序並不保證。一個 `s3:ObjectCreated:Put` 緊接著一個 `s3:ObjectRemoved:Delete`，如果第一次投遞需要重試，兩者可能以任意順序到達你的 webhook。設計消費者時要能容忍狀態亂序，或者以重新讀取物件的當前狀態來對帳，而不是隻信任事件載荷。

第三個意外是背壓。如果某個目標長時間掛掉，事件會在內部佇列中累積；當佇列滿了，MinIO 必須決定怎麼辦，而實際的答案是事件可能被丟棄，而不是阻塞寫入。這是正確的取捨——你不會希望物件儲存因為下游服務不健康就停止接受 PUT——但這也意味著通知只是提示，不是帳本。對於任何絕不能遺失的東西，請把通知搭配一個週期性的對帳掃描，列出 bucket 並與消費者自己的狀態比對。

最後，記住通知設定是逐 bucket 的，並且與該 bucket 的其他設定放在一起。在 bucket 之間複製物件不會複製通知規則，而從備份還原的 bucket 回來時可能沒有這些規則。請把設定和 bucket 定義一起放進你的基礎設施即程式碼（infrastructure-as-code）中，並把缺失的規則視為一次靜默故障，而不是外觀問題。

## Key Takeaway

Bucket notifications are an at-least-once, possibly out-of-order, droppable hint stream, so make consumers idempotent and back them with periodic reconciliation.

## Related Concepts
- At-least-once delivery semantics
- Idempotent consumers

## Diagram
```mermaid
flowchart TD
    A[Bucket Event Occurs] --> B[Rules Match Event]
    B --> C[Event Persisted to Queue]
    C --> D[Delivery Attempt to Target]
    D --> E{Ack Received}
    E -->|no| F[Retry with Backoff]
    F --> D
    E -->|yes| G[Target Consumes Event]
    B --> H[Other Matching Rules]
    H --> D
```
