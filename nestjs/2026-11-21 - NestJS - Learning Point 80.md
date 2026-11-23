---
title: "2026-11-21 - NestJS - Learning Point 80"
tags:
  - learning
  - nestjs
created: 2026-11-21
---

# Content Negotiation and Response Formats: Serving JSON, XML and Beyond

## English

HTTP clients do not always want JSON. A mobile app might prefer compact binary, a legacy SOAP client wants XML, and a browser hitting an API endpoint might accept HTML. Content negotiation is the mechanism where the client declares its preferences via the `Accept` header and the server picks the best match, signalling the choice back with `Content-Type`. In NestJS, you rarely see this because the default JSON serialisation is so automatic, but the framework gives you hooks to intercept and reshape the response body before it leaves.

The cleanest approach is an interceptor that inspects the incoming `Accept` header, decides on a target format, and transforms the handler's return value accordingly. For XML you could pull in a serialiser library, convert the plain object to an XML string, and set the response `Content-Type` header to `application/xml`. The interceptor runs after the handler returns but before the response is flushed, so it has full access to both the data and the response object. This keeps your controllers and services completely unaware of format concerns — they just return domain objects.

A subtler point: NestJS serialises return values through `class-transformer` (via the `ClassSerializerInterceptor`) and then hands the result to the underlying HTTP adapter (Express or Fastify) which calls `JSON.stringify`. If you want to bypass that default pipeline entirely, you can use `@Res()` to get the raw response object and write whatever you like. But doing so opts you out of NestJS's response handling, so you become responsible for status codes, headers and flushing. The interceptor approach is usually the better trade-off because it stays inside the framework's lifecycle.

Error responses deserve the same treatment. If a client asked for XML and gets a JSON error body, parsing breaks. A global exception filter can check the `Accept` header and format the error payload to match. The same principle applies to `Accept-Language` for localised error messages — a topic that overlaps with i18n but follows the same negotiate-then-format pattern.

Finally, remember that content negotiation is advisory, not mandatory. The server can always return `406 Not Acceptable` if it cannot satisfy any of the client's stated preferences, or it can ignore the header and return its default. Good API design usually means honouring the header when feasible, documenting what formats you support, and returning a clear error when the client asks for something you cannot provide. Content negotiation done well makes an API feel native to every client that touches it.

## 中文

HTTP 客戶端不一定想要 JSON。手機應用程式可能偏好緊湊的二進位格式，舊式 SOAP 客戶端想要 XML，而瀏覽器打到 API 端點時可能接受 HTML。內容協商（content negotiation）就是客戶端透過 `Accept` 標頭宣告偏好、伺服器挑選最合適格式、再用 `Content-Type` 把選擇告知對方的機制。在 NestJS 裡你很少直接看到它，因為預設的 JSON 序列化實在太自動了，但框架提供了掛鉤，讓你在回應離開之前攔截並重塑回應主體。

最乾淨的做法是寫一個攔截器（interceptor），檢查進來的 `Accept` 標頭、決定目標格式，然後據此轉換處理常式的回傳值。要輸出 XML，你可以引入序列化函式庫，把純物件轉成 XML 字串，並把回應的 `Content-Type` 設為 `application/xml`。攔截器在處理常式回傳之後、回應送出之前執行，所以它同時握有資料與回應物件。這樣一來，控制器和服務完全不需要知道格式的事——它們只管回傳領域物件。

更細緻的一點：NestJS 會先透過 `class-transformer`（經由 `ClassSerializerInterceptor`）序列化回傳值，再把結果交給底層 HTTP 轉接器（Express 或 Fastify），由它呼叫 `JSON.stringify`。如果你想完全繞過這條預設管線，可以用 `@Res()` 取得原始回應物件，自己寫任何東西。但這麼做等於退出 NestJS 的回應處理，狀態碼、標頭、flush 都變成你的責任。攔截器做法通常是更好的取捨，因為它仍留在框架的生命週期之內。

錯誤回應也該比照辦理。如果客戶端要的是 XML，卻收到 JSON 的錯誤主體，解析就掛了。全域例外過濾器可以檢查 `Accept` 標頭，把錯誤酬載格式化成一致的格式。同樣的原則也適用於 `Accept-Language` 與本地化錯誤訊息——這和 i18n 有重疊，但遵循的是同一套「先協商、再格式化」的模式。

最後要記得，內容協商是建議性的，不是強制的。伺服器若無法滿足客戶端列出的任何偏好，可以回 `406 Not Acceptable`；也可以忽略標頭、直接回預設格式。好的 API 設計通常是：能力範圍內尊重標頭、在文件中寫明支援哪些格式、客戶端要不到時給出清楚的錯誤。內容協商做得好，會讓 API 對每一個接觸它的客戶端都像原生的一樣。

## Key Takeaway

Content negotiation lets one endpoint serve many formats by reading the Accept header and reshaping the response in an interceptor, keeping controllers ignorant of serialisation details.

## Related Concepts
- Interceptors
- HTTP headers

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Accept Header]
    B --> C[Content Negotiation Interceptor]
    C --> D{Target Format}
    D -->|JSON| E[JSON Serialize]
    D -->|XML| F[XML Serialize]
    D -->|HTML| G[HTML Serialize]
    E --> H[Response Content Type]
    F --> H
    G --> H
```
