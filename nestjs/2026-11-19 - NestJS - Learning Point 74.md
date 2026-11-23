---
title: "2026-11-19 - NestJS - Learning Point 74"
tags:
  - learning
  - nestjs
created: 2026-11-19
---

# ValidationPipe Internals: How class-transformer and class-validator Actually Run

## English

Most tutorials say 'add ValidationPipe and your DTOs are validated'. That sentence hides a two-stage pipeline that is worth understanding, because almost every confusing validation bug lives in the seam between the stages. Stage one is transformation: class-transformer takes the plain object that arrived over the wire (a body parsed by body-parser, or a query string, where every value is a string) and turns it into an instance of your DTO class. Stage two is validation: class-validator walks the decorators on that instance and collects constraint violations. If transformation never happens, validation still 'works' in a shallow sense but type-sensitive decorators like @IsInt, @IsDate or nested @ValidateNested behave in ways that surprise people, because the value is still the string '5' rather than the number 5.

The key switch is `transform: true`. With it off, the pipe still converts the payload to a DTO instance with `plainToInstance` and validates that instance — validation always runs against a class instance. What `transform: false` changes is only what reaches your handler: it gets a plain object (via `classToPlain`), not the instance. With it on, your handler receives a real instance with a prototype, which matters if you later call methods or rely on getters. Related switches you will meet: `whitelist: true` strips properties that have no validation decorator, `forbidNonWhitelisted: true` upgrades that stripping into a 400 error, and `transformOptions: { enableImplicitConversion: true }` lets class-transformer coerce '5' into 5 based on the TypeScript type metadata reflected on the property.

Implicit conversion is convenient and slightly dangerous. It relies on `emitDecoratorMetadata`, which emits design-time type information into the compiled JavaScript. That metadata is coarse: it can tell the library 'this is a Number', but not 'this is a positive integer below 100'. So implicit conversion handles the shape, and class-validator decorators handle the rules. If you have ever seen a query parameter silently become NaN, or a boolean 'false' string become truthy, you have met the boundary between those two jobs.

Nested objects need their own care. `@ValidateNested({ each: true })` combined with `@Type(() => ChildDto)` tells class-transformer to instantiate each element of an array as ChildDto before validation runs. Forget `@Type`, and validation sees plain objects with no metadata to check, so constraints on the child silently pass. This is the single most common 'my nested DTO is not validated' bug, and it is purely a transformation problem, not a validation one.

Finally, remember that the pipe is per-parameter and can be scoped. `@UsePipes` on a handler, `APP_PIPE` as a global provider, or a pipe passed directly to `@Body(new ValidationPipe(...))` all work, and mixing them stacks behaviour. When two pipes both transform, the second one receives an instance and may re-transform it. If validation results look inconsistent across routes, check which pipes are actually in the chain before you blame the decorators.

## 中文

大部分教學都說「加上 ValidationPipe，你的 DTO 就會被驗證」。這句話掩蓋了一個兩段式的管道，而幾乎所有令人困惑的驗證 bug 都藏在兩段之間的接縫，所以值得拆開來看。第一段是轉換：class-transformer 把從網絡送來的純物件（由 body-parser 解析的 body，或 query string——裡面每個值都是字串）變成你的 DTO 類別的實例。第二段是驗證：class-validator 走訪該實例上的裝飾器，收集違反約束的項目。若轉換從未發生，驗證在很表面的意義上仍然「有效」，但對型別敏感的裝飾器如 @IsInt、@IsDate 或巢狀的 @ValidateNested 會出現令人意外的行為，因為值仍然是字串 '5' 而不是數字 5。

關鍵開關是 `transform: true`。關掉時，管道仍然會用 `plainToInstance` 把 payload 轉成 DTO 實例並驗證那個實例——驗證永遠是針對類別實例進行的。`transform: false` 改變的只是交到 handler 手上的東西：那是一個純物件（經 `classToPlain`），而不是實例。打開時，handler 收到的是帶有 prototype 的真正實例——如果你之後要呼叫方法或依賴 getter，這點很重要。相關的開關還有：`whitelist: true` 會剝掉沒有驗證裝飾器的屬性；`forbidNonWhitelisted: true` 把「剝掉」升級成 400 錯誤；`transformOptions: { enableImplicitConversion: true }` 讓 class-transformer 根據屬性上反射出來的 TypeScript 型別中繼資料，把 '5' 強制轉成 5。

隱式轉換方便之餘也有點危險。它依賴 `emitDecoratorMetadata`，這個選項會把設計期的型別資訊寫進編譯後的 JavaScript。那份中繼資料很粗糙：它能告訴程式庫「這是 Number」，但不能說「這是小於 100 的正整數」。所以隱式轉換處理形狀，class-validator 裝飾器處理規則。如果你見過 query 參數悄悄變成 NaN，或字串 'false' 變成 truthy，你已經碰到這兩種職責的邊界了。

巢狀物件要另外照顧。`@ValidateNested({ each: true })` 配合 `@Type(() => ChildDto)`，會告訴 class-transformer 在驗證前把陣列中每個元素都實例化成 ChildDto。忘了 `@Type`，驗證看到的就只是沒有任何中繼資料可檢查的純物件，子層的約束於是默默通過。這是最常見的「我的巢狀 DTO 沒被驗證」bug，而它純粹是轉換問題，不是驗證問題。

最後，記住管道是逐參數、也可以分層套用的。handler 上的 `@UsePipes`、作為全域 provider 的 `APP_PIPE`、或直接傳進 `@Body(new ValidationPipe(...))` 的管道都能運作，混用時行為會疊加。當兩個管道都做轉換，第二個收到的是實例，可能再轉換一次。如果不同路由的驗證結果看起來不一致，先檢查管道鏈上實際有哪些管道，再怪裝飾器。

## Key Takeaway

ValidationPipe is really two pipes in a trench coat — class-transformer builds the instance, class-validator checks it — and most validation bugs are transformation bugs in disguise.

## Related Concepts
- class-transformer and class-validator
- DTO design

## Diagram
```mermaid
flowchart TD
    A[Raw request body or query] --> B[ValidationPipe]
    B --> C{transform true}
    C --> E[plainToInstance class-transformer]
    E --> F[Validate DTO instance class-validator]
    C -->|transform false| G[Handler receives plain object]
    F -->|transform true| H[Handler receives DTO instance]
```
