---
title: "2026-12-04 - MinIO - Learning Point 114"
tags:
  - learning
  - minio
created: 2026-12-04
---

# The Object Store as a Message Bus: Using MinIO to Decouple Producers and Consumers

## English

Most people think of object storage as a place to dump files, but MinIO can also act as a durable handoff point between services. A producer writes an object into a bucket, and a consumer polls that bucket (or listens to a notification) and picks up the work. Because objects are immutable once written and because PUT is atomic — the object either exists in full or not at all — you get a natural "commit" boundary that a shared filesystem or a database row cannot easily give you. The producer does not need to know who consumes the file, how many consumers there are, or whether they are running right now.

This pattern shows up constantly in real systems. A nightly job uploads a CSV of new orders to `incoming/`, and a worker process lists that prefix every minute, moves each file to `processing/`, transforms it, and writes results to `done/`. The move is a server-side copy plus a delete, so the worker's state is visible to anyone who looks at the bucket. If the worker crashes mid-batch, the file is still in `processing/` and a supervisor can requeue it. Nothing is lost because the object store is the queue.

The catch is that listing a bucket is not a blocking read. There is no `pop` operation — you call `ListObjectsV2` with a prefix and a delimiter, get a page of keys, and decide what to do. That means polling, which costs requests and adds latency. MinIO's bucket notifications (configured as a target plus a rule) can push events to a webhook, Kafka, or AMQP broker, which turns the poll into a push. But notifications are delivered at least once and sometimes out of order, so consumers must be idempotent — writing the same output twice must produce the same result.

A second catch is that object keys sort lexicographically, not by time. If you name files `order-2024-03-01.csv`, listing gives you chronological order for free. If you name them `order-<uuid>.csv`, you cannot tell old from new by listing alone; you need the `Last-Modified` field from each HEAD, or you need to encode a timestamp in the key. Teams that get this wrong end up scanning the whole bucket to find the newest file, which is exactly the kind of load that a proper queue would have avoided.

The pattern is not a replacement for a real message broker when you need sub-second latency, strict ordering, or per-message acknowledgment. It is excellent when you need durable, cheap, replayable handoffs of large payloads — the file itself is the message, and the bucket is the log. Think of it as a mailbox with very large envelopes: slow to check, but you never lose a letter.

## 中文

多數人以為物件儲存只是用來堆放檔案的地方，但 MinIO 亦可以充當服務之間的持久交接點。生產者把物件寫入 bucket，消費者則輪詢該 bucket（或監聽通知）並接手工作。由於物件一旦寫入便不可變，而且 PUT 是原子操作——物件要麼完整存在，要麼完全不存在——你便得到一個天然的「提交」邊界，這是共享檔案系統或資料庫的一行記錄難以提供的。生產者毋須知道誰會消費這個檔案、有多少個消費者，或者它們此刻是否正在執行。

這個模式在真實系統中屢見不鮮。一個每晚執行的任務把新訂單的 CSV 上傳到 `incoming/`，而一個 worker 程序每分鐘列出該字首，把每個檔案移到 `processing/`、轉換它，再把結果寫到 `done/`。這個「移動」其實是伺服器端複製加刪除，所以 worker 的狀態對任何檢視 bucket 的人都是可見的。如果 worker 在一批處理中途崩潰，檔案仍然留在 `processing/`，監督程序可以把它重新排隊。因為物件儲存本身就是佇列，所以什麼都不會丟失。

陷阱在於：列出 bucket 並不是阻塞式讀取。沒有 `pop` 操作——你呼叫 `ListObjectsV2` 並帶上字首和分隔符，取得一頁 key，再決定怎樣做。這意味著輪詢，會消耗請求並增加延遲。MinIO 的 bucket 通知（由一個 target 加一條規則組成）可以把事件推送到 webhook、Kafka 或 AMQP broker，把輪詢變成推送。但通知是「至少一次」送達，而且有時會亂序，所以消費者必須具備冪等性——同一份輸出寫兩次必須產生相同結果。

第二個陷阱是：物件 key 是按字典序排序，而不是按時間排序。如果你把檔案命名為 `order-2024-03-01.csv`，列出時便自然得到時間順序。如果你命名為 `order-<uuid>.csv`，單靠列出無法分辨新舊；你需要對每個 key 做 HEAD 取得 `Last-Modified`，或者把時間戳編碼進 key 裡。搞錯這一點的團隊最終會掃描整個 bucket 去尋找最新的檔案，這正是正規佇列本來可以避免的負載。

當你需要亞秒級延遲、嚴格順序或逐訊息確認時，這個模式不能取代真正的訊息代理。但當你需要對大型 payload 做持久、便宜、可重放的交接時，它非常出色——檔案本身就是訊息，bucket 就是日誌。把它想像成一個信封非常大的信箱：檢查起來很慢，但你永遠不會丟失一封信。

## Key Takeaway

MinIO can serve as a durable, replayable handoff point between services, but only if you design keys for ordering and make consumers idempotent, because notifications are at-least-once and listing is not a queue pop.

## Related Concepts
- Bucket notifications
- Idempotent consumers

## Diagram
```mermaid
flowchart TD
    A[Producer writes object] --> B[Bucket prefix incoming]
    B --> C[Consumer polls list]
    B --> D[Notification push]
    C --> E[Move to processing]
    D --> E
    E --> F[Transform object]
    F --> G[Write to done]
    E --> H[Crash requeue]
    H --> E
```
