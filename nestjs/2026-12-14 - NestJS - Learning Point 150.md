---
title: "2026-12-14 - NestJS - Learning Point 150"
tags:
  - learning
  - nestjs
created: 2026-12-14
---

# The Discovery Service: How NestJS Finds Every Controller and Provider Without You Listing Them

## English

You never write a registry of controllers. You just add @Controller() to a class, list it in a module's controllers array, and it works. But something has to walk the module graph, find every class, read its metadata, and bind routes. That something is the RouterExplorer, which binds the routes once the graph is built. Alongside it, the @nestjs/core package exposes a DiscoveryService, built on the ModulesContainer, which lets you ask read-only questions about the same graph. It is one of the least-discussed but most useful parts of the framework, because it lets your own code ask the same questions the framework asks: what controllers exist, what providers are registered, what metadata do they carry?

At boot, NestJS builds the module graph first, then instantiates the DiscoveryService with a reference to the ModulesContainer (a Map of module tokens to Module instances). Each Module holds its controllers, providers, imports and exports. The DiscoveryService wraps this with helper methods like getControllers() and getProviders(). From NestJS 10 onwards each of those accepts an optional { metadataKey } filter, so discoveryService.getControllers({ metadataKey: MY_FLAG }) gives you every controller that carries your custom decorator (in NestJS 9 the only option was { include }). There is no generic get() method on the wrapper object; the wrapper exposes an `instance` getter plus fields such as metatype and scope, and for a specific decorator you reach for discoveryService.getMetadataByDecorator(SomeDecorator, wrapper). This is how libraries like @nestjs/swagger and @nestjs/graphql find your endpoints without you registering them anywhere — though note that they read the same ModulesContainer directly through their own scanners rather than going through DiscoveryService.

A practical use case: you want a health endpoint that automatically lists every controller and its routes. You inject DiscoveryService, call getControllers(), read the PATH_METADATA and METHOD_METADATA keys from @nestjs/common/constants, and produce a JSON report. Another use: a plugin system where any class decorated with @Plugin() is automatically registered as a provider — you scan at boot, resolve each one, and call a register() method. This is the same pattern NestJS itself uses internally; you are just applying it to your own domain.

The catch is that DiscoveryService is only useful after the graph exists. You cannot call it in a module's constructor and expect the full picture, because the container is still being built. The safe place is onModuleInit or onApplicationBootstrap of a provider that depends on DiscoveryService — by then, every module has been scanned. Also, discovery returns wrappers, not instances; you must call wrapper.instance to get the actual object, and for request-scoped providers that instance may be a proxy or may not exist yet. Read the scope before assuming.

Finally, discovery is a form of reflection over your own codebase, and it is easy to overuse. If you find yourself scanning every provider on every request, you have probably turned a compile-time concern into a runtime one. Cache the discovery results at boot, treat them as immutable, and keep the scanning in lifecycle hooks. Used well, it turns NestJS from a framework you configure into a framework you query.

## 中文

你從來不用寫一份 controller 的登記表。你只要在類別上加 @Controller()、把它列進模組的 controllers 陣列，它就能運作。但總得有東西去走訪模組圖、找到每個類別、讀取它的 metadata、綁定路由。綁定路由的是 RouterExplorer；而 @nestjs/core 套件裡另有一個 DiscoveryService，透過 ModulesContainer 對外暴露，可以就同一張圖提出唯讀問題。它是框架裡最少被討論、卻最有用的部分之一，因為它讓你的程式碼能問出框架自己也在問的問題：有哪些 controller 存在、哪些 provider 已註冊、它們帶著什麼 metadata？

啟動時，NestJS 會先建好模組圖，然後用一個指向 ModulesContainer（一個把 module token 對應到 Module 實例的 Map）的參考來實例化 DiscoveryService。每個 Module 持有它的 controllers、providers、imports 和 exports。DiscoveryService 用 getControllers()、getProviders() 這類輔助方法把它包起來。由 NestJS 10 起，每個方法都接受一個可選的 { metadataKey } 過濾條件，例如 discoveryService.getControllers({ metadataKey: MY_FLAG }) 就會給你所有帶著你自訂 decorator 的 controller（NestJS 9 只有 { include } 這個選項）。wrapper 物件上並沒有通用的 get() 方法；wrapper 提供的是 instance 這個 getter，以及 metatype、scope 等欄位，而要針對特定 decorator 取 metadata，則用 discoveryService.getMetadataByDecorator(SomeDecorator, wrapper)。@nestjs/swagger 和 @nestjs/graphql 這類函式庫，就是這樣找到你的 endpoint，而不需要你在任何地方登記它們——不過要注意，佢哋係直接讀同一個 ModulesContainer、用自己嘅掃描器，而唔係經由 DiscoveryService。

實用場景：你想要一個 health endpoint，自動列出每個 controller 及其路由。你注入 DiscoveryService，呼叫 getControllers()，從 @nestjs/common/constants 讀取 PATH_METADATA 和 METHOD_METADATA，產出一份 JSON 報告。另一個場景：一個外掛系統，任何標了 @Plugin() 的類別都自動註冊為 provider——你在啟動時掃描、逐一解析、呼叫 register() 方法。這正是 NestJS 自己內部在用的模式；你只是把它套用到自己的領域。

要注意的是，DiscoveryService 只有在圖建好之後才有用。你不能在模組的 constructor 裡呼叫它並期望看到全貌，因為容器還在建構中。安全的位置是某個依賴 DiscoveryService 的 provider 的 onModuleInit 或 onApplicationBootstrap——到那時，每個模組都已被掃描。另外，discovery 回傳的是 wrapper，不是實例；你必須呼叫 wrapper.instance 才能拿到真正的物件，而對於 request-scoped provider，那個實例可能是 proxy，或根本還不存在。先讀 scope 再假設。

最後，discovery 是對你自己程式碼庫的一種反射，很容易用過頭。如果你發現自己在每個請求上都掃描所有 provider，你大概是把一個編譯期的關注點變成了執行期的。在啟動時快取 discovery 結果，把它們當不可變，並把掃描留在生命週期 hook 裡。用得好，它會把 NestJS 從一個「你去設定它」的框架，變成一個「你去查詢它」的框架。

## Key Takeaway

DiscoveryService lets your own code ask the same questions NestJS asks at boot — what controllers and providers exist and what metadata they carry — but only after the module graph is built, so use it in lifecycle hooks and cache the results.

## Related Concepts
- ModulesContainer and the module graph
- Reflector and metadata reading

## Diagram
```mermaid
flowchart TD
    A[App Boot] --> B[Build Module Graph]
    B --> C[ModulesContainer Map]
    C --> D[DiscoveryService]
    D --> E[getControllers]
    D --> F[getProviders]
    E --> G[Wrapper get Metadata]
    F --> G
    G --> H[Filter and Use]
```
