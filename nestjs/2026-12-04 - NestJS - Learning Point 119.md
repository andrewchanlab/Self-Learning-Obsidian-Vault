---
title: "2026-12-04 - NestJS - Learning Point 119"
tags:
  - learning
  - nestjs
created: 2026-12-04
---

# The Request Object Is Shared: What Happens When Two Handlers Touch the Same Express Request

## English

In NestJS, every HTTP request is represented by an Express (or Fastify) request object, and the framework hands that same object to your controller method, to any interceptor that wraps it, and to any middleware that ran before it. This is not a copy — it is a single mutable JavaScript object living for the lifetime of that one request. That has a subtle consequence: if an interceptor or middleware attaches a property to `req`, every later handler in the chain sees it, and if you mutate something like `req.body` you are changing the object that other components may still depend on.

A common pattern is to attach a user object after authentication, e.g. `req.user = { id, roles }`, and then read it later with a custom decorator. This works because middleware, guards, and interceptors all receive the same `req`. But it also means the shape of `req` is not documented by any type — it is whatever you and your middleware decided to put there. To keep this sane, NestJS encourages typed custom decorators built with `createParamDecorator` that read `req.user` and return it as a typed value, so controllers never touch the raw `req` directly.

Another wrinkle: `@Res()` gives you the raw Express response object, and once you use it, NestJS stops writing the response for you. You must call `res.send()`, `res.json()`, or `res.end()` yourself, or the request will hang until the client times out. Most teams avoid `@Res()` unless they truly need to stream, set custom headers late, or use a library that requires the raw response. The safer alternative is `@Res({ passthrough: true })`, which gives you the object but still lets NestJS send the return value of your handler.

Because the request object is shared, one of the most dangerous bugs is a handler that mutates `req` in a way that surprises a later interceptor. For example, an interceptor that logs `req.body` after your handler has already transformed it will log the transformed version, not the original. The fix is discipline: treat `req` as read-only except for a small set of well-known slots (`user`, `correlationId`, `tenant`), and document those slots in one place.

Finally, remember that this whole story is Express-shaped. If you switch to Fastify via the adapter, the underlying request object is a Fastify request, which has different properties and methods. NestJS papers over the most common ones, but anything that reaches for `req.socket`, `req.raw`, or Express-specific helpers is now adapter-dependent. That is why the framework pushes you toward typed decorators and `ExecutionContext` rather than raw `req` access.

## 中文

在 NestJS 裡，每一個 HTTP 請求都由一個 Express（或 Fastify）的 request 物件代表，而框架會把同一個物件交給你 controller 的方法、包住它的任何 interceptor，以及之前跑過的 middleware。這不是複本——它是同一個可變的 JavaScript 物件，壽命就是那一個請求。這有個微妙的後果：如果某個 interceptor 或 middleware 喺 `req` 上掛咗個屬性，鏈條後面所有 handler 都見到；如果你改咗 `req.body` 之類嘅嘢，你改嘅係其他元件可能仍然依賴緊嘅物件。

常見做法係認證之後喺 `req.user` 掛上使用者資料，例如 `req.user = { id, roles }`，之後用自訂 decorator 讀返。呢個之所以行得通，係因為 middleware、guard、interceptor 收到嘅都係同一個 `req`。但同時代表 `req` 嘅形狀冇任何型別檔案——佢就係你同你嘅 middleware 決定擺乜落去嘅嘢。為咗唔亂，NestJS 鼓勵你用 `createParamDecorator` 建立有型別嘅自訂 decorator，讀 `req.user` 再以有型別嘅值回傳，咁 controller 就永遠唔使直接掂 raw `req`。

另一個陷阱：`@Res()` 會俾你 raw Express response 物件，而一旦你用咗佢，NestJS 就唔會再幫你寫 response。你必須自己呼叫 `res.send()`、`res.json()` 或 `res.end()`，否則請求會一直吊住直到 client timeout。大部分團隊除非真係要 streaming、遲啲先設 header、或者用某啲一定要 raw response 嘅 library，否則都會避開 `@Res()`。更安全嘅替代係 `@Res({ passthrough: true })`，佢俾你個物件但仍然容許 NestJS 送 handler 嘅回傳值。

因為 request 物件係共用嘅，最危險嘅 bug 之一就係 handler 改咗 `req` 而令後面嘅 interceptor 大吃一驚。例如有個 interceptor 喺你 handler 執行完之後 log `req.body`，佢 log 嘅會係改過嘅版本，唔係原本嗰個。解法係紀律：把 `req` 當成唯讀，只准少數幾個眾所周知嘅位（`user`、`correlationId`、`tenant`）可以寫，並且喺一個地方記錄低呢啲位。

最後，記住成個故事都係 Express 形狀嘅。如果你透過 adapter 轉去 Fastify，底層 request 物件就係 Fastify request，屬性同方法都唔同。NestJS 遮蓋咗最常見嗰啲，但任何伸手去攞 `req.socket`、`req.raw` 或者 Express 專用 helper 嘅程式碼，就變成依賴 adapter。呢個就係點解框架推你走向有型別嘅 decorator 同 `ExecutionContext`，而唔係 raw `req`。

## Key Takeaway

The request object is one shared mutable thing per request; treat it as read-only except for a small documented set of slots, and prefer typed decorators over raw @Req access.

## Related Concepts
- The Execution Context
- Custom Route Decorators with createParamDecorator

## Diagram
```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Express Request Object]
    B --> C[Middleware]
    C --> D[Guard]
    D --> E[Interceptor]
    E --> F[Controller Handler]
    F --> G[Shared Mutable Req]
    G --> H[Custom Decorator Reads Req]
```
