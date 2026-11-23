---
title: "2026-11-22 - NestJS - Learning Point 85"
tags:
  - learning
  - nestjs
created: 2026-11-22
---

# From NestJS Error to HTTP Response: The Exception Filter Chain

## English

Between 'a handler throws' and 'the client sees a response' sits a small but important pipeline: the exception filter chain. When an exception escapes a controller, route handler, guard, interceptor, or pipe, NestJS looks for a filter that can handle it. The lookup is layered. First, method-level filters registered with `@UseFilters()` on the handler. Then controller-level filters. Then global filters registered with `app.useGlobalFilters()` or, more flexibly, via an `APP_FILTER` provider. The first filter whose `catch(exception, host)` method matches wins; the default `BaseExceptionFilter` at the bottom of the chain is what turns an `HttpException` into a JSON response and a plain `Error` into a 500.

The `ArgumentsHost` passed to `catch` is the key to writing filters that work across transports. It gives you `switchToHttp()`, `switchToRpc()`, `switchToWs()` — each returning a transport-specific wrapper with the request, response, and next function (or their equivalents). A filter that calls `host.switchToHttp().getResponse()` will fail the moment the same code runs under a WebSocket adapter, so the careful filter inspects the host type first and only builds an HTTP response when it actually is one. This is the same abstraction that powers the execution context used by guards and interceptors; the filter chain is just its error-handling counterpart.

Global filters registered via `useGlobalFilters()` have a limitation: they run outside the dependency injection container, so they cannot inject services like a logger or a config reader. Registering the same filter through the `APP_FILTER` token instead puts it inside the container, so constructor injection works normally. This is one of those small framework details that you only notice when you try to inject something into a filter and it comes back `undefined` — and then you spend an hour wondering why.

A practical pattern is a catch-all filter that logs the error with a correlation ID, then delegates to the base filter for the actual response. The base filter knows how to shape `HttpException` bodies and how to hide the internals of unknown errors; your filter adds the logging, metrics, and any domain-specific translation on top. Wrapping rather than replacing is usually the right move — reimplementing the response-shaping logic by hand is a reliable way to drift from the framework's behaviour over time.

The mental model: filters are the last line of defence, the place where 'something went wrong' becomes 'here is what the client sees'. They are also the natural home for cross-cutting error concerns — logging, alerting, error-code mapping — because every failure passes through them exactly once.

## 中文

在「處理器拋出錯誤」與「客戶端看到回應」之間，存在一條小而重要的管線：例外過濾器鏈。當例外從控制器、路由處理器、守衛、攔截器或管道逃逸出來時，NestJS 會尋找能處理它的過濾器。這個查找是分層的。首先是處理器上用 `@UseFilters()` 註冊的方法級過濾器。接著是控制器級過濾器。然後是用 `app.useGlobalFilters()` 註冊的全域過濾器，或更靈活地透過 `APP_FILTER` 提供者註冊。第一個 `catch(exception, host)` 方法匹配的過濾器勝出；鏈條底部的預設 `BaseExceptionFilter` 負責把 `HttpException` 變成 JSON 回應，把普通 `Error` 變成 500。

傳給 `catch` 的 `ArgumentsHost`，是寫出跨傳輸過濾器的關鍵。它給你 `switchToHttp()`、`switchToRpc()`、`switchToWs()`——各自回傳一個傳輸專屬的包裝，內含請求、回應與 next 函式（或它們的對應物）。一個呼叫 `host.switchToHttp().getResponse()` 的過濾器，在同樣的程式碼於 WebSocket 適配器下執行時就會失敗，所以細心的過濾器會先檢查 host 型別，只有在它真的是 HTTP 時才建構 HTTP 回應。這和守衛、攔截器使用的執行上下文是同一套抽象；過濾器鏈只是它在錯誤處理上的對應物。

透過 `useGlobalFilters()` 註冊的全域過濾器有一個限制：它們在依賴注入容器之外執行，因此無法注入像日誌器或設定讀取器這樣的服務。改為透過 `APP_FILTER` token 註冊同一個過濾器，就能把它放進容器裡，建構子注入便正常運作。這是那種小型框架細節之一，只有當你試著注入東西到過濾器、卻得到 `undefined` 時才會注意到——然後你會花一個小時想為什麼。

一個實用模式，是一個萬用捕捉過濾器：用關聯 ID 記錄錯誤，然後委派給基底過濾器產生實際回應。基底過濾器知道如何塑造 `HttpException` 主體、如何隱藏未知錯誤的內部細節；你的過濾器則在其上加上日誌、指標，以及任何領域專屬的轉譯。包裝而非取代，通常是正確的做法——親手重新實作回應塑形邏輯，是讓行為逐漸偏離框架的可靠方式。

心智模型是這樣的：過濾器是最後一道防線，是「有東西出錯了」變成「這是客戶端看到的內容」的地方。它們也是跨切面錯誤關注點（日誌、告警、錯誤碼映射）的自然歸宿，因為每一個失敗都恰好經過它們一次。

## Key Takeaway

Exception filters form a layered chain from method to global scope, and ArgumentsHost is what lets one filter serve HTTP, RPC, and WebSocket transports without breaking.

## Related Concepts
- Exception Filters Handle Errors Globally
- The Execution Context: Writing Code That Works Across HTTP, WebSockets, and RPC

## Diagram
```mermaid
flowchart TD
    A[Handler throws exception] --> B{Method filters}
    B -->|no match| C{Controller filters}
    C -->|no match| D{Global filters}
    D -->|no match| E[Default BaseExceptionFilter]
    B -->|match| F[Filter catch runs]
    C -->|match| F
    D -->|match| F
    F --> G[Build response via ArgumentsHost]
    E --> G
    G --> H[Client sees response]
```
