---
title: "2026-12-03 - NestJS - Learning Point 116"
tags:
  - learning
  - nestjs
created: 2026-12-03
---

# The NestJS Runtime Dependency Graph: Why Bootstrapping Fails Before Your Code Runs

## English

When a NestJS application starts, the framework does far more than `require()` your modules. It first discovers every module reachable from the root module, then walks each module's `imports`, `providers`, `controllers` and `exports` arrays to construct a directed graph of dependencies. Only after that graph is fully resolved does the IoC container begin instantiating anything. This ordering matters: a missing provider, an unexported service, or a circular import will surface as a bootstrap error before a single HTTP request is served. Understanding this two-phase process — graph construction, then instantiation — is what lets you read those long startup errors calmly instead of guessing.

A concrete example: suppose `OrdersModule` declares `OrdersService` as a provider but does not list it in `exports`, and `CheckoutModule` imports `OrdersModule` and injects `OrdersService`. The graph builds fine — the module edge exists — but at instantiation time the container cannot find `OrdersService` in the visible scope of `CheckoutModule`, and you get a `Nest can't resolve dependencies of the CheckoutService` error. The message is telling you about a visibility boundary, not a missing file. Once you know the two phases, you can map the error to the correct fix: add the export, or move the provider.

This is also why circular dependencies are so painful. If `AModule` imports `BModule` and `BModule` imports `AModule`, the graph walk loops. NestJS does not silently break the loop; it either throws or, with `forwardRef()`, defers resolution so that one side is instantiated lazily. `forwardRef()` is a workaround, not a solution — it tells the container to accept the cycle and resolve it later. Real fixes usually mean extracting shared logic into a third module that both can depend on without depending on each other.

A useful mental model is a city map. Modules are districts, providers are buildings, and `exports` are the roads that connect them. A provider that exists but is not exported is a building with no road to it — it is real, but nobody from another district can reach it. The container is the postal service: it can only deliver a package (an instance) along an existing road. When the postal service complains, it is almost always complaining about the roads, not the buildings.

Finally, this explains why startup time scales with the size of the graph. Every provider must be instantiated, every factory called, every `onModuleInit` hook awaited in order. In a large application this can be hundreds of milliseconds to several seconds. That is why health checks and readiness probes exist — the process is up long before the graph is ready to serve traffic. Treating bootstrap as a real, observable phase of your application's life, rather than an invisible prelude, is the first step to debugging it effectively.

## 中文

當一個 NestJS 應用啟動時，框架做的事情遠不止 `require()` 你的模組。它首先會從根模組出發，找出所有可達的模組，然後逐一走訪每個模組的 `imports`、`providers`、`controllers` 和 `exports` 陣列，建立一張有向的依賴圖。只有在這張圖完全解析之後，IoC 容器才會開始實例化任何東西。這個順序很重要：缺少 provider、未匯出的 service、或循環匯入，都會在服務任何一個 HTTP 請求之前，以啟動錯誤的形式浮現。理解這個兩階段流程——先建圖、再實例化——正是讓你能冷靜閱讀那些冗長啟動錯誤、而不是憑猜測瞎改的關鍵。

舉個具體例子：假設 `OrdersModule` 把 `OrdersService` 宣告為 provider，但沒有把它列進 `exports`；而 `CheckoutModule` 匯入了 `OrdersModule` 並注入 `OrdersService`。圖建立得沒問題——模組之間的邊存在——但到了實例化階段，容器在 `CheckoutModule` 的可見範圍內找不到 `OrdersService`，於是丟出 `Nest can't resolve dependencies of the CheckoutService` 錯誤。這個訊息講的是可見性邊界，不是檔案不存在。一旦你知道有這兩個階段，就能把錯誤對應到正確的修法：補上 export，或把 provider 搬過去。

這也解釋了為什麼循環依賴如此棘手。如果 `AModule` 匯入 `BModule`，而 `BModule` 又匯入 `AModule`，建圖過程就會打結。NestJS 不會默默把迴圈拆掉；它要不是直接拋錯，就是透過 `forwardRef()` 延後解析，讓其中一邊延遲實例化。`forwardRef()` 是權宜之計，不是解法——它是在告訴容器「接受這個環，之後再解」。真正的修法通常是抽出一塊共用邏輯到第三個模組，讓兩邊都能依賴它，而彼此不再互相依賴。

一個好用的心智模型是城市地圖。模組是行政區，provider 是建築物，`exports` 是連接它們的道路。一個存在但未匯出的 provider，就是一棟沒有道路通往它的建築——它是真實的，但別區的人到不了。容器是郵差：它只能沿著既有的道路投遞包裹（實例）。當郵差抱怨時，它抱怨的幾乎總是道路，而不是建築物。

最後，這也解釋了為什麼啟動時間會隨圖的大小而增加。每個 provider 都得被實例化、每個 factory 都得被呼叫、每個 `onModuleInit` 鉤子都得依序 await。在大型應用中，這可能是數百毫秒到好幾秒。這就是為什麼需要健康檢查和就緒探針——行程早就起來了，但圖還沒準備好接流量。把啟動視為應用生命週期中一個真實、可觀察的階段，而不是一段隱形的序幕，是有效除錯的第一步。

## Key Takeaway

NestJS bootstraps in two phases — build the dependency graph, then instantiate it — and almost every startup error is really a complaint about the graph's roads, not its buildings.

## Related Concepts
- Module Resolution Order
- Circular Dependencies

## Diagram
```mermaid
flowchart TD
    A[Root Module] --> B[Discover Reachable Modules]
    B --> C[Walk Imports Providers Controllers Exports]
    C --> D[Build Dependency Graph]
    D --> E[Instantiate Providers]
    E --> F{Resolvable in Scope}
    F -->|yes| G[App Boots]
    F -->|no| H[Bootstrap Error]
```
