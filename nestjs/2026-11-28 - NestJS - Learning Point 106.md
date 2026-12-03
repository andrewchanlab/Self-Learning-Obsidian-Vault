---
title: "2026-11-28 - NestJS - Learning Point 106"
tags:
  - learning
  - nestjs
created: 2026-11-28
---

# The Adapter Abstraction: One Programming Model, Many Transports

## English

NestJS promises that your business logic does not care how a request arrives. The same controller method can be reached over HTTP, WebSockets, gRPC, or a message queue. This is possible because of adapters: small classes that translate between a transport's native request/response objects and the abstractions NestJS expects. For HTTP, the default adapter wraps Express; for WebSockets, adapters wrap Socket.IO or the `ws` library; for microservices, adapters wrap Kafka, RabbitMQ, Redis, NATS, and others. The controller code you write is identical in every case. What changes is the adapter that sits underneath, converting incoming bytes into a call to your handler and converting the return value back into the transport's format.

The HTTP adapter is the easiest place to see this. When NestJS boots, it creates an Express application (or Fastify, if you chose that adapter) and registers routes based on your controller metadata. Each `@Get('cats/:id')` becomes an Express route with a handler that extracts the parameters, runs the pipeline, calls your method, and sends the result. If you swap to Fastify, NestJS registers the same logical routes on a Fastify instance instead. Your controller does not change; only the adapter does. The adapter is also where Express-specific features live, like middleware registration and the raw request/response objects. If you ever need to reach the underlying framework, you ask the adapter for it, not the framework.

The microservices side is where the abstraction pays off most. A message handler decorated with `@MessagePattern('order.created')` looks almost like a controller method, but the transport underneath might be Kafka, RabbitMQ, or Redis. The adapter receives a message, deserialises it, calls your handler, and publishes the reply. Because the programming model is the same, you can develop and test your handlers without running the actual broker, then swap the transport in production. You can even run HTTP and Kafka in the same application, sharing services and modules, because both are just adapters plugged into the same container.

The trade-off is that the abstraction can leak. Some features are transport-specific: HTTP has status codes and headers, WebSockets have rooms and namespaces, gRPC has streaming and protobuf schemas, Kafka has partitions and offsets. NestJS exposes these through transport-specific decorators and injected objects, but they do not always map cleanly. A guard written for HTTP that reads `request.headers.authorization` will not work for a Kafka message, which has no HTTP headers. This is why the framework provides the `ExecutionContext` abstraction: it lets a guard or interceptor ask "what kind of transport am I in?" and switch behaviour accordingly. The abstraction is a promise of similarity, not identity.

For a developer, the practical lesson is to design your business logic around plain inputs and outputs, then let adapters handle the edges. A service that takes an `Order` object and returns a `Receipt` works over any transport. A service that takes an `Express.Request` is locked to HTTP forever. The adapter abstraction rewards clean boundaries and punishes leaky ones, which is exactly the kind of pressure that keeps a growing codebase maintainable.

## 中文

NestJS 承諾你嘅業務邏輯唔需要理會請求點樣到達。同一個 controller 方法可以經 HTTP、WebSockets、gRPC 或者訊息隊列被呼叫。呢個之所以可行，係因為有 adapter：一啲細細嘅 class，負責喺某種 transport 嘅原生 request/response 物件同 NestJS 期望嘅抽象之間做翻譯。對 HTTP 嚟講，預設 adapter 包住 Express；對 WebSockets 嚟講，adapter 包住 Socket.IO 或者 `ws` 庫；對微服務嚟講，adapter 包住 Kafka、RabbitMQ、Redis、NATS 等等。你寫嘅 controller 程式碼喺每個情況都一模一樣。變嘅係坐喺下面嘅 adapter，佢將收到嘅 bytes 轉做對你 handler 嘅呼叫，再將回傳值轉返做嗰個 transport 嘅格式。

HTTP adapter 係最容易睇到呢點嘅地方。當 NestJS 啟動，佢會建立一個 Express 應用程式（或者 Fastify，如果你揀咗嗰個 adapter），然後根據你嘅 controller metadata 註冊路由。每個 `@Get('cats/:id')` 會變成一條 Express 路由，佢嘅 handler 會抽取參數、跑管道、呼叫你嘅方法、再送出結果。如果你換做 Fastify，NestJS 會喺一個 Fastify 實例上面註冊同樣嘅邏輯路由。你嘅 controller 唔變；變嘅只有 adapter。Adapter 亦係 Express 專屬功能住嘅地方，好似 middleware 註冊同原生 request/response 物件。如果你有需要掂到底層框架，你係向 adapter 攞，唔係向框架攞。

微服務嗰邊就係抽象最值回票價嘅地方。一個用 `@MessagePattern('order.created')` 裝飾嘅訊息 handler，睇落幾乎同一個 controller 方法一樣，但下面嘅 transport 可能係 Kafka、RabbitMQ 或者 Redis。Adapter 收到訊息、反序列化、呼叫你嘅 handler、再發佈回覆。因為編程模型一樣，你可以喺唔跑真正 broker 嘅情況下開發同測試你嘅 handlers，然後喺 production 換入真正嘅 transport。你甚至可以喺同一個應用程式入面同時跑 HTTP 同 Kafka，共用 services 同 modules，因為兩者都只係插喺同一個容器上面嘅 adapter。

代價係抽象會漏。有啲功能係 transport 專屬嘅：HTTP 有 status code 同 headers，WebSockets 有 rooms 同 namespaces，gRPC 有 streaming 同 protobuf schema，Kafka 有 partitions 同 offsets。NestJS 透過 transport 專屬嘅裝飾器同注入物件去暴露呢啲嘢，但佢哋唔一定乾淨咁對應。一個為 HTTP 寫、會讀 `request.headers.authorization` 嘅 guard，唔會喺一條 Kafka 訊息上面行得通，因為佢冇 HTTP headers。呢個就係點解框架提供 `ExecutionContext` 抽象：佢令一個 guard 或者 interceptor 可以問「我而家喺邊種 transport？」然後相應咁切換行為。抽象係相似性嘅承諾，唔係同一性嘅承諾。

對一個開發人員嚟講，實際嘅教訓係：圍繞純粹嘅輸入同輸出設計你嘅業務邏輯，然後俾 adapters 處理邊緣。一個收 `Order` 物件、回傳 `Receipt` 嘅 service，喺任何 transport 上面都行得通。一個收 `Express.Request` 嘅 service 就永遠鎖死喺 HTTP。Adapter 抽象會獎勵乾淨嘅邊界，懲罰漏嘅邊界，而呢種壓力正正就係令一個成長緊嘅 codebase 保持可維護嘅原因。

## Key Takeaway

Adapters let one controller serve HTTP, WebSockets, gRPC, or a message broker, so keeping business logic on plain inputs and outputs is what makes the abstraction pay off.

## Related Concepts
- ExecutionContext
- Transport strategies

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Transport Adapter]
    B --> C[Deserialize and Map]
    C --> D[Controller or Message Handler]
    D --> E[Business Logic]
    E --> F[Return Value]
    F --> G[Adapter Serialize]
    G --> H[Transport Response]
```
