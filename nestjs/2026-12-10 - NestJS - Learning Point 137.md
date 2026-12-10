---
title: "2026-12-10 - NestJS - Learning Point 137"
tags:
  - learning
  - nestjs
created: 2026-12-10
---

# The NestJS Middleware Contract: What Runs Before the Framework Even Knows You

## English

Middleware in NestJS is the one layer that is genuinely borrowed from Express and barely reshaped. When you configure a module with `configure(consumer: MiddlewareConsumer)`, you are not registering a Nest provider in the usual sense — you are telling Nest to splice a raw Express-style function into the underlying HTTP adapter's stack, ahead of the router that Nest itself builds. That is why a middleware receives `(req, res, next)` rather than a Nest `ExecutionContext`, and why it cannot see route parameters or the matched handler the way a guard can.

The practical consequence is ordering. Middleware runs before the adapter has resolved which controller method will handle the request, so it is the only place where you can safely rewrite the URL, attach a request ID, parse a non-standard body format, or short-circuit with a raw `res.end()`. A guard, by contrast, runs after routing, so it knows the handler and the class metadata but is already too late to change the path.

Because middleware sits below the Nest abstraction, it is also where the framework's capabilities stop. You cannot inject a request-scoped provider into a functional middleware easily, and you cannot rely on Nest's exception filters to catch errors thrown inside it — those propagate to the adapter's own error handling unless you call `next(err)` and let Express deal with it. This is why the Nest docs recommend using middleware for infrastructure concerns (CORS, helmet, body parsers, logging envelopes) and guards/pipes/interceptors for anything that needs framework context.

A useful mental model: middleware is the doorman of the building, guards are the receptionist on your floor, pipes are the security scanner at the door of the meeting room, and interceptors are the assistant who takes notes on the way in and out. Each layer is closer to your business logic and has more context — but also less power to change the request fundamentally.

One subtle gotcha: `consumer.apply(LoggerMiddleware).forRoutes('*')` and `forRoutes({ path: 'users', method: RequestMethod.GET })` behave differently across Express versions, and the wildcard semantics changed in Express 5. If your middleware suddenly stops firing after an upgrade, the route pattern is usually the culprit, not the middleware itself.

## 中文

NestJS 的 middleware（中間件）是整個框架中唯一真正沿用 Express、幾乎沒有重新包裝的一層。當你在 module 裡寫 `configure(consumer: MiddlewareConsumer)` 時，你並不是在註冊一個 Nest 慣例下的 provider — 你是在告訴 Nest 把一個原生的 Express 風格函式，插入底層 HTTP adapter 的呼叫堆疊，位置在 Nest 自己建立的路由器之前。這就是為何 middleware 收到的是 `(req, res, next)`，而不是 Nest 的 `ExecutionContext`；也是為何它看不到路由參數、看不到將由哪個 handler 處理請求，這一點與 guard 截然不同。

實務上的後果就是「順序」。Middleware 在 adapter 尚未確定哪個 controller 方法要處理請求之前就執行了，所以它是唯一能安全改寫 URL、附加 request ID、解析非標準 body 格式，或用原生 `res.end()` 直接中斷請求的地方。相對地，guard 在路由之後才執行，所以它知道 handler 與 class metadata，但已經太遲，無法改變路徑。

正因為 middleware 位於 Nest 抽象層之下，它同時也是框架能力止步之處。你很難把 request-scoped provider 注入到 functional middleware；你也不能指望 Nest 的 exception filter 去捕捉 middleware 內拋出的錯誤 — 那些錯誤會一路傳到 adapter 自己的錯誤處理，除非你呼叫 `next(err)` 交給 Express 處理。這就是為何 Nest 官方文件建議：middleware 用來處理基礎設施層面的事（CORS、helmet、body parser、日誌信封），而 guard／pipe／interceptor 則留給需要框架 context 的邏輯。

一個好用的心智模型：middleware 是大樓的門房，guard 是你樓層的接待員，pipe 是會議室門口的安檢掃描器，interceptor 則是進出時幫你記筆記的助理。每一層都更靠近你的商業邏輯、握有更多 context，但同時也喪失了從根本上改變請求的能力。

一個容易踩到的細節：`consumer.apply(LoggerMiddleware).forRoutes('*')` 與 `forRoutes({ path: 'users', method: RequestMethod.GET })` 在不同 Express 版本行為不同，而 wildcard 的語意在 Express 5 有變動。若升級後 middleware 突然不再觸發，問題通常出在路由 pattern，而不是 middleware 本身。

## Key Takeaway

Middleware is the one NestJS layer that still speaks raw Express, which is why it can rewrite the request but cannot see the handler.

## Related Concepts
- Middleware vs Guards: The Two Different Kinds of Gate
- The Request Object Is Not Yours: How NestJS Wraps Express

## Diagram
```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Express Adapter Stack]
    B --> C[Raw Middleware Function]
    C --> D[URL Rewrite Request ID Body Parse]
    C --> E[Short Circuit with res end]
    D --> F[Nest Router Matches Handler]
    F --> G[Guard Runs After Routing]
    G --> H[Pipes and Interceptors]
    E --> I[Response Sent Directly]
```
