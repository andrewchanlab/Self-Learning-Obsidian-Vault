---
title: "2026-11-27 - NestJS - Learning Point 101"
tags:
  - learning
  - nestjs
created: 2026-11-27
---

# Choosing a Transport: HTTP, WebSocket, gRPC and Kafka as Interchangeable Pipes

## English

In NestJS, a transport is simply the mechanism by which messages arrive at and leave your application. The default is HTTP, but the framework also ships first-class support for WebSockets, gRPC, MQTT, Redis pub/sub, NATS and Kafka through the microservices package. The important insight is that your handler logic does not change shape based on transport: a class annotated with @Controller still receives messages, and its methods still return values or promises. What changes is the decorator you use to read the incoming payload and the shape of the message envelope that the transport delivers. HTTP gives you a request with headers, query and body; gRPC gives you a typed protobuf message; Kafka gives you a record with a key, value, partition and offset. The framework abstracts the surface but not the semantics.

The transport is selected at bootstrap time. For a hybrid app you call app.connectMicroservice() with an options object that names the transport (for example Transport.KAFKA or Transport.GRPC) and supplies transport-specific settings such as broker addresses, consumer group IDs or a proto file path. You can run HTTP and one or more microservice transports in the same process, which is why the term hybrid application exists. The HTTP side listens on a port; the microservice side connects outward to a broker or listens on a separate socket. Both share the same dependency injection container, so a service that writes to the database can be called from an HTTP controller and from a Kafka consumer without duplication.

Message patterns matter because they determine how the transport routes to your handler. In request-response style transports (gRPC, TCP, NATS request-reply), the client sends a pattern like { cmd: 'getUser' } and awaits a reply. In event style transports (Kafka, Redis pub/sub, MQTT), the client publishes and does not expect a response; the handler is decorated with @EventPattern rather than @MessagePattern. The distinction is not cosmetic: with @EventPattern there is no reply channel, so throwing an exception does not notify anyone. You need to log, retry, or route to a dead-letter topic yourself. This is the same producer-consumer discipline you would apply in any message broker, just expressed through NestJS decorators.

Error handling also shifts. An HttpException thrown inside an HTTP handler becomes a status code with a JSON body. The same exception thrown inside a Kafka consumer has nowhere to go; the framework will log it, but the message has already been acknowledged or will be redelivered depending on the consumer configuration. gRPC is different again: exceptions are mapped to gRPC status codes, and you can attach metadata to the error. Understanding these mappings is what separates a developer who uses NestJS microservices from one who debugs them at 2am. The transport is a contract, and the contract defines what failure looks like.

The practical takeaway is to treat transport as a deployment concern rather than a domain concern. Your services and DTOs should not know whether they are being called over HTTP or Kafka. Controllers are the thin adapters that translate transport-specific envelopes into domain calls. When you keep that boundary clean, moving a feature from a synchronous HTTP endpoint to an asynchronous Kafka consumer is a matter of writing a new controller, not rewriting the business logic. That is the real payoff of the transport abstraction.

## 中文

在 NestJS 裡，傳輸方式（transport）說到底就係訊息入出應用程式嘅渠道。預設係 HTTP，但框架透過 microservices 套件亦原生支援 WebSocket、gRPC、MQTT、Redis pub/sub、NATS 同 Kafka。關鍵洞見係：你嘅處理邏輯唔會因為傳輸方式而改變形狀。一個標咗 @Controller 嘅類別依然會收訊息，佢嘅方法依然會回傳值或者 promise。變嘅只係你讀取傳入 payload 嘅裝飾器，以及該傳輸方式所帶嘅訊息信封形狀。HTTP 俾你 request，有 headers、query 同 body；gRPC 俾你一個有型別嘅 protobuf 訊息；Kafka 俾你一條 record，有 key、value、partition 同 offset。框架抽象咗表面，但無抽象到語意。

傳輸方式係喺啟動時揀嘅。喺混合應用（hybrid application）入面，你會呼叫 app.connectMicroservice()，傳入一個 options 物件，指明 transport（例如 Transport.KAFKA 或 Transport.GRPC），並提供該傳輸專屬嘅設定，例如 broker 位址、consumer group ID 或者 proto 檔路徑。你可以在同一個 process 入面同時跑 HTTP 同一個或幾個 microservice 傳輸，呢個就係「混合應用」呢個詞嘅由來。HTTP 嗰邊喺某個 port 監聽；microservice 嗰邊就向外連去 broker，或者喺另一個 socket 監聽。兩邊共用同一個依賴注入容器，所以一個寫資料庫嘅 service 可以由 HTTP controller 呼叫，亦可以由 Kafka consumer 呼叫，唔需要重複寫。

訊息模式（message pattern）好重要，因為佢決定傳輸方式點樣路由去你嘅 handler。喺請求-回應式傳輸（gRPC、TCP、NATS request-reply）入面，client 送出一個好似 { cmd: 'getUser' } 嘅 pattern，然後等回覆。喺事件式傳輸（Kafka、Redis pub/sub、MQTT）入面，client 只係發佈，唔期望有回應；呢類 handler 用 @EventPattern 而唔係 @MessagePattern 標記。呢個分別唔係裝飾：用 @EventPattern 嘅話根本無回覆渠道，所以拋出例外唔會通知到任何人。你要自己 log、重試，或者路由去死信 topic（dead-letter topic）。呢個就係任何 message broker 都要遵守嘅生產者-消費者紀律，只係用 NestJS 裝飾器表達出嚟。

錯誤處理亦會轉變。喺 HTTP handler 入面拋出嘅 HttpException 會變成一個 status code 加 JSON body。同一個例外喺 Kafka consumer 入面拋出就無處可去；框架會 log 佢，但訊息視乎 consumer 設定，要麼已經被 acknowledge，要麼會被重投。gRPC 又唔同：例外會映射成 gRPC status code，而且你可以喺錯誤上面附加 metadata。明白呢啲映射，就係「用 NestJS microservices」同「凌晨兩點 debug NestJS microservices」嘅分別。傳輸方式係一份合約，而合約定義咗失敗係咩樣。

實務上嘅重點係：把傳輸方式當成部署層面嘅關注點，而唔係領域層面嘅關注點。你嘅 services 同 DTOs 唔應該知道佢哋係經 HTTP 定 Kafka 被呼叫。Controllers 就係薄薄嘅轉接器，將傳輸專屬嘅信封翻譯成領域呼叫。當你守住呢條界線，將一個功能由同步 HTTP endpoint 搬去非同步 Kafka consumer，就只係寫一個新 controller，而唔係重寫商業邏輯。呢個就係傳輸抽象真正嘅回報。

## Key Takeaway

In NestJS, transport is a deployment choice, not a domain choice — controllers are thin adapters that translate transport-specific envelopes (HTTP request, Kafka record, gRPC message) into the same service calls.

## Related Concepts
- Message Patterns vs Event Patterns
- Hybrid Applications

## Diagram
```mermaid
flowchart TD
    A[Bootstrap] --> B[HTTP Listener]
    A --> C[connectMicroservice]
    C --> D[Transport Choice]
    D --> E[WebSocket]
    D --> F[gRPC]
    D --> G[Kafka]
    B --> H[Controller Handler]
    E --> H
    F --> H
    G --> H
```
