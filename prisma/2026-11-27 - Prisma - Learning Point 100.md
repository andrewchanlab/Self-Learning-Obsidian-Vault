---
title: "2026-11-27 - Prisma - Learning Point 100"
tags:
  - learning
  - prisma
created: 2026-11-27
---

# Prisma in Edge Runtimes: What Runs Without Node APIs

## English

Edge runtimes (Cloudflare Workers, Vercel Edge Functions, Deno Deploy) are not Node.js. They expose a subset of the Web platform: fetch, Request, Response, crypto, streams, and timers. There is no fs, no net, no child_process, no native addons, and no arbitrary TCP sockets in most cases. That matters for Prisma because the classic Prisma Client is a JavaScript wrapper around a separate query engine binary — a native executable that the client talks to over a local socket or pipe. If your runtime cannot spawn a process or open a raw socket, the classic engine cannot run there at all. This is the structural reason Prisma needed a different architecture for the edge, and why driver adapters exist: they replace the engine's role in connection management with a database driver that speaks the runtime's own networking primitives (for example HTTP-based drivers for serverless-friendly databases).

A second constraint is size. Edge bundles are uploaded per deployment and cold-started on demand, so every kilobyte of dependency counts. The generated Prisma Client is not small: it includes the query compiler, the type machinery stripped at build time, and the runtime that shapes results. Historically the engine binary was tens of megabytes and simply could not be shipped to an edge worker. Even the Rust-free client, which compiles queries to SQL in JavaScript or WebAssembly, adds weight you must budget for. The practical consequence is that you often cannot use the full client at the edge, and you must decide whether the edge function itself queries the database or calls an origin service that does.

A third issue is connection lifetime. Edge functions are ephemeral and may run in hundreds of locations simultaneously. A traditional connection pool assumes a long-lived process holding a fixed number of connections; an edge fleet assumes nothing. If each of a thousand edge invocations opens a connection, your database will refuse most of them. This is why edge deployments usually pair Prisma with a connection proxy, an HTTP-based data API, or a caching layer that sits in front of the database. The ORM is not the problem here — the network topology is — but the ORM's defaults were designed for a world of long-lived servers, so you must override them deliberately.

A fourth consideration is behaviour differences. Edge runtimes may lack Node's Buffer, process.env, and parts of the crypto module. Prisma's runtime uses some of these internally; the client has been progressively adapted, but third-party extensions and middleware may not be. Environment variables are typically injected at build or deploy time, not read from a .env file at runtime, so your datasource URL wiring must change. Logging also differs: console output may be buffered or dropped, so structured logging to an external sink is safer than relying on stdout.

The takeaway is not that Prisma cannot run at the edge — it can, with the right adapter and architecture — but that the edge is a different execution model, and you should choose it for latency or geography reasons, not because it is fashionable. If your workload is a single-region API with a normal connection pool, a conventional Node server is simpler, cheaper, and easier to debug. If you truly need global low-latency reads, consider whether the read path can be served from a cache or a replicated store rather than from Prisma at the edge.

## 中文

邊緣執行環境（Edge runtime，例如 Cloudflare Workers、Vercel Edge Functions、Deno Deploy）並不是 Node.js。它們只提供 Web 平臺的一個子集：fetch、Request、Response、crypto、streams 與計時器。沒有 fs、沒有 net、沒有 child_process、沒有原生擴充模組，而且在大多數情況下也沒有任意 TCP socket。這一點對 Prisma 影響很大，因為傳統的 Prisma Client 本質上是一個 JavaScript 封裝層，背後有一個獨立的查詢引擎（query engine）二進位檔——一個原生可執行檔，Client 透過本機 socket 或管道與它溝通。如果你的執行環境不能啟動子行程或開啟原始 socket，傳統引擎根本無法在該處執行。這正是 Prisma 必須為邊緣環境設計另一套架構的結構性原因，也是 driver adapter 存在的理由：它們以能使用該執行環境自身網路原語的資料庫驅動程式，取代引擎在連線管理中的角色（例如針對 serverless 友善資料庫的 HTTP 型驅動程式）。

第二個限制是體積。邊緣環境的打包檔是按部署上傳、按需冷啟動的，所以每一 KB 的相依套件都要計較。產生的 Prisma Client 並不小：它包含查詢編譯器、在建置時被剝離的型別機制，以及負責塑造結果的執行時期。歷史上引擎二進位檔動輒數十 MB，根本不可能塞進邊緣 worker。即使是無 Rust 的 Client（把查詢編譯成 SQL 的工作改由 JavaScript 或 WebAssembly 執行），仍然會增加你必須編列預算的重量。實務上的後果是：你往往無法在邊緣使用完整的 Client，而必須決定究竟是由邊緣函式直接查詢資料庫，還是由它呼叫源站的服務來查。

第三個問題是連線生命週期。邊緣函式是短命的，而且可能同時在數百個地點執行。傳統連線池假設有一個長駐行程持有固定數量的連線；邊緣叢集則假設什麼都沒有。如果一千個邊緣呼叫各開一條連線，你的資料庫會拒絕大部分連線。這就是為什麼邊緣部署通常會搭配連線代理、HTTP 型資料 API，或放在資料庫前面的快取層。這裡的問題不在 ORM 本身，而在網路拓撲；但 ORM 的預設值是為長駐伺服器的世界設計的，所以你必須刻意覆寫它們。

第四個考量是行為差異。邊緣環境可能缺少 Node 的 Buffer、process.env 以及 crypto 模組的部分功能。Prisma 的執行時期內部會用到其中一些；Client 已逐步調適，但第三方擴充與中介層未必跟得上。環境變數通常是在建置或部署時注入，而不是執行時從 .env 檔讀取，所以你的 datasource URL 接線方式必須改變。日誌記錄也不同：console 輸出可能被緩衝或丟棄，因此把結構化日誌送到外部收集端，比依賴 stdout 安全。

結論不是 Prisma 不能在邊緣執行——配合正確的 adapter 與架構，它可以——而是邊緣是另一種執行模型，你應該為了延遲或地理因素選擇它，而不是因為它流行。如果你的工作負載是單一區域的 API 搭配正常的連線池，傳統 Node 伺服器更簡單、更便宜、也更好除錯。如果你真的需要全球低延遲讀取，先考慮讀取路徑能否由快取或複本儲存來服務，而不是在邊緣直接跑 Prisma。

## Key Takeaway

Edge runtimes lack processes and raw sockets, so Prisma there requires driver adapters, a connection proxy or data API, and a deliberate decision about whether the edge should query the database at all.

## Related Concepts
- Driver adapters
- Connection pooling

## Diagram
```mermaid
flowchart TD
    A[Edge Runtime] --> B[Web APIs Only]
    B --> C[No fs net or child process]
    C --> D[Classic Prisma Engine Fails]
    D --> E[Driver Adapters Needed]
    E --> F[HTTP Based Drivers]
    B --> G[Small Bundle Budget]
    G --> H[Full Client Often Too Heavy]
```
