---
title: "2026-11-22 - NestJS - Learning Point 83"
tags:
  - learning
  - nestjs
created: 2026-11-22
---

# The Built-in Exception Hierarchy: HttpException and Its Subclasses

## English

Every error your API returns has to become an HTTP response eventually, and NestJS draws a clear line between errors it understands and errors it doesn't. The base class is `HttpException`, which carries two things: a response body (either a string or an object) and a status code. Everything else in the framework is a convenience subclass — `BadRequestException` (400), `UnauthorizedException` (401), `ForbiddenException` (403), `NotFoundException` (404), `ConflictException` (409), `UnprocessableEntityException` (422), `InternalServerErrorException` (500), and so on. When you `throw new NotFoundException('Order not found')`, you are not throwing a special control-flow signal; you are constructing an object that the exception layer will recognise and serialise into a JSON body like `{ statusCode: 404, message: 'Order not found', error: 'Not Found' }`.

The interesting part is what happens when you throw something that is NOT an `HttpException`. Suppose a database driver raises `Error: connection refused`, or a library throws a plain `TypeError`. The framework's default exception filter catches it, logs it, and returns a generic 500 response — deliberately hiding the internal message from the client, because leaking stack traces or SQL fragments is a security problem. This is why the distinction matters: throwing an `HttpException` says 'this is a client-facing, expected failure'; throwing a plain `Error` says 'something broke and I don't want to talk about it in public'. You get to choose which signal you send.

There is a subtlety in how the response body is shaped. If you pass a string to the constructor, NestJS wraps it into the standard `{ statusCode, message }` shape. If you pass an object, that object becomes the body verbatim — which is how you attach structured details, like a list of validation failures. The `cause` option (a newer addition) lets you attach the original error without exposing it in the response, which is useful for logging pipelines that want the full chain.

A practical pattern is to define your own domain exceptions by subclassing `HttpException` (or one of its children) and giving them a stable error code in the body. That way your API contract has machine-readable identifiers (`{ code: 'ORDER_ALREADY_SHIPPED', statusCode: 409 }`) instead of relying on English message strings that will inevitably change. Clients can branch on `code`, humans can read `message`, and your logs can carry the `cause`.

The mental model: exceptions are the vocabulary your application uses to say 'no' to a request. The built-in hierarchy gives you a shared language for the common cases, and subclassing lets you extend that language to your own domain without inventing a parallel error system.

## 中文

你 API 回傳的每一個錯誤，最終都要變成一個 HTTP 回應；而 NestJS 在「它看得懂的錯誤」與「它看不懂的錯誤」之間，畫了一條清楚的界線。基底類別是 `HttpException`，它攜帶兩樣東西：一個回應主體（可以是字串或物件），以及一個狀態碼。框架裡其他一切都是方便的衍生類別——`BadRequestException`（400）、`UnauthorizedException`（401）、`ForbiddenException`（403）、`NotFoundException`（404）、`ConflictException`（409）、`UnprocessableEntityException`（422）、`InternalServerErrorException`（500）等等。當你 `throw new NotFoundException('Order not found')`，你並不是在拋出一個特殊的控制流程訊號；你是在建構一個物件，例外處理層會認得它，並將它序列化成類似 `{ statusCode: 404, message: 'Order not found', error: 'Not Found' }` 的 JSON 主體。

有趣的地方在於：當你拋出的東西「不是」`HttpException` 時會發生什麼事。假設資料庫驅動程式拋出 `Error: connection refused`，或某個函式庫拋出一個普通的 `TypeError`。框架預設的例外過濾器會接住它、記錄下來，然後回傳一個通用的 500 回應——刻意對客戶端隱藏內部訊息，因為洩漏堆疊追蹤或 SQL 片段是安全問題。這就是為什麼這個區別很重要：拋出 `HttpException` 等於說「這是一個面向客戶端、預期內的失敗」；拋出普通 `Error` 等於說「有東西壞了，但我不想在公開場合談論它」。你可以自己選擇送出哪一種訊號。

回應主體的形狀有一個微妙之處。如果你在建構子傳入字串，NestJS 會把它包成標準的 `{ statusCode, message }` 形狀。如果你傳入物件，那個物件就會原封不動成為主體——這正是你附加結構化細節（例如一串驗證失敗清單）的方式。`cause` 選項（較新的新增功能）讓你附上原始錯誤，卻不會在回應中暴露它，這對想要完整錯誤鏈的日誌管線很有用。

一個實用的模式，是繼承 `HttpException`（或其子類別）來定義你自己的領域例外，並在主體中給它們一個穩定的錯誤碼。如此一來，你的 API 契約就有了機器可讀的識別碼（`{ code: 'ORDER_ALREADY_SHIPPED', statusCode: 409 }`），而不是依賴那些必然會改變的英文訊息字串。客戶端可以根據 `code` 分支處理，人類可以閱讀 `message`，而你的日誌可以攜帶 `cause`。

心智模型是這樣的：例外是你的應用程式用來對請求說「不」的詞彙。內建的階層提供了常見情況的共用語言，而繼承則讓你把自己的領域延伸進這套語言，而不必另創一套平行的錯誤系統。

## Key Takeaway

HttpException and its subclasses are the framework's shared vocabulary for expected failures; anything else is treated as an internal error and hidden from clients.

## Related Concepts
- Exception Filters Handle Errors Globally
- The Response Path: Return Values, Streams, and Why `@Res()` Changes Everything

## Diagram
```mermaid
flowchart TD
    A[throw an error] --> B{is it an HttpException}
    B -->|yes| C[exception layer recognises it]
    C --> D[status code from class]
    C --> E[response body string or object]
    D --> F[serialise to JSON response]
    E --> F
    B -->|no| G[default filter catches and logs]
    G --> H[generic 500 hides internals]
```
