---
title: "2026-12-07 - MinIO - Learning Point 123"
tags:
  - learning
  - minio
created: 2026-12-07
---

# The Object Store as a Handoff Point: Passing Large Payloads Between Services Without Copying Them

## English

A common pattern in distributed systems is that service A produces a large artifact (a database dump, a video transcode, a model checkpoint) and service B needs to consume it. The naive approach is to send the bytes through a message queue or an HTTP call, which means the bytes travel twice: once from A into the broker, once from the broker into B, and the broker has to buffer megabytes or gigabytes it does not care about. Object storage gives you a different shape: A writes the object once, then sends a tiny message containing only the bucket, key, and maybe a checksum. B reads the object directly. The bytes move from A to the store and from the store to B, but the message bus only ever carries a pointer.

The critical design question is not 'can I do this' but 'who is allowed to read the pointer'. If A and B are separate services with separate credentials, B needs its own read permission on that bucket or key prefix. This is where a presigned URL becomes a handoff token: A can generate a time-limited URL scoped to a single object and put it in the message, so B never needs standing credentials. The trade-off is that the URL is now a bearer token travelling through your queue and logs, so it should be short-lived and scoped to exactly one key, not to a prefix.

A subtler issue is lifecycle. The pointer is cheap to send but the object it points to costs money and space. If B is slow, crashes, or is decommissioned, the object lingers. A common fix is to give the handoff bucket a lifecycle rule that expires objects after a window comfortably longer than the slowest expected consumer, and to make the consumer idempotent so a redelivered message that re-reads the same key is harmless. This is why the object key often embeds a content hash or a UUID rather than a human-readable name: re-reading the same key must mean re-reading the same bytes.

There is also a failure mode around partial visibility. If A writes the object and then publishes the message, a consumer might see the message before the write is fully durable — usually not an issue because a successful PUT is the durability signal, but it becomes real if A publishes first and writes second, or if A writes asynchronously in the background. The rule of thumb is: publish after the PUT returns success, never before, and include the checksum in the message so B can verify it got the bytes A intended rather than a stale version from a previous attempt.

Finally, think about what this pattern costs in requests. Every handoff is at minimum one PUT, one GET, and often a HEAD to check existence or size. For a pipeline doing millions of small handoffs, those request counts dominate the bill far more than the stored bytes. For large, infrequent handoffs, the pattern is close to free. The shape of your workload — many small messages or few large ones — should decide whether the pointer-in-a-queue pattern is elegant or expensive.

## 中文

分散式系統有一個很常見的模式：服務 A 產生一份大型產物（資料庫傾印、影片轉檔結果、模型檢查點），而服務 B 需要消費它。最天真的做法是把位元組直接塞進訊息佇列或 HTTP 呼叫，這代表位元組要旅行兩次：一次由 A 進 broker，一次由 broker 進 B，而 broker 必須緩衝它根本不在乎的數百 MB 或數 GB。物件儲存給你另一種形狀：A 只寫入一次物件，然後送出一則極小的訊息，裡面只有 bucket、key，也許再加一個 checksum。B 直接去讀那個物件。位元組從 A 到儲存、再從儲存到 B，但訊息匯流排永遠只搬一個指標。

關鍵的設計問題不是「我做不做得到」，而是「誰有權讀這個指標」。如果 A 和 B 是各自擁有憑證的獨立服務，B 就必須對該 bucket 或該 key 前綴有自己的讀取權限。這正是 presigned URL 變成「交接令牌」的地方：A 可以產生一個有時效、只針對單一物件的 URL 放進訊息裡，B 就完全不需要長期憑證。代價是這個 URL 現在是一個 bearer token，會流經你的佇列與日誌，所以它應該短命，而且只綁定一個 key，不要綁定整個前綴。

更微妙的問題是生命週期。指標很便宜，但它指向的物件要花錢、佔空間。如果 B 很慢、崩潰或被下線，物件就會殘留。常見的解法是給這個交接用的 bucket 一條生命週期規則，在「最慢預期消費者所需時間」再加一段安全邊界之後過期；同時讓消費者具備冪等性，這樣訊息重送、重讀同一個 key 也無害。這就是為什麼物件 key 常常嵌入內容雜湊或 UUID，而不是人類可讀的名字：重讀同一個 key 必須代表重讀同一批位元組。

還有一種失敗模式與「部分可見性」有關。如果 A 先寫物件再發訊息，消費者可能還沒看到完整寫入就收到訊息——通常不是問題，因為 PUT 成功本身就是持久性訊號；但如果 A 先發訊息後寫入，或 A 在背景非同步寫入，問題就真的會發生。經驗法則是：在 PUT 回傳成功之後才發佈訊息，絕不提前；並在訊息裡帶上 checksum，讓 B 能驗證它拿到的是 A 這次意圖寫入的位元組，而不是上一次嘗試留下的舊版本。

最後，想想這個模式在請求數上的成本。每一次交接至少是一次 PUT、一次 GET，還常常加一次 HEAD 來確認存在或大小。對於每天做幾百萬次小型交接的管線，這些請求數對帳單的影響遠大於實際儲存的位元組。對於大型、不頻繁的交接，這個模式幾乎免費。你的工作負載形狀——很多小訊息還是少數大訊息——應該決定「把指標放進佇列」這個模式是優雅還是昂貴。

## Key Takeaway

Object storage turns large-payload handoffs into pointer-passing, but the design work moves to scoping credentials, bounding object lifetime, and publishing only after the write is durable.

## Related Concepts
- Presigned URLs
- Bucket notification and event delivery

## Diagram
```mermaid
flowchart TD
    A[Producer Service] -->|writes object| B[Object Store Bucket]
    A -->|sends pointer| C[Message Bus]
    C -->|delivers pointer| D[Consumer Service]
    D -->|reads object| B
    A -->|issues presigned URL| C
    B -->|lifecycle expiry| E[Object Expired]
    D -->|idempotent retry| B
```
