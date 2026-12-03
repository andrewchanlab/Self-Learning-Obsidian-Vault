---
title: "2026-11-27 - NestJS - Learning Point 103"
tags:
  - learning
  - nestjs
created: 2026-11-27
---

# Job Idempotency and the Poison Message Problem

## English

Any queue-based system eventually meets two enemies: the job that runs twice, and the job that never succeeds. The first is a duplicate; the second is a poison message. Both are consequences of how queues guarantee delivery. Most brokers, including Redis-backed BullMQ, offer at-least-once delivery: a worker takes a job, and if it crashes before acknowledging, the job is handed to another worker. That means your handler can be invoked more than once for the same logical task. If the handler sends an email, charges a card or increments a counter, running it twice is a real-world bug, not a theoretical one.

The defence is idempotency, which means making the operation safe to repeat. The classic technique is an idempotency key: a unique identifier attached to the logical request, stored in a database table with a unique constraint, and checked at the start of the handler. If the key already exists with a completed status, the handler returns the stored result instead of doing the work again. If it exists with an in-progress status, the handler can wait, return a conflict, or simply skip. The database's unique constraint is the arbiter; you cannot rely on an in-memory Set because it disappears on restart and is not shared across workers. This is the same reasoning behind HTTP idempotency keys used by payment APIs.

A subtler trap is partial failure: the handler writes to the database, then crashes before acknowledging the job. On retry, the write happens again. The fix is to make the database write and the acknowledgement atomic, or to structure the handler so the write is itself idempotent — for example, an upsert keyed on a natural identifier, or an insert guarded by a unique index. For multi-step writes, the outbox pattern helps: write the business change and an outbox record in one transaction, then let a separate process deliver the outbox messages. If the delivery fails, the outbox record is still there to be retried.

Poison messages are jobs that fail every time — a malformed payload, a missing referenced row, a bug in the handler. If you retry forever, they clog the queue and starve healthy work. BullMQ lets you cap attempts with an attempts option and an exponential backoff strategy. After the cap, the job lands in the failed set, where it can be inspected, alerted on, and moved to a dead-letter queue for manual triage. The dead-letter queue is not a graveyard; it is an inbox for humans. Every production queue should have one, and someone should be responsible for reading it.

Observability ties this together. You want metrics on jobs completed, jobs failed, retry counts and queue depth. You want structured logs that include the job ID, the idempotency key and the attempt number, so a failure can be traced across retries. And you want alerts when the failed set grows faster than the completed set. Idempotency, dead-letter queues and observability are not three separate concerns; they are three views of the same contract: a job is a unit of work that must be safe to retry, visible when it fails, and recoverable when it cannot succeed automatically.

## 中文

任何以隊列為基礎嘅系統，最終都會遇到兩個敵人：跑咗兩次嘅 job，同永遠唔成功嘅 job。前者係重複，後者係毒訊息（poison message）。兩者都係隊列保證送達方式嘅後果。大部分 broker，包括以 Redis 為基礎嘅 BullMQ，都提供「至少一次」（at-least-once）送達：worker 攞起一個 job，如果佢喺確認之前死咗，個 job 就會交俾另一個 worker。即係話，你嘅 handler 有可能為同一個邏輯任務被呼叫多過一次。如果個 handler 係寄電郵、扣信用卡或者加計數器，跑兩次就係真實世界嘅 bug，唔係理論問題。

防禦方法係冪等（idempotency），即係令操作重複執行都安全。經典技巧係冪等鍵（idempotency key）：一個附喺邏輯請求上面嘅唯一識別碼，存喺一張有唯一約束嘅資料庫表，喺 handler 開頭檢查。如果個鍵已經存在而且狀態係完成，handler 就回傳已儲存嘅結果，而唔係再做一次。如果存在但狀態係進行中，handler 可以等、回傳衝突、或者索性跳過。仲裁者係資料庫嘅唯一約束；你唔可以靠一個喺記憶體嘅 Set，因為佢重啟就消失，而且唔會喺 worker 之間共用。呢個就係支付 API 用 HTTP 冪等鍵背後嘅同一套推理。

更微妙嘅陷阱係部分失敗：handler 寫入資料庫，然後喺確認 job 之前死咗。重試嗰陣，寫入又再發生一次。解決方法係令資料庫寫入同確認變成原子操作，或者將 handler 設計成寫入本身已經冪等——例如用自然識別碼做 key 嘅 upsert，或者由唯一索引守住嘅 insert。對於多步驟寫入，outbox 模式有幫助：喺同一個交易入面寫入業務變更同 outbox 紀錄，然後由另一個 process 負責送出 outbox 訊息。如果送出失敗，outbox 紀錄仍然喺度可以重試。

毒訊息係每次都失敗嘅 job——畸形 payload、引用咗唔存在嘅資料列、handler 有 bug。如果你永遠重試，佢哋會塞住條隊，餓死健康嘅工作。BullMQ 俾你用 attempts 選項同指數退避策略去限制嘗試次數。達到上限之後，個 job 會落入 failed 集合，喺嗰度可以檢查、告警，同埋移去死信隊列（dead-letter queue）等人手分類處理。死信隊列唔係墳場，係俾人睇嘅收件匣。每個生產環境隊列都應該有一個，而且要有專人負責睇。

可觀測性將呢啲嘢串埋一齊。你要有已完成 job、失敗 job、重試次數同隊列深度嘅指標。你要有結構化 log，包含 job ID、冪等鍵同嘗試次數，令失敗可以跨重試追蹤。你亦要喺 failed 集合增長速度快過 completed 集合嗰陣告警。冪等、死信隊列同可觀測性唔係三個獨立關注點；佢哋係同一份合約嘅三個面向：一個 job 係一個工作單位，必須可以安全重試、失敗時可見、唔能夠自動成功時可以復原。

## Key Takeaway

Because queues deliver at least once, every job handler must be idempotent (typically via a database-backed idempotency key), and every queue needs a capped retry policy, a dead-letter queue and metrics — otherwise duplicates silently corrupt data and poison messages starve healthy work.

## Related Concepts
- Idempotency Keys
- Dead-Letter Queues

## Diagram
```mermaid
flowchart TD
    A[Job arrives at worker] --> B[Extract idempotency key]
    B --> C[Look up key in database]
    C --> D{Key already exists}
    D -->|Yes| E[Return stored result and skip]
    D -->|No| F[Insert key with in progress status]
    F --> G[Run handler work]
    G --> H[Mark key completed and acknowledge job]
```
