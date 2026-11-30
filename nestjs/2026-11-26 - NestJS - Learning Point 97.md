---
title: "2026-11-26 - NestJS - Learning Point 97"
tags:
  - learning
  - nestjs
created: 2026-11-26
---

# Reading NestJS Performance: Where the Milliseconds Actually Go

## English

When a NestJS endpoint feels slow, the instinct is to blame the framework. In practice, the framework overhead is usually a small fraction of the total, and the interesting costs sit in a few predictable places. Knowing where to look saves hours of guessing and prevents premature rewrites.

First, understand what the framework does per request. The router matches the path and method, then the request enters the pipeline: middleware, guards, interceptors (before), pipes, the handler, interceptors (after), exception filters if needed. Each of these is a function call, and for a typical controller that is negligible. The costs that grow are the ones that involve I/O or reflection: validation with class-validator walks the DTO's metadata and runs each constraint; serialization with class-transformer walks the response object; guards that call a database or an auth service add a round trip; interceptors that log or trace add allocation. A single round trip to Postgres or Redis will dwarf all the reflection work combined.

Second, look at the database layer. The classic NestJS performance bug is the N+1 query: a repository call inside a loop, or a relation loaded lazily per row. The framework cannot see this, because it is inside your service. Turn on query logging in TypeORM or Prisma, run the endpoint, and count queries. If a list endpoint fires one query per item, that is your problem, not the pipeline. The fix is usually a join, a batch load, or a DataLoader-style aggregation.

Third, watch for accidental per-request work. Request-scoped providers are convenient but create a new instance per request, which means any dependencies they pull in may also become request-scoped transitively. A service that opens a connection or compiles a regex in its constructor becomes expensive when it runs a thousand times a second. Singletons are the default for a reason; reserve request scope for things that genuinely need per-request state, and keep those providers thin.

Fourth, measure before you optimise. Use a profiler (Node's built-in `--prof`, or `clinic` / `0x`) and distributed tracing (OpenTelemetry instrumentation for NestJS exists) to see where time actually goes. Add a simple timing interceptor to log slow handlers and slow downstream calls separately. In most real systems, you will find that the framework's per-request overhead is microseconds while the database, an external API, or a serialization of a huge object dominates. Optimise the dominant cost, not the one that is easiest to blame.

## 中文

當 NestJS 端點感覺很慢，直覺會怪框架。實務上框架開銷通常只佔總時間一小部分，真正有趣成本落在幾個可預測的地方。知道該看哪裡能省下數小時瞎猜，並避免過早重寫。

首先，理解框架每個請求做什麼。路由器比對路徑與方法，然後請求進入管線：中介軟體、守衛、攔截器（前）、管道、處理器、攔截器（後），必要時例外過濾器。每個都是函式呼叫，對典型控制器而言微不足道。會增長的成本是涉及 I/O 或反射的那些：class-validator 驗證會走訪 DTO 中介資料並執行每條約束；class-transformer 序列化會走訪回應物件；呼叫資料庫或驗證服務的守衛多一次往返；記錄或追蹤的攔截器增加配置。一次到 Postgres 或 Redis 的往返，就會讓所有反射工作總和相形見絀。

第二，看資料庫層。經典 NestJS 效能臭蟲是 N+1 查詢：迴圈內呼叫 repository，或每列延遲載入關聯。框架看不到，因為它在你的服務裡。開啟 TypeORM 或 Prisma 的查詢記錄，跑一次端點，數查詢次數。若列表端點每項觸發一次查詢，那是你的問題，不是管線。修法通常是 join、批次載入，或 DataLoader 風格的聚合。

第三，留意意外的每請求工作。請求作用域供應器很方便，但每請求建立新例項，意味著它們拉進的依賴也可能傳遞性地變成請求作用域。一個在建構子開啟連線或編譯正規表示式的服務，每秒跑一千次就變昂貴。單例是預設有其原因；把請求作用域留給真正需要每請求狀態的東西，並讓那些供應器保持精簡。

第四，先量測再最佳化。用分析器（Node 內建 `--prof`，或 `clinic`／`0x`）與分散式追蹤（NestJS 有 OpenTelemetry 儀器化）看時間真正花在哪。加一個簡單計時攔截器，分開記錄慢處理器與慢下游呼叫。多數真實系統中，你會發現框架每請求開銷是微秒級，而資料庫、外部 API，或序列化巨大物件才是主導。最佳化主導成本，而不是最容易怪罪的那個。

## Key Takeaway

NestJS's own per-request overhead is tiny; real latency usually lives in database queries, downstream calls, and accidental per-request work, so profile before you optimise.

## Related Concepts
- N+1 query detection
- Node.js profiling with clinic

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Router matches path and method]
    B --> C[Pipeline middleware guards interceptors pipes]
    C --> D[Handler runs]
    D --> E[Service database layer]
    E --> F[N plus one queries]
    E --> G[Per request provider work]
    D --> H[Interceptors after and filters]
    F --> I[Slow endpoint]
    G --> I
```
