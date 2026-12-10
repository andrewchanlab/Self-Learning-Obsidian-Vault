---
title: "2026-12-08 - NestJS - Learning Point 132"
tags:
  - learning
  - nestjs
created: 2026-12-08
---

# Mapped Types: Deriving DTOs Instead of Repeating Them

## English

Once you have a base DTO like `CreateUserDto` with ten fields, the temptation is to hand-write `UpdateUserDto` with the same ten fields, all optional. That duplication rots: add a field to create, forget to add it to update, and now clients can create users with a `nickname` but never change it. NestJS ships `@nestjs/mapped-types` precisely to stop this. `PartialType(CreateUserDto)` returns a new class where every property is optional and every validator decorator is preserved. `PickType(CreateUserDto, ['email', 'password'] as const)` returns a class with only those two fields. `OmitType`, `IntersectionType`, and `PartialType` compose: you can build `UpdateUserDto = PartialType(OmitType(CreateUserDto, ['email'] as const))` to say 'everything updatable except the email'. The result is a real class with real metadata, so `ValidationPipe` treats it exactly as it treats a hand-written DTO.

The mechanism is worth understanding because it explains the limits. `@nestjs/mapped-types` uses TypeScript's `class-transformer`-adjacent machinery to copy metadata from the source class to the derived one. It reads the `design:type` and validator metadata that decorators attached to the original, then rewrites them on the new class. That means it works with `class-validator` decorators, but it does not know about arbitrary custom metadata you have invented unless you teach it. It also does not carry over anything that depends on the property being present — `@IsNotEmpty()` on an optional field becomes a contradiction, so you should not blindly `PartialType` a DTO whose validators assume presence.

The bigger lesson is architectural. Mapped types let you express a family of DTOs as one source of truth plus a transformation. That is exactly the discipline you want at a boundary: one canonical description of 'what a user looks like', and derived views for create, update, patch, and response. When a new field arrives, you add it once and every derived DTO inherits it — or explicitly excludes it. The composition is also self-documenting: reading `UpdateUserDto = PartialType(OmitType(CreateUserDto, ['email'] as const))` tells a reviewer in one line that email is immutable after creation. That is a design decision encoded in code rather than a comment.

There is one honest caveat: mapped types can hide complexity. If your `CreateUserDto` has fifteen fields and five conditional validators, the derived `UpdateUserDto` inherits all of that, and the diff between 'what create allows' and 'what update allows' becomes invisible unless you read carefully. When the two diverge meaningfully — different required fields, different validation rules, different semantics — write them out by hand. Mapped types are for cases where the shapes are genuinely the same modulo optionality or field selection. When they are not, the derivation lies about the relationship.

## 中文

當你有一個含十個欄位的基底 DTO `CreateUserDto`，誘惑就是把 `UpdateUserDto` 手寫一遍，同樣十個欄位、全部設為選填。這種重複會腐爛：在 create 加了欄位卻忘了加到 update，於是客戶端可以建立帶 `nickname` 的使用者，卻永遠無法更改它。NestJS 推出 `@nestjs/mapped-types` 正是為了阻止這件事。`PartialType(CreateUserDto)` 回傳一個新 class，每個屬性都變成選填，每個驗證裝飾器都保留。`PickType(CreateUserDto, ['email', 'password'] as const)` 回傳只含這兩個欄位的 class。`OmitType`、`IntersectionType`、`PartialType` 可以組合：你可以寫 `UpdateUserDto = PartialType(OmitType(CreateUserDto, ['email'] as const))`，意思是「除了 email 以外的一切都可更新」。結果是一個真正的 class，帶著真正的 metadata，`ValidationPipe` 對待它就跟對待手寫 DTO 一模一樣。

機制本身值得理解，因為它解釋了限制所在。`@nestjs/mapped-types` 利用與 `class-transformer` 相鄰的機制，把來源 class 的 metadata 複製到衍生 class。它讀取裝飾器原本掛上的 `design:type` 與驗證 metadata，然後在新 class 上重寫。這表示它能處理 `class-validator` 的裝飾器，但對你自己發明的任意自訂 metadata 一無所知，除非你教它。它也無法搬移那些依賴「屬性必須存在」的規則——在選填欄位上掛 `@IsNotEmpty()` 會變成矛盾，所以不該盲目地對一個假設欄位必填的 DTO 套 `PartialType`。

更大的啟示是架構層面的。Mapped types 讓你用「一份真相來源加一個轉換」來表達一整個 DTO 家族。這正是你在邊界上想要的紀律：一份「使用者長什麼樣子」的標準描述，再為 create、update、patch、response 衍生出不同視角。新欄位到來時，你只加一次，每個衍生 DTO 自動繼承——或明確排除。這種組合也自我說明：讀到 `UpdateUserDto = PartialType(OmitType(CreateUserDto, ['email'] as const))`，審查者一眼就知道 email 在建立後不可變。那是寫進程式碼裡、而非寫在註解裡的設計決策。

有一個誠實的警告：mapped types 可能隱藏複雜度。如果你的 `CreateUserDto` 有十五個欄位、五個條件式驗證器，衍生的 `UpdateUserDto` 會全盤繼承，而「create 允許什麼」與「update 允許什麼」之間的差異，除非細讀否則看不見。當兩者有意義地分歧——不同的必填欄位、不同的驗證規則、不同的語意——就手寫出來。Mapped types 適用於形狀在選填性或欄位選取之外真正相同的情況；當它們不同時，衍生就會對這層關係撒謊。

## Key Takeaway

Use @nestjs/mapped-types (PartialType, PickType, OmitType, IntersectionType) to derive DTO variants from one source of truth, but write them by hand when the shapes genuinely diverge.

## Related Concepts
- @nestjs/mapped-types
- DTO composition and inheritance

## Diagram
```mermaid
flowchart TD
    A[CreateUserDto source class] --> B[Read design type metadata]
    A --> C[Read validator metadata]
    B --> D[Copy metadata to derived class]
    C --> D
    D --> E[PartialType makes all optional]
    D --> F[PickType keeps chosen fields]
    D --> G[OmitType removes chosen fields]
    E --> H[UpdateUserDto real class]
    F --> H
    G --> H
```
