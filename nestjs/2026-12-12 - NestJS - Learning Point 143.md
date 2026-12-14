---
title: "2026-12-12 - NestJS - Learning Point 143"
tags:
  - learning
  - nestjs
created: 2026-12-12
---

# The NestJS Request Object Is a Shared Mutable Thing: Aliasing and the Cost of Touching It

## English

When a NestJS handler receives `@Req()`, it is not getting a fresh object; it is getting the same Express (or Fastify) request instance that middleware, guards, interceptors, and pipes have all been looking at. This is a deliberate design choice: the framework wants one canonical representation of the incoming call, and every layer in the pipeline is encouraged to enrich it (attach `req.user`, `req.tenant`, `req.correlationId`) rather than pass new objects around. That is convenient and fast, but it also means the request object is a piece of shared mutable global state scoped to a single call. If two interceptors both write `req.user`, whoever runs last wins, and the ordering is not always obvious from reading the code.

The practical danger is aliasing. If you stash the raw request on `this.currentRequest` inside a singleton service, you have now leaked a per-request object into a per-process lifetime, and the next request will see stale data. This is the classic bug where a request-scoped value appears to "stick" between users. The fix is either to use request-scoped providers (with the cost described elsewhere) or to copy the small pieces you actually need out of the request before it leaves the handler. Treat `req` as a read-mostly object owned by the framework.

A second subtlety: the request object is not part of the public NestJS contract. The framework documents `@Req()` as giving you the underlying platform request, which means its shape is whatever Express or Fastify defines. If you switch adapters, `req.query`, `req.params`, and `req.body` are largely compatible, but things like `req.get()` versus `req.headers` differ in edge cases, and Fastify's request is a different class entirely. Writing handlers that depend on Express-only methods couples your business logic to an adapter you might want to swap later.

The cleaner pattern is to use custom parameter decorators (built with `createParamDecorator`) to extract exactly the fields you care about and hand them to the handler as typed arguments. That way the handler never sees the raw request, never mutates it, and never has to know which HTTP adapter is underneath. The decorator reads the shared object once, pulls out a value, and the rest of the pipeline stays decoupled. This is the same reason DTOs exist: give downstream code a narrow, well-typed view instead of the full mutable surface.

Finally, remember that in NestJS the request object is also where guards and interceptors put their results. `req.user` from Passport, `req.tenant` from a tenancy guard, `req.startTime` from a timing interceptor — these are all conventions, not framework features. Document them in one place (a decorator file, a README section) so that the next developer knows which keys are reserved. Undocumented keys on a shared object are the HTTP equivalent of global variables.

## 中文

當 NestJS 的處理器收到 `@Req()` 時，它拿到的不是一個全新的物件，而是同一個 Express（或 Fastify）請求例項——中介層、守衛、攔截器、管道全都看過它。這是刻意的設計：框架希望整個呼叫只有一份權威的表示，並鼓勵每一層去「豐富」這個物件（例如掛上 `req.user`、`req.tenant`、`req.correlationId`），而不是層層傳遞新物件。這既方便又快速，但代價是：請求物件變成一個「每次呼叫一份」的共享可變狀態。如果兩個攔截器都寫入 `req.user`，最後寫的那個贏，而執行順序從程式碼上未必一眼看得出來。

實務上最大的危險是別名（aliasing）。如果你在單例服務裡把原始請求存到 `this.currentRequest`，你就把一個「每次請求一份」的物件洩漏進了「每個行程一份」的生命週期，下一個請求就會看到舊資料。這就是那種經典 bug：某個請求範圍的值好像會「黏」在不相關的使用者之間。解法有兩個：要麼用請求範圍的 provider（成本另述），要麼在處理器結束前，把你真正需要的少量欄位從請求物件複製出來。請把 `req` 當成由框架擁有、以讀取為主的物件。

第二個微妙之處：請求物件不屬於 NestJS 的公開契約。框架檔案說 `@Req()` 給你的是底層平臺的請求，也就是說它的形狀取決於 Express 或 Fastify 的定義。如果你換 adapter，`req.query`、`req.params`、`req.body` 大致相容，但像 `req.get()` 與 `req.headers` 這類細節會有差異，而 Fastify 的請求根本是另一個類別。依賴 Express 專屬方法的處理器，等於把商業邏輯綁死在一個你日後可能想換掉的 adapter 上。

比較乾淨的作法是自訂引數裝飾器（用 `createParamDecorator` 建立），只把你真正在意的欄位抽出來，以具型別的引數交給處理器。這樣處理器永遠看不到原始請求、永遠不會改動它，也不需要知道底層是哪個 HTTP adapter。裝飾器只讀一次共享物件、取一個值，管線其餘部分保持解耦。這跟 DTO 存在的理由相同：給下游程式碼一個狹窄、具型別的視野，而不是整個可變的表面。

最後要記得，在 NestJS 裡請求物件也是守衛與攔截器存放結果的地方。Passport 寫的 `req.user`、多租戶守衛寫的 `req.tenant`、計時攔截器寫的 `req.startTime`——這些全是慣例，不是框架功能。把它們集中記錄在一處（例如一個裝飾器檔案或 README 的一節），讓下一個開發者知道哪些鍵是保留的。共享物件上沒有檔案的鍵，就是 HTTP 世界裡的全域變數。

## Key Takeaway

Treat the request object as framework-owned shared state: read from it, copy out what you need, and never store it in a singleton.

## Related Concepts
- Request-Scoped Providers
- Custom Parameter Decorators

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Middleware]
    B --> C[Guards]
    C --> D[Interceptors]
    D --> E[Pipes]
    E --> F[Handler with Req]
    F --> G[Shared Mutable Request Object]
    G --> H[Aliasing Risk in Singleton]
    G --> I[Adapter Specific Shape]
```
