---
title: "2026-12-05 - NestJS - Learning Point 123"
tags:
  - learning
  - nestjs
created: 2026-12-05
---

# Idempotency and Safe Retries: Why Your POST Handler Needs a Memory

## English

HTTP has a built-in vocabulary for this: GET, PUT and DELETE are defined as idempotent — calling them twice should leave the server in the same state as calling them once. POST is not. That is fine in theory, but in practice networks drop responses, mobile clients time out, and users double-tap the submit button. If your `POST /orders` creates a new order every time it is called, a retried request creates a duplicate order and someone gets charged twice. This is not an edge case; it is the normal failure mode of any distributed system.

The standard fix is an idempotency key. The client generates a unique value (a UUID is typical) and sends it in a header — Stripe popularised `Idempotency-Key`, and it is now a common convention. Your server records that key alongside the result of the first request. When the same key arrives again, instead of re-running the handler, you return the stored response. The client sees the same answer it would have seen the first time, and no duplicate side effect occurs. Stripe's own documentation describes storing the key, the response body and status, and returning them verbatim on replay.

In NestJS you can implement this as a guard or an interceptor. An interceptor is a natural fit: before the handler runs, look up the key in a store (Redis is common, with a TTL of a day or so); if it exists, return the cached response immediately; if not, let the handler run, then persist the key together with the status code and body. The tricky parts are concurrency and atomicity. Two retries can arrive within milliseconds of each other, both miss the cache, and both run the handler. You need a lock or an atomic "set if not exists" operation — Redis's `SET key value NX` is designed for exactly this — so the second request either waits or gets a "still processing" response rather than racing ahead.

There is also a scoping question: an idempotency key should be tied to the authenticated user or tenant, not global, otherwise one customer's key could collide with another's. And you should decide what counts as "the same request": usually the key alone is enough, but some implementations also compare a hash of the request body and reject mismatches with a 422-style error, because reusing a key with different content is almost certainly a client bug.

The mental model: idempotency keys turn an unsafe operation into a safe one by giving the server a short memory. It is the same idea as a database transaction's "commit once" guarantee, but at the HTTP boundary. Once you have it, you can confidently tell clients "retry on timeout" — which is exactly what you want them to do.

## 中文

HTTP 本身有一套詞彙講呢件事：GET、PUT、DELETE 被定義為 idempotent（冪等）——叫兩次同叫一次，伺服器狀態應該一樣。POST 唔係。理論上冇問題，但現實係網絡會漏回應、手機 client 會 timeout、用戶會連撳兩下提交。如果你個 `POST /orders` 每叫一次就開一張新單，一個重試請求就會開多張重複訂單，有人被收兩次錢。呢個唔係邊緣情況，係任何分散式系統嘅正常失敗模式。

標準做法係 idempotency key（冪等鍵）。Client 產生一個獨一無二嘅值（通常係 UUID），放喺 header 度送出——Stripe 令 `Idempotency-Key` 呢個名流行起嚟，而家已經係常見慣例。你嘅伺服器將呢個 key 連同第一個請求嘅結果一齊記低。同一個 key 再嚟到嘅時候，你唔好再跑 handler，而係直接回傳儲起咗嘅回應。Client 見到嘅答案同第一次一樣，而且唔會產生重複副作用。Stripe 自己嘅文件就係講儲起個 key、回應 body 同 status，重播時原封不動咁回傳。

喺 NestJS 入面，你可以用 guard 或者 interceptor 實現。Interceptor 好啱用：handler 跑之前，喺 store（Redis 好常見，TTL 設一日左右）查個 key；有就即刻回傳 cached 回應；冇就俾 handler 跑，跑完將 key 連同 status code 同 body 一齊存起。難嘅位係併發同原子性。兩個重試可以喺幾毫秒內同時到，兩個都 miss cache，兩個都跑 handler。你需要一個鎖，或者一個原子嘅「唔存在才寫入」操作——Redis 嘅 `SET key value NX` 就係為此而設——令第二個請求要麼等，要麼收到「處理緊」嘅回應，而唔係一齊衝。

仲有個 scope 問題：idempotency key 應該綁定已認證嘅用戶或者 tenant，唔可以全局，否則一個客嘅 key 可能同另一個客撞。你亦要決定咩叫「同一個請求」：通常淨係個 key 就夠，但有啲實作會連 request body 嘅 hash 都比較，唔夾就回 422 類嘅錯誤，因為用同一個 key 送唔同內容，幾乎肯定係 client bug。

心法係：idempotency key 俾伺服器一個短期記憶，將一個唔安全嘅操作變成安全。概念上同 database transaction 嘅「commit 一次」保證一樣，只不過發生喺 HTTP 邊界。有咗佢，你就可以好有信心咁叫 client「timeout 就重試」——而呢個正正係你想佢做嘅嘢。

## Key Takeaway

POST is not idempotent by default; an Idempotency-Key header plus a server-side store of past responses turns retries from a duplicate-charge hazard into a safe operation.

## Related Concepts
- Interceptors for cross-cutting request handling
- Redis atomic operations and distributed locking

## Diagram
```mermaid
flowchart TD
    A[Client sends POST with Idempotency Key] --> B[Interceptor checks Key in Redis]
    B --> C{Key already exists}
    C -->|yes| D[Return stored status and body]
    C -->|no| E[Atomic SET NX acquires lock]
    E --> F[Handler runs and creates order]
    F --> G[Store key with response and TTL]
    G --> H[Return fresh response to client]
```
