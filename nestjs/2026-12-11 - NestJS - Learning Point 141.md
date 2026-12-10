---
title: "2026-12-11 - NestJS - Learning Point 141"
tags:
  - learning
  - nestjs
created: 2026-12-11
---

# The Module Graph as a Compile-Time Check: What the Container Proves Before Your Code Runs

## English

Most people think of the NestJS module graph as a runtime wiring diagram. It is also a static proof, performed at boot, that every dependency a provider declares can actually be satisfied. When `NestFactory.create()` runs, the container walks the module graph, collects every provider token that each module exports, and then tries to resolve each provider's constructor parameters against the tokens visible to its module. If a parameter has no matching provider, boot fails with `Nest can't resolve dependencies of the X (?)`. That error is not a runtime bug in your handler; it is a failed proof, and it happens before any request arrives.

This is why the module graph deserves to be read like a type system. A module's `exports` array is a promise: 'any module that imports me may depend on these tokens.' A module's `imports` array is a claim: 'I need whatever these modules export.' The container checks the claim against the promise, transitively, at boot. If module A imports B and B imports C, A does not automatically see C's exports — only B's. That is the single most surprising rule for newcomers, and it is deliberate: it forces you to declare the dependency you actually use, rather than inheriting it through a chain. The result is a graph where every edge is visible in source code.

The graph also catches a class of bugs that would otherwise appear only under load. Suppose a provider is declared in two modules with the same token. The container will happily instantiate both, and each module will get its own copy. If that provider holds state — a cache, a counter, a connection — you now have two caches, two counters, two connections, and a bug that looks like a race condition. The fix is to declare the provider once, export it from a shared module, and import that module wherever it is needed. The graph makes this pattern obvious; the absence of the pattern is what causes the bug.

A related discipline is to treat `forwardRef` as a code smell rather than a tool. Circular module dependencies usually mean two modules are really one module, or that a shared piece of logic belongs in a third module that both import. The container can resolve circles with `forwardRef`, but the resulting graph is harder to reason about, harder to test in isolation, and prone to subtle initialisation-order bugs, because whichever side is constructed first sees an incompletely initialised partner. If you find yourself reaching for `forwardRef`, the better question is usually: which of these two modules is doing too much?

Finally, remember that the graph is checked once, at boot, and then frozen. Adding providers at runtime is not part of the framework's model; the container does not re-validate the graph after startup. That is a feature: it means the graph you tested is the graph that runs. It also means that anything dynamic — a plugin system, a tenant-specific provider — has to be modelled as a provider that reads configuration at construction time, not as a provider that appears later. Design the graph so that it is complete before the first request, and the container's boot-time proof becomes a genuine safety net rather than a formality.

## 中文

多數人把 NestJS 的模組圖想成執行時的接線圖。它同時也是一份在啟動時進行的靜態證明：證明某個 provider 宣告的每一項依賴，實際上都能被滿足。當 `NestFactory.create()` 執行時，容器會走訪模組圖，收集每個模組匯出的每一個 provider token，然後嘗試用該模組可見的 token 去解析每個 provider 的建構子參數。如果某個參數找不到對應的 provider，啟動就會失敗，並拋出 `Nest can't resolve dependencies of the X (?)`。這個錯誤不是你 handler 裡的執行時 bug；它是一份失敗的證明，而且發生在任何請求抵達之前。

這就是為什麼模組圖值得像型別系統一樣去閱讀。一個模組的 `exports` 陣列是一項承諾：「任何 import 我的模組，都可以依賴這些 token。」一個模組的 `imports` 陣列則是一項主張：「我需要這些模組所匯出的東西。」容器會在啟動時遞迴地拿主張去核對承諾。如果模組 A import 了 B，而 B import 了 C，A 不會自動看見 C 的匯出——只看見 B 的。這是新手最感意外的一條規則，而且是刻意的：它強迫你宣告自己真正使用的依賴，而不是透過鏈條繼承。結果就是一個每一條邊都能在原始碼中看見的圖。

這個圖也會攔下一類原本只會在高負載下才浮現的 bug。假設某個 provider 以同一個 token 在兩個模組裡各被宣告一次。容器會很樂意把兩者都實例化，而每個模組會拿到自己的一份。如果那個 provider 持有狀態——快取、計數器、連線——你現在就有兩個快取、兩個計數器、兩條連線，以及一個看起來像競態條件的 bug。解法是只宣告一次，從一個共用模組匯出，然後在需要的地方 import 那個模組。模組圖讓這個模式一目了然；而這個模式的缺席，正是 bug 的成因。

相關的一項紀律，是把 `forwardRef` 當成程式碼異味，而不是工具。循環的模組依賴通常意味著兩個模組其實是一個模組，或者某段共用邏輯應該放進第三個模組、由兩者共同 import。容器可以用 `forwardRef` 解開循環，但產生的圖更難推理、更難單獨測試，而且容易出現微妙的初始化順序 bug，因為先被建構的那一方會看到一個尚未完整初始化的夥伴。如果你發現自己伸手去拿 `forwardRef`，更好的問題通常是：這兩個模組之中，哪一個做得太多了？

最後，要記住這張圖只在啟動時檢查一次，然後就凍結了。在執行時新增 provider 並不是這個框架模型的一部分；容器在啟動之後不會重新驗證這張圖。這是一項優點：它意味著你測試過的圖，就是實際運行的圖。它也意味著任何動態的東西——外掛系統、租戶專屬的 provider——都必須被建模成「在建構時讀取設定的 provider」，而不是「稍後才出現的 provider」。把圖設計成在第一個請求之前就完整，容器的啟動時證明就會成為真正的安全網，而不是形式。

## Key Takeaway

The module graph is validated once at boot, so treat exports and imports as a compile-time contract that catches wiring bugs before the first request.

## Related Concepts
- Circular dependencies
- Module boundaries

## Diagram
```mermaid
flowchart TD
    A[Boot NestFactory create] --> B[Walk module graph]
    B --> C[Collect exported tokens]
    C --> D[Resolve constructor params]
    D --> E{Token visible}
    E -->|yes| F[Provider instantiated]
    E -->|no| G[Boot fails unresolved dependency]
    F --> H[Requests served]
```
