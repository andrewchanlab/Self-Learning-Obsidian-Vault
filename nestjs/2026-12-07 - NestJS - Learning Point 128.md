---
title: "2026-12-07 - NestJS - Learning Point 128"
tags:
  - learning
  - nestjs
created: 2026-12-07
---

# The Framework's Escape Hatches: When to Leave the Nest

## English

Every opinionated framework has a moment where its opinions stop fitting, and NestJS is unusually honest about this: it gives you several explicit doors out. The first is `@Res()` (or `@Next()` for GraphQL). Normally NestJS takes whatever your handler returns and serialises it for you; the moment you inject the raw response object, NestJS steps back and hands you the wheel — but that also means you must call `res.send()` or `res.json()` yourself, or the request will hang forever. The second is `HttpAdapterHost`, which lets you reach past Nest's abstraction to the underlying platform (Express or Fastify) when you need something the adapter interface doesn't expose. The third is the standalone context (`NestFactory.createApplicationContext`), which boots the container without any HTTP server at all.

A common example: you want to stream a very large CSV. Nest's normal return-value path would buffer it. Instead you inject `@Res()`, set the headers yourself, and pipe a readable stream into the response — Nest never sees the body. Or you need a library that only speaks raw Express middleware (say, an old session handler): you register it in `configure(consumer)` of a `NestModule` and Nest wires it into the underlying app for you.

The cost of using an escape hatch is that you lose the guarantees the framework was giving you. Interceptors still run for `@Res()` handlers, but they can't transform the body because you already wrote it. Exception filters still catch thrown errors, but if you've already sent half a response, the filter can't rewrite the status code — the client sees a truncated body. So the rule of thumb is: use `@Res({ passthrough: true })` when you only need to set a header or cookie, and use the full `@Res()` only when you genuinely control the entire response lifecycle.

Another escape hatch is `@Inject(forwardRef(...))` for circular dependencies, and `ModuleRef` for pulling services out of the container at runtime when you don't know at compile time which one you need. These are all signs of the same philosophy: NestJS prefers to expose the machinery rather than hide it. When you find yourself fighting the framework, check whether one of these doors is the intended exit before you start rewriting everything.

The deeper lesson is that frameworks are contracts, not cages. Knowing exactly where NestJS's contract ends — and what it stops doing for you once you cross that line — is what separates someone who uses the framework from someone who understands it.

## 中文

每個有主見的框架都有那麼一刻，它的主張不再合適；而 NestJS 對這一點異常坦誠：它給你幾道明確的逃生門。第一道是 `@Res()`（GraphQL 則是 `@Next()`）。一般情況下，NestJS 會接手你 handler 回傳的任何東西，幫你序列化；但當你注入原始 response 物件的那一刻，NestJS 就退後一步，把方向盤交給你——但這也代表你必須自己呼叫 `res.send()` 或 `res.json()`，否則請求會永遠掛住。第二道是 `HttpAdapterHost`，它讓你越過 Nest 的抽象層，直接觸及底層平臺（Express 或 Fastify），去拿 adapter 介面沒有暴露出來的東西。第三道是 standalone context（`NestFactory.createApplicationContext`），它啟動容器但完全不開 HTTP server。

一個常見例子：你想串流一份非常大的 CSV。Nest 正常的回傳值路徑會把它整份緩衝在記憶體裡。相反，你注入 `@Res()`，自己設定 headers，然後把 readable stream pipe 進 response——Nest 從頭到尾看不到 body。又或者你需要一個只懂原始 Express middleware 的舊套件（例如某個老舊的 session handler）：你在 `NestModule` 的 `configure(consumer)` 裡註冊它，Nest 就會幫你接進底層 app。

使用逃生門的代價，是你失去了框架原本給你的保證。對 `@Res()` handler 而言，interceptors 仍然會執行，但它們無法轉換 body，因為你已經寫出去了。Exception filters 仍然會捕捉丟擲的錯誤，但如果你已經送出半個 response，filter 就無法改寫 status code——客戶端會看到被截斷的 body。所以經驗法則是：當你只需要設定一個 header 或 cookie 時，用 `@Res({ passthrough: true })`；只有當你真正掌控整個 response 生命週期時，才用完整的 `@Res()`。

另一道逃生門是處理迴圈依賴的 `@Inject(forwardRef(...))`，以及 `ModuleRef`——當你在編譯期不知道要哪個 service 時，可以在執行期從容器裡把它拉出來。這些全都指向同一種哲學：NestJS 寧願把機制暴露出來，也不願把它藏起來。當你發現自己在跟框架搏鬥時，先檢查這些門是不是本來就為你開好的出口，再決定要不要整個重寫。

更深的教訓是：框架是契約，不是牢籠。清楚知道 NestJS 的契約在哪裡結束——以及一旦越過那條線，它就不再替你做的事——正是「會用框架」和「懂框架」之間的分界線。

## Key Takeaway

NestJS gives you explicit escape hatches like @Res(), HttpAdapterHost and the standalone context, but each one means you take over responsibilities the framework was quietly handling for you.

## Related Concepts
- The Response Path: Return Values, Streams, and Why `@Res()` Changes Everything
- The Platform Abstraction: Express vs Fastify Under the Hood

## Diagram
```mermaid
flowchart TD
    A[Handler returns value] --> B[Framework serialises body]
    A --> C[Inject Res object]
    C --> D[Framework steps back]
    D --> E[Handler writes response]
    E --> F[Call send or json]
    E --> G[Omit call request hangs]
    C --> H[Passthrough true for headers only]
    H --> B
```
