---
title: "2026-12-15 - NestJS - Learning Point 152"
tags:
  - learning
  - nestjs
created: 2026-12-15
---

# The Module System as a Static Analysis Problem: How NestJS Detects Unresolvable Dependencies Before Startup

## English

When you run a NestJS app, the framework does not simply start listening and hope for the best. Before a single request is served, the container compiles a dependency graph: it walks every module, reads the metadata attached to each provider class, and resolves what each constructor parameter needs. The resolution is reflective rather than a separate compile-time pass: the container reads the metadata that TypeScript emitted at build time, but it does so at runtime, while it is instantiating providers during bootstrap. If a provider declares a dependency that no module in its scope exports, the container knows this before the constructor body ever runs — the error is raised while resolving the dependency, not from inside the constructor.

This is why the error «Nest can't resolve dependencies of the UserService (?, ConfigService)» appears at boot rather than at request time. The question marks are the container's way of saying: I found the parameter list, I read the metadata, but I could not match this slot to a provider in the visible graph. The key insight is that this is a graph problem, not a runtime problem. The container is essentially checking whether every node has an inbound edge from a module that is actually imported in the right scope.

There are three common reasons a slot stays unresolved. First, the provider exists but the module exporting it is not imported where the consumer lives — the edge is missing. Second, the provider exists and is imported, but it is not listed in the `exports` array of the exporting module — the edge exists but is not visible. Third, the dependency is a circular reference that the container cannot linearise without an explicit `forwardRef`. Each of these is a different kind of graph defect, and the error message is the same, which is why reading the module graph carefully matters more than reading the error text.

A useful mental model: imagine your modules as rooms in a building, and providers as equipment. A provider in room A can only see equipment that room A owns or that room A has been explicitly told is available from another room. NestJS does not let you reach through walls. This is deliberate — it is what makes the module boundary a real boundary rather than a convention. If you find yourself exporting everything from a shared module to make errors go away, you are removing walls rather than fixing the wiring.

Practically, when you hit an unresolved dependency, the fastest diagnostic is to trace the chain: which module declares the consumer, which modules does it import, and which of those actually exports the provider. The container's error is a starting point, not a diagnosis. The real question is always: does the path from consumer module to provider module exist in the import graph, and is every edge on that path visible?

## 中文

當你啟動一個 NestJS 應用程式，框架並不是隨便開始監聽然後祈禱一切順利。在服務任何一個請求之前，容器會先編譯一張依賴圖：它走訪每一個模組，讀取每個 provider 類別上附加的 metadata，然後解析每個建構子參數需要什麼。這個解析是反射式的，而不是一趟獨立的編譯期分析：容器讀取的是 TypeScript 在建置期輸出的 metadata，但它是在執行期、於啟動期間例項化 provider 的過程中讀的。如果某個 provider 宣告了一個在其作用域內沒有任何模組匯出的依賴，容器在建構子本體執行之前就已經知道——錯誤是在解析依賴時拋出的，而不是從建構子裡面冒出來的。

這就是為什麼「Nest can't resolve dependencies of the UserService (?, ConfigService)」這種錯誤會出現在啟動時，而不是請求時。那些問號是容器在說：我找到了參數清單，我讀了 metadata，但我無法把這個位置對應到可見圖譜中的某個 provider。關鍵洞察在於：這是圖論問題，不是執行期問題。容器本質上是在檢查：每一個節點是否都有一條來自「在正確作用域內被實際 import 的模組」的入邊。

槽位無法解析通常有三個原因。第一，provider 存在，但匯出它的模組沒有在消費者所在之處被 import——邊不見了。第二，provider 存在且已被 import，但它沒有被列在匯出模組的 `exports` 陣列中——邊存在但不可見。第三，依賴是循環引用，容器在沒有明確 `forwardRef` 的情況下無法線性化。這三種都是不同類型的圖缺陷，但錯誤訊息卻一模一樣，所以仔細閱讀模組圖比閱讀錯誤文字更重要。

一個好用的心智模型：把模組想像成建築物裡的房間，provider 是設備。房間 A 裡的 provider 只能看見房間 A 自己擁有的設備，或是房間 A 被明確告知「可以從別的房間取得」的設備。NestJS 不讓你穿牆。這是刻意設計——這正是讓模組邊界成為真正邊界、而非僅是慣例的原因。如果你發現自己為了讓錯誤消失而把共用模組裡所有東西都匯出，你其實是在拆牆，而不是在修正接線。

實務上，遇到無法解析的依賴時，最快的診斷方式是追蹤鏈路：哪個模組宣告了消費者、它 import 了哪些模組、其中哪些模組真的匯出了該 provider。容器的錯誤只是起點，不是診斷。真正的問題永遠是：從消費者模組到 provider 模組的路徑，在 import 圖中是否存在？而那條路徑上的每一條邊是否都可見？

## Key Takeaway

NestJS resolves dependencies reflectively at boot, while instantiating providers, so an unresolved dependency is a missing or invisible edge in the module import graph rather than a surprise that only shows up when the code path is hit.

## Related Concepts
- Module import graph
- Provider visibility and exports

## Diagram
```mermaid
flowchart TD
    A[App Boot] --> B[Compile Container]
    B --> C[Walk Every Module]
    C --> D[Read Provider Metadata]
    D --> E[Resolve Constructor Params]
    E --> F[Check Graph Edges]
    F --> G[Unresolved Slot]
    F --> H[Graph Valid]
```
