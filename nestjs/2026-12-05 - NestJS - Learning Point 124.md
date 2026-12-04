---
title: "2026-12-05 - NestJS - Learning Point 124"
tags:
  - learning
  - nestjs
created: 2026-12-05
---

# Graceful Shutdown Done Properly: Draining Connections, Not Just Calling process.exit

## English

When you deploy, your container orchestrator sends SIGTERM to the process and waits a grace period (Kubernetes defaults to 30 seconds) before SIGKILL. If your app ignores SIGTERM, in-flight requests are severed mid-response, database transactions are abandoned, and queue jobs are half-processed. NestJS gives you the vocabulary to handle this correctly: `app.enableShutdownHooks()` registers listeners for SIGTERM, SIGINT and similar signals, and then calls the `onModuleDestroy`, `beforeApplicationShutdown` and `onApplicationShutdown` hooks on every provider and module that implements them.

The order matters. `onModuleDestroy` runs first — this is where you close database connections, flush buffers, or stop accepting new jobs. `beforeApplicationShutdown` receives the signal name and is the place to begin refusing new work. `onApplicationShutdown` runs last, after everything else, and is where you release final resources. If you implement these in the wrong order, you can end up closing the database before your queue worker has finished its current job, producing a failed job that gets retried and processed twice.

There is a subtlety that catches almost everyone: `enableShutdownHooks()` makes NestJS handle the signal, but it does not automatically stop the HTTP server from accepting new connections. In older NestJS versions you often had to call `server.close()` yourself inside a hook; newer versions integrate better with the underlying platform, but the safe pattern is still to explicitly stop listening, wait for in-flight requests to complete, and only then tear down the container. A load balancer should also be told to stop routing to the pod — usually by failing readiness checks — before the process actually exits, which is why readiness probes and graceful shutdown are two halves of the same story.

A common mistake is calling `process.exit(0)` inside a shutdown hook. That short-circuits everything else: other hooks never run, logs are not flushed, and you get a clean exit code masking an unclean shutdown. Let the hooks complete naturally; NestJS will exit when the event loop drains. If something hangs, that is a bug worth finding, not something to paper over with a forced exit.

Finally, graceful shutdown is testable. You can send SIGTERM to a running instance in a staging environment and watch the logs to confirm each hook fires in order and the process exits within the grace period. If it doesn't, you have found a leak — an open timer, a dangling socket, a provider that never released its resource — and finding it in staging is vastly cheaper than finding it during a rolling deploy at 2 a.m.

## 中文

你部署嗰陣，container orchestrator 會送 SIGTERM 俾個 process，然後等一段寬限期（Kubernetes 預設 30 秒）先至 SIGKILL。如果你個 app 唔理 SIGTERM，進行中嘅請求就會喺回應中途被斬斷、database transaction 被遺棄、queue job 處理到一半。NestJS 有一套詞彙幫你正確處理：`app.enableShutdownHooks()` 會註冊 SIGTERM、SIGINT 等訊號嘅 listener，然後對每個有實作嘅 provider 同 module 呼叫 `onModuleDestroy`、`beforeApplicationShutdown` 同 `onApplicationShutdown` 呢幾個 hook。

次序好重要。`onModuleDestroy` 最先跑——你喺呢度關 database 連線、flush buffer、或者停止接收新 job。`beforeApplicationShutdown` 會收到訊號名，係開始拒絕新工作嘅位。`onApplicationShutdown` 最後跑，喺其他嘢之後，用嚟釋放最後嘅資源。如果你次序搞錯，就可能喺 queue worker 未做完當前 job 之前就關咗 database，產生一個失敗 job，之後被重試、變成處理兩次。

有個幾乎人人都中招嘅細節：`enableShutdownHooks()` 只係叫 NestJS 處理個訊號，但佢唔會自動令 HTTP server 停止接收新連線。舊版 NestJS 你通常要喺 hook 入面自己叫 `server.close()`；新版同底層平臺整合得好啲，但安全嘅模式仍然係：明確停止監聽、等進行中嘅請求完成、然後先拆 container。Load balancer 亦應該喺 process 真正退出之前就停止將流量送去個 pod——通常靠 readiness check 失敗——所以 readiness probe 同 graceful shutdown 其實係同一件事嘅兩半。

一個常見錯誤係喺 shutdown hook 入面叫 `process.exit(0)`。咁樣會短路其他所有嘢：其他 hook 永遠唔會跑、log 未 flush、而一個乾淨嘅 exit code 會掩蓋咗一次唔乾淨嘅關機。俾啲 hook 自然完成；event loop 乾塘嗰陣 NestJS 就會退出。如果有嘢卡住，嗰個係值得你去搵嘅 bug，唔係用強制退出遮住佢。

最後，graceful shutdown 係可以測試嘅。你喺 staging 環境對一個執行中嘅 instance 送 SIGTERM，睇住 log 確認每個 hook 依次序觸發、process 喺寬限期內退出。如果唔係，你就搵到一個洩漏——一個未清嘅 timer、一條吊住嘅 socket、一個永遠冇釋放資源嘅 provider——喺 staging 搵到，點都便宜過喺凌晨兩點嘅 rolling deploy 途中先至發現。

## Key Takeaway

enableShutdownHooks plus correctly ordered onModuleDestroy and onApplicationShutdown hooks let in-flight work finish; never call process.exit inside a hook, and pair shutdown with readiness probes.

## Related Concepts
- Lifecycle hooks and graceful shutdown
- Health checks and readiness probes

## Diagram
```mermaid
flowchart TD
    A[Orchestrator sends SIGTERM] --> B[enableShutdownHooks registers listeners]
    B --> C[Readiness probe fails]
    C --> D[onModuleDestroy runs]
    D --> E[beforeApplicationShutdown runs]
    E --> F[Stop accepting new connections]
    F --> G[Wait for in flight requests]
    G --> H[onApplicationShutdown runs]
    H --> I[Process exits]
```
