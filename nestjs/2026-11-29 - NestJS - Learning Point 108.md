---
title: "2026-11-29 - NestJS - Learning Point 108"
tags:
  - learning
  - nestjs
created: 2026-11-29
---

# The Request Object Is Not Yours: How NestJS Wraps Express and What That Means for Middleware

## English

NestJS does not implement HTTP itself — it delegates to an adapter, by default `@nestjs/platform-express`, which wraps the Express `app` and `req`/`res` objects. When you inject `@Req()` into a handler, you get the raw Express `Request`. This sounds convenient, but it creates a subtle coupling: your controller now depends on Express-specific properties like `req.session`, `req.cookies` (which requires `cookie-parser` middleware to be registered), or `req.user` (which Passport attaches). If you later switch to `@nestjs/platform-fastify`, those properties may not exist or may be shaped differently. Fastify's request object has `request.raw` for the Node `IncomingMessage` and exposes parsed cookies via `@fastify/cookie` differently. The adapter abstraction is real, but it is not a force field — `@Req()` punches a hole straight through it.

Middleware is where this matters most. NestJS middleware is essentially Express middleware with a NestJS-shaped class: you implement `NestMiddleware` with a `use(req, res, next)` method, and NestJS registers it with the underlying Express app. Because of this, middleware runs *before* guards, pipes, and interceptors — it is outside the NestJS request pipeline entirely. That means middleware cannot use the DI container in the same scoped way that guards can, cannot read route metadata easily, and cannot throw `HttpException` and expect NestJS's exception filter to catch it unless you are careful. A thrown error in middleware goes to Express's error handler, not NestJS's. This is a common source of confusion: people put validation logic in middleware and wonder why their `ValidationPipe`-style error format is not applied.

The practical rule: use middleware for things that genuinely belong to the transport layer — body parsing, cookie parsing, CORS, request logging with a correlation ID, raw body capture for webhook signature verification. Use guards for authentication/authorisation decisions that need access to route metadata and DI. Use interceptors for anything that wraps the handler's execution (timing, caching, transformation). Use pipes for validation and transformation of specific arguments. NestJS's `MiddlewareConsumer` API (in `configure(consumer: MiddlewareConsumer)`) lets you apply middleware to specific routes with `.forRoutes()` and exclude paths with `.exclude()`, which is more precise than Express's global `app.use`. You can also apply middleware functionally with `consumer.apply(LoggerMiddleware).forRoutes('*')`.

A specific trap worth knowing: `@Res()` (without `passthrough: true`) tells NestJS "I will handle the response myself." This disables NestJS's automatic response serialisation and, critically, disables interceptors that would have transformed the return value. If you use `@Res()` and also return a value, the return value is ignored. The safer pattern is `@Res({ passthrough: true })`, which gives you access to the response object (to set headers or cookies) while still letting NestJS send the return value through the normal pipeline. Similarly, `@Req()` is fine for reading, but if you find yourself mutating `req` in a controller, you are probably fighting the framework — a guard or interceptor is usually the right home for that logic.

The adapter abstraction is not just about swapping Express for Fastify. It is about what you are allowed to rely on. If you stick to NestJS's own abstractions — `@Body()`, `@Query()`, `@Param()`, `@Headers()`, `@Ip()`, and the `HttpAdapterHost` for adapter-agnostic operations — your code travels. The moment you reach for `@Req()` to grab `req.socket.remoteAddress` or `req.rawBody`, you have made a bet on the underlying platform. That bet is often fine, but it should be a conscious one, documented in the code, not an accident of convenience.

## 中文

NestJS 本身不實作 HTTP — 它委派給 adapter，預設是 `@nestjs/platform-express`，它包裝 Express 的 `app` 和 `req`／`res` 物件。當你在 handler 注入 `@Req()` 時，你拿到的是原始 Express `Request`。聽起來很方便，但這造成微妙的耦合：你的控制器現在依賴 Express 特有的屬性，例如 `req.session`、`req.cookies`（需要註冊 `cookie-parser` 中介軟體才有），或 `req.user`（Passport 掛上去的）。如果你之後換成 `@nestjs/platform-fastify`，這些屬性可能不存在或形狀不同。Fastify 的 request 物件有 `request.raw` 指向 Node 的 `IncomingMessage`，並透過 `@fastify/cookie` 以不同方式暴露解析後的 cookie。Adapter 抽象是真的，但不是力場 — `@Req()` 會在它上面直接打一個洞。

