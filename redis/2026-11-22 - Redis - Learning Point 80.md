---
title: "2026-11-22 - Redis - Learning Point 80"
tags:
  - learning
  - redis
created: 2026-11-22
---

# Redis in the Data Pipeline: Idempotent Consumers, Dead Letters, and At-Least-Once Reality

## English

A very common architecture uses Redis Streams as a work queue: producers XADD to a stream, a group of workers XREADGROUP from a consumer group, process each message, and XACK when done. The appeal is real — consumer groups track which messages each worker has taken, pending entries list (PEL) tracks what has been delivered but not acknowledged, and XAUTOCLAIM lets a healthy worker take over messages from a worker that died. But it is easy to read this as 'exactly once' delivery, and it is not. Redis Streams give you at-least-once semantics: a message can be delivered to a worker, processed, and then the worker crashes before the XACK lands. The message stays in the PEL, gets claimed later, and is processed a second time.

The consequence is that every consumer must be idempotent — meaning processing the same message twice must produce the same end state as processing it once. The classic technique is to carry a unique message identifier in the payload and record it in a durable place (a database row, a Redis key with a TTL, a deduplication table) as part of the same transaction that applies the effect. If the ID is already present, the consumer skips the work and just XACKs. This turns a duplicate delivery into a no-op instead of a double charge, a double email, or a double inventory decrement. The dedup record must live at least as long as the message could plausibly be re-delivered — which is why a TTL on the dedup key is a design decision, not an afterthought.

A second practical issue is the pending entries list growing without bound. Every message that is delivered but never acknowledged stays in the PEL until it is claimed and acknowledged, or explicitly deleted with XACK or XDEL. If a worker dies and nobody runs XAUTOCLAIM, the PEL grows forever, memory climbs, and the stream becomes a graveyard of half-processed work. Production systems need a reaper: a periodic job that inspects XAUTOCLAIM with a minimum idle time (for example, messages idle for more than 60 seconds), claims them, and either processes them or moves them to a dead-letter stream after a retry limit. The dead-letter stream is where you park messages that keep failing, so a human can inspect them without blocking the healthy flow.

A third issue is trimming. Streams do not shrink on their own — XADD keeps appending, and even acknowledged messages remain in the stream until you trim. XADD supports MAXLEN and MINID options to cap the stream, and XTRIM does it explicitly. The safe pattern is to trim by minimum ID (MINID) based on a consumer-group's last-delivered ID, so you never delete a message that has not yet been delivered to every group. Trimming by MAXLEN is simpler but can drop messages that a slow consumer group has not yet read, which is a silent data loss. If you have multiple consumer groups on one stream, the trim boundary must be the minimum across all of them.

Finally, remember that Streams are not the only queue shape Redis offers. Lists with LPUSH/BRPOPLPUSH (or the newer LMOVE) give a simpler at-least-once queue, and the 'reliable queue' pattern uses a processing list plus a reaper that moves stuck items back. Sorted sets can act as a delayed queue by scoring messages with their scheduled time and polling with ZRANGEBYSCORE. Streams are the richest option because they give you consumer groups, pending tracking, and claim semantics in one structure — but they still live inside the same at-least-once reality, and the design work of idempotency, reaping, and trimming is yours to do regardless of which structure you choose.

## 中文

一個非常常見的架構是用 Redis Streams 當工作佇列：生產者 XADD 到一個 stream，一群 worker 從 consumer group 用 XREADGROUP 讀取、處理每則訊息、完成後 XACK。吸引力是真的——consumer group 追蹤每個 worker 取了哪些訊息，待處理專案清單（PEL）追蹤已送達但未確認的訊息，而 XAUTOCLAIM 讓健康的 worker 接手已死 worker 的訊息。但很容易把這讀成「恰好一次」送達，而它並不是。Redis Streams 給你的是至少一次語意：一則訊息可能被送達 worker、處理完成，然後 worker 在 XACK 落地前崩潰。訊息留在 PEL 裡，之後被認領，於是被處理第二次。

後果是每個消費者都必須冪等——意思同一則訊息處理兩次，必須產生與處理一次相同的終態。經典技巧是在負載中攜帶唯一的訊息識別碼，並在套用效果的同一筆交易中，把它記錄到持久的地方（資料庫的一列、帶 TTL 的 Redis 鍵、去重表）。如果 ID 已存在，消費者就跳過工作、直接 XACK。這把重複送達變成空操作，而不是重複扣款、重複寄信、或重複扣庫存。去重紀錄必須活得至少與訊息可能被重送的期間一樣長——這就是為什麼去重鍵上的 TTL 是設計決策，而不是事後補丁。

第二個實務問題是待處理專案清單無界成長。每一則已送達但從未確認的訊息都留在 PEL 裡，直到被認領並確認，或用 XACK 或 XDEL 明確刪除。如果一個 worker 死掉而沒有人跑 XAUTOCLAIM，PEL 就永遠成長、記憶體攀升，stream 變成半處理工作的墳場。生產系統需要一個清道夫：定期用最小閒置時間（例如閒置超過 60 秒的訊息）檢查 XAUTOCLAIM、認領它們，然後要嘛處理、要嘛在超過重試上限後移到死信 stream。死信 stream 是你停放一直失敗的訊息的地方，讓人可以檢視而不阻塞健康的流程。

第三個問題是裁剪。Stream 不會自己縮小——XADD 一直附加，即使已確認的訊息也留在 stream 裡直到你裁剪。XADD 支援 MAXLEN 與 MINID 選項來限制 stream，XTRIM 則明確執行。安全的模式是依 consumer group 的最後送達 ID 用最小 ID（MINID）裁剪，這樣你永遠不會刪掉還沒送達給每個 group 的訊息。用 MAXLEN 裁剪比較簡單，但可能丟掉慢速 consumer group 還沒讀到的訊息，那是無聲的資料遺失。如果一個 stream 上有多個 consumer group，裁剪邊界必須是所有 group 中的最小值。

最後，記住 Streams 不是 Redis 提供的唯一佇列形狀。用 LPUSH/BRPOPLPUSH（或較新的 LMOVE）的 List 給你更簡單的至少一次佇列，而「可靠佇列」模式用一個處理中清單加上清道夫把卡住的專案搬回去。Sorted set 可以用排定時間當分數，並用 ZRANGEBYSCORE 輪詢，來充當延遲佇列。Streams 是最豐富的選項，因為它把 consumer group、待處理追蹤、認領語意放在同一個結構裡——但它仍然活在同樣的至少一次現實中，而冪等、清理、裁剪的設計工作，不論你選哪個結構，都是你要做的。

## Key Takeaway

Redis Streams give at-least-once delivery, so consumers must be idempotent, the pending list must be reaped, and the stream must be trimmed — otherwise duplicates, memory growth, or silent loss will find you.

## Related Concepts
- Redis Streams Are a Log-Based Data Structure for Event Sourcing
- Idempotency and Retries: Making Writes Safe When the Network Lies

## Diagram
```mermaid
flowchart TD
    A[Producer XADD] --> B[Stream]
    B --> C[Consumer Group]
    C --> D[Worker XREADGROUP]
    D --> E[Process Message]
    E --> F[XACK]
    E --> G[Crash Before XACK]
    G --> H[PEL Pending]
    H --> I[XAUTOCLAIM Retry]
    I --> E
    E --> J[Dedup Check]
```
