---
title: "2026-11-29 - NestJS - Learning Point 109"
tags:
  - learning
  - nestjs
created: 2026-11-29
---

# NestJS Without a Server: Scripts, Workers, and the Standalone Application Pattern

## English

One of the least-appreciated parts of NestJS is that it is not really a web framework — it is a dependency injection container with optional HTTP. The `NestFactory.create()` method returns an `INestApplication` that you call `.listen(3000)` on, but `NestFactory.createApplicationContext()` returns an `INestApplicationContext` that never listens on a port. This is the standalone application pattern: you get the full module graph, DI, lifecycle hooks, and providers, but no HTTP server. It is the right tool for CLI scripts, batch jobs, migration runners, queue consumers, and one-off maintenance tasks that need your services but should not open a socket.

Why does this matter? Consider a script that needs to send a welcome email to every user who signed up yesterday. You could write a plain Node script that imports your `UsersService` and `MailService` directly — but then you have to manually construct them, manually wire their dependencies, manually read configuration, manually initialise the database connection. With `NestFactory.createApplicationContext(AppModule)`, you get all of that for free: the container resolves `UsersService`, which gets its `Repository`, which gets its `DataSource`, which was configured from `ConfigService`. You also get `onModuleInit` and `onApplicationShutdown` hooks, so your database connection is opened and closed correctly. The script becomes five lines of business logic instead of fifty lines of plumbing.

The gotcha is lifecycle. In a standalone context, `onModuleInit` runs when the context is created, but `onApplicationShutdown` only runs if you explicitly call `app.close()`. If your script throws an unhandled exception and exits, connections may not be released cleanly. The pattern is to wrap your work in a `try/finally` and call `await app.close()` in the `finally`, or to register a `process.on('SIGINT', ...)` handler that closes the context. NestJS also supports `app.enableShutdownHooks()` on standalone contexts, which hooks into Node's `SIGTERM`/`SIGINT` and calls the shutdown lifecycle — but that is intended for long-running processes, not for scripts that finish in seconds.

A related pattern is the hybrid application: `NestFactory.create()` followed by `app.connectMicroservice()` and `app.startAllMicroservices()`. This boots both an HTTP server and, say, a Kafka consumer in the same process, sharing the same DI container. It is useful when a small service needs to accept both REST calls and queue messages, but it comes with the cost of coupling their lifecycles — a crash in one transport can take down the other. For most cases, a standalone context running a queue consumer is cleaner: the consumer process has no HTTP surface, no attack surface, and can be scaled independently from the API.

A final consideration: standalone contexts are also the right way to write integration tests that do not need HTTP. `Test.createTestingModule({ imports: [AppModule] }).compile()` gives you a testing module; calling `.createNestApplication()` on it gives you an HTTP app, but calling `.compile()` and then `moduleRef.get(SomeService)` gives you a standalone context you can poke at directly. This is often faster than spinning up Supertest, because you skip the HTTP layer entirely and call service methods as plain functions. The trade-off is that you no longer test the routing, guards, pipes, and serialisation — so use standalone tests for service-level integration and full `createNestApplication()` tests for end-to-end coverage.

## 中文

NestJS 最少被欣賞的部分之一，是它其實不是網頁框架 — 它是一個依賴注入容器，HTTP 只是選項。`NestFactory.create()` 回傳 `INestApplication`，你對它呼叫 `.listen(3000)`；但 `NestFactory.createApplicationContext()` 回傳 `INestApplicationContext`，永遠不會監聽任何埠。這就是獨立應用程式模式：你拿到完整的模組圖、DI、生命週期鉤子、provider，但沒有 HTTP 伺服器。它是 CLI 腳本、批次工作、遷移執行器、佇列消費者，以及需要你的服務但不該開 socket 的一次性維護任務的正確工具。

為什麼這很重要？想像一個腳本，要寄歡迎信給昨天註冊的每位使用者。你可以寫一個純 Node 腳本，直接匯入 `UsersService` 和 `MailService` — 但這樣你得手動建構它們、手動接上依賴、手動讀取設定、手動初始化資料庫連線。用 `NestFactory.createApplicationContext(AppModule)`，這些全部免費：容器解析 `UsersService`，它拿到它的 `Repository`，Repository 拿到它的 `DataSource`，而 DataSource 是由 `ConfigService` 設定的。你也拿到 `onModuleInit` 和 `onApplicationShutdown` 鉤子，所以資料庫連線會正確開啟和關閉。腳本從五十行管線程式碼變成五行業務邏輯。

陷阱在生命週期。在獨立 context 中，`onModuleInit` 在 context 建立時執行，但 `onApplicationShutdown` 只有在你明確呼叫 `app.close()` 時才執行。如果你的腳本拋出未處理例外而退出，連線可能不會乾淨釋放。模式是用 `try/finally` 包住工作，在 `finally` 裡 `await app.close()`；或註冊 `process.on('SIGINT', ...)` 處理器來關閉 context。NestJS 也支援在獨立 context 上 `app.enableShutdownHooks()`，它會掛上 Node 的 `SIGTERM`／`SIGINT` 並呼叫關機生命週期 — 但那是為長時間執行的程序設計的，不是為幾秒就結束的腳本。

一個相關模式是混合式應用程式：`NestFactory.create()` 之後接 `app.connectMicroservice()` 和 `app.startAllMicroservices()`。這會在同一程序啟動 HTTP 伺服器和（比如）Kafka 消費者，共用同一個 DI 容器。當一個小服務需要同時接受 REST 呼叫和佇列訊息時有用，但代價是它們的生命週期被綁在一起 — 一個傳輸崩潰可能拖垮另一個。多數情況下，用獨立 context 跑佇列消費者更乾淨：消費者程序沒有 HTTP 表面、沒有攻擊面，可以與 API 獨立擴展。

最後一個考量：獨立 context 也是寫不需要 HTTP 的整合測試的正確方式。`Test.createTestingModule({ imports: [AppModule] }).compile()` 給你一個測試模組；對它呼叫 `.createNestApplication()` 會給你 HTTP 應用程式，但呼叫 `.compile()` 然後 `moduleRef.get(SomeService)` 給你一個可以直接戳的獨立 context。這通常比啟動 Supertest 快，因為你完全跳過 HTTP 層，把服務方法當普通函數呼叫。取捨是你不再測試路由、guard、pipe、序列化 — 所以服務層整合用獨立測試，端到端覆蓋用完整的 `createNestApplication()` 測試。

## Key Takeaway

`NestFactory.createApplicationContext()` gives you the full DI graph without a socket, making it the right tool for scripts, workers, and service-level integration tests.

## Related Concepts
- NestFactory.createApplicationContext
- INestApplicationContext

## Diagram
```mermaid
flowchart TD
    A[Script Entry] --> B[Create Application Context]
    B --> C[Resolve Providers]
    C --> D[Run Business Logic]
    D --> E[onModuleInit Fires]
    D --> F[Call app close]
    F --> G[onApplicationShutdown Fires]
    G --> H[Connections Released]
```
