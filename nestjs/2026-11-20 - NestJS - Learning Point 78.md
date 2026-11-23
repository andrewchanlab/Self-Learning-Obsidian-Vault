---
title: "2026-11-20 - NestJS - Learning Point 78"
tags:
  - learning
  - nestjs
created: 2026-11-20
---

# Route Matching and Parameter Binding: How `:id` Becomes a Typed Argument

## English

A route like `@Get('users/:id/posts/:postId')` looks declarative, but a fair amount of machinery runs between the incoming URL and the arguments your method receives. NestJS parses the path template into a platform-specific route pattern at boot: for Express it converts `:id` into Express's own parameter syntax, and for Fastify it builds a router entry in Fastify's radix-tree router. The framework does not do its own URL matching at request time; it delegates matching to the platform, then reads the matched parameters back out of the request object.

Once a request matches, Nest runs a parameter resolution pass. Each parameter decorator on your method — `@Param('id')`, `@Query('page')`, `@Body()`, `@Headers('authorization')`, `@Ip()`, `@Session()` — is interpreted as an instruction: pull this value from the request, optionally run it through a pipe, and pass it as the Nth argument. The order of the parameters in your method signature matters, because Nest builds the argument array positionally, not by name. If you reorder parameters without reordering decorators, you will silently swap what each parameter receives — a classic source of bugs that TypeScript cannot catch because both values may be typed `string`.

Pipes are where the raw string from the URL becomes a typed value. A route parameter always arrives as a string, even when the URL segment looks numeric. If your handler signature says `id: number`, Nest does not automatically coerce it — that is what `ParseIntPipe`, `ParseUUIDPipe`, or a custom pipe does. Without a pipe, `id` is the string `'42'`, and any arithmetic or database comparison against a number may behave unexpectedly. This is a deliberate design: coercion is explicit, so you decide what counts as valid input and what error the client receives when it is not. A `ParseIntPipe` on a non-numeric segment returns a 400 with a structured error body, not a 500 from a downstream crash.

The order of pipe execution is also worth knowing. Global pipes run before controller-level pipes, which run before method-level pipes, which run before parameter-level pipes. If you register `ValidationPipe` globally and also attach a `ParseIntPipe` to a specific parameter, both run, and the order determines which error surfaces first when both would fail. Pipes can also transform, not just validate: a pipe that trims whitespace or normalises casing is legitimate, but it must return the transformed value, and the transformed value is what the handler sees.

One subtlety: `@Param()` without an argument gives you the whole params object, while `@Param('id')` gives one key. The whole-object form is useful when you have a DTO describing all route parameters, and it lets `ValidationPipe` treat the params object like a body DTO with `class-validator` decorators. That is often cleaner than a dozen individual `ParseIntPipe` calls, but it means your validation rules live in a class rather than inline on the handler. Both are valid; the choice is about where you want the contract to be visible.

## 中文

像 `@Get('users/:id/posts/:postId')` 這樣的路由看似宣告式，但從進來的 URL 到你方法收到的引數之間，其實跑了不少機制。NestJS 會在啟動時把路徑樣板解析成平臺特定的路由模式：對 Express 而言，`:id` 會轉成 Express 自己的引數語法；對 Fastify 而言，則會在 Fastify 的 radix-tree router 中建立一條路由專案。框架在請求時並不做自己的 URL 比對，而是交給平臺比對，然後從 request 物件把對到的引數讀回來。

請求比對成功後，Nest 會執行引數解析階段。你方法上的每個引數裝飾器——`@Param('id')`、`@Query('page')`、`@Body()`、`@Headers('authorization')`、`@Ip()`、`@Session()`——都被解讀成一條指令：從 request 取出這個值、視情況經過 pipe、當作第 N 個引數傳入。方法簽章中引數的順序很重要，因為 Nest 是按位置建立引數陣列，而不是按名稱。如果你調換引數卻沒調換裝飾器，每個引數收到的東西會悄悄對調——這是 TypeScript 抓不到的經典 bug，因為兩個值的型別可能都是 `string`。

Pipe 就是 URL 上的原始字串變成有型別值的地方。路由引數永遠以字串抵達，即使該 URL 片段看起來是數字。若你的 handler 簽章寫 `id: number`，Nest 不會自動轉型——那是 `ParseIntPipe`、`ParseUUIDPipe` 或自訂 pipe 的工作。沒有 pipe 的話，`id` 就是字串 `'42'`，任何算術或與數字比較的資料庫查詢都可能出現意外行為。這是刻意的設計：轉型是顯式的，由你決定什麼算合法輸入、不合法時客戶端收到什麼錯誤。對非數字片段套用 `ParseIntPipe`，會回傳帶結構化錯誤內容的 400，而不是下游崩潰造成的 500。

Pipe 的執行順序也值得知道。全域 pipe 先於 controller 層 pipe，再到方法層 pipe，最後才是引數層 pipe。如果你在全域註冊 `ValidationPipe`，又對某個引數掛上 `ParseIntPipe`，兩者都會執行，而順序決定兩者都會失敗時哪個錯誤先浮現。Pipe 也能轉換而不只驗證：去除空白或正規化大小寫的 pipe 是合理的，但它必須回傳轉換後的值，而 handler 看到的就是轉換後的值。

有個微妙之處：不帶引數的 `@Param()` 給你整個 params 物件，`@Param('id')` 則只給一個鍵。整個物件的寫法適合用 DTO 描述所有路由引數，也讓 `ValidationPipe` 能把 params 物件當成 body DTO 一樣，用 `class-validator` 裝飾器驗證。這通常比十幾個 `ParseIntPipe` 更乾淨，但驗證規則就活在類別裡而非寫在 handler 上。兩種都合理；差別在於你想讓契約在哪裡看得見。

## Key Takeaway

Route parameters arrive as strings and are bound positionally, so pipes are the explicit mechanism that turns URL text into the typed values your handler actually receives.

## Related Concepts
- ValidationPipe Internals: How class-transformer and class-validator Actually Run
- Request Lifecycle in Depth: What Actually Happens, In Order

## Diagram
```mermaid
flowchart TD
    A[Incoming Request URL] --> B[Platform Router Matches Path]
    B --> C[Matched Params On Request]
    C --> D[Parameter Resolution Pass]
    D --> E[Read Decorator Instructions]
    E --> F[Pipes Transform Raw Strings]
    F --> G[Positional Argument Array]
    G --> H[Handler Method Runs]
```
