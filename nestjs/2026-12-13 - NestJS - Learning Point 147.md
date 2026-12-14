---
title: "2026-12-13 - NestJS - Learning Point 147"
tags:
  - learning
  - nestjs
created: 2026-12-13
---

# The Provider Is a Recipe, Not an Object: How the Container Reads Your Class

## English

When you write `@Injectable() export class OrdersService { constructor(private readonly repo: OrdersRepository) {} }`, you have not created an instance. You have handed the container a recipe. The class is a constructor function; the decorator attaches metadata that says 'this class can be instantiated by the container, and its constructor parameters need to be resolved'. The actual object appears only when something asks for it.

This distinction matters because it explains a class of errors that surprise newcomers. If you inject `OrdersService` into a controller but forget to list it in the module's `providers` array, the container will fail at boot with a message about unresolved dependencies — even though the class exists and compiles fine. The class is a valid recipe; the container just was not told to cook it. Conversely, if you list a class in `providers` but never inject it anywhere, it is still instantiated eagerly at boot (unless it is lazy-loaded), because the default scope is singleton and the container builds every singleton up front.

A useful analogy is a restaurant kitchen. The `providers` array is the prep list: 'we are preparing these dishes tonight'. The constructor parameters are the ingredients each dish needs. If a dish needs an ingredient that is not on any prep list, the kitchen cannot start service. The container builds the whole graph before the first request arrives, and any missing node stops the whole thing.

This is why the boot sequence is a real constraint, not a formality. A provider whose constructor throws, or whose async factory rejects, will prevent the app from listening on its port. The container does not start serving and patch things up later; it either assembles the full graph or it fails loudly. That failure is a feature: it means you find wiring mistakes at deploy time, not at 3am when a specific route is hit.

The mental model to keep is: providers are declarations, not instances. The instance is a runtime artefact the container produces, caches, and hands out. Once you see your classes as recipes, the container's behaviour — eager instantiation, singleton caching, boot-time failure — all follows naturally.

## 中文

當你寫 `@Injectable() export class OrdersService { constructor(private readonly repo: OrdersRepository) {} }`，你並沒有建立實例。你交給容器一份食譜。這個 class 是一個建構函式；decorator 附上 metadata，說「這個 class 可以由容器實例化，它的建構參數需要被解析」。真正的物件只有在某個東西要求它時才出現。

這個區別很重要，因為它解釋了一類讓新手意外的錯誤。如果你把 `OrdersService` 注入到 controller，卻忘了在模組的 `providers` 陣列裡列出它，容器會在啟動時失敗，訊息說依賴無法解析——儘管這個 class 存在、也編譯得好好的。這個 class 是有效的食譜；只是容器沒被告知要煮它。反過來說，如果你在 `providers` 列了一個 class，卻從沒在任何地方注入它，它仍然會在啟動時被積極實例化（除非是延遲載入），因為預設 scope 是 singleton，而容器會在一開始就把每個 singleton 建好。

一個好用的類比是餐廳廚房。`providers` 陣列是備料清單：「今晚我們要準備這些菜」。建構參數是每道菜需要的食材。如果一道菜需要某樣不在任何備料清單上的食材，廚房就無法開始出餐。容器在第一個請求到達之前就把整張圖建好，任何缺失的節點都會讓整件事停擺。

這就是為什麼啟動順序是真正的限制，不是形式。建構函式會拋錯的 provider，或 async factory 會 reject 的 provider，都會讓應用無法監聽它的 port。容器不會先開始服務、之後再補救；它要嘛把整張圖組起來，要嘛大聲失敗。那個失敗是特性：意思是你在部署時就發現接線錯誤，而不是凌晨三點某條路由被命中時才發現。

要記住的心智模型是：provider 是宣告，不是實例。實例是容器產出、快取、發送的執行期產物。一旦你把 class 看成食譜，容器的行為——積極實例化、singleton 快取、啟動時失敗——就全都順理成章了。

## Key Takeaway

A provider is a recipe the container cooks on demand; the instance is a runtime artefact, and a missing ingredient stops the whole kitchen at boot.

## Related Concepts
- Provider registration and the providers array
- Eager singleton instantiation

## Diagram
```mermaid
flowchart TD
    A[Class with Injectable] --> B[Metadata Recipe]
    B --> C[Providers Array]
    C --> D[Container Reads Graph]
    D --> E{All Ingredients Found}
    E -->|yes| F[Instantiate Singletons]
    E -->|no| G[Boot Fails Loudly]
    F --> H[App Listens]
```
