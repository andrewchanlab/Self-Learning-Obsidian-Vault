---
title: "2026-11-25 - NestJS - Learning Point 92"
tags:
  - learning
  - nestjs
created: 2026-11-25
---

# NestJS and Node's Async Model: Promises, Observables and the Event Loop

## English

NestJS runs on Node.js, which is single-threaded but non-blocking: one JavaScript call stack, plus an event loop that picks up callbacks when I/O finishes. This shapes everything about how a NestJS handler behaves. When a controller method is marked `async` and returns a Promise, NestJS awaits it and only then serialises the resolved value into the response. If you return a plain object, it is treated as already-resolved. If you forget to `await` an async call inside your service, an `async` function still returns a Promise, but that Promise resolves to the *returned value* of the unawaited call rather than to what you intended — often `undefined` — and NestJS serialises that resolved value into the response, so the error surfaces far from its cause. The mental model is: every handler must eventually produce a value or throw; NestJS subscribes to whatever you return and waits for it to settle.

Observables are the second currency. Methods can return an RxJS `Observable`, and NestJS will subscribe to it, wait for the Observable to **complete**, and then respond with the **last** value it emitted — internally it does this with `lastValueFrom`. This matters when a handler returns a stream of events — you must ensure it completes, or the connection hangs. Interceptors are built around Observables because they can transform each emission, apply `tap`, `map`, `catchError`, and `retry` semantics that Promises cannot express as naturally. A `timeout` operator on an interceptor is a clean way to cap a slow downstream call without threading timers through every service.

The trap for newcomers is mixing the two worlds carelessly. `await` inside an Observable chain does nothing useful; you need `from(promise)` or `mergeMap`. Conversely, wrapping an Observable in `firstValueFrom` inside a service changes behaviour in ways you have to own: it rejects with an `EmptyError` if the source completes without emitting, and it silently discards every later emission. Doing it inside an interceptor additionally defeats the streaming contract. Blocking the event loop — with a synchronous `crypto.pbkdf2Sync`, a huge `JSON.parse`, or a tight `for` loop over millions of rows — freezes every concurrent request, not just the slow one. NestJS gives you no protection against this; it is a Node property, not a framework one.

The practical discipline: keep handlers `async` and small, push CPU-bound work to worker threads or a queue, prefer Observables only where streaming or cancellation genuinely helps, and never `await` inside a `map`. When you see a request hang, ask first whether the returned Promise or Observable ever settles. When you see latency spikes across unrelated routes, ask whether something is blocking the loop. These two questions resolve most production mysteries in a NestJS service.

## 中文

NestJS 建基於 Node.js，而 Node 是單執行緒但非阻塞的：只有一條 JavaScript 呼叫堆疊，加上一個事件迴圈（event loop），當 I/O 完成時就撿起對應的 callback。這件事決定了 NestJS handler 的一切行為。當 controller 方法標記為 `async` 並回傳 Promise 時，NestJS 會 await 它，然後才把解析出的值序列化成回應。若你回傳純物件，框架會視為已解析。若你在 service 內忘記 `await` 一個非同步呼叫，`async` 函式仍然會回傳一個 Promise，但這個 Promise 解析出來的是那個「沒被 await 的呼叫所回傳的值」，而不是你原本想要的東西——通常是 `undefined`——而 NestJS 會把這個解析值序列化進回應，於是錯誤會在離源頭很遠的地方才爆發。心智模型是：每個 handler 最終都必須產出值或丟擲錯誤；NestJS 會訂閱你回傳的任何東西，並等它 settle。

Observable 是第二種貨幣。方法可以回傳 RxJS 的 `Observable`，NestJS 會訂閱它、**等它 complete**，然後以它**最後一次發出的值**回應——內部是透過 `lastValueFrom` 完成的。當 handler 回傳事件串流時這很重要——你必須確保它會 complete，否則連線會一直掛著。Interceptor 就是圍繞 Observable 建構的，因為它可以轉換每一次發出、套用 `tap`、`map`、`catchError`，以及 Promise 難以自然表達的 `retry` 語意。在 interceptor 上用 `timeout` operator 是為慢速下游呼叫設上限的乾淨做法，不必在每個 service 裡穿針引線地散佈計時器。

新手常踩的陷阱是不小心混用兩個世界。在 Observable 鏈裡寫 `await` 毫無用處；你需要 `from(promise)` 或 `mergeMap`。反過來說，在 service 內用 `firstValueFrom` 把 Observable 包起來會改變行為，你必須自己承擔：來源若在沒有發出任何值的情況下完成，它會以 `EmptyError` 拒絕，而之後所有發出的值都會被靜靜丟棄。在 interceptor 裡這樣做還會額外破壞串流契約。阻塞事件迴圈——用同步的 `crypto.pbkdf2Sync`、巨大的 `JSON.parse`，或對幾百萬列跑緊湊的 `for` 迴圈——會凍結所有並行請求，不只慢的那一個。NestJS 對此毫無防護；這是 Node 的性質，不是框架的。

實務紀律是：handler 保持 `async` 且短小，把 CPU 密集工作推到 worker thread 或佇列，只在串流或取消真正有幫助時才用 Observable，並且永遠不要在 `map` 裡 `await`。當你看到請求掛住，先問回傳的 Promise 或 Observable 到底會不會 settle。當你看到不相關路由一起延遲飆升，先問是不是有東西在阻塞迴圈。這兩個問題能解開 NestJS 服務在生產環境中大部分的謎團。

## Key Takeaway

Every NestJS handler must eventually settle a Promise or complete an Observable, and anything that blocks the event loop freezes all concurrent requests.

## Related Concepts
- The Node.js event loop
- RxJS Observables in NestJS

## Diagram
```mermaid
flowchart TD
    A[Handler invoked] --> B{Return type}
    B -->|Promise| C[Nest awaits settle]
    B -->|Observable| D[Nest waits for completion takes last value]
    B -->|Plain object| E[Treated as resolved]
    C --> F[Serialize value or throw]
    D --> F
    E --> F
    F --> G[Response sent]
    C -->|Missing await| H[Serialises resolved value of unawaited call]
```
