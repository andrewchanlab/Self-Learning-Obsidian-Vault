---
title: "2026-12-08 - NestJS - Learning Point 131"
tags:
  - learning
  - nestjs
created: 2026-12-08
---

# DTOs as the Shared Contract Between Layers

## English

A DTO (Data Transfer Object) in NestJS is more than a validation target. It is the shape of a promise between your HTTP boundary and the rest of your code. When you declare `CreateUserDto` with `@IsEmail()` on `email` and `@MinLength(12)` on `password`, you are not just telling `class-validator` what to reject — you are declaring what the rest of the application may assume. Every service that accepts a `CreateUserDto` can treat `email` as a syntactically valid address without re-checking, because the pipe at the edge already enforced it. The DTO becomes a typed firewall: outside the wall, anything goes; inside, invariants hold.

The subtle trap is that DTOs are often reused across contexts where the invariants no longer match. The same `UserDto` returned from `GET /users/:id` may carry a `passwordHash` field that the create DTO never had. If you share one class for input and output, `class-transformer`'s `@Exclude()` on the hash field becomes load-bearing — forget it once and you leak secrets. The disciplined pattern is to keep input DTOs and output DTOs distinct even when they look similar. Input DTOs describe what a client may send; output DTOs describe what a client may see. They evolve for different reasons: adding a field to input is a compatibility question, adding it to output is a disclosure question.

A second subtlety is that DTOs are plain classes, not interfaces. Interfaces vanish at compile time; classes survive as runtime metadata that `class-transformer` can instantiate and `class-validator` can decorate. This is why NestJS docs insist on classes for DTOs: the framework needs a constructor to build an instance, and decorators need a target to attach to. If you define `type CreateUser = { email: string }`, `ValidationPipe` has nothing to work with — it sees only `Object`, and validation is silently skipped. The class/interface distinction is not stylistic; it is the whole mechanism.

Finally, DTOs are where you should decide the boundary between 'shape' and 'meaning'. A DTO can enforce that `age` is a positive integer, but it cannot enforce that the user is old enough to register — that depends on jurisdiction, product rules, and possibly a database lookup. Keep DTOs syntactic and push semantic rules into the service. When a rule needs data the DTO does not carry, it does not belong in the DTO. When it needs only the fields on the DTO, it is a good candidate for a custom validator — a small class implementing `ValidatorConstraintInterface` that can express rules like 'startDate must be before endDate' without leaking into the service layer.

## 中文

在 NestJS 裡，DTO（Data Transfer Object，資料傳輸物件）不只是一個驗證目標，它更是 HTTP 邊界與程式其餘部分之間的一紙承諾。當你宣告 `CreateUserDto`，在 `email` 上掛 `@IsEmail()`、在 `password` 上掛 `@MinLength(12)`，你不只是在告訴 `class-validator` 要拒絕什麼——你是在宣告整個應用可以假設什麼。任何接收 `CreateUserDto` 的 service 都可以把 `email` 當成語法上合法的位址，不必再檢查一次，因為邊緣的 pipe 已經強制執行過了。DTO 就是一道有型別的防火牆：牆外什麼都有可能，牆內不變量成立。

微妙的陷阱在於，DTO 常常被重用到不變量已不再吻合的情境。從 `GET /users/:id` 回傳的同一個 `UserDto`，可能帶著 `passwordHash` 欄位，而建立用的 DTO 從來沒有這個欄位。如果你讓輸入與輸出共用同一個 class，那麼 `class-transformer` 在 hash 欄位上的 `@Exclude()` 就變成關鍵承重牆——忘了一次就會洩漏機密。有紀律的做法是：即使看起來很像，輸入 DTO 與輸出 DTO 也要分開。輸入 DTO 描述客戶端可以送什麼，輸出 DTO 描述客戶端可以看到什麼。兩者演進的理由不同：對輸入加欄位是相容性問題，對輸出加欄位是揭露問題。

第二個微妙之處是：DTO 是普通的 class，不是 interface。interface 在編譯期就消失；class 則以執行期 metadata 的形式存活下來，讓 `class-transformer` 能實例化、讓 `class-validator` 能掛裝飾器。這就是為什麼 NestJS 文件堅持 DTO 要用 class：框架需要建構子來建立實例，裝飾器也需要一個目標來附著。如果你寫 `type CreateUser = { email: string }`，`ValidationPipe` 就無從下手——它只看到 `Object`，驗證會被默默跳過。class 與 interface 之差不是風格問題，而是整個機制本身。

最後，DTO 是你決定「形狀」與「意義」分界線的地方。DTO 可以強制 `age` 是正整數，卻無法強制使用者已達註冊年齡——那取決於司法管轄區、產品規則，甚至可能需要查資料庫。讓 DTO 保持語法層次，把語意規則推進 service。當一條規則需要 DTO 沒帶的資料時，它就不屬於 DTO；當它只需要 DTO 上的欄位時，它就是自訂 validator 的好候選——一個實作 `ValidatorConstraintInterface` 的小 class，可以表達「startDate 必須早於 endDate」這類規則，而不會滲進 service 層。

## Key Takeaway

Treat DTOs as the typed contract at your boundary: keep input and output shapes separate, use classes (not interfaces) so metadata survives, and let syntactic rules live in DTOs while semantic rules live in services.

## Related Concepts
- class-validator and class-transformer
- ValidationPipe internals

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[CreateUserDto]
    B --> C[ValidationPipe]
    C --> D[Controller]
    D --> E[Service]
    E --> F[UserDto Output]
    F --> G[Response]
    B --> H[Shared Contract]
    H --> E
```
