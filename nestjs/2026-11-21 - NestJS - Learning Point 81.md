---
title: "2026-11-21 - NestJS - Learning Point 81"
tags:
  - learning
  - nestjs
created: 2026-11-21
---

# Idempotency Keys: Making Retries Safe for Writes

## English

Networks fail in ambiguous ways. A client sends a POST to create an order, the connection drops before the response arrives, and the client has no idea whether the order was created. Retrying might create a duplicate; not retrying might leave the customer without an order. This is the classic at-least-once delivery problem, and the standard solution is the idempotency key: the client generates a unique token (often a UUID) and sends it in a header such as `Idempotency-Key` on every attempt of the same logical request. The server records the key alongside the result, so a repeat with the same key returns the original result instead of performing the operation again.

In NestJS the natural home for this is a combination of a guard or interceptor plus a small store. The interceptor reads the header, looks up the key in a persistence layer (Redis is common because it supports TTLs and atomic operations), and either short-circuits with the stored response or lets the handler run. After the handler completes, the interceptor writes the response body and status code under that key. The store needs a TTL — keys should not live forever — and it needs to handle the race where two identical requests arrive nearly simultaneously. A common pattern is to set a 'processing' marker atomically before the handler runs, so the second request can wait or return a conflict.

Subtlety matters here. The key must be scoped to the authenticated user or tenant; otherwise one client could replay another's key and receive someone else's response. The stored response should include status code and headers, not just the body, so a replayed 201 Created still looks like a 201 Created. And the operation itself must be genuinely idempotent in effect — if the handler has side effects outside the database (sending an email, charging a card), the interceptor's caching only prevents the duplicate HTTP-level work, not necessarily the downstream effect. That is why payment APIs pair idempotency keys with their own downstream idempotency.

Not every endpoint needs this. GET, PUT and DELETE are already idempotent by HTTP semantics (repeating them has the same effect as doing them once). POST is the dangerous one because it usually means 'create something new'. So idempotency keys are typically applied selectively — to endpoints that create resources or trigger money-moving operations — rather than globally. Applying them everywhere adds storage cost and latency for no benefit.

When you build this, write tests that simulate the double-send: fire the same request twice with the same key and assert only one side effect occurred and both responses are identical. That test is the real proof the mechanism works. Idempotency keys turn an unreliable network into a reliable API, and they are one of the highest-leverage reliability patterns you can add to a NestJS service.

## 中文

網路故障的方式往往模稜兩可。客戶端送出 POST 建立訂單，連線在回應抵達前斷了，客戶端根本不知道訂單有沒有建立。重試可能重複下單；不重試可能讓客戶少了訂單。這是經典的「至少一次」投遞問題，標準解法是冪等鍵（idempotency key）：客戶端產生一個唯一權杖（通常是 UUID），放在例如 `Idempotency-Key` 的標頭裡，同一個邏輯請求的每次嘗試都帶上它。伺服器把鍵和結果一起記錄下來，於是同一個鍵的重複請求會回傳原本的結果，而不是再執行一次操作。

在 NestJS 裡，自然的落點是「守衛或攔截器 + 一個小型儲存」的組合。攔截器讀取標頭、在持久層查這個鍵（Redis 很常見，因為它支援 TTL 和原子操作），然後要嘛直接短路回傳已存的回應，要嘛讓處理常式繼續跑。處理常式完成後，攔截器把回應主體和狀態碼寫進該鍵底下。儲存層需要 TTL——鍵不該永久存在——也要處理兩個相同請求幾乎同時抵達的競態。常見做法是在處理常式執行前原子性地設一個「處理中」標記，讓第二個請求可以等待或回傳衝突。

細節很重要。鍵必須繫結到已驗證的使用者或租戶，否則某個客戶端可以重放別人的鍵，拿到別人的回應。儲存下來的回應應該包含狀態碼和標頭，不只主體，這樣重放的 201 Created 看起來仍然像 201 Created。而且操作本身必須在效果上真正冪等——如果處理常式在資料庫之外有副作用（寄信、刷卡），攔截器的快取只擋掉 HTTP 層的重複工作，未必擋得住下游效果。這就是為什麼支付 API 會把冪等鍵和自己的下游冪等機制搭配使用。

不是每個端點都需要。依 HTTP 語意，GET、PUT、DELETE 本來就是冪等的（重複執行與執行一次效果相同）。POST 才是危險的那個，因為它通常代表「建立新東西」。所以冪等鍵通常選擇性套用——只用在會建立資源或觸發金流操作的端點——而不是全域套用。到處都套只會增加儲存成本和延遲，卻沒有好處。

實作時，務必寫測試模擬重複送出：用同一個鍵連打兩次請求，斷言副作用只發生一次、而且兩個回應完全相同。那個測試才是機制真的有效的證明。冪等鍵把不可靠的網路變成可靠的 API，是你能加在 NestJS 服務上、槓桿最高的可靠性模式之一。

## Key Takeaway

Idempotency keys let clients safely retry POST requests by having the server cache the original result under a client-supplied token, preventing duplicate side effects.

## Related Concepts
- Interceptors
- Redis

## Diagram
```mermaid
flowchart TD
    A[Client sends request with Idempotency Key] --> B[Interceptor reads key header]
    B --> C{Key found in store}
    C -->|yes| D[Return stored response]
    C -->|no| E[Set processing marker atomically]
    E --> F[Handler runs business logic]
    F --> G[Store response and status under key with TTL]
    G --> H[Return response to client]
```
