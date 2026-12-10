---
title: "2026-12-06 - NestJS - Learning Point 126"
tags:
  - learning
  - nestjs
created: 2026-12-06
---

# Interceptors as Streams: RxJS Operators on the Response Path

## English

A NestJS interceptor is not a middleware with extra powers — it is a function that wraps the handler's return value in an RxJS `Observable`. Understanding that single fact unlocks almost everything else about them. When you write `intercept(context, next)`, you call `next.handle()` and get back an observable that will emit exactly one value for a normal HTTP handler (the return value of your method) and then complete. If your method throws, the observable errors instead. So an interceptor is really a place to attach operators to that stream: `map`, `tap`, `catchError`, `timeout`, `retry`, `mergeMap`, and so on.

The classic use is `map`, because that is how you reshape a response without touching the handler. `next.handle().pipe(map(data => ({ data, meta: { timestamp: Date.now() } })))` wraps every response in an envelope. But note what `map` cannot do: it only sees the value that was emitted. If your handler returns `undefined` (a 204-style delete), there is nothing to wrap and the operator still runs with `undefined`. If your handler returns a stream or a raw `@Res()` response, the interceptor may see nothing at all, because the framework has already handed the socket to your code. This is why interceptors and `@Res()` do not mix well, and why serialization (class-transformer) happens after interceptors, not inside them.

`tap` is the operator for side effects that must not change the value: logging, metrics, audit trails. `next.handle().pipe(tap({ next: v => log(v), error: e => log(e) }))` records both success and failure without altering either. This is the idiomatic place for timing instrumentation, because you can capture `Date.now()` before `next.handle()` and compute the delta inside `tap`. `catchError` is the operator for transforming failures — you can map a domain error into an `HttpException`, or log and rethrow. Careful: `catchError` inside an interceptor catches errors from the handler and from downstream operators, but not errors thrown in the interceptor's own setup code before `next.handle()` is called.

`timeout` and `retry` are where interceptors start to feel powerful and dangerous. `timeout(5000)` will error the observable if the handler does not emit within five seconds — but it does not cancel the underlying work. Your database query keeps running; the client just gets a 500. `retry(2)` will re-invoke the observable, which for a handler that already performed a side effect means doing it three times. These operators are safe for idempotent reads and hazardous for writes, and the framework gives you no protection — it is just RxJS semantics applied to your handler.

One more subtlety: interceptors run in a specific order. Global interceptors wrap controller-level interceptors wrap method-level interceptors, and the request side runs outermost-first while the response side runs innermost-first, like an onion. If you register a logging interceptor globally and a caching interceptor on a method, the global one sees the cached response as if it were fresh — because it wraps the cache. Ordering is configured by registration, not by anything in the decorator, so keep your global interceptor list short and intentional.

## 中文

NestJS 的 interceptor 不是「多了點許可權的 middleware」——它是一個把 handler 的回傳值包進 RxJS `Observable` 的函式。理解這一個事實，就幾乎解鎖了 interceptor 的一切。當你寫 `intercept(context, next)`，你呼叫 `next.handle()`，拿回一個 observable，對於一般的 HTTP handler 而言，它會發出恰好一個值（你方法的回傳值），然後 complete。如果你的方法拋錯，observable 就 error。所以 interceptor 本質上就是讓你掛 operator 到那條 stream 上的地方：`map`、`tap`、`catchError`、`timeout`、`retry`、`mergeMap` 等等。

最經典的用法是 `map`，因為那就是你不碰 handler 就重塑回應的方法。`next.handle().pipe(map(data => ({ data, meta: { timestamp: Date.now() } })))` 會把每個回應包進一個信封。但要注意 `map` 做不到什麼：它只看得到被發出的那個值。如果你的 handler 回傳 `undefined`（例如 204 風格的 delete），沒有東西可包，operator 還是會帶著 `undefined` 跑一次。如果你的 handler 回傳的是 stream 或直接用了 `@Res()` 的原始回應，interceptor 可能什麼都看不到，因為框架已經把 socket 交給你的程式碼了。這就是為什麼 interceptor 和 `@Res()` 混用會出問題，也是為什麼序列化（class-transformer）發生在 interceptor 之後，而不是裡面。

`tap` 是給「不能改變值」的副作用用的 operator：log、metrics、稽核軌跡。`next.handle().pipe(tap({ next: v => log(v), error: e => log(e) }))` 同時記錄成功與失敗，而不改動任何一邊。這是量測耗時的慣用位置，因為你可以在 `next.handle()` 之前抓 `Date.now()`，在 `tap` 裡算差值。`catchError` 是轉換失敗的 operator——你可以把領域錯誤對映成 `HttpException`，或者記錄後重新丟擲。小心：interceptor 裡的 `catchError` 接得住 handler 和下游 operator 的錯誤，但接不住 interceptor 自己在呼叫 `next.handle()` 之前就丟擲的錯誤。

`timeout` 和 `retry` 是 interceptor 開始讓人覺得強大又危險的地方。`timeout(5000)` 會在 handler 五秒內沒發出值時讓 observable error——但它不會取消底層工作。你的資料庫查詢繼續跑，客戶端只是收到 500。`retry(2)` 會重新訂閱 observable，對於已經產生副作用的 handler，這意味著副作用做了三次。這些 operator 對冪等的讀取是安全的，對寫入則很危險，而框架不會保護你——那就是 RxJS 語意套用在你的 handler 上而已。

還有一個微妙之處：interceptor 有固定的執行順序。全域 interceptor 包住 controller 層的，controller 層的包住 method 層的；請求方向由最外層先跑，回應方向由最內層先跑，像洋蔥一樣。如果你在全域註冊了一個 logging interceptor，又對某個 method 註冊了 caching interceptor，那個全域的會把「快取後的回應」當成新鮮回應來記錄——因為它包在外面。順序是由註冊決定的，不是 decorator 裡的任何東西，所以你的全域 interceptor 清單要短、要有意識。

## Key Takeaway

An interceptor is an RxJS operator pipeline around your handler's return value, so think in terms of map/tap/catchError/timeout — and remember that timeout and retry do not cancel or undo the work already done.

## Related Concepts
- RxJS Observable operators
- Response serialization order

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Interceptor intercept]
    B --> C[next.handle returns Observable]
    C --> D[RxJS Operators map tap catchError timeout retry]
    D --> E{Handler Outcome}
    E -->|Success| F[Emit One Value then Complete]
    E -->|Error| G[Observable Errors]
    F --> H[Serialization and Response]
    G --> H
```
