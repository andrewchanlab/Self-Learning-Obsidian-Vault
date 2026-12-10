---
title: "2026-12-09 - NestJS - Learning Point 134"
tags:
  - learning
  - nestjs
created: 2026-12-09
---

# NestJS and the Two Kinds of Validation: Structural vs Semantic

## English

Most people think validation is one thing: 'is this input valid?' In practice there are two different jobs hiding under one word, and NestJS splits them cleanly. Structural validation asks whether the shape is right — is `email` a string, is `age` a number, is `items` an array of objects with a `sku` field? Semantic validation asks whether the values make sense in your domain — is this email already registered, is this age plausible for a customer, does this SKU exist in the warehouse? NestJS's `ValidationPipe` with `class-validator` is built for the first job. It runs before your handler is called, has no access to your database or services, and is designed to be fast and deterministic. That is a feature, not a limitation: it means structural validation can run on every request without touching I/O.

The second job — semantic validation — belongs inside your service layer, where you have a repository, a config service, or an external API to consult. If you try to smuggle semantic rules into a DTO (say, a custom `@IsUnique()` decorator that hits the database), you break the container's assumptions: the DTO becomes stateful, hard to test, and coupled to infrastructure. Worse, you have now made validation depend on I/O, which means your validation step can fail for reasons unrelated to the input, and every unit test of the DTO needs a mocked database. NestJS's docs hint at this by showing DTOs as plain classes with declarative decorators — no injected services.

A useful rule of thumb: if the rule can be checked by looking at the request body alone, it belongs in the DTO. If it needs to look anywhere else — the database, another service, the current user, the clock — it belongs in the service. This is why `@IsEmail()` is a DTO concern (syntax) but 'this email must not already exist' is a service concern (uniqueness). Both are validations; they just live at different layers with different costs and different failure modes.

The practical payoff is a clean error contract. Structural failures come back as a 400 with a field-by-field error map from `ValidationPipe`. Semantic failures come back as a 409 Conflict or a 422 Unprocessable Entity thrown explicitly by the service, with a message you control. Clients can tell the difference: 'you sent garbage' vs 'your request was well-formed but the world says no.' Mixing them collapses this distinction and makes retries and user-facing error messages much harder to design.

Finally, this split has a testing consequence. DTOs with only structural rules are pure and trivially unit-testable — construct the object, call `validate()`, assert the errors. Services with semantic rules need their dependencies mocked, but you are testing real business logic rather than re-testing `class-validator`. Keep the two layers honest and both become easy to test; blur them and every test becomes an integration test in disguise.

## 中文

大部分人以為驗證只有一件事：「這個輸入是否有效？」但實際上，一個詞底下藏著兩份不同的工作，而 NestJS 把兩者分得很清楚。結構驗證（structural validation）問的是形狀對不對 — `email` 是否字串、`age` 是否數字、`items` 是否一組帶有 `sku` 欄位的物件？語意驗證（semantic validation）問的是值在領域裡是否說得通 — 這個 email 是否已註冊、這個年齡對客戶是否合理、這個 SKU 在倉庫是否存在？NestJS 的 `ValidationPipe` 配 `class-validator` 是為第一份工作而設：它在你的處理器被呼叫之前執行，無法接觸資料庫或服務，設計上講求快速與確定性。這是特性而非限制：它代表結構驗證可以在每個請求上執行而不必觸及 I/O。

第二份工作 — 語意驗證 — 屬於服務層，在那裡你有 repository、config service 或外部 API 可查。若你硬把語意規則塞進 DTO（例如寫一個會打資料庫的自訂 `@IsUnique()` 裝飾器），就會破壞容器的假設：DTO 變成有狀態、難以測試、且與基礎設施耦合。更糟的是，驗證從此依賴 I/O，意味著驗證步驟可能因為與輸入無關的原因而失敗，而每個 DTO 單元測試都要 mock 資料庫。NestJS 文件其實已暗示這一點：DTO 被展示為帶宣告式裝飾器的普通類別 — 沒有注入任何服務。

一個實用的判斷準則：如果規則只看請求主體就能檢查，就屬於 DTO。如果需要看別的地方 — 資料庫、其他服務、當前使用者、時鐘 — 就屬於服務。這就是為何 `@IsEmail()` 是 DTO 的事（語法），而「這個 email 不得已存在」是服務的事（唯一性）。兩者都是驗證，只是位於不同層、有不同成本、不同失敗模式。

實際的好處是乾淨的錯誤契約。結構失敗會以 400 及 `ValidationPipe` 提供的逐欄錯誤對照表回傳。語意失敗則由服務明確拋出 409 Conflict 或 422 Unprocessable Entity，訊息由你控制。客戶端能分辨兩者：「你送來垃圾」對比「你的請求格式正確，但現實說不行」。把兩者混在一起會令這個區分出不來，也令重試與面向使用者的錯誤訊息設計變得難得多。

最後，這個分界對測試有直接影響。只含結構規則的 DTO 是純粹的，單元測試輕而易舉 — 建構物件、呼叫 `validate()`、斷言錯誤。含語意規則的服務需要 mock 依賴，但你測的是真正的業務邏輯，而不是重複測試 `class-validator`。兩層各自誠實，兩者都容易測；一旦模糊，每個測試都變成偽裝的整合測試。

## Key Takeaway

Split validation into a structural layer in DTOs (no I/O, runs in the pipe) and a semantic layer in services (can consult the world, throws explicit errors) so each stays testable and the error contract stays clear.

## Related Concepts
- class-validator and ValidationPipe
- Service layer business rules

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[ValidationPipe]
    B --> C[Structural Validation DTO]
    C -->|fails| D[Reject 400]
    C -->|passes| E[Controller]
    E --> F[Service Layer]
    F --> G[Semantic Validation]
    G -->|fails| D
    G -->|passes| H[Business Logic]
```
