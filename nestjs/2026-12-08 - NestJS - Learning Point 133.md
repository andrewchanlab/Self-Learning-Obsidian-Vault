---
title: "2026-12-08 - NestJS - Learning Point 133"
tags:
  - learning
  - nestjs
created: 2026-12-08
---

# Transforming the Payload: When Validation Is Not Enough

## English

Validation asks 'is this acceptable?'. Transformation asks 'how should I read it?'. NestJS's `ValidationPipe` does both, but most people only notice the first. When you pass `transform: true`, the pipe runs the payload through `class-transformer`, which can coerce types, strip fields, and instantiate nested DTOs. Consider a query string: HTTP query parameters always arrive as strings, so `GET /users?limit=20` gives you `{ limit: '20' }`. Without transformation, `@IsInt()` on `limit` fails because `'20'` is a string. With `transform: true` and `@Type(() => Number)` on the property, `class-transformer` converts it to `20` before validation runs, and your handler receives a number. This is the difference between a DTO that describes your intent and a DTO that survives contact with HTTP.

Nested objects need explicit help. If `CreateOrderDto` has a `lines: OrderLineDto[]` property, `class-transformer` will not know that each element should become an `OrderLineDto` unless you annotate it with `@Type(() => OrderLineDto)`. Without that, each line arrives as a plain object, the nested validators never run, and invalid orders slip through. The `@Type` decorator is not optional decoration — it is the instruction that tells the transformer which class to instantiate at each level. The same applies to `@ValidateNested({ each: true })`, which tells the validator to descend into each element. Both are required; one builds the instance, the other checks it.

Transformation also gives you the tools to sanitise. `@Transform(({ value }) => value.trim())` runs an arbitrary function on the incoming value before validation, so `'  alice  '` becomes `'alice'`. `@Transform(({ value }) => value.toLowerCase())` normalises emails so `Alice@Example.com` and `alice@example.com` are the same account. This is where you put the small, boring, load-bearing normalisations that would otherwise be repeated in every service. The rule of thumb: if a normalisation is required for the field to be meaningful, it belongs in the DTO's `@Transform`, not scattered through the codebase.

One important caveat: transformation runs before validation, so a transform that throws will produce an unhelpful error rather than a validation message. If `@Transform` calls `JSON.parse` on a string, malformed input throws a `SyntaxError` that `ValidationPipe` does not catch as a validation failure — you get a 500 rather than a 400. The safe pattern is to make transforms total: never throw, return a sentinel the validator will reject, or do the parsing in a custom validator that can report a proper message. And remember the ordering: `transform: true` changes what your handler sees, so tests written against the raw payload will diverge from production. Test the transformed shape, not the wire shape.

## 中文

驗證問的是「這可以接受嗎？」，轉換問的是「我該怎麼讀它？」。NestJS 的 `ValidationPipe` 兩者都做，但多數人只注意到前者。當你傳入 `transform: true`，pipe 會讓 payload 穿過 `class-transformer`，它可以強制轉型、剝除欄位、實例化巢狀 DTO。想想 query string：HTTP query 參數永遠以字串抵達，所以 `GET /users?limit=20` 給你的是 `{ limit: '20' }`。沒有轉換時，`limit` 上的 `@IsInt()` 會失敗，因為 `'20'` 是字串。有了 `transform: true` 並在屬性上掛 `@Type(() => Number)`，`class-transformer` 會在驗證執行前把它轉成 `20`，你的 handler 收到的是數字。這就是「描述你意圖的 DTO」與「能撐過 HTTP 洗禮的 DTO」之間的差別。

巢狀物件需要明確協助。如果 `CreateOrderDto` 有 `lines: OrderLineDto[]` 屬性，`class-transformer` 不會知道每個元素該變成 `OrderLineDto`，除非你用 `@Type(() => OrderLineDto)` 標註。少了它，每一行都以普通物件抵達，巢狀驗證器從不執行，無效訂單就溜過去了。`@Type` 不是可有可無的裝飾——它是告訴轉換器在每一層該實例化哪個 class 的指令。同樣地，`@ValidateNested({ each: true })` 告訴驗證器要深入每個元素。兩者都必要：一個建立實例，另一個檢查實例。

轉換也給你清理資料的工具。`@Transform(({ value }) => value.trim())` 在驗證前對傳入值執行任意函式，於是 `'  alice  '` 變成 `'alice'`。`@Transform(({ value }) => value.toLowerCase())` 會正規化 email，讓 `Alice@Example.com` 與 `alice@example.com` 是同一個帳號。這裡正是你放置那些微小、無聊、卻承重的正規化之處，否則它們會在每個 service 裡被重複。經驗法則：如果某個正規化是欄位產生意義的必要條件，它就屬於 DTO 的 `@Transform`，不該散落在程式庫各處。

一個重要警告：轉換在驗證之前執行，所以會拋錯的 transform 會產生沒用的錯誤，而不是驗證訊息。如果 `@Transform` 對字串呼叫 `JSON.parse`，格式錯誤的輸入會拋出 `SyntaxError`，而 `ValidationPipe` 不會把它當成驗證失敗捕捉——你得到 500 而不是 400。安全的做法是讓 transform 是全函數：絕不拋錯，回傳一個驗證器會拒絕的哨兵值，或把解析放進能回報正確訊息的自訂 validator。也別忘了順序：`transform: true` 改變了 handler 看到的東西，所以針對原始 payload 寫的測試會與生產環境分歧。要測轉換後的形狀，不是線上的形狀。

## Key Takeaway

Enable transform: true and use @Type and @Transform to coerce, normalise, and build nested DTOs before validation runs—but keep transforms total so they never throw a 500 where a 400 belongs.

## Related Concepts
- class-transformer @Type and @Transform
- ValidationPipe transform option

## Diagram
```mermaid
flowchart TD
    A[Raw HTTP Payload] --> B[ValidationPipe]
    B --> C[class-transformer]
    C --> D[Coerce Types with Type]
    D --> E[Instantiate Nested DTOs]
    E --> F[Apply Transform Functions]
    F --> G[class-validator Checks]
    G --> H[Typed Sanitised DTO]
```
