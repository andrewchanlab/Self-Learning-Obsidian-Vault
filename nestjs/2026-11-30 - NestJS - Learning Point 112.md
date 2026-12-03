---
title: "2026-11-30 - NestJS - Learning Point 112"
tags:
  - learning
  - nestjs
created: 2026-11-30
---

# The HttpService and Outbound HTTP: Making Your App a Good Client

## English

Most NestJS tutorials focus on receiving requests, but real services also make them. NestJS wraps the popular axios library in a module called @nestjs/axios, exposing an HttpService that is injectable like any provider. The reason to use it instead of importing axios directly is the same reason you use any NestJS abstraction: it participates in dependency injection, so you can swap it in tests, configure timeouts and base URLs centrally, and observe outbound calls through interceptors.

The module is registered as HttpModule, and it supports both register() for static configuration and registerAsync() for configuration that depends on other providers (for example, a ConfigService). You can pass axios options such as timeout, baseURL and headers. The HttpService itself exposes methods mirroring axios (get, post, put, delete) that return RxJS Observables, so you either subscribe or, more commonly in async handlers, convert with firstValueFrom() from RxJS to get a Promise. Forgetting this conversion is a classic beginner error: an un-awaited Observable never fires the request.

Outbound HTTP is where resilience lives. Three concerns dominate: timeouts (axios defaults to no timeout, which means a hung upstream can pin your request forever), retries (safe only for idempotent methods, or when you send an idempotency key), and circuit breaking (stop calling a failing dependency for a while so it can recover). NestJS's interceptor mechanism applies to HttpService calls too, so you can write an interceptor that logs latency, adds a correlation header, or retries on 5xx with exponential backoff. Alternatively, libraries like axios-retry or opossum integrate cleanly.

Observability matters here as much as on the inbound side. Every outbound call should carry a correlation id propagated from the incoming request, so a trace spans both services. Structured logs should record the target host, status code, and duration — but never the full request body if it may contain secrets. Because HttpService returns Observables, you can also compose multiple calls with RxJS operators like forkJoin (parallel) or mergeMap (sequential), which is often cleaner than a chain of awaits.

Finally, remember that outbound calls are I/O bound and share the event loop with inbound traffic. A slow upstream that you call synchronously in a handler will slow your own response times. Timeouts are not optional; they are the contract that prevents one flaky dependency from cascading into your own outage. Treat every outbound call as a potential failure and design the handler to degrade gracefully rather than hang.

## 中文

大部分 NestJS 教學都聚焦在接收請求，但真實的服務也會發出請求。NestJS 把流行的 axios 包進一個叫 @nestjs/axios 的模組，提供可像任何 provider 一樣注入的 HttpService。用它而不是直接 import axios 的理由，跟你使用任何 NestJS 抽象一樣：它參與依賴注入，所以你能在測試中替換它、集中設定 timeout 與 base URL，並透過 interceptor 觀察對外呼叫。

這個模組以 HttpModule 註冊，支援 register() 做靜態設定，以及 registerAsync() 做依賴其他 provider 的設定（例如 ConfigService）。你可以傳入 axios 選項如 timeout、baseURL、headers。HttpService 本身暴露對應 axios 的方法（get、post、put、delete），回傳 RxJS Observable，所以你要嘛 subscribe，要嘛更常見地在 async handler 裡用 RxJS 的 firstValueFrom() 轉成 Promise。忘記這個轉換是經典的新手錯誤：未被 await 的 Observable 根本不會發出請求。

對外 HTTP 正是韌性所在。三個關注點主導一切：timeout（axios 預設沒有 timeout，意味著上游卡住會讓你的請求永遠卡住）、retry（只對 idempotent 方法安全，或在你送出 idempotency key 時才安全）、以及 circuit breaking（暫時停止呼叫失敗的依賴，讓它有機會恢復）。NestJS 的 interceptor 機制同樣適用於 HttpService 呼叫，所以你可以寫一個 interceptor 記錄延遲、加上 correlation header，或在 5xx 時以指數退避重試。或者，axios-retry、opossum 這類函式庫也能乾淨地整合。

可觀測性在這裡跟 inbound 一樣重要。每個對外呼叫都應該帶著從進來的請求傳遞下來的 correlation id，讓 trace 橫跨兩個服務。結構化日誌應記錄目標主機、狀態碼、耗時 — 但若 request body 可能含機密，絕不要記完整內容。因為 HttpService 回傳 Observable，你也可以用 RxJS 的 forkJoin（平行）或 mergeMap（循序）組合多個呼叫，往往比一連串 await 更清爽。

最後，記住對外呼叫是 I/O bound，與 inbound 流量共用 event loop。你在 handler 裡同步呼叫一個慢上游，就會拖慢自己的回應時間。timeout 不是選項，而是防止一個不穩定的依賴串連成你自己故障的契約。把每個對外呼叫都當成可能失敗，並設計 handler 優雅降級而不是卡死。

## Key Takeaway

HttpService brings outbound HTTP into the DI container, making timeouts, retries, tracing and testability first-class concerns.

## Related Concepts
- Graceful Degradation
- Logging, Correlation IDs and Structured Output

## Diagram
```mermaid
flowchart TD
    A[App Handler] --> B[HttpService]
    B --> C[Axios Core]
    C --> D[Remote Upstream]
    B --> E[Observable Result]
    E --> F[firstValueFrom]
    F --> G[Promise Resolved]
    C --> H[Interceptor Resilience]
    H --> C
```
