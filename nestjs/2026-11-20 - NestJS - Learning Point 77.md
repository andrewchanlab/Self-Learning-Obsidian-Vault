---
title: "2026-11-20 - NestJS - Learning Point 77"
tags:
  - learning
  - nestjs
created: 2026-11-20
---

# The Adapter Layer for HTTP: How a NestJS Handler Becomes an Express Route

## English

When you write `@Get(':id')` on a controller method, you have not yet written anything Express or Fastify understands. NestJS is a framework that sits above an HTTP library, not a replacement for one, and the piece that bridges the two is the HttpAdapter. At boot, Nest builds an internal routing table from the metadata on your controllers, then asks the adapter to register each route with the underlying platform. With the default Express adapter, that means calling something equivalent to `app.get('/users/:id', handler)` on the Express instance; with the Fastify adapter, it means calling Fastify's `route()` with a schema object. The same controller code produces different concrete registrations depending on which adapter you chose.

The handler you wrote is never passed to Express directly. Nest wraps it in a generated function that does the framework work first: it creates the execution context, resolves any request-scoped providers, runs guards, runs interceptors on the way in, runs pipes on the arguments, calls your method, runs interceptors on the way out, and finally hands the return value back to the adapter. The adapter's job at that point is narrow: take the value your method returned (a plain object, a string, a stream, a `StreamableFile`) and translate it into whatever the platform expects. For Express, that usually means `res.json(value)`; for Fastify, it means returning the value and letting Fastify serialize it.

This is why some Express idioms do not work the same way with Fastify and vice versa. `@Res()` gives you the raw platform response object, but its shape is the adapter's response type, not Express's `Response`. If you inject `@Res() res` and call `res.status(404).send(...)`, you are relying on Express semantics; under Fastify the same call may not exist. Nest documents this as the reason to prefer returning values from handlers and letting the framework reply, rather than reaching for the raw response. The adapter is the seam where framework-level abstraction meets platform-level reality, and knowing where that seam is tells you which behaviours are portable and which are not.

Adapters also handle the smaller plumbing: parsing the request body (Express uses `body-parser` under the hood, Fastify has its own), setting headers, reading query strings and route parameters into a uniform shape, and handling the response when your handler throws. If you swap adapters, the framework code above the seam stays the same, but the wire-level behaviour — how JSON is serialized, how 404s are shaped, how errors are logged — can shift. That is the trade-off the adapter abstraction buys you: portability at the controller level, in exchange for a small amount of platform-specific knowledge at the edges.

Finally, you can write your own adapter by implementing the `AbstractHttpAdapter` interface. This is rarely needed for HTTP, but it is the same mechanism that lets Nest support WebSockets (via `@nestjs/platform-socket.io` or `@nestjs/platform-ws`) and microservice transports. The adapter pattern is the reason Nest can claim to be platform-agnostic: the framework's core never imports Express or Fastify directly, it only talks to an adapter it was handed at bootstrap.

## 中文

當你在 controller 方法上寫 `@Get(':id')`，你其實還未寫出任何 Express 或 Fastify 看得懂的東西。NestJS 是站在 HTTP 函式庫之上的一個框架，而不是取代它；把兩者接起來的那一層就叫 HttpAdapter。啟動時，Nest 會根據 controller 上的 metadata 建立內部路由表，然後要求 adapter 把每條路由註冊到底層平臺。用預設的 Express adapter，就等於在 Express 例項上呼叫類似 `app.get('/users/:id', handler)`；用 Fastify adapter，就等於用 schema 物件呼叫 Fastify 的 `route()`。同一份 controller 程式碼，會因你選了哪個 adapter 而產生不同的具體註冊。

你寫的 handler 從來不會直接交給 Express。Nest 會把它包在一個生成的函式裡，先做框架的工作：建立 execution context、解析任何 request-scoped provider、執行 guard、進入時執行 interceptor、對引數執行 pipe、呼叫你的方法、離開時再執行 interceptor，最後把回傳值交回 adapter。此時 adapter 的職責很窄：把你方法回傳的值（純物件、字串、stream、`StreamableFile`）翻譯成平臺期望的東西。對 Express 而言通常是 `res.json(value)`；對 Fastify 而言則是回傳值讓 Fastify 自己序列化。

這就是為何某些 Express 慣用法在 Fastify 下不一樣，反之亦然。`@Res()` 給你的是原生平臺的 response 物件，但它的型別是 adapter 的 response 型別，不是 Express 的 `Response`。如果你注入 `@Res() res` 並呼叫 `res.status(404).send(...)`，你依賴的是 Express 語意；在 Fastify 下同樣的呼叫可能不存在。Nest 檔案正是以此為理由，建議優先在 handler 回傳值讓框架回覆，而不要伸手去拿原生 response。Adapter 就是框架抽象與平臺現實交會的那道縫，知道縫在哪裡，就知道哪些行為可攜、哪些不可攜。

Adapter 也處理較細碎的管線：解析 request body（Express 底層用 `body-parser`，Fastify 有自己的一套）、設定 header、把 query string 與路由引數讀成統一形狀，以及你的 handler 拋錯時如何處理 response。換 adapter 時，縫以上的框架程式碼不變，但線路層行為——JSON 如何序列化、404 長什麼樣、錯誤如何記錄——可能改變。這就是 adapter 抽象換來的取捨：controller 層可攜，代價是邊緣地帶需要一點平臺特定知識。

最後，你可以實作 `AbstractHttpAdapter` 介面來寫自己的 adapter。HTTP 場景很少需要，但正是同一機制讓 Nest 支援 WebSocket（透過 `@nestjs/platform-socket.io` 或 `@nestjs/platform-ws`）與微服務傳輸。Adapter 模式就是 Nest 能宣稱平臺無關的原因：框架核心從不直接 import Express 或 Fastify，它只跟啟動時交給它的 adapter 對話。

## Key Takeaway

The HttpAdapter is the seam between NestJS's framework logic and the underlying HTTP library, which is why the same controller behaves slightly differently under Express and Fastify.

## Related Concepts
- The Platform Abstraction: Express vs Fastify Under the Hood
- The NestJS Boot Sequence: What Happens Between main.ts and the First Request

## Diagram
```mermaid
flowchart TD
    A[Controller Metadata] --> B[Build Route Table]
    B --> C[HttpAdapter]
    C --> D[Register Route]
    D --> E[Platform Handler]
    E --> F[Framework Pipeline]
    F --> G[User Method]
    G --> H[Adapter Serialize]
```
