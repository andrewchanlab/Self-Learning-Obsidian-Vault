---
title: "2026-11-20 - NestJS - Learning Point 79"
tags:
  - learning
  - nestjs
created: 2026-11-20
---

# The Response Path: Return Values, Streams, and Why `@Res()` Changes Everything

## English

In NestJS, the normal way to respond is to return a value from your handler. Return a plain object and Nest serializes it as JSON with a 200 status; return `undefined` and it sends an empty 200; throw an `HttpException` and the exception filter turns it into the appropriate status and body. This is the framework's default contract, and it is worth understanding because it is what makes interceptors and serializers work: they can inspect and modify the value between your handler and the wire, because Nest controls that final handoff.

When you inject `@Res()` (or `@Res({ passthrough: true })`), you take over that handoff. With plain `@Res()`, Nest stops managing the response entirely: it will not serialize your return value, it will not apply interceptors' response transformations, and it will not send anything unless you call `res.send()` or `res.json()` yourself. This is occasionally necessary — setting a custom header that the framework does not expose, streaming a file with fine-grained control, or integrating a third-party middleware that expects the raw response — but it is a sharp tool. The passthrough variant is the compromise: you get the raw response object to set headers or status, but Nest still sends the return value for you, so interceptors and serialization keep working.

The response path also handles streaming. Returning a Node `Readable` stream from a handler tells Nest to pipe it to the response, which is how you serve large files or server-sent events without buffering everything in memory. `StreamableFile` is a small wrapper that adds content-type and length hints and works across adapters. For file downloads, this is the idiomatic path: create a read stream from disk or object storage, wrap it, return it. The framework sets the appropriate headers and cleans up the stream if the client disconnects, which is easy to get wrong if you are managing the raw response yourself.

Status codes follow a similar pattern. `@HttpCode(204)` on a handler overrides the default 200 for that route, and `@Header('Cache-Control', 'no-store')` sets a static header declaratively. For dynamic status, throw an exception (`throw new NotFoundException()`) rather than setting a status and returning — this keeps the error path uniform and lets global exception filters observe every non-2xx response. The rule of thumb: if the request succeeded, return a value; if it failed, throw. Mixing the two — returning an error-shaped object with a 200 — defeats the framework's ability to log, monitor, and transform failures consistently.

Finally, serialization happens at the very edge. If you use `ClassSerializerInterceptor` or a custom `ClassSerializerInterceptor`-style interceptor, it works on the value your handler returned before the adapter sees it. That is why returning plain objects and letting the framework serialize is more powerful than calling `res.json()` yourself: you keep the value in a form the framework can still inspect. The response path is short but consequential — every choice about how you return data determines which framework features can still act on it.

## 中文

在 NestJS 裡，正常的回應方式是從 handler 回傳一個值。回傳純物件，Nest 會序列化成 JSON 並附上 200 狀態；回傳 `undefined`，會送出空的 200；拋出 `HttpException`，例外過濾器會把它轉成對應的狀態碼與內容。這是框架的預設契約，值得理解，因為它正是 interceptor 與序列化器能運作的基礎：Nest 掌控最後那段交接，所以能在你的 handler 與線路之間檢視、修改那個值。

當你注入 `@Res()`（或 `@Res({ passthrough: true })`），你就接管了那段交接。用單純的 `@Res()`，Nest 完全不再管理回應：它不會序列化你的回傳值、不會套用 interceptor 的回應轉換，也不會送出任何東西，除非你自己呼叫 `res.send()` 或 `res.json()`。這偶爾必要——設定框架沒暴露的自訂 header、以細緻控制串流檔案、或整合期待原生 response 的第三方中介軟體——但它是把利刃。passthrough 版本是折衷：你拿到原生 response 物件來設定 header 或狀態，但 Nest 仍替你送出回傳值，interceptor 與序列化照常運作。

回應路徑也處理串流。從 handler 回傳 Node 的 `Readable` stream，等於告訴 Nest 把它 pipe 到 response，這就是不必把整個檔案讀進記憶體也能提供大檔案或 server-sent events 的方法。`StreamableFile` 是個小包裝，加上 content-type 與長度提示，且跨 adapter 可用。檔案下載的慣用做法就是這條路：從磁碟或物件儲存建立 read stream、包起來、回傳。框架會設定合適的 header，並在客戶端斷線時清理 stream——若你自己管原生 response，這很容易做錯。

狀態碼也遵循類似模式。handler 上的 `@HttpCode(204)` 會覆寫該路由預設的 200，`@Header('Cache-Control', 'no-store')` 則以宣告方式設定靜態 header。要動態狀態碼，就拋出例外（`throw new NotFoundException()`），而不是設狀態再回傳——這讓錯誤路徑統一，也讓全域例外過濾器能觀察每個非 2xx 回應。經驗法則：請求成功就回傳值；失敗就拋出。把兩者混在一起——回傳錯誤形狀的物件卻附 200——就毀掉了框架一致地記錄、監控、轉換失敗的能力。

最後，序列化發生在最邊緣。如果你用 `ClassSerializerInterceptor` 或類似自訂 interceptor，它作用於你 handler 回傳、adapter 尚未看到的值。這就是為什麼回傳純物件讓框架序列化，比你自己呼叫 `res.json()` 更有威力：你讓值保持在框架仍能檢視的形態。回應路徑很短但影響深遠——你如何回傳資料的每個選擇，都決定了哪些框架功能還能對它起作用。

## Key Takeaway

Returning a value keeps the response inside the framework's control so interceptors and serializers can act on it, while injecting `@Res()` hands that control to you and silently disables those features.

## Related Concepts
- Serialization: How NestJS Decides What Leaves Your API
- Working With the Raw Request: @Req, @Res and When to Bypass the Framework

## Diagram
```mermaid
flowchart TD
    A[Handler returns value] --> B{What is returned}
    B -->|Plain object| C[Nest serializes to JSON 200]
    B -->|Undefined| D[Nest sends empty 200]
    B -->|HttpException| E[Exception filter sets status and body]
    B -->|Readable stream| F[Nest pipes stream to response]
    C --> G[Interceptors and serializers apply]
    D --> G
    A --> H[Res injected]
    H -->|Plain Res| I[Nest stops managing response]
    H -->|Passthrough Res| J[Nest still sends return value]
```
