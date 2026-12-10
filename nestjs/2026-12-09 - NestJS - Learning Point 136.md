---
title: "2026-12-09 - NestJS - Learning Point 136"
tags:
  - learning
  - nestjs
created: 2026-12-09
---

# Why NestJS Boot Fails Before Your Code Runs: The Three Pre-Request Phases

## English

When a NestJS app fails to start, the error often appears before any HTTP request is handled — sometimes before `listen()` is called. That is because bootstrapping is not one step but three distinct phases, each with its own failure modes. Understanding them turns a confusing stack trace into a diagnosis. Phase one is metadata collection: the framework scans your decorated classes, reads the metadata that decorators attached at runtime, and builds an internal description of every module, controller, and provider. Phase two is graph construction: the injector resolves dependencies, detects cycles, checks that every requested token is either provided locally or exported by an imported module, and instantiates singletons. Phase three is the application lifecycle: adapters are created, routes are registered with the underlying HTTP framework, and lifecycle hooks such as `onModuleInit` and `onApplicationBootstrap` fire.

Phase one failures usually look like 'no metadata found' or strange behaviour where a decorator seems ignored. The classic cause is a missing `emitDecoratorMetadata` or `experimentalDecorators` setting in `tsconfig.json`, or a class that was imported through a path that bypassed the TypeScript transform — for example, a plain `.js` file or a package compiled without decorator metadata. NestJS relies on `design:paramtypes` metadata to know what to inject; without it, constructor parameters become `undefined` and the injector has nothing to resolve.

Phase two failures are the ones most people meet first: `Nest can't resolve dependencies of the XxxService (?, ...)`. This means the injector walked the graph and found a token it could not satisfy. The fix is rarely 'add `@Injectable()`' — that is usually already there — and more often 'you forgot to import the module that exports this provider', or 'you imported it but the provider is not in `exports`'. Circular dependencies also surface here, usually with a message suggesting `forwardRef`, which is a bandage, not a cure; the real fix is to break the cycle by extracting shared logic into a third module. Duplicate provider registration (the same class registered in two modules) can also cause subtle issues here, because you end up with two instances where you expected one.

Phase three failures happen after the graph is built. A route registration error, a port already in use, a missing adapter method, or an exception thrown inside `onModuleInit` all land here. A particularly confusing case is when a provider's constructor starts an async operation (opening a database connection, subscribing to a queue) and the failure surfaces as an unhandled rejection rather than a boot error — the app 'starts' but is not actually ready. The fix is to move readiness checks into a lifecycle hook that the framework awaits, or into a health check, rather than firing them off in a constructor.

Knowing which phase you are in tells you where to look. If the error mentions a token, it is phase two — check imports and exports. If it mentions metadata or a parameter is `undefined`, it is phase one — check `tsconfig` and how the file was loaded. If it mentions a port, adapter, or a hook, it is phase three — check `main.ts`, adapter configuration, and lifecycle code. This three-phase mental model is the fastest way to read a boot failure and stop guessing.

## 中文

當 NestJS 應用啟動失敗，錯誤往往在任何 HTTP 請求被處理之前就出現 — 有時甚至在 `listen()` 被呼叫之前。這是因為啟動不是一步，而是三個不同階段，各有各的失敗模式。理解它們能把令人困惑的堆疊追蹤變成診斷。第一階段是中介資料收集：框架掃描你帶裝飾器的類別，讀取裝飾器在執行時附加的中介資料，並建立每個模組、控制器與 provider 的內部描述。第二階段是依賴圖建構：注入器解析依賴、偵測循環、檢查每個被要求的 token 是否在本地提供或由已匯入模組匯出，並實例化單例。第三階段是應用生命週期：轉接器被建立、路由被註冊到底層 HTTP 框架、`onModuleInit` 與 `onApplicationBootstrap` 等生命週期鉤子被觸發。

第一階段的失敗通常表現為「找不到中介資料」或裝飾器似乎被忽略的奇怪行為。經典成因是 `tsconfig.json` 缺少 `emitDecoratorMetadata` 或 `experimentalDecorators` 設定，或某個類別透過繞過 TypeScript 轉換的路徑被匯入 — 例如純 `.js` 檔，或未編譯裝飾器中介資料的套件。NestJS 依賴 `design:paramtypes` 中介資料來知道要注入什麼；沒有它，建構子參數會變成 `undefined`，注入器無從解析。

第二階段的失敗是大多數人最先遇到的：`Nest can't resolve dependencies of the XxxService (?, ...)`。這代表注入器走過依賴圖，找到一個無法滿足的 token。解法很少是「加上 `@Injectable()`」 — 那通常早已存在 — 更常見的是「你忘了匯入匯出此 provider 的模組」，或「你匯入了但該 provider 不在 `exports` 裡」。循環依賴也在這裡浮現，通常附帶建議使用 `forwardRef`，但那是繃帶而非解藥；真正的修法是抽出共用邏輯到第三個模組以打破循環。重複註冊 provider（同一個類別在兩個模組註冊）也可能在此造成微妙問題，因為你會在期望只有一個實例的地方得到兩個。

第三階段失敗發生在依賴圖建好之後。路由註冊錯誤、連接埠已被佔用、轉接器缺少方法、或在 `onModuleInit` 內拋出例外，都落在這裡。特別令人困惑的情況是 provider 建構子啟動非同步操作（開啟資料庫連線、訂閱佇列），而失敗以未處理的 rejection 浮現而非啟動錯誤 — 應用「啟動了」但其實未就緒。解法是把就緒檢查移到框架會等待的生命週期鉤子，或移到健康檢查，而不是在建構子裡發射後不理。

知道自己處於哪個階段，就知道往哪裡看。若錯誤提到 token，就是第二階段 — 檢查 imports 與 exports。若提到中介資料或某參數是 `undefined`，就是第一階段 — 檢查 `tsconfig` 與檔案如何被載入。若提到連接埠、轉接器或鉤子，就是第三階段 — 檢查 `main.ts`、轉接器設定與生命週期程式碼。這個三階段心智模型是閱讀啟動失敗、停止瞎猜的最快方法。

## Key Takeaway

Boot failures fall into three phases — metadata collection, graph construction, and lifecycle — and the error's vocabulary (token vs metadata vs port/hook) tells you which phase to debug.

## Related Concepts
- NestJS boot sequence
- Dependency resolution errors

## Diagram
```mermaid
flowchart TD
    A[App start] --> B[Phase one metadata collection]
    B --> C{Decorator metadata present}
    C -->|no| D[Phase one failure undefined params]
    C -->|yes| E[Phase two graph construction]
    E --> F{All tokens resolvable}
    F -->|no| G[Phase two failure unresolved dependency]
    F -->|yes| H[Phase three lifecycle adapters routes hooks]
```
