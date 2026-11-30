---
title: "2026-12-01 - MinIO - Learning Point 93"
tags:
  - learning
  - minio
created: 2026-12-01
---

# The Slow Consumer Problem: Backpressure and Retry Semantics in MinIO Event Delivery

## English

MinIO's bucket notification system is a push pipeline: when an object is created or removed, the server writes an event to an internal persistent queue and a background worker drains that queue toward your configured targets (webhook, AMQP, Kafka, NATS, Redis, Elasticsearch). The queue is the crucial buffer. If your webhook endpoint is slow — say it takes 800 ms to acknowledge each POST — the drain rate falls below the arrival rate during a burst, and the queue grows. MinIO persists this queue on disk under the internal metadata directory, so a restart does not lose undelivered events, but the queue is finite in practice: it competes for space and I/O with real object data, and a persistently full queue is an operational signal, not a silent fact.

Delivery is at-least-once. If MinIO sends an event and your endpoint processes it but the HTTP response is lost on the way back, MinIO will retry. Your consumer must therefore be idempotent: key your processing on the event's identity (the bucket, object key, version ID, and sequencer/event ID fields in the payload) rather than on 'I received a POST, so do the thing'. A common bug is a webhook handler that increments a counter or appends a row for every delivery, producing duplicates during any network hiccup.

Retries are not infinite and they are not instant. MinIO retries failed deliveries with backoff, and after a configured number of attempts the event is dropped from the queue — it does not sit there forever waiting for your endpoint to come back. This means a target that is down for an hour during a bulk load can silently lose events for that window. The practical defence is to treat the notification stream as a hint, not a ledger: run a periodic reconciliation job that lists objects modified since the last watermark and repairs anything the stream missed.

Ordering is also not guaranteed. Events for the same object can arrive out of order, and events across objects interleave freely. If your pipeline assumes 'created' always precedes 'deleted', it will eventually be wrong. Design consumers to be state-tolerant: apply the latest state carried in the event, or compare timestamps and version IDs rather than assuming sequence.

Finally, watch the fan-out cost. A single bucket can have multiple notification targets, and each matching event is delivered to each one independently. Adding a third target triples the delivery work for the same write traffic. When notification latency starts to matter, the fix is usually architectural — a durable message broker as the single target, with your real consumers reading from the broker — rather than tuning MinIO itself.

## 中文

MinIO 的 bucket 通知系統是一條推送管道：當物件被建立或刪除時，伺服器會把事件寫入內部的持久化佇列，並由背景 worker 把佇列排空、送往你設定的 target（webhook、AMQP、Kafka、NATS、Redis、Elasticsearch）。這個佇列就是關鍵的緩衝區。假設你的 webhook 端點很慢——每個 POST 要 800 毫秒才回應——那麼在流量爆發時，排空速度低於到達速度，佇列就會膨脹。MinIO 會把這個佇列持久化在內部 metadata 目錄下的磁碟上，所以重啟不會丟失未送達的事件；但佇列在實務上是有限的：它會與真正的物件資料爭奪空間和 I/O，而佇列長期爆滿是一個營運訊號，不是一件靜悄悄的事實。

送遞語意是 at-least-once（至少一次）。如果 MinIO 送出事件、你的端點也處理了，但 HTTP 回應在回程中遺失，MinIO 就會重試。因此你的消費者必須是冪等的：以事件本身的身分（payload 中的 bucket、object key、version ID，以及 sequencer／event ID 欄位）作為處理的鍵，而不是「我收到一個 POST，所以去做那件事」。常見的 bug 是 webhook handler 每收到一次送遞就遞增計數器或插入一列，結果在任何網路抖動時就產生重複。

重試不是無限的，也不是即時的。MinIO 會以退避方式重試失敗的送遞，並在達到設定的嘗試次數後把事件從佇列丟棄——它不會永遠躺在那裡等你恢復。這意味著：若某個 target 在一次大量載入期間掛掉一小時，那一小時內的事件可能就這樣悄悄消失了。實務上的防禦是把通知流當成提示（hint），而不是帳本（ledger）：定期跑一個對帳工作，列出上次水位之後被修改過的物件，修補串流漏掉的東西。

順序同樣沒有保證。同一個物件的事件可能亂序到達，不同物件之間的事件也會自由交錯。如果你的管道假設「created 一定先於 deleted」，它總有一天會出錯。請把消費者設計成能容忍狀態：套用事件攜帶的最新狀態，或比較時間戳與 version ID，而不是假設次序。

最後，注意 fan-out 成本。同一個 bucket 可以有多個通知 target，每個符合條件的事件都會獨立送到每一個 target。加第三個 target，等於對同樣的寫入流量做三倍的送遞工作。當通知延遲開始成為問題時，解法通常是架構性的——用一個持久化的訊息 broker 作為唯一 target，讓真正的消費者從 broker 讀取——而不是去調校 MinIO 本身。

## Key Takeaway

Treat bucket notifications as an at-least-once hint stream with a finite retry budget, and make every consumer idempotent plus reconciled by a periodic listing job.

## Related Concepts
- At-least-once delivery
- Idempotent event consumers

## Diagram
```mermaid
flowchart TD
    A[Object Created or Removed] --> B[Event Written to Persistent Queue]
    B --> C[Background Worker Drains Queue]
    C --> D[Target Endpoint Slow or Down]
    D --> E[Queue Grows on Disk]
    C --> F[Delivery Attempt to Target]
    F --> G[Retry with Backoff]
    G --> H[Event Dropped After Max Attempts]
    E --> I[Reconciliation Job Lists Objects]
```
