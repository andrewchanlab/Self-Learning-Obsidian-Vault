---
title: "2026-12-11 - NestJS - Learning Point 140"
tags:
  - learning
  - nestjs
created: 2026-12-11
---

# Sharing the Container Between Two Apps: NestFactory.createApplicationContext and Multiple Roots

## English

A single Node process can host more than one NestJS application instance. Calling `NestFactory.create()` twice inside one process builds two independent IoC containers, each with its own module graph, its own providers, and its own HTTP server (or none at all). This is different from a hybrid application, where one container listens on several transports. Here you literally have two containers in the same process, sharing nothing except the JavaScript runtime and the event loop. It is a real technique: an admin API and a public API can run side by side in one deployment, or a short-lived migration script can boot a context, run a job, and close it, while the main HTTP app stays up.

The reason this works is that NestJS keeps almost no global state. The metadata store that decorators write into is attached to classes, not to a process-wide registry, and the container is a plain object graph that lives inside the object returned by `NestFactory.create()`. If you never keep a reference to it, it can be garbage-collected. The practical consequence is that two apps in one process do not accidentally share providers. If you want them to share something — a database connection pool, a config service, a logger — you have to pass it in deliberately, usually by constructing a shared module and importing it into both roots, or by handing over an already-built instance via a custom provider.

This pattern is useful when you want process isolation to be a deployment decision rather than a code decision. You can develop an admin app and a public app as two separate NestJS applications inside a monorepo, and in production either run them as two processes (cleanest) or as one process with two containers (simplest to operate). The second option costs you a shared event loop: a slow request in one app can starve the other, because Node has no threads for your code. It also means a crash in either app takes both down. Those are the two real trade-offs, and they are the same trade-offs you would face with any two servers sharing a process.

A subtler point is lifecycle. Each container has its own `onModuleInit`, `onApplicationBootstrap`, `onModuleDestroy`, and `onApplicationShutdown` hooks, and each must be shut down separately. If you call `app.close()` on one, the other keeps running and its providers keep their connections open. A clean shutdown routine therefore has to enumerate every app instance it created and close them in reverse order of creation, so dependencies that were opened first are closed last. Forgetting this is one of the most common sources of hanging processes in tests and in scripts that boot a context, do work, and then expect the process to exit.

Finally, be careful with global state that lives outside NestJS. Environment variables, `process.on('unhandledRejection')` handlers, and any library that patches a global (some APM agents, some ORMs) do not care how many containers you have. Two containers will both see the same `process.env`, and if both register a signal handler for `SIGTERM`, the second one silently replaces the first. When you run two apps in one process, decide once, at the top level, who owns the process-level concerns, and let each container own only its own graph.

## 中文

同一個 Node 程序可以承載多於一個 NestJS 應用程式例項。在同一個程序裡呼叫兩次 `NestFactory.create()`，就會建立兩個獨立的 IoC 容器，各自擁有自己的模組圖、自己的 provider，以及自己的 HTTP 伺服器（或者完全沒有伺服器）。這與混合式應用不同：混合式應用是同一個容器監聽多種傳輸方式；這裡則是同一個程序裡真的有兩個容器，除了 JavaScript 執行環境與事件迴圈之外，彼此不共用任何東西。這是一項真實可用的技巧：管理後臺 API 與對外公開 API 可以在同一次部署中並行執行；或者一支短命的遷移指令碼可以啟動一個 context、執行一項工作、然後關閉，而主要的 HTTP 應用一直保持執行。

之所有可行，是因為 NestJS 幾乎不保留全域狀態。裝飾器寫入的 metadata 儲存庫是掛在類別上的，而不是程序層級的全域登錄檔；而容器本身只是一個普通的物件圖，活在 `NestFactory.create()` 回傳的那個物件裡。只要你不再保留對它的引用，它就可以被垃圾回收。實際的後果是：同一個程序裡的兩個應用不會意外共用 provider。如果你想讓它們共用某些東西——資料庫連線池、config service、logger——你必須刻意傳進去，通常是把一個共用模組建好並讓兩個 root 都 import，或者透過自訂 provider 交入一個已經建好的例項。

這個模式在你希望「程序隔離」成為部署決策、而不是程式碼決策時很有用。你可以在 monorepo 裡把管理後臺應用與公開應用開發成兩個獨立的 NestJS 應用，在生產環境要嘛把它們跑成兩個程序（最乾淨），要嘛跑成一個程序承載兩個容器（最容易維運）。第二種做法的代價是共用事件迴圈：其中一個應用的慢請求可以餓死另一個，因為 Node 不會為你的程式碼開執行緒。它也意味著任何一邊崩潰都會拖垮兩邊。這就是兩個真正的取捨，而且與任何兩個伺服器共用一個程序所面對的取捨完全相同。

更細緻的一點是生命週期。每個容器都有自己的 `onModuleInit`、`onApplicationBootstrap`、`onModuleDestroy` 與 `onApplicationShutdown` 鉤子，而且每個都必須分別關閉。如果你對其中一個呼叫 `app.close()`，另一個會繼續執行，它的 provider 也會繼續保持連線開啟。因此，乾淨的關閉流程必須列舉它建立過的每一個應用例項，並按建立的相反順序關閉，讓先開啟的依賴最後才關閉。忘記這一點，是測試以及「啟動 context、做完事、期望程序結束」的指令碼中，程序卡住最常見的來源之一。

最後，要小心那些活在 NestJS 之外的全域狀態。環境變數、`process.on('unhandledRejection')` 處理器，以及任何會改動全域的函式庫（某些 APM agent、某些 ORM）都不在乎你有幾個容器。兩個容器會看到同一個 `process.env`；如果兩者都為 `SIGTERM` 註冊訊號處理器，第二個會悄悄取代第一個。當你在一個程序裡跑兩個應用時，請在頂層一次性決定誰擁有程序層級的關注點，讓每個容器只擁有自己的物件圖。

## Key Takeaway

Two NestJS containers can live in one process with no shared state, but they share the event loop and process-level signals, so isolation is a deliberate design choice, not a free one.

## Related Concepts
- NestApplicationContext
- Graceful shutdown

## Diagram
```mermaid
flowchart TD
    A[Node Process] --> B[NestFactory create App A]
    A --> C[NestFactory create App B]
    B --> D[Container A]
    C --> E[Container B]
    D --> F[Module Graph A]
    E --> G[Module Graph B]
    F --> H[Shared Module]
    G --> H
```
