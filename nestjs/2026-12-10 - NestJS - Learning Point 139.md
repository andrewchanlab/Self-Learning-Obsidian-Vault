---
title: "2026-12-10 - NestJS - Learning Point 139"
tags:
  - learning
  - nestjs
created: 2026-12-10
---

# NestJS as a Runtime Contract: Why the Framework Can Outlive Your Framework Choices

## English

One of the least-discussed but most consequential properties of NestJS is that your business logic is written against a set of interfaces that do not mention HTTP. A service class with `@Injectable()` and a plain method signature knows nothing about Express, Fastify, WebSockets, or gRPC. That is not just a stylistic nicety — it is what allows the same service to be invoked from an HTTP controller, a microservice message handler, a scheduled cron job, and a test, without any changes.

This is why NestJS is sometimes described as a 'meta-framework': it defines a programming model (modules, providers, decorators, lifecycle hooks) that is independent of the transport underneath. The transport is supplied by an adapter — `@nestjs/platform-express` by default, `@nestjs/platform-fastify` as an alternative — and the adapter is responsible for translating between the framework's abstract request/response model and the concrete library's API. When you swap adapters, your controllers and services do not change; only the platform-specific bits (like `@Res()` usage or middleware signatures) do.

The same principle extends beyond HTTP. A message handler decorated with `@MessagePattern()` receives the same kind of context object and can inject the same providers as an HTTP controller. A cron job decorated with `@Cron()` runs inside the same IoC container and can call the same services. This is why the same codebase can be deployed as a REST API in one environment and as a worker process in another, with the only change being which module gets bootstrapped in `main.ts`.

The trade-off is that the abstraction is not free. Anything that is transport-specific — streaming responses, WebSocket handshakes, gRPC metadata — needs the escape hatches (`@Res()`, `@ConnectedSocket()`, `@GrpcMetadata()`), and once you use those, your code is no longer portable. The discipline is to keep the escape hatches at the edges (controllers, gateways) and let services stay transport-agnostic. When a service starts importing `Request` from Express, you have leaked the transport into your domain, and the portability that NestJS was supposed to give you is gone.

A useful test: if you deleted every controller in your app, could your services still be compiled and unit-tested? If yes, you are using the meta-framework as intended. If no, you have coupled your business logic to HTTP, and the framework is merely decorating Express rather than abstracting it.

## 中文

NestJS 最少被討論、卻最關鍵的特性之一，是你的商業邏輯是對著一組「不提及 HTTP」的介面撰寫的。一個掛了 `@Injectable()` 的 service class，加上樸素的方法簽章，對 Express、Fastify、WebSocket、gRPC 一無所知。這不只是風格上的講究 — 正是這一點讓同一個 service 能被 HTTP controller、microservice message handler、排程 cron job 以及測試呼叫，而完全不用修改。

這就是為何 NestJS 有時被形容為「meta-framework（元框架）」：它定義了一套程式設計模型（module、provider、decorator、lifecycle hook），獨立於底下的 transport。Transport 由 adapter 提供 — 預設是 `@nestjs/platform-express`，替代方案是 `@nestjs/platform-fastify` — adapter 負責在框架抽象的 request/response 模型與具體函式庫的 API 之間翻譯。當你換 adapter，你的 controller 與 service 不變；只有平臺相關的部分（例如 `@Res()` 的用法、middleware 簽章）會變。

同樣的原則延伸到 HTTP 之外。標了 `@MessagePattern()` 的 message handler 收到的是同類的 context 物件，也能注入與 HTTP controller 相同的 provider。標了 `@Cron()` 的排程工作在同一個 IoC container 內執行，也能呼叫同樣的 service。這就是為何同一份程式碼可以在某個環境部署為 REST API、在另一個環境部署為 worker process，唯一差別是 `main.ts` 啟動哪個 module。

代價是抽象不是免費的。任何與 transport 相關的東西 — streaming response、WebSocket handshake、gRPC metadata — 都需要逃生口（`@Res()`、`@ConnectedSocket()`、`@GrpcMetadata()`），而一旦用了，你的程式碼就不再可攜。紀律在於：把逃生口留在邊緣（controller、gateway），讓 service 保持 transport-agnostic。當某個 service 開始 import Express 的 `Request`，你就把 transport 洩漏進你的領域層，NestJS 原本要給你的可攜性就消失了。

一個好用的測試：如果你把應用裡每個 controller 都刪掉，你的 service 還能編譯、還能做單元測試嗎？能，代表你正確地使用了這個 meta-framework；不能，代表你的商業邏輯已耦合到 HTTP，框架只是在裝飾 Express，而不是在抽象它。

## Key Takeaway

NestJS is a transport-agnostic programming model — the moment a service imports Express types, you have traded portability for convenience.

## Related Concepts
- The Platform Abstraction: Express vs Fastify Under the Hood
- NestJS as a Meta-Framework: The Layer Between Node and Your Business Logic

## Diagram
```mermaid
flowchart TD
    A[Business Logic Service] --> B[Injectable Provider]
    B --> C[HTTP Controller]
    B --> D[Message Handler]
    B --> E[Cron Job]
    B --> F[Test]
    C --> G[Platform Adapter]
    G --> H[Express or Fastify]
```