中介軟體是這件事最要緊的地方。NestJS 中介軟體本質上就是 Express 中介軟體，只是套上 NestJS 形狀的類別：你實作 `NestMiddleware` 的 `use(req, res, next)` 方法，NestJS 把它註冊到底層 Express app。因此，中介軟體在 guard、pipe、interceptor *之前*執行 — 它完全在 NestJS 請求管線之外。這表示中介軟體不能用 guard 那種 scoped 方式使用 DI 容器、不容易讀取路由 metadata，也不能丟出 `HttpException` 然後期望 NestJS 的例外過濾器接住 — 除非你很小心。中介軟體裡丟擲的錯誤會進到 Express 的錯誤處理器，不是 NestJS 的。這是常見的困惑來源：有人把驗證邏輯放進中介軟體，然後納悶為什麼 `ValidationPipe` 那種錯誤格式沒有套用。

實用原則：中介軟體用在真正屬於傳輸層的事情 — body 解析、cookie 解析、CORS、帶 correlation ID 的請求日誌、為 webhook 簽章驗證擷取原始 body。Guard 用在需要路由 metadata 和 DI 的認證／授權決策。Interceptor 用在任何包住 handler 執行的東西（計時、快取、轉換）。Pipe 用在特定引數的驗證和轉換。NestJS 的 `MiddlewareConsumer` API（在 `configure(consumer: MiddlewareConsumer)` 裡）讓你用 `.forRoutes()` 把中介軟體套到特定路由，用 `.exclude()` 排除路徑，比 Express 全域 `app.use` 更精準。你也可以用函式式方式套用：`consumer.apply(LoggerMiddleware).forRoutes('*')`。

一個值得知道的具體陷阱：`@Res()`（不加 `passthrough: true`）告訴 NestJS「我自己處理回應」。這會停用 NestJS 的自動回應序列化，而且關鍵是，停用那些原本會轉換回傳值的 interceptor。如果你用了 `@Res()` 又回傳值，回傳值會被忽略。比較安全的模式是 `@Res({ passthrough: true })`，讓你存取回應物件（設定 header 或 cookie），同時仍讓 NestJS 把回傳值送過正常管線。同樣地，`@Req()` 用來讀取沒問題，但如果你發現自己在控制器裡改 `req`，你大概在跟框架對抗 — guard 或 interceptor 通常是那個邏輯的正確歸屬。

Adapter 抽象不只是「把 Express 換成 Fastify」。它關乎你可以依賴什麼。如果你只用 NestJS 自己的抽象 — `@Body()`、`@Query()`、`@Param()`、`@Headers()`、`@Ip()`，以及用於 adapter 無關操作的 `HttpAdapterHost` — 你的程式碼可以帶著走。一旦你伸手用 `@Req()` 去抓 `req.socket.remoteAddress` 或 `req.rawBody`，你就對底層平臺下了注。這個注常常沒問題，但它應該是有意識的、在程式碼裡記錄下來的，而不是圖方便的意外。

## Key Takeaway

Middleware lives outside the NestJS pipeline in Express land, so use it for transport concerns and keep `@Req()`/`@Res()` usage deliberate and documented.

## Related Concepts
- NestMiddleware
- HttpAdapterHost

## Diagram
```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Express Adapter]
    B --> C[NestJS Middleware]
    C --> D[Guards]
    D --> E[Pipes]
    E --> F[Interceptors]
    F --> G[Controller Handler]
    G --> H[Req Injects Raw Express Request]
    C -->|outside pipeline| X[Express Error Handler]
    G -->|thrown error| X
```
