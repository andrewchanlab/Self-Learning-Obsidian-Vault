---
title: "2026-12-07 - NestJS - Learning Point 130"
tags:
  - learning
  - nestjs
created: 2026-12-07
---

# Choosing the Right Level of Abstraction: Service, Repository, or Controller

## English

One of the most common sources of messy NestJS codebases is putting logic at the wrong layer. The framework doesn't enforce where business rules live — it just gives you modules, controllers, services and (optionally) repositories — so teams drift into patterns like fat controllers that do everything, or anaemic services that just forward calls to a repository. Both are symptoms of the same problem: nobody agreed on what each layer is for.

A useful mental model: a controller's job is to translate between the outside world (HTTP, WebSocket, gRPC) and your domain. That means parsing the request into a DTO, calling one service method, and returning a value. It should contain almost no branching logic — no `if (user.role === 'admin')`, no database calls, no third-party API calls. If a controller is longer than about twenty lines, something belongs in a service. The controller is your adapter; the service is your domain.

A service's job is to express a use case in domain terms: `placeOrder`, `cancelSubscription`, `transferFunds`. It may call a repository, an outbound HTTP client, an event emitter, or other services. The key discipline is that a service should not know about HTTP — no `Request`, no `Response`, no status codes. If you find yourself importing `@nestjs/common`'s HTTP types into a service, that's a smell: the same service should be callable from a cron job, a message consumer, or a test without any HTTP scaffolding.

A repository's job is persistence. It knows about SQL, ORM entities, transactions. It should not know about business rules — it shouldn't decide whether an order can be cancelled, only how to save the fact that it was. When repositories start containing `if (order.status === 'shipped') throw ...`, business logic has leaked downward, and now every caller has to remember that rule.

The pragmatic test: if you wanted to add a GraphQL resolver or a CLI command that does the same thing as an existing HTTP endpoint, how much code would you have to duplicate? If the answer is "almost none, just call the service", your layering is right. If the answer is "a lot, because the logic is in the controller", it's time to move code. This single question catches most layering mistakes before they calcify.

## 中文

NestJS 程式碼庫之所以混亂，最常見的來源之一，就是把邏輯放錯層。框架不會強制你業務規則住在哪裡——它只給你 modules、controllers、services，還有（可選的）repositories——所以團隊往往漂向某些模式，例如什麼都做的肥胖 controller，或只是把呼叫轉發給 repository 的貧血 service。兩者都是同一個問題的症狀：沒有人對每一層該做什麼達成共識。

一個好用的心智模型：controller 的工作，是在外部世界（HTTP、WebSocket、gRPC）和你的領域之間做翻譯。也就是說，把請求解析成 DTO、呼叫一個 service 方法、回傳一個值。它幾乎不該包含分支邏輯——不該有 `if (user.role === 'admin')`、不該有資料庫呼叫、不該有第三方 API 呼叫。如果一個 controller 超過大約二十行，就有東西該搬進 service 了。controller 是你的 adapter；service 是你的領域。

service 的工作，是用領域詞彙表達一個使用案例：`placeOrder`、`cancelSubscription`、`transferFunds`。它可能會呼叫 repository、對外 HTTP client、event emitter，或其他 service。關鍵紀律是：service 不該知道 HTTP——不該有 `Request`、不該有 `Response`、不該有 status code。如果你發現自己在 service 裡 import `@nestjs/common` 的 HTTP 型別，那是個壞味道：同一個 service 應該能在 cron job、message consumer 或測試裡被呼叫，完全不需要任何 HTTP 鷹架。

repository 的工作是持久化。它懂 SQL、懂 ORM entity、懂 transaction。它不該懂業務規則——它不該決定一張訂單能不能取消，只該負責保存「它被取消了」這個事實。當 repository 開始出現 `if (order.status === 'shipped') throw ...`，代表業務邏輯往下洩漏了，現在每個呼叫方都得記得這條規則。

務實的測試方法：如果你想加一個 GraphQL resolver 或 CLI 指令，做跟現有 HTTP endpoint 一樣的事，你得複製多少程式碼？如果答案是「幾乎不用，只要呼叫那個 service」，你的分層是對的。如果答案是「很多，因為邏輯都在 controller 裡」，那就該搬程式碼了。這一個問題，就能在分層錯誤固化之前抓到大多數問題。

## Key Takeaway

Controllers translate, services express use cases, repositories persist — and the test for correct layering is how much code you'd duplicate to expose the same behaviour through a different transport.

## Related Concepts
- Controllers Direct Traffic, Services Do the Work
- NestJS and the Database Layer: TypeORM, Prisma and the Repository Pattern

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Controller]
    B --> C[Parse into DTO]
    C --> D[Call one Service method]
    D --> E[Service]
    E --> F[Express use case in domain terms]
    F --> G[Repository]
    G --> H[Persistence only]
    E --> I[Outbound clients events other services]
```
