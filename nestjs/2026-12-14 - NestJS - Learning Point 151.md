---
title: "2026-12-14 - NestJS - Learning Point 151"
tags:
  - learning
  - nestjs
created: 2026-12-14
---

# The NestJS Application Context Is Not Your App: What Actually Lives in the Container

## English

People often say 'the NestJS app' when they mean the HTTP server, but these are two different things. NestFactory.create() gives you an INestApplication — a container plus an HTTP adapter plus a listening socket. NestFactory.createApplicationContext() gives you an INestApplicationContext — just the container, no adapter, no port. The distinction matters because the container is the real product; the server is one possible front door. Understanding what is inside the context explains why some code works in tests, scripts and workers, and some does not.

An ApplicationContext contains the fully instantiated provider graph: every singleton provider, every module, every lifecycle hook, every configuration value. It does instantiate controllers, but with no transport attached there are no routes to bind: no request ever reaches them, so guards, interceptors and pipes never run against their methods. It also does not run the HTTP-specific parts of the boot sequence, such as binding middleware or registering global pipes against a router. The official docs are explicit that get() retrieves an instance of a controller or provider from the application context, so a standalone app can still pull a controller out and call it directly. What it does run is onModuleInit, onApplicationBootstrap, and on shutdown, onModuleDestroy and beforeApplicationShutdown. So a service that needs a database connection, a cache warmup or a scheduled job registration can live happily in a context-only app.

This is why standalone applications work. A CLI script can call NestFactory.createApplicationContext(AppModule), grab a service with app.get(MyService), call a method, and then app.close() to trigger graceful shutdown. A queue worker can do the same: it boots the container, resolves the processor class, and starts consuming. The same AppModule that powers your HTTP server powers the worker, because the container does not care about transport. This is the practical payoff of the modular design — you are not writing two apps, you are writing one container and two entry points.

The subtlety is that some code assumes an adapter exists. The application-context interface simply does not offer app.getHttpServer(), app.use() or app.enableCors() — those are HTTP-application APIs, so calling them on a context is a compile-time type error rather than a runtime failure. Middleware registered via configure(consumer) in a module is only applied when an adapter is present, so a module that relies on middleware for authentication will behave differently in a worker. The fix is to move that logic into guards or interceptors, which live at the framework layer and are transport-agnostic, or to explicitly re-register it in the worker entry point. Knowing which layer a concern belongs to is what makes the same container safe in both worlds.

A useful rule of thumb: if a piece of code needs to know about HTTP, it should be a controller, a guard, an interceptor or a pipe — things that only exist when an adapter is present. If it needs to know about the domain, it should be a provider, and providers should work in any context. When you find yourself wanting to call app.use() from a service, that is a signal that the concern has leaked into the wrong layer, and the same signal tells you the code will break the moment you run it in a worker or a test.

## 中文

人們常說「NestJS 應用程式」，其實指的是 HTTP 伺服器，但這兩者是不同的東西。NestFactory.create() 給你一個 INestApplication——一個容器加上一個 HTTP adapter 再加上一個監聽中的 socket。NestFactory.createApplicationContext() 給你一個 INestApplicationContext——只有容器，沒有 adapter，沒有 port。這個區別很重要，因為容器才是真正的產物；伺服器只是其中一個可能的門面。理解 context 裡面有什麼，就能解釋為什麼有些程式碼在測試、腳本和 worker 裡能跑，有些則不行。

一個 ApplicationContext 包含完整實例化的 provider 圖：每個 singleton provider、每個模組、每個生命週期 hook、每個設定值。它確實會實例化 controller，但因為沒有傳輸層，也沒有路由可綁：沒有任何請求會到達它們，guard、interceptor 同 pipe 也就永遠不會對它們的方法生效。它也不會執行啟動序列中 HTTP 專屬的部分，例如綁定 middleware 或在 router 上註冊 global pipe。它會執行的是 onModuleInit、onApplicationBootstrap，以及關閉時的 onModuleDestroy 和 beforeApplicationShutdown。所以一個需要資料庫連線、快取預熱或排程工作註冊的 service，可以安然活在只有 context 的應用程式裡。

這就是 standalone application 之所以可行的原因。一個 CLI 腳本可以呼叫 NestFactory.createApplicationContext(AppModule)，用 app.get(MyService) 取得某個 service，呼叫一個方法，然後 app.close() 觸發優雅關閉。一個佇列 worker 也可以這樣做：啟動容器、解析 processor 類別、開始消費。驅動你 HTTP 伺服器的同一個 AppModule 也驅動 worker，因為容器不在乎傳輸層。這就是模組化設計的實際回報——你不是在寫兩個應用程式，你是在寫一個容器和兩個入口。

微妙之處在於，有些程式碼假設 adapter 存在。application context 的介面根本沒有 app.getHttpServer()、app.use() 或 app.enableCors()——它們屬於 HTTP 應用的 API，所以在 context 上呼叫它們是編譯期的型別錯誤，而不是執行期拋錯。透過模組裡 configure(consumer) 註冊的 middleware，只有在 adapter 存在時才會套用，所以一個依賴 middleware 做認證的模組，在 worker 裡行為會不同。解法是把那段邏輯搬進 guard 或 interceptor——它們活在框架層、與傳輸無關——或在 worker 入口明確重新註冊。知道一個關注點屬於哪一層，就是讓同一個容器在兩個世界都安全的關鍵。

一個好用的經驗法則：如果一段程式碼需要知道 HTTP，它就該是 controller、guard、interceptor 或 pipe——這些東西只在 adapter 存在時才存在。如果它需要知道領域，它就該是 provider，而 provider 應該在任何 context 都能運作。當你發現自己想從 service 裡呼叫 app.use()，那就是關注點洩漏到錯誤層的訊號，而同一個訊號也告訴你：這段程式碼在你把它放進 worker 或測試的那一刻就會壞掉。

## Key Takeaway

The NestJS container is the real product and the HTTP server is just one adapter on top of it; code that stays in providers works everywhere, while code that reaches for the adapter only works when a server exists.

## Related Concepts
- INestApplicationContext vs INestApplication
- Standalone applications and workers

## Diagram
```mermaid
flowchart TD
    A[NestFactory create] --> B[INestApplication]
    A --> C[INestApplicationContext]
    B --> D[Container Provider Graph]
    B --> E[HTTP Adapter]
    E --> F[Listening Socket]
    C --> D
    D --> G[Modules Providers Hooks]
    D --> H[Services Available]
    F --> I[Controllers Routed]
```
