---
title: "2026-12-12 - NestJS - Learning Point 145"
tags:
  - learning
  - nestjs
created: 2026-12-12
---

# Async Providers and the Boot Barrier: Why Startup Order Is a Real Constraint

## English

NestJS lets you declare a provider with `useFactory` and mark it `async`, which means the container will `await` the factory before handing the result to anyone who injects it. This is how you do things like open a database connection, fetch a secret from a vault, or warm a cache before the first request arrives. The important thing to understand is that this creates a boot barrier: the entire application does not finish starting until every async provider has resolved. If one of them hangs, the app hangs; if one throws, boot fails. That is usually what you want, but it means startup time is the sum (roughly) of your slowest async providers, not the fastest.

The mechanics are worth knowing. When the container encounters an async factory, it does not block the event loop — it stores a promise and continues resolving other providers that do not depend on it. Only when something actually injects that provider does the container await the promise. So the graph is resolved in dependency order, and independent branches of the graph can resolve concurrently. This is why a well-structured app with several async providers can still boot quickly: they are not serialised unless one depends on another.

A common mistake is putting expensive work in an async provider that does not need to be there. If you fetch a list of feature flags from a remote service at boot, and that service is slow or down, your app will not start. A better pattern is to make the provider resolve quickly with a safe default and refresh in the background, or to make the dependency optional and degrade gracefully. The boot barrier is a hard constraint, so anything you put behind it is something that can prevent your service from coming up.

Another subtlety: async providers interact with the lifecycle hooks. `onModuleInit` fires after the module's providers are resolved, but the order across modules follows the dependency graph, not the order you wrote the files. If you need a guarantee that service A is initialised before service B, encode that as a dependency (B injects A), not as a hope about file order. The container will honour the dependency; it will not honour your intuition about alphabetical order.

Finally, remember that async providers are not free at runtime. Each one is a promise that must be resolved, and the container tracks it. For a handful of them this is negligible. For dozens, you are adding measurable startup latency and more failure modes. The discipline is to ask, for each async provider: does the app genuinely need this value before the first request, or could it be lazily loaded, cached, or defaulted? The ones that pass that test deserve the boot barrier; the rest are just slowing you down.

## 中文

NestJS 允許你用 `useFactory` 宣告 provider 並標記為 `async`，意思是容器會 `await` 這個工廠函式，再把結果交給任何注入它的人。這就是你在第一個請求到達前開啟資料庫連線、從 vault 取得密鑰、或預熱快取的方法。重要的是要理解：這會形成一道啟動屏障（boot barrier）——在每一個 async provider 解析完成之前，整個應用程式都不算啟動完成。如果其中一個卡住，應用就卡住；如果其中一個拋錯，啟動就失敗。這通常是你要的，但也意味著啟動時間大致是你最慢那幾個 async provider 的總和，而不是最快的。

機制本身值得了解。當容器遇到 async 工廠，它不會阻塞事件迴圈——它會存下一個 promise，繼續解析其他不依賴它的 provider。只有當真的有東西注入那個 provider 時，容器才會 await 那個 promise。所以圖是按依賴順序解析的，而圖中彼此獨立的支線可以並行解析。這就是為什麼結構良好、有多個 async provider 的應用仍然能快速啟動：除非其中一個依賴另一個，否則它們不會被序列化。

常見的錯誤是把昂貴的工作放進一個其實不需要那樣的 async provider。如果你在啟動時從遠端服務抓一份 feature flag 清單，而那個服務很慢或掛了，你的應用就起不來。更好的模式是讓 provider 用安全的預設值快速解析、在背景刷新，或者讓這個依賴變成可選、能優雅降級。啟動屏障是硬性限制，所以你放在它後面的任何東西，都是可能讓服務起不來的東西。

另一個微妙之處：async provider 會與生命週期鉤子互動。`onModuleInit` 會在模組的 provider 解析完成後觸發，但跨模組的順序是依賴圖決定的，不是你寫檔案的順序。如果你需要保證服務 A 先於服務 B 初始化，就把這件事編碼成依賴（讓 B 注入 A），而不是祈禱檔案順序。容器會尊重依賴，不會尊重你對字母順序的直覺。

最後，記得 async provider 在執行期不是免費的。每一個都是一個必須被解析的 promise，容器會追蹤它。少數幾個無所謂；幾十個就會加上可觀的啟動延遲和更多失敗模式。紀律是：對每個 async provider 問一句——應用程式真的在第一個請求之前就需要這個值嗎？還是可以延遲載入、快取、或用預設值？通過這個測試的才值得啟動屏障，其餘的只是在拖慢你。

## Key Takeaway

Every async provider is a gate the app must pass before serving traffic; keep the gate small and make each one genuinely necessary.

## Related Concepts
- Async Providers
- Lifecycle Hooks

## Diagram
```mermaid
flowchart TD
    A[Container scans providers] --> B[Async factory found]
    B --> C[Promise stored]
    C --> D[Other providers resolve]
    D --> E[Injection requested]
    E --> F[Container awaits promise]
    F --> G[Boot barrier clears]
    F --> H[Boot fails on reject]
```
