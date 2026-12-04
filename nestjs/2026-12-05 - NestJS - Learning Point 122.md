---
title: "2026-12-05 - NestJS - Learning Point 122"
tags:
  - learning
  - nestjs
created: 2026-12-05
---

# The NestFactory Options Object: What You Can Configure Before a Single Request Arrives

## English

Most people call `NestFactory.create(AppModule)` and never look at the second argument. That second argument is an options object — `NestApplicationOptions` for HTTP — and it quietly decides a surprising amount about how your app behaves. You can pass `logger` to control which log levels survive (for example `['error', 'warn']` to silence noisy debug output in production), `abortOnError` to make boot fail fast instead of limping along, `cors` to enable the built-in CORS wiring without manually calling `app.enableCors()`, and `bodyParser` to turn off Express's built-in JSON and URL-encoded parsers so you can install your own with different limits.

One of the most consequential options is `rawBody`. By default NestJS hands your handler a parsed object, which is convenient — until you need to verify a Stripe or GitHub webhook signature, which is computed over the exact bytes the sender transmitted. Setting `rawBody: true` keeps a `Buffer` of the untouched payload on the request (accessible via `RawBodyRequest<Request>`), so you can hash it and compare against the header. Without this, re-serialising the parsed JSON rarely produces byte-identical output, and signature checks fail mysteriously.

`httpsOptions` is another one people forget exists. If you pass `{ key, cert }` (PEM buffers or strings), NestJS starts a TLS server directly instead of plain HTTP. That is fine for local development or a small internal service, though in production most teams terminate TLS at a load balancer or reverse proxy. Knowing the option exists helps you reason about where encryption actually happens in your deployment.

There is also `preview` (a boolean that runs the application in preview mode, where providers and controllers are not instantiated or resolved) and `snapshot` (a boolean that generates a serialized dependency-graph snapshot). The lesson is that `NestFactory.create` is not a magic incantation — it is a configuration surface. Reading its type definition in your editor (ctrl-click on the function) tells you exactly what knobs exist for your installed version, which is more reliable than any blog post. Treat that options object the way you treat `tsconfig.json`: something you should understand, not just inherit.

A practical habit: keep a short comment block in `main.ts` listing which options you set and why. Six months later, when a webhook signature starts failing or CORS behaves oddly, that comment is the difference between a five-minute fix and an afternoon of guessing.

## 中文

大部分人都係叫一句 `NestFactory.create(AppModule)` 就完事，從來冇睇過第二個參數。其實第二個參數係一個選項物件（HTTP 嘅話就係 `NestApplicationOptions`），佢靜靜雞決定咗你個 app 好多行為。你可以傳 `logger` 去控制邊啲 log level 留低（例如 `['error', 'warn']` 令 production 唔再俾 debug 噪音洗版），`abortOnError` 令啟動失敗時即刻死俾你睇、唔好死唔斷氣，`cors` 直接開內建 CORS 而唔使自己手動叫 `app.enableCors()`，仲有 `bodyParser` 可以關掉 Express 內建嘅 JSON 同 URL-encoded parser，等你可以裝自己嗰套、改 limit。

最影響深遠嘅選項之一係 `rawBody`。預設情況下 NestJS 會俾你一個已經 parse 咗嘅物件，好方便——直到你要驗證 Stripe 或者 GitHub 嘅 webhook 簽名，而個簽名係計喺對方傳送嘅原始 bytes 上面。設 `rawBody: true` 之後，未經處理嘅 payload 會以 `Buffer` 形式留喺 request 度（可以透過 `RawBodyRequest<Request>` 攞到），你就可以 hash 佢再同 header 比對。冇開呢個選項嘅話，將 parse 咗嘅 JSON 再 serialize 好少會 byte-for-byte 一樣，簽名驗證就會莫名其妙咁失敗。

`httpsOptions` 係另一個成日俾人遺忘嘅選項。你傳 `{ key, cert }`（PEM buffer 或者字串），NestJS 就會直接開 TLS server 而唔係普通 HTTP。本地開發或者細型內部服務咁做冇問題，不過 production 多數會喺 load balancer 或者 reverse proxy 度做 TLS termination。知道有呢個選項，幫你諗清楚加密喺你個部署入面究竟發生喺邊一層。

仲有 `preview`（一個 boolean，令應用程式以 preview 模式運行，即 provider 同 controller 唔會被實例化或解析）同 `snapshot`（一個 boolean，用嚟產生序列化嘅依賴圖快照）。重點係：`NestFactory.create` 唔係咩魔法咒語，佢係一個設定介面。喺 editor 度 ctrl-click 個 function 睇佢個 type definition，就 exactly 知道你裝嘅版本有咩掣可以扭，比睇任何 blog 都可靠。對待呢個選項物件，就好似對待 `tsconfig.json` 咁：係應該理解嘅嘢，唔係照抄就算。

一個實用習慣：喺 `main.ts` 留一段短註解，寫低你設咗邊啲選項同埋點解。半年之後，當 webhook 簽名突然驗唔到、或者 CORS 行為古怪嗰陣，嗰段註解就係「五分鐘搞掂」同「搞足一個下晝」嘅分別。

## Key Takeaway

The second argument to NestFactory.create is a real configuration surface — rawBody, logger, cors, bodyParser and httpsOptions all change behaviour long before your first handler runs.

## Related Concepts
- RawBodyRequest and webhook signature verification
- Bootstrapping and the main.ts entry point

## Diagram
```mermaid
flowchart TD
    A[Call NestFactory.create] --> B[Pass Options Object]
    B --> C[logger levels]
    B --> D[abortOnError fail fast]
    B --> E[cors built in wiring]
    B --> F[bodyParser custom limits]
    B --> G[rawBody keep Buffer]
    B --> H[httpsOptions TLS server]
    G --> I[Verify webhook signature]
    H --> J[Reason about encryption]
```
