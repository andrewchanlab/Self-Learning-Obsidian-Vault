---
title: "2026-12-15 - NestJS - Learning Point 154"
tags:
  - learning
  - nestjs
created: 2026-12-15
---

# Why the Container Is a Recipe Book, Not a Warehouse: Instantiating Providers Lazily and the Singleton Default

## English

A common misconception is that the NestJS container holds instances of your providers. In fact, what the container holds is a set of recipes: for each token, it knows how to build the thing — which class to call, which factory to run, which value to hand back. A singleton instance is created exactly once, during bootstrap, and then cached for the lifetime of the application. Nothing has to ask for it first: the container instantiates every provider in every module as it boots, which is the singleton default and the reason most NestJS apps start fast even with hundreds of providers.

Think of a restaurant kitchen. The menu lists every dish, and during opening the kitchen cooks everything on the menu in dependency order — the sauce before the dish that uses it. NestJS behaves the same way: a provider that is declared in a module is instantiated during bootstrap even if nothing ever injects it, because the container instantiates every provider in every module. What is genuinely lazy is only the request-scoped and transient providers.

Instantiation has an important consequence for startup order. During boot, the container resolves the graph and instantiates providers in dependency order: if A depends on B, B is constructed first. Only request-scoped providers are created per request and transient providers per consumer; every singleton is built once, at startup. This is also why `onModuleInit` lifecycle hooks run for every singleton provider — the hook is called on the instance, and by the time the hook fires every singleton has one.

When you request a provider at runtime with `app.get(SomeService)` or `moduleRef.get(SomeService)`, you are asking the container to look up the recipe and, if the singleton has not yet been built, build it now. The container does not rebuild it on subsequent calls. This is different from request-scoped providers, where a new instance is created per request and the recipe is executed each time — which is exactly why request-scoped providers are more expensive.

Understanding the recipe model clarifies several behaviours that otherwise look inconsistent. A provider's constructor runs once, not per request, so state stored on `this` is shared across all requests — a fact that surprises people who expect per-request isolation. Conversely, if you need fresh state per request, you must change the scope explicitly. The container is not a warehouse of objects; it is a book of instructions, and it only follows an instruction when someone asks for the result.

## 中文

一個常見的誤解是：NestJS 容器裡存放著你的 provider 例項。事實上，容器存放的是一套食譜：對每個 token，它知道如何建構那樣東西——要呼叫哪個類別、要執行哪個 factory、要交回哪個值。singleton 例項會在啟動期間建立恰好一次，然後在應用程式的整個生命週期中被快取；不需要先有誰來要求它——容器在啟動時會例項化每個模組裡的每一個 provider。這就是 singleton 預設值，也是為什麼大多數 NestJS 應用程式即使有數百個 provider 也能快速啟動的原因。

想像一間餐廳廚房。選單列出每一道菜，而開店準備期間廚房會依照依賴次序把整張單都煮好——先醬汁，後面那道用到它的菜。NestJS 的行為相同：一個在模組中宣告的 provider，即使從未被注入到任何地方，也會在啟動期間被例項化，因為容器會例項化每個模組裡的每一個 provider。真正延遲建立的，只有 request-scoped 與 transient 的 provider。

例項化對啟動順序有重要後果。啟動期間，容器解析圖譜並依依賴順序例項化 provider：如果 A 依賴 B，B 會先被建構。只有 request-scoped 的 provider 會每個請求建立一次，transient 的則每個消費者建立一次；每一個 singleton 都在啟動時建立一次。這也是為什麼 `onModuleInit` 生命週期鉤子會對每個 singleton provider 執行——鉤子是呼叫在例項上的，而到鉤子觸發時，每個 singleton 都已經有例項了。

當你在執行期用 `app.get(SomeService)` 或 `moduleRef.get(SomeService)` 要求一個 provider 時，你是在請容器查閱食譜，如果那個 singleton 還沒被建構，就現在建構它。容器不會在後續呼叫時重建它。這與 request-scoped provider 不同：後者每個請求都建立新例項，食譜每次都被執行——這正是 request-scoped provider 更昂貴的原因。

理解食譜模型能釐清幾個原本看似不一致的行為。provider 的建構子只執行一次，不是每個請求一次，所以存在 `this` 上的狀態會被所有請求共用——這讓期待每請求隔離的人大吃一驚。反過來說，如果你需要每個請求都有全新狀態，就必須明確改變作用域。容器不是物件倉庫，而是一本操作說明書，只有在有人要求結果時，它才會照著說明書做。

## Key Takeaway

The NestJS container stores recipes rather than instances, building every singleton once at bootstrap in dependency order and caching it — which is why constructor side effects and shared state behave the way they do.

## Related Concepts
- Provider instantiation order
- Singleton vs request scope

## Diagram
```mermaid
flowchart TD
    A[Provider declared in module] --> B[Recipe registered for token]
    B --> C{Requested by consumer}
    C -->|No| D[Constructor never runs]
    C -->|Yes| E[Resolve dependencies first]
    E --> F[Instantiate provider once]
    F --> G[Cache singleton instance]
    G --> H[Reuse on later requests]
```
