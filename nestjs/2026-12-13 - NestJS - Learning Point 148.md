---
title: "2026-12-13 - NestJS - Learning Point 148"
tags:
  - learning
  - nestjs
created: 2026-12-13
---

# Why NestJS Prefers Composition to Inheritance — and What That Buys You

## English

NestJS offers `extends` in many places. You can extend `HttpException` to build custom errors, extend `PassportStrategy` for auth, extend `ValidationPipe` to tweak validation. But the framework's core composition story is not inheritance — it is decoration and injection. The reason is that inheritance couples you to a base class's constructor signature, its lifecycle, and its version. Decorators and injected collaborators do not.

Consider a service that needs logging, caching, and metrics. The inheritance approach would be a `BaseService` with all three baked in, and every service extends it. The moment one service needs caching but not metrics, you are either duplicating code or adding flags to the base class. The NestJS approach is to inject a `Logger`, a `CacheService`, and a `MetricsService` — each independently swappable, each mockable in tests, each replaceable in a different module.

This is why the framework's cross-cutting features are implemented as decorators and interceptors rather than base classes. An `@UseInterceptors(CacheInterceptor)` on a controller adds caching without touching the controller's class hierarchy. A `@SetMetadata` decorator attaches policy without a base class. You compose behaviour by stacking metadata and wiring collaborators, not by deepening a tree.

The trade-off is that composition is more verbose in small cases. Extending a base class is one line; injecting three collaborators is three constructor parameters plus three provider registrations. NestJS accepts that verbosity because it scales: a codebase with a shallow class tree and explicit wiring is easier to refactor, easier to test, and easier to reason about than one with a deep inheritance chain where every subclass inherits every ancestor's assumptions.

The practical rule that follows: when you are tempted to make a `BaseController` or `BaseService`, ask whether the shared behaviour could be a decorator, an interceptor, or an injected helper instead. Most of the time it can, and the resulting code is flatter, more testable, and less coupled to the framework's internals.

## 中文

NestJS 在很多地方提供 `extends`。你可以繼承 `HttpException` 來建立自訂錯誤、繼承 `PassportStrategy` 做認證、繼承 `ValidationPipe` 來調整驗證。但框架核心的組合故事不是繼承——而是裝飾與注入。原因是繼承會把你綁在基底類別的建構簽章、它的生命週期、它的版本上。Decorator 和注入的協作者不會。

考慮一個需要 logging、caching、metrics 的 service。繼承的做法是一個把三者都烤進去的 `BaseService`，每個 service 都繼承它。一旦某個 service 要 caching 但不要 metrics，你要嘛重複程式碼，要嘛在基底類別加旗標。NestJS 的做法是注入一個 `Logger`、一個 `CacheService`、一個 `MetricsService`——每個都可獨立替換、在測試裡可 mock、在不同模組裡可換掉。

這就是為什麼框架的橫切功能是用 decorator 和 interceptor 實作，而不是基底類別。controller 上的 `@UseInterceptors(CacheInterceptor)` 加上 caching，卻不碰 controller 的類別階層。`@SetMetadata` decorator 附上策略，不需要基底類別。你透過堆疊 metadata 和接上協作者來組合行為，而不是把一棵樹挖深。

代價是，在小情況下組合比較囉嗦。繼承基底類別是一行；注入三個協作者是三個建構參數加三個 provider 註冊。NestJS 接受這份囉嗦，因為它會規模化：類別樹淺、接線明確的程式庫，比重繼承鏈——每個子類都繼承每個祖先的假設——更容易重構、更容易測試、更容易推理。

由此得出的實用規則：當你想做 `BaseController` 或 `BaseService` 時，先問共用的行為能不能是 decorator、interceptor 或注入的 helper。大多數時候可以，而結果的程式碼更扁平、更好測、對框架內部耦合更少。

## Key Takeaway

NestJS composes behaviour through decorators and injected collaborators, not base classes, because shallow trees and explicit wiring scale better than deep inheritance.

## Related Concepts
- Decorator-based composition
- Cross-cutting concerns via interceptors

## Diagram
```mermaid
flowchart TD
    A[Service Needs Behaviour] --> B{Choose Approach}
    B --> C[Inheritance BaseService]
    B --> D[Composition Injection]
    C --> E[Deep Class Tree Coupled]
    C --> F[Flags and Duplication]
    D --> G[Inject Logger Cache Metrics]
    D --> H[Decorators and Interceptors]
    G --> I[Swappable Mockable Testable]
    H --> I
```
