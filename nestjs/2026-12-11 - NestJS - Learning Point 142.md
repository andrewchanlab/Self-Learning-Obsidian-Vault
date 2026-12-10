---
title: "2026-12-11 - NestJS - Learning Point 142"
tags:
  - learning
  - nestjs
created: 2026-12-11
---

# Transport-Agnostic Handlers: Writing Business Logic That Never Sees a Request Object

## English

NestJS is often described as letting you swap HTTP for gRPC or WebSockets without rewriting your code. That is true only if your business logic never touches transport-specific objects. The moment a service method calls `req.headers`, or a controller returns `res.status(201)`, the code is welded to HTTP. The framework gives you a clean seam — the controller — and the discipline that makes transport-agnosticism real is keeping everything below the controller free of transport vocabulary.

Concretely, a controller's job is to translate. It reads the incoming message in whatever shape the transport delivers (an Express `Request`, a gRPC message object, a WebSocket payload), converts it into a plain domain input — usually a DTO — and calls a service. The service takes and returns plain objects and throws domain errors. The controller then translates the result back into whatever the transport expects. If the service throws `InsufficientFundsError`, the HTTP controller maps it to a 402 via an exception filter; a gRPC controller maps the same error to a `FAILED_PRECONDITION` status code; a queue consumer maps it to a retry. The error is the same; the mapping is per-transport.

This is why the `ExecutionContext` abstraction matters. Guards, interceptors, and filters all receive an `ExecutionContext`, which lets them ask 'what kind of transport am I in?' and 'what is the underlying handler?' without importing Express. A guard that checks a header can call `context.switchToHttp().getRequest()` and read it; a guard that checks a gRPC metadata field can call `context.switchToRpc().getContext()`. The framework's own abstractions are written this way, and copying that style into your own cross-cutting code is what keeps it reusable across transports.

A useful test for transport-agnosticism is to boot the same service in a `NestFactory.createApplicationContext()` — no HTTP server at all — and call it directly. If the service works, it is transport-agnostic. If it fails because it needs a request object, or because it depends on an HTTP-only provider like `REQUEST`, it is not. This test is cheap and catches the leak early. It also doubles as a unit test: a service that can run without a transport is a service that can be tested without one.

The payoff is not just theoretical portability. Transport-agnostic services are easier to test, easier to reuse in background jobs, and easier to reason about, because their inputs and outputs are plain data rather than framework objects. The cost is a small amount of translation code in each controller, and a discipline of resisting the temptation to reach for `@Req()` when a custom parameter decorator would do. That discipline is the difference between a codebase that could switch transports and one that only claims it could.

## 中文

NestJS 常被形容為讓你可以在不改寫程式碼的情況下，把 HTTP 換成 gRPC 或 WebSocket。這句話只有在你的業務邏輯從不碰觸傳輸專屬物件時才成立。一旦某個 service 方法呼叫 `req.headers`，或者某個 controller 回傳 `res.status(201)`，程式碼就被焊死在 HTTP 上了。框架給你一個乾淨的接縫——controller——而讓「傳輸無關」真正落實的紀律，就是讓 controller 以下的一切都不帶傳輸詞彙。

具體來說，controller 的工作是翻譯。它讀取進來的訊息，不論傳輸用什麼形狀送達（Express 的 `Request`、gRPC 的訊息物件、WebSocket 的 payload），把它轉換成純粹的領域輸入——通常是 DTO——然後呼叫 service。service 接收並回傳純物件，並拋出領域錯誤。controller 再把結果翻譯回傳輸期望的樣子。如果 service 拋出 `InsufficientFundsError`，HTTP controller 透過例外過濾器把它對應到 402；gRPC controller 把同一個錯誤對應到 `FAILED_PRECONDITION` 狀態碼；佇列消費者把它對應到重試。錯誤是同一個；對應方式則是逐一傳輸而定。

這就是為什麼 `ExecutionContext` 抽象很重要。Guard、interceptor 與 filter 都會收到一個 `ExecutionContext`，讓它們可以問「我現在身處哪一種傳輸？」以及「底層的 handler 是什麼？」，而不必 import Express。一個檢查 header 的 guard 可以呼叫 `context.switchToHttp().getRequest()` 來讀取；一個檢查 gRPC metadata 欄位的 guard 可以呼叫 `context.switchToRpc().getContext()`。框架自己的抽象就是這樣寫的，把你自己的橫切關注程式碼也照這個風格寫，就能讓它在各種傳輸之間重複使用。

一個測試「傳輸無關」的實用方法，是把同一個 service 放進 `NestFactory.createApplicationContext()` 啟動——完全沒有 HTTP 伺服器——然後直接呼叫它。如果 service 能運作，它就是傳輸無關的。如果它因為需要 request 物件、或因為依賴像 `REQUEST` 這種只存在於 HTTP 的 provider 而失敗，它就不是。這個測試很便宜，而且能及早抓到滲漏。它同時也兼作單元測試：一個能在沒有傳輸的情況下運行的 service，就是一個能在沒有傳輸的情況下被測試的 service。

回報不只是理論上的可攜性。傳輸無關的 service 更容易測試、更容易在背景工作中重用、也更容易推理，因為它們的輸入與輸出是純資料，而不是框架物件。代價是每個 controller 裡少量的翻譯程式碼，以及一份紀律：當自訂參數裝飾器就能解決時，要忍住不去伸手拿 `@Req()`。這份紀律，就是「可以切換傳輸的程式庫」與「只是自稱可以切換的程式庫」之間的差別。

## Key Takeaway

Keep services free of transport vocabulary and do all translation in the controller, so the same business logic can be reused across HTTP, gRPC, and queues.

## Related Concepts
- ExecutionContext
- Hybrid applications

## Diagram
```mermaid
flowchart TD
    A[Transport Request] --> B[Controller Translate]
    B --> C[Plain DTO Input]
    C --> D[Service Domain Logic]
    D --> E[Plain Result Or Domain Error]
    E --> F[Controller Translate Back]
    F --> G[Transport Response]
    E --> H[Exception Filter Maps Error]
```
