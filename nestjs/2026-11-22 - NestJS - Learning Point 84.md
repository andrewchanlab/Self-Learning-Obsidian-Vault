---
title: "2026-11-22 - NestJS - Learning Point 84"
tags:
  - learning
  - nestjs
created: 2026-11-22
---

# Validation Errors as a Contract: What ValidationPipe Actually Returns

## English

When a request fails validation, the client receives a 400 response — but the shape of that response is not arbitrary. It comes from `ValidationPipe` catching the errors raised by `class-validator` and re-throwing them as a `BadRequestException` whose body is a list of messages. By default, that list is flat: one string per failed constraint, like `['email must be an email', 'password must be longer than 8 characters']`. This is fine for a human debugging in Postman and terrible for a frontend that wants to highlight the right field. Understanding how to reshape it is the difference between a validation layer that helps consumers and one that fights them.

The pipe has a few options that change the output. `stopAtFirstError` short-circuits after the first constraint on each property, which is useful when you have several constraints on the same field and only want to show the most relevant one. `validationError: { target: false, value: false }` strips the original object and the rejected value from the errors — important, because the default `ValidationError` includes the whole DTO instance and the bad value, which can leak fields you didn't intend to send back (think: a password that failed a length check). Setting both to false is a cheap way to shrink the payload and avoid accidental disclosure.

For structured field-level errors, the standard approach is a custom `exceptionFactory`. Instead of letting the pipe build its default message array, you receive the raw `ValidationError[]` and return your own exception. A common shape is `{ statusCode: 400, message: 'Validation failed', errors: { email: ['must be an email'], password: ['too short'] } }` — a map from field name to list of messages. Building that map is a small recursive walk over `error.children`, because nested DTOs (an `AddressDto` inside a `UserDto`) produce nested `ValidationError` objects with their own `children`. Flattening them into `address.street` keys is a design decision, not something the framework does for you.

There is also the question of localisation. The messages come from `class-validator`'s decorators, and they are English by default. If your product ships in multiple languages, you either write custom messages per decorator (tedious but explicit) or use the i18n hooks that `class-validator` provides to swap message templates at runtime. Either way, the messages are part of your public API contract — changing them is a breaking change for any client that parses them, which is another argument for stable error codes alongside human-readable text.

The bigger lesson: validation is not just 'reject bad input'. It is a contract between your API and every client that calls it. The error body is documentation that arrives exactly when the client needs it. Designing that body deliberately — stable keys, no leaked values, field-level structure — is as much a part of your API design as choosing the URL scheme.

## 中文

當請求驗證失敗時，客戶端會收到 400 回應——但那個回應的形狀並非任意。它來自 `ValidationPipe` 接住 `class-validator` 拋出的錯誤，並將它們重新拋成一個 `BadRequestException`，其主體是一串訊息。預設情況下，那串訊息是扁平的：每個失敗的約束對應一個字串，例如 `['email must be an email', 'password must be longer than 8 characters']`。這對在 Postman 裡除錯的人來說沒問題，對想要標示正確欄位的前端來說卻很糟糕。懂得如何重塑它，就是「有幫助的驗證層」與「和消費者對抗的驗證層」之間的差別。

這個管道有幾個會改變輸出的選項。`stopAtFirstError` 會在每個屬性的第一個約束失敗後就短路，當同一欄位有多個約束、而你只想顯示最相關的那一個時很有用。`validationError: { target: false, value: false }` 會從錯誤中剝除原始物件與被拒絕的值——這很重要，因為預設的 `ValidationError` 會包含整個 DTO 實例與那個壞值，可能洩漏你根本不想回傳的欄位（想想：一個長度檢查失敗的密碼）。把兩者都設為 false，是縮小承載內容並避免意外洩漏的便宜做法。

若要有結構化的欄位級錯誤，標準做法是自訂 `exceptionFactory`。你不讓管道建構預設的訊息陣列，而是接收原始的 `ValidationError[]` 並回傳你自己的例外。常見的形狀是 `{ statusCode: 400, message: 'Validation failed', errors: { email: ['must be an email'], password: ['too short'] } }`——一個從欄位名稱對應到訊息清單的映射。建構那個映射，是對 `error.children` 做一次小型遞迴走訪，因為巢狀 DTO（`UserDto` 裡的 `AddressDto`）會產生帶有自己 `children` 的巢狀 `ValidationError` 物件。把它們攤平成 `address.street` 這類鍵，是一個設計決策，而不是框架會替你做的事。

還有在地化的問題。訊息來自 `class-validator` 的裝飾器，預設是英文。如果你的產品以多種語言出貨，你要嘛為每個裝飾器寫自訂訊息（繁瑣但明確），要嘛使用 `class-validator` 提供的 i18n 鉤子在執行時替換訊息範本。無論哪種方式，訊息都是你公開 API 契約的一部分——改變它們，對任何會解析它們的客戶端都是破壞性變更，這也是另一個支持「在人類可讀文字之外附上穩定錯誤碼」的論點。

更大的教訓是：驗證不只是「拒絕壞輸入」。它是你的 API 與每一個呼叫它的客戶端之間的契約。錯誤主體是一份文件，而且恰好在客戶端最需要它的時候送達。刻意設計那個主體——穩定的鍵、不洩漏的值、欄位級結構——和選擇 URL 方案一樣，都是 API 設計的一部分。

## Key Takeaway

The validation error body is a public contract; a custom exceptionFactory with stable field keys and no leaked values turns validation from a nuisance into documentation.

## Related Concepts
- Request Validation End to End: class-validator, DTOs and the Whitelist
- ValidationPipe Internals: How class-transformer and class-validator Actually Run

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[ValidationPipe runs class validator]
    B --> C{Validation fails}
    C -->|yes| D[ValidationError array raised]
    D --> E[Default exceptionFactory builds BadRequestException]
    E --> F[Flat message array returned in 400 body]
    D --> G[Custom exceptionFactory walks children]
    G --> H[Field to messages map returned in 400 body]
```
