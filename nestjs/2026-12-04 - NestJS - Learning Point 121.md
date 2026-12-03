---
title: "2026-12-04 - NestJS - Learning Point 121"
tags:
  - learning
  - nestjs
created: 2026-12-04
---

# Response Headers You Forgot You Were Sending: Helmet, CORS and the Trust Boundary

## English

Every NestJS app ships with a set of default response headers that most developers never look at, and a set of headers it does not send that you probably should. The default Express adapter sends `X-Powered-By: Express`, which is a small information leak — it tells an attacker which framework you are running. Disabling it is one line: `app.disable('x-powered-by')` on the Express instance, or the equivalent in Fastify. It is not a security fix on its own, but it is the kind of detail that separates a hobby project from something you would put on the public internet.

The bigger gap is security headers. NestJS does not enable Helmet by default, so your responses lack `Content-Security-Policy`, `X-Content-Type-Options`, `Strict-Transport-Security`, and friends unless you add them. Helmet is a small middleware that sets sensible defaults, and in NestJS you apply it with `app.use(helmet())` in `main.ts` before the app listens. The defaults are conservative and sometimes too strict for an API that serves HTML, so read the options; for a pure JSON API you can usually take the defaults and move on.

CORS is the other header family people get wrong. `app.enableCors()` with no arguments allows every origin, which is fine for a local prototype and wrong for production. The correct configuration names the exact origins you trust, the methods you allow, and whether credentials (cookies) are permitted. Crucially, `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Credentials: true` cannot be combined — browsers reject it — so if you need cookies, you must list origins explicitly. This is a common source of "it works in Postman but not the browser" confusion.

There is also the question of what headers your own code adds. A correlation ID header set by an interceptor is useful for tracing, but it must be on the allow-list for CORS if a browser client needs to read it, and it must be exposed explicitly via `Access-Control-Expose-Headers`. Similarly, custom headers that carry sensitive data should never be echoed back on error responses, because error handlers often bypass the normal response pipeline.

A good habit is to treat headers as part of your API contract: write them down, test them, and review them when you change infrastructure. A single test that asserts the presence of `X-Content-Type-Options: nosniff` and the absence of `X-Powered-By` will catch a regression the day someone swaps the adapter or removes a middleware. Headers are cheap to set and expensive to forget.

## 中文

每個 NestJS 應用都有一組預設 response header，大部分開發者從來唔會望，同時亦有一組佢冇送、但你可能應該送嘅 header。預設嘅 Express adapter 會送 `X-Powered-By: Express`，呢個係輕微嘅資訊洩漏——等於話俾攻擊者知你跑緊邊個框架。關掉佢只需一行：喺 Express 實例上 `app.disable('x-powered-by')`，Fastify 亦有對應做法。佢本身唔係安全修復，但呢類細節就係業餘項目同你敢放上公網嘅嘢之間嘅分別。

更大嘅缺口係安全 header。NestJS 預設唔會開 Helmet，所以你嘅 response 冇 `Content-Security-Policy`、`X-Content-Type-Options`、`Strict-Transport-Security` 等等，除非你自己加。Helmet 係一個細細嘅 middleware，會設定合理嘅預設值，喺 NestJS 你喺 `main.ts` 入面、app listen 之前用 `app.use(helmet())` 套用。預設值偏保守，對於要送 HTML 嘅 API 有時會太嚴，所以要睇下選項；如果係純 JSON API，通常用預設就可以收工。

CORS 係另一組成日搞錯嘅 header。無參數嘅 `app.enableCors()` 會允許所有 origin，本地 prototype 冇問題，但生產環境就錯。正確嘅配置要明確列出你信任嘅 origin、允許嘅 method，以及係咪容許 credentials（cookie）。關鍵係：`Access-Control-Allow-Origin: *` 同 `Access-Control-Allow-Credentials: true` 唔可以同時出現——瀏覽器會拒絕——所以如果你需要 cookie，就一定要明確列出 origin。呢個就係「Postman 得但瀏覽器唔得」嘅常見原因。

仲有個問題係你自己程式碼加嘅 header。由 interceptor 設定嘅 correlation ID header 對追蹤好有用，但如果瀏覽器 client 要讀佢，佢必須喺 CORS 嘅 allow-list 入面，並且要透過 `Access-Control-Expose-Headers` 明確暴露。同樣，帶敏感資料嘅自訂 header 絕對唔應該喺錯誤 response 度回彈，因為錯誤處理器經常繞過正常嘅 response pipeline。

好習慣係將 header 當成 API 合約嘅一部分：寫低佢、測試佢，改基礎設施時 review 佢。一個測試，斷言有 `X-Content-Type-Options: nosniff` 同冇 `X-Powered-By`，就可以喺有人換 adapter 或者移除 middleware 嗰日捉到回歸。Header 設定好便宜，忘記咗就好貴。

## Key Takeaway

Response headers are part of your API contract: disable X-Powered-By, add Helmet, configure CORS explicitly (never wildcard plus credentials), and test the headers you rely on.

## Related Concepts
- Compression, ETags and Conditional Requests
- Cross-Cutting Concerns

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Disable X Powered By]
    B --> C[Apply Helmet Middleware]
    C --> D[Configure CORS Origins]
    D --> E{Credentials Needed}
    E -->|Yes| F[List Exact Origins]
    E -->|No| G[Wildcard Allowed]
    F --> H[Add Correlation ID Header]
    G --> H
    H --> I[Send Response]
```
