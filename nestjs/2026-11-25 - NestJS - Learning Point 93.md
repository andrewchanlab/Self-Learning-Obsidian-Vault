---
title: "2026-11-25 - NestJS - Learning Point 93"
tags:
  - learning
  - nestjs
created: 2026-11-25
---

# Errors That Escape the Framework: Unhandled Rejections and Process-Level Safety Nets

## English

Exception filters catch errors thrown inside the request pipeline — a guard raising `UnauthorizedException`, a pipe failing validation, a service throwing `NotFoundException`. But some errors never reach the pipeline. A rejected Promise inside `setTimeout`, an event listener callback, a scheduled task, or a stream that emits `error` after the response has already been sent — these live outside the request/response lifecycle. NestJS cannot route them to your filters because there is no request to attach them to. They land on Node's `process` object as `unhandledRejection` or `uncaughtException` events. Since Node v15, the default `--unhandled-rejections` mode is `throw`, so an unhandled rejection is raised as an uncaught exception and **crashes the process** rather than printing a warning; an uncaught exception crashes it too.

The distinction matters because it changes your safety strategy. Within a request, you rely on filters and `HttpException` subclasses to produce a clean HTTP response. Outside a request, you need process-level listeners on `process.on('unhandledRejection', handler)` and `process.on('uncaughtException', handler)`. The conventional advice is: log the error with full context, emit a metric, and then decide whether the process can continue. After an `uncaughtException`, the Node process may be in an inconsistent state — half-written files, dangling database connections — so the safe move is often to log, flush logs, and exit, letting your orchestrator restart the pod. For `unhandledRejection`, many teams log and continue, but you should still treat repeated occurrences as a bug to fix, not a warning to ignore.

A subtler case is fire-and-forget code inside a request. If a service calls `saveAuditLog()` without awaiting it, and that Promise rejects, the request succeeds but the rejection surfaces later as a process-level event with no request context. The fix is either to await it, to attach `.catch()` explicitly, or to route it through a queue where failures are visible. The optional `@nestjs/event-emitter` and `@nestjs/schedule` packages (neither is part of NestJS core) are common culprits: a scheduled job that throws will not trigger your HTTP exception filter, because no HTTP request exists. Wrap scheduled handlers in try/catch and log deliberately.

Finally, ordering matters during shutdown. If you register process listeners, register them early — before `NestFactory.create` — so errors during boot are also captured. During graceful shutdown, in-flight requests should be allowed to finish while new ones are refused; a rejection during that window should be logged, not crash the process mid-drain. Treat process-level handlers as a last line of defence, not a substitute for handling errors where they occur. The framework's filters are for request-scoped faults; the process listeners are for everything else, and the two should never be confused.

## 中文

Exception filter 會捕捉在請求管線內拋出的錯誤——guard 拋 `UnauthorizedException`、pipe 驗證失敗、service 拋 `NotFoundException`。但有些錯誤永遠到不了管線。`setTimeout` 裡被拒絕的 Promise、事件監聽器的 callback、排程任務，或在回應已送出後才發出 `error` 的串流——這些都活在請求／回應生命週期之外。NestJS 無法把它們導向你的 filter，因為根本沒有請求可以附著。它們會落到 Node 的 `process` 物件上，成為 `unhandledRejection` 或 `uncaughtException` 事件。自 Node v15 起，`--unhandled-rejections` 的預設模式是 `throw`，因此未被處理的 rejection 會被當成 uncaught exception 拋出、**讓行程崩潰**，而不是印出警告；uncaught exception 同樣會讓行程崩潰。

這個區別之所以重要，是因為它改變你的安全策略。在請求內，你依賴 filter 與 `HttpException` 子類來產生乾淨的 HTTP 回應。在請求外，你需要在 `process.on('unhandledRejection', handler)` 與 `process.on('uncaughtException', handler)` 上掛行程級監聽器。慣例建議是：連同完整脈絡記錄錯誤、發出指標，然後決定行程能否繼續。發生 `uncaughtException` 之後，Node 行程可能處於不一致狀態——寫到一半的檔案、懸空的資料庫連線——所以安全的做法往往是記錄、沖出日誌、然後結束，讓編排器重啟 pod。對 `unhandledRejection`，許多團隊選擇記錄後繼續，但反覆發生仍應視為待修的 bug，而不是可忽略的警告。

更細微的情況是請求內「射後不理」的程式碼。若 service 呼叫 `saveAuditLog()` 卻沒 await，而那個 Promise 被拒絕，請求會成功，但拒絕會在稍後以行程級事件浮現，毫無請求脈絡。解法是 await 它、明確接上 `.catch()`，或把它送進佇列讓失敗可見。選用的 `@nestjs/event-emitter` 與 `@nestjs/schedule` 套件（兩者都不是 NestJS 核心的一部分）是常見禍首：會拋錯的排程任務不會觸發你的 HTTP exception filter，因為根本沒有 HTTP 請求。把排程 handler 包在 try/catch 裡並刻意記錄。

最後，關機時的順序很重要。若你註冊行程監聽器，要早點註冊——在 `NestFactory.create` 之前——這樣啟動期間的錯誤也會被捕捉。優雅關機時，進行中的請求應被允許完成，新請求則被拒絕；這個窗口內的 rejection 應被記錄，而不是讓行程在排水途中崩潰。把行程級 handler 當最後一道防線，而不是在錯誤發生處處理錯誤的替代品。框架的 filter 是給請求範疇的故障；行程監聽器是給其他一切，兩者絕不該混淆。

## Key Takeaway

Exception filters only see errors inside the request pipeline; everything else lands on process-level handlers, which need their own deliberate strategy.

## Related Concepts
- Exception filters
- Node.js process events

## Diagram
```mermaid
flowchart TD
    A[Error Occurs] --> B{Inside Request Pipeline}
    B -->|Yes| C[Exception Filter Catches]
    C --> D[Clean HTTP Response]
    B -->|No| E[Process Level Event]
    E --> F{Event Type}
    F -->|Rejection| G[Log and Continue]
    F -->|Exception| H[Log Flush and Exit]
```
