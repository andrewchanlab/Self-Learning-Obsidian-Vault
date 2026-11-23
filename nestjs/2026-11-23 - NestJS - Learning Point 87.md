---
title: "2026-11-23 - NestJS - Learning Point 87"
tags:
  - learning
  - nestjs
created: 2026-11-23
---

# Idempotent Writes and the Outbox Pattern: Making Side Effects Safe

## English

When a client retries a POST because the network dropped the response, your server sees two requests. If the handler charges a card or creates an order, you just did it twice. Idempotency means the same request applied twice has the same effect as once. The standard HTTP-level solution is an idempotency key: the client generates a unique value (a UUID) per logical operation and sends it in a header such as `Idempotency-Key`. The server stores a record keyed by that value, along with the response it produced. On a repeat, the server returns the stored response instead of re-executing.

Implementing this in NestJS usually means a small guard or interceptor that runs before the handler. It checks a store (Redis is the common choice; a database table works too) for the key. If found and the stored state is `completed`, it short-circuits and returns the cached response. If found and `in_progress`, it returns a 409 Conflict so the client knows to wait or retry later. If not found, it writes an `in_progress` record, lets the handler run, then updates the record with the status code and body. The store entry needs a TTL — usually 24 hours — because you only need to deduplicate retries within a reasonable window. Note the race: two concurrent requests with the same key must not both run the handler, so the initial insert must be atomic (a unique constraint plus `INSERT ... ON CONFLICT DO NOTHING`, or Redis `SET NX`).

Idempotency keys only protect the HTTP boundary. They do not help if your handler succeeds, writes to the database, and then crashes before publishing a message to a queue. The downstream consumer never learns the event happened. The outbox pattern fixes this: in the same database transaction that writes the business row, you also insert a row into an `outbox` table describing the event to publish. A separate relay process (a scheduled job, or a change-data-capture tool) reads unpublished outbox rows, publishes them, and marks them published. Because the business write and the outbox insert share a transaction, you cannot have one without the other. The relay may publish the same event twice (at-least-once delivery), so consumers must be idempotent too — usually by tracking processed event IDs.

In NestJS, the outbox relay is a natural fit for `@nestjs/schedule` or a BullMQ worker. The business service writes the row and the outbox row inside `dataSource.transaction()`. The relay runs every few seconds, picks up pending rows with `SELECT ... FOR UPDATE SKIP LOCKED` (Postgres) so multiple relay instances do not fight, publishes to the broker, and updates the row. If the relay crashes after publishing but before marking, the event is republished — hence the need for consumer-side deduplication.

Put together, idempotency keys and the outbox give you a system that survives retries and crashes without duplicating money, orders or emails. The cost is extra tables, a relay process, and a discipline of never publishing events directly from a request handler. That discipline is the whole lesson: side effects that leave your process must be tied to a durable record, and the record must be written atomically with the state change it describes.

## 中文

當客戶端因為網路斷咗而重試一個 POST，你嘅伺服器就會見到兩個請求。如果處理器會扣信用卡或者建立訂單，你就做咗兩次。冪等（idempotency）嘅意思係：同一個請求應用兩次，效果同一次一樣。HTTP 層嘅標準解法係 idempotency key：客戶端為每個邏輯操作產生一個唯一值（UUID），放喺例如 `Idempotency-Key` 嘅 header 送出。伺服器用呢個值做鍵去儲存一筆記錄，連同佢產生嘅回應。重複嘅時候，伺服器就回傳已儲存嘅回應，而唔係再執行一次。

喺 NestJS 實現呢樣嘢，通常係一個喺處理器之前執行嘅小型 guard 或者 interceptor。佢喺一個儲存（Redis 係常見選擇；資料庫表都得）查呢個鍵。如果搵到而且狀態係 `completed`，就短路並回傳快取嘅回應。如果搵到而且係 `in_progress`，就回傳 409 Conflict，等客戶端知道要等或者遲啲再試。如果搵唔到，就寫一筆 `in_progress` 記錄，俾處理器執行，然後用狀態碼同 body 更新記錄。儲存專案需要 TTL——通常 24 小時——因為你只需要喺合理時間窗內去重。注意競態：兩個用同一個鍵嘅並發請求唔可以都執行處理器，所以初始插入必須係原子嘅（唯一約束加 `INSERT ... ON CONFLICT DO NOTHING`，或者 Redis `SET NX`）。

Idempotency key 只保護 HTTP 邊界。如果處理器成功、寫入資料庫，然後喺釋出訊息去佇列之前崩潰，佢哋幫唔到你。下游消費者永遠唔會知道件事發生過。Outbox pattern 修正呢個問題：喺寫入業務行嘅同一個資料庫交易入面，你同時插入一行去 `outbox` 表，描述要釋出嘅事件。一個獨立嘅 relay 程式（一個排程任務，或者 change-data-capture 工具）讀取未釋出嘅 outbox 行，釋出佢哋，然後標記為已釋出。因為業務寫入同 outbox 插入共用一個交易，你唔可能只有其中一個。Relay 可能會釋出同一個事件兩次（at-least-once 傳遞），所以消費者都必須冪等——通常靠追蹤已處理嘅事件 ID。

喺 NestJS，outbox relay 好適合用 `@nestjs/schedule` 或者 BullMQ worker 去做。業務 service 喺 `dataSource.transaction()` 入面寫業務行同 outbox 行。Relay 每隔幾秒執行，用 `SELECT ... FOR UPDATE SKIP LOCKED`（Postgres）揀出待處理嘅行，咁多個 relay 例項就唔會打架，釋出去 broker，再更新行。如果 relay 喺釋出之後、標記之前崩潰，事件就會被重新釋出——所以需要消費者端去重。

將兩樣嘢放埋一齊，idempotency key 同 outbox 俾你一個可以承受重試同崩潰、又唔會重複金錢、訂單或者電郵嘅系統。代價係額外嘅表、一個 relay 程式，同埋一條紀律：永遠唔好喺請求處理器直接釋出事件。呢條紀律就係成課嘅重點：離開你程式嘅副作用必須繫結到一個持久記錄，而呢個記錄必須同佢描述嘅狀態變更原子地寫入。

## Key Takeaway

Combine an idempotency key at the HTTP edge with a transactional outbox for downstream events, and you make retries and crashes safe without duplicating side effects.

## Related Concepts
- Idempotency key
- Transactional outbox pattern

## Diagram
```mermaid
flowchart TD
    A[Client sends POST with Idempotency Key] --> B[Interceptor checks store for key]
    B --> C{Key found}
    C -- no --> D[Atomic insert in progress record]
    D --> E[Handler runs business logic]
    E --> F[Store completed response with TTL]
    C -- yes --> G{Stored state}
    G -- completed --> H[Return cached response]
    G -- in progress --> I[Return 409 Conflict]
```
