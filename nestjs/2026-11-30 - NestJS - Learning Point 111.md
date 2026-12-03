---
title: "2026-11-30 - NestJS - Learning Point 111"
tags:
  - learning
  - nestjs
created: 2026-11-30
---

# Serving Two Audiences From One Codebase: REST and GraphQL Side by Side

## English

A common assumption is that a NestJS app must choose either REST controllers or a GraphQL schema. In practice NestJS lets both coexist in the same process, and understanding how they share the container is a useful lesson in how the framework is layered. The GraphQL module (@nestjs/graphql) installs an adapter (Apollo or Mercurius) that mounts a single endpoint, typically /graphql, while your @Controller() classes keep serving their own routes. Both resolve providers from the same module graph.

What this means concretely: a UsersService injected into a UsersResolver and into a UsersController is the same singleton instance, so business logic, caching and transactions are shared. You write the domain layer once and expose it through two surfaces. The typical motivation is that a mobile client wants one round-trip with nested data (GraphQL) while internal services or third parties want simple cacheable REST endpoints. Rather than duplicating, you keep the service as the source of truth and let each surface shape its own view.

There are real costs. GraphQL schemas are code-first or schema-first in NestJS: code-first uses decorators like @ObjectType() and @Field() on classes, schema-first uses SDL files and generated types. Either way the schema is a second contract to maintain, and the N+1 query problem (one resolver call per list item hitting the database) becomes your responsibility — usually solved with a DataLoader that batches lookups per request. REST endpoints, by contrast, tend to be naturally batched by the client's request shape.

Another wrinkle: guards, interceptors and pipes apply to both surfaces, but the ExecutionContext differs. A guard that calls context.switchToHttp().getRequest() will throw when invoked from a GraphQL resolver, because there is no HTTP request in that context — you must use GqlExecutionContext.create(context).getContext() instead, or write the guard to branch on context.getType(). This is the single most common bug when adding GraphQL to an existing REST app.

Finally, authentication usually needs to work on both. A Passport JWT strategy registered normally works for REST; for GraphQL you typically wrap it in a custom guard that translates the GraphQL context into something the strategy understands, or use a dedicated GraphQL guard. The pattern to internalise: NestJS treats transports as adapters over a shared container, so 'adding GraphQL' is really 'mounting a second adapter that resolves the same providers through a different execution context'.

## 中文

常見的假設是 NestJS 應用必須在 REST controller 與 GraphQL schema 之間二選一。實務上 NestJS 容許兩者共存於同一個 process，而理解它們如何共用容器，正是理解框架分層的好教材。GraphQL 模組（@nestjs/graphql）會安裝一個 adapter（Apollo 或 Mercurius），掛載單一 endpoint，通常是 /graphql；而你的 @Controller() 類別則繼續服務自己的路由。兩者都從同一個 module graph 解析 provider。

具體來說：一個被注入到 UsersResolver 與 UsersController 的 UsersService 是同一個 singleton 實例，所以業務邏輯、快取、交易都共用。你只寫一次 domain 層，然後透過兩個介面曝光。典型動機是：行動客戶端想要一次往返就拿到巢狀資料（GraphQL），而內部服務或第三方則想要簡單、可快取的 REST endpoint。與其複製，你讓 service 成為唯一真相來源，每個介面各自塑形。

代價是真實的。NestJS 的 GraphQL schema 有 code-first 與 schema-first 兩種：code-first 用 @ObjectType()、@Field() 等裝飾器標在類別上，schema-first 用 SDL 檔與產生的型別。無論哪種，schema 都是第二份要維護的契約，而 N+1 查詢問題（清單每一項各打一次資料庫）也變成你的責任 — 通常用 DataLoader 在每個請求內批次查詢來解決。相對地，REST endpoint 的批次通常自然由客戶端的請求形狀決定。

另一個細節：guard、interceptor、pipe 對兩個介面都適用，但 ExecutionContext 不同。一個呼叫 context.switchToHttp().getRequest() 的 guard，在 GraphQL resolver 被呼叫時會拋錯，因為那個 context 裡沒有 HTTP request — 你必須改用 GqlExecutionContext.create(context).getContext()，或讓 guard 依 context.getType() 分支。這是把 GraphQL 加進既有 REST 應用時最常見的單一 bug。

最後，驗證通常要兩邊都能用。以正常方式註冊的 Passport JWT strategy 對 REST 有效；對 GraphQL 你通常要包一層自訂 guard，把 GraphQL context 轉成 strategy 能理解的東西，或用專屬的 GraphQL guard。要內化的模式是：NestJS 把 transport 視為共用容器上的 adapter，所以「加上 GraphQL」其實是「掛載第二個 adapter，透過不同的 execution context 解析同一批 provider」。

## Key Takeaway

REST and GraphQL can share one NestJS container and one service layer, but guards and context handling must be transport-aware.

## Related Concepts
- Going Beyond HTTP: WebSockets, GraphQL and the Adapter Abstraction
- The Execution Context

## Diagram
```mermaid
flowchart TD
    Client[Client Requests] --> Rest[REST Controllers]
    Client --> Graph[GraphQL Endpoint]
    Rest --> Shared[Shared Service Singleton]
    Graph --> Shared
    Shared --> Domain[Domain Logic]
    Graph --> Resolver[Resolvers]
    Resolver --> Loader[DataLoader Batching]
    Loader --> Shared
```
