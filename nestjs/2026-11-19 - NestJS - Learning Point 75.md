---
title: "2026-11-19 - NestJS - Learning Point 75"
tags:
  - learning
  - nestjs
created: 2026-11-19
---

# Reading the NestJS Source: How to Answer 'What Does the Framework Actually Do?'

## English

Sooner or later a NestJS question stops being answerable from documentation: why did this guard run before that interceptor, why did my provider get instantiated twice, why does this decorator have no effect here. The fastest way past that wall is to read the framework's own source, and the good news is that NestJS is unusually readable. It is TypeScript, it is not minified, and the core package is small enough that a determined undergraduate can trace a request from the HTTP adapter to the handler in an afternoon.

The mental map that makes the source navigable: `@nestjs/core` contains the container and the application machinery, while `@nestjs/common` contains decorators, the pipe/guard/interceptor interfaces, and the exception classes. When you see an import from `@nestjs/common` in your own code, it is almost always a decorator factory that attaches metadata via `Reflect.defineMetadata`, or an abstract class that the framework checks with `instanceof`. Knowing which of the two you are looking at tells you whether the framework will find your code by metadata lookup or by type check.

A practical technique is to start from a symbol you already use and follow it. Take `@Injectable()`. Open its definition: you will find it is a thin decorator that sets a metadata key on the class. Then search the core package for that key. You will land in `packages/core/scanner.ts`, whose `isInjectable()` reads `INJECTABLE_WATERMARK` — mostly to raise `InvalidClassModuleException` when an `@Injectable()` class is mistakenly registered as a module. The injector itself reads constructor-injection metadata (`design:paramtypes`), not the injectable watermark. That one hop — decorator to metadata key to the code that reads the key — explains a whole family of 'why is this not being picked up' questions, because the answer is always 'the code that reads the key never saw your class'.

Another technique is to read the bootstrap path end to end. Start at `NestFactory.create` in the core package, then follow into the application instance, the module scanner, and the instance loader. You do not need to understand every line; you need the shape. Once you have seen that modules are scanned before providers are instantiated, and that routes are registered with the HTTP adapter after the container is ready, questions about ordering answer themselves. This is also how you learn which parts are stable public behaviour and which are internal details that may change between minor versions — a distinction the docs rarely make explicit.

Two cautions. First, read the source of the version you actually installed, not the one on the main branch; the compiled JavaScript in `node_modules` is the truth your app runs against, and the `.d.ts` files tell you the public surface. Second, do not treat source-reading as a substitute for understanding the documented contract. Use the source to answer 'how' and 'why', and use the docs to answer 'what is promised'. When the two disagree, the source wins for today and the changelog wins for tomorrow.

## 中文

總有一天，某個 NestJS 問題會無法單靠文件回答：為什麼這個 guard 跑在那個 interceptor 之前、為什麼我的 provider 被實例化兩次、為什麼這個裝飾器在這裡沒有效果。越過這道牆最快的方法，就是讀框架自己的原始碼，而好消息是 NestJS 異常易讀。它是 TypeScript、沒有被壓縮，核心套件小到一個有決心的本科生可以在一個下午之內，把一個請求從 HTTP adapter 追到 handler。

讓原始碼可導航的心智地圖是這樣的：`@nestjs/core` 裝著容器與應用程式機制，而 `@nestjs/common` 裝著裝飾器、pipe/guard/interceptor 介面，以及例外類別。當你在自己的程式碼裡看到從 `@nestjs/common` 匯入的東西，它幾乎總是兩種之一：透過 `Reflect.defineMetadata` 掛上中繼資料的裝飾器工廠，或是框架用 `instanceof` 檢查的抽象類別。知道你看見的是哪一種，就決定了框架是靠中繼資料查找、還是靠型別檢查來找到你的程式碼。

一個實用技巧是從你已在用的符號出發，一路追下去。拿 `@Injectable()` 為例：打開它的定義，你會發現它只是一個在類別上設定某個中繼資料鍵的薄裝飾器。接著在 core 套件裡搜尋那個鍵，你會落在 `packages/core/scanner.ts`，那裡的 `isInjectable()` 會讀取 `INJECTABLE_WATERMARK`——主要是當某個 `@Injectable()` 類別被誤註冊成 module 時拋出 `InvalidClassModuleException`。injector 本身讀取的是建構子注入的中繼資料（`design:paramtypes`），而不是 injectable watermark。這一步「裝飾器 → 中繼資料鍵 → 讀取該鍵的程式碼」，就解釋了一整族「為什麼這個沒被撿起來」的問題，因為答案永遠是「讀取該鍵的程式碼從未看見你的類別」。

另一個技巧是把啟動路徑從頭讀到尾。從 core 套件裡的 `NestFactory.create` 開始，跟著進入應用程式實例、module scanner、instance loader。你不必懂每一行，你需要的是形狀。一旦你看見模組是在 provider 被實例化之前掃描的，而路由是在容器就緒之後才向 HTTP adapter 註冊的，關於順序的問題就會自己解答。這也是你學到哪些部分是穩定的公開行為、哪些是可能在次版本之間改變的內部細節的方法——這個區別文件很少明講。

兩點告誡。第一，讀你實際安裝的那個版本的原始碼，而不是主分支上的；`node_modules` 裡編譯後的 JavaScript 才是你的應用程式實際執行的真相，而 `.d.ts` 檔告訴你公開介面。第二，不要把讀原始碼當成理解文件契約的替代品。用原始碼回答「如何」與「為何」，用文件回答「被承諾了什麼」。當兩者衝突時，原始碼贏得今天，changelog 贏得明天。

## Key Takeaway

NestJS is small enough to read: follow a decorator to its metadata key, follow the bootstrap path once, and most 'why did the framework do that' questions answer themselves.

## Related Concepts
- NestJS core package
- Reflect metadata

## Diagram
```mermaid
flowchart TD
    A[Start from a symbol you use] --> B[Find its definition in common]
    B --> C[Decorator sets metadata key]
    C --> D[Search core for that key]
    D --> E[Scanner reads INJECTABLE_WATERMARK]
    E --> F[Module registration check]
    C --> G[Or abstract class checked by instanceof]
    G --> H[Framework finds code by type check]
```
