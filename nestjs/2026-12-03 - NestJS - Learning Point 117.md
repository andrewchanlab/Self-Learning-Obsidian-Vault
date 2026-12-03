---
title: "2026-12-03 - NestJS - Learning Point 117"
tags:
  - learning
  - nestjs
created: 2026-12-03
---

# Reading a NestJS Error Message: A Field Guide to the Four Failure Families

## English

NestJS errors are famously verbose, and that verbosity is a feature: each message is a small report about which part of the framework gave up and why. In practice, almost all framework-level errors fall into four families, and learning to recognise them by their opening phrase turns debugging from archaeology into triage. The first family is resolution errors — messages beginning with `Nest can't resolve dependencies of ...`. These mean the container could not find a provider in the current scope. The second is module errors, often phrased as `Nest cannot export a provider/module that is not a part of the currently processed module`. The third is metadata errors, where a decorator was applied to something the framework does not understand. The fourth is runtime errors from your own code that happen to pass through framework layers, such as a `ValidationPipe` rejection or an uncaught exception in a guard.

Resolution errors deserve the most attention because they are the most common. The full message usually names the provider, the argument index, and the module where the resolution was attempted. Read it right to left: the module is where the search failed, the argument index tells you which constructor parameter is missing, and the provider name is what the container was looking for. A very common cause is that you injected an interface rather than a class — TypeScript interfaces vanish at compile time, so there is nothing for the container to look up. The fix is either to inject a concrete class or to use an injection token (`@Inject('MY_TOKEN')`) with a matching custom provider.

Module errors are the second most common and usually point at a copy-paste mistake. If you move a service from one module to another but forget to update the `providers` array, or if you list a module in `exports` that you never imported, the framework will tell you exactly that. These errors are almost always caught at bootstrap, before any request is served, which is a blessing — you find out immediately rather than under load.

Metadata errors are rarer but more confusing when they happen. They typically arise when a decorator is used in a place the framework does not scan, such as a class that is never registered as a provider, or when a custom decorator returns metadata in the wrong shape. The telltale sign is that the error mentions `Reflect` or metadata keys rather than a provider name. When you see this, check whether the class carrying the decorator is actually reachable from the module graph — a decorator on an orphan class is invisible to the framework.

Runtime errors that pass through the framework are the ones users actually see, and they are the ones your exception filters are designed to handle. The distinction matters: framework errors happen at startup and are for you, the developer; runtime errors happen per-request and are for your clients. Keeping these two categories separate in your head — and in your logs — is what makes a NestJS codebase feel predictable rather than magical. When something goes wrong, ask first: is this a graph problem or a request problem? That single question narrows the search dramatically.

## 中文

NestJS 的錯誤訊息以冗長著稱，而這種冗長其實是優點：每一則訊息都是一份小報告，說明框架的哪個部分放棄了、為什麼放棄。實務上，幾乎所有框架層級的錯誤都落在四個家族裡，學會用開頭那句話辨認它們，就能把除錯從考古變成檢傷分類。第一個家族是解析錯誤——以 `Nest can't resolve dependencies of ...` 開頭的訊息。這表示容器在目前的作用域裡找不到某個 provider。第二個是模組錯誤，常見說法是 `Nest cannot export a provider/module that is not a part of the currently processed module`。第三個是 metadata 錯誤，也就是某個裝飾器被套用在框架看不懂的地方。第四個是你自己程式碼的執行期錯誤，只是剛好流經框架層，例如 `ValidationPipe` 的拒絕，或 guard 裡未捕捉的例外。

解析錯誤最值得關注，因為它最常見。完整訊息通常會指出 provider 名稱、參數索引，以及嘗試解析的模組。從右往左讀：模組是搜尋失敗的地方，參數索引告訴你哪個建構子參數缺失，provider 名稱則是容器在找的東西。一個非常常見的成因是你注入了介面而不是類別——TypeScript 的介面在編譯期就消失了，容器根本沒有東西可以查。解法要不是注入具體類別，就是使用注入權杖（`@Inject('MY_TOKEN')`）搭配對應的自訂 provider。

模組錯誤是第二常見的，通常指向複製貼上的疏漏。如果你把某個 service 從一個模組搬到另一個模組，卻忘了更新 `providers` 陣列；或者你在 `exports` 裡列了一個從未 import 的模組，框架會直接告訴你。這類錯誤幾乎總是在啟動時就被抓到，還沒服務任何請求——這是好事，你馬上就知道，而不是等到上線壓力下才發現。

Metadata 錯誤比較少見，但發生時更令人困惑。它們通常出現在裝飾器被用在框架不會掃描的地方，例如一個從未註冊為 provider 的類別，或自訂裝飾器回傳的 metadata 形狀不對。辨識特徵是錯誤訊息提到 `Reflect` 或 metadata 鍵，而不是 provider 名稱。看到這種錯誤時，先檢查掛著裝飾器的那個類別是否真的能從模組圖到達——孤兒類別上的裝飾器，對框架而言是隱形的。

流經框架的執行期錯誤，才是使用者真正看到的，也是你的例外過濾器設計來處理的。這個區分很重要：框架錯誤發生在啟動時，是給開發者看的；執行期錯誤則是每個請求發生，是給客戶端看的。在腦中（以及日誌裡）把這兩類分開，正是讓 NestJS 程式庫感覺可預測、而非魔法的關鍵。出問題時，先問一句：這是圖的問題，還是請求的問題？光是這個問題，就能大幅縮小搜尋範圍。

## Key Takeaway

Almost every NestJS error belongs to one of four families — resolution, module, metadata, or runtime — and identifying the family first is faster than reading the whole message.

## Related Concepts
- Reading a NestJS Stack Trace
- The Built-in Exception Hierarchy

## Diagram
```mermaid
flowchart TD
    A[Read NestJS error message] --> B{Opening phrase}
    B --> C[Nest cant resolve dependencies]
    B --> D[Nest cannot export]
    B --> E[Decorator metadata error]
    B --> F[Runtime error from your code]
    C --> G[Container could not find provider in scope]
    D --> H[Provider or module not part of current module]
    E --> I[Decorator applied to unsupported target]
    F --> J[ValidationPipe guard or uncaught exception]
```
