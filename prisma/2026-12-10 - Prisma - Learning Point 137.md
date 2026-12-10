---
title: "2026-12-10 - Prisma - Learning Point 137"
tags:
  - learning
  - prisma
created: 2026-12-10
---

# When Prisma Refuses: Reading Validation Errors as a Map of Your Schema

## English

Prisma performs a layer of validation before any SQL leaves your process. This is client-side validation, and it is worth understanding what it checks and what it does not. It checks the shape of your arguments against the generated types: wrong field name, wrong type, missing required field, malformed `where` operator. These produce `PrismaClientValidationError` — they are thrown before the database is contacted, and they are always programming errors, never data errors. If you see one in production, your build or your types are wrong somewhere.

Distinct from that is `PrismaClientKnownRequestError`, which comes from the database and carries a code such as `P2002` (unique constraint violation), `P2025` (record not found for `update` or `delete`), or `P2003` (foreign key constraint failed). These are runtime conditions: another request beat you to the unique email, or the row you tried to update was deleted. They are expected in a correct system and should be handled, not logged as bugs. The prefix `P` distinguishes known database errors; `PrismaClientUnknownRequestError` and `PrismaClientInitializationError` cover the rest.

The gap worth internalising is what Prisma does not validate. It does not enforce string length unless your schema declares it. It does not check that a string matches an email pattern — that is your job with Zod or similar. It does not enforce numeric ranges, check constraints, or business rules like "end date must be after start date". The database may enforce some of these (via `CHECK` constraints), and Prisma will faithfully pass through the resulting error, but the schema file alone will not tell you.

This creates a useful discipline: treat validation errors as diagnostics. A `P2002` tells you a unique constraint exists and was violated — go read the schema. A `P2025` tells you the row was gone — ask why your flow assumed it was there. A `PrismaClientValidationError` tells you the types disagree with reality — check that the client was regenerated after the last schema change. Each error class points at a different layer of your stack.

A practical habit: catch errors at the boundary of your data layer, translate known codes into domain errors (`EmailAlreadyTaken`, `OrderNotFound`), and let unknown errors bubble up. This keeps your application code free of Prisma-specific knowledge while preserving the diagnostic value of the codes when something genuinely unexpected happens.

## 中文

Prisma 會在任何 SQL 離開你的進程之前，先做一層驗證。這是客戶端驗證，值得理解它檢查什麼、不檢查什麼。它對照生成的型別檢查你參數的形狀：欄位名錯誤、型別錯誤、缺少必填欄位、`where` 運算子格式錯誤。這些會產生 `PrismaClientValidationError`——在接觸資料庫之前就拋出，而且它們永遠是程式設計錯誤，不是資料錯誤。如果你在生產環境看到它，代表你的建置或型別在某處出了問題。

與之不同的是 `PrismaClientKnownRequestError`，它來自資料庫，並帶有一個代碼，例如 `P2002`（違反唯一約束）、`P2025`（`update` 或 `delete` 找不到記錄）、或 `P2003`（外鍵約束失敗）。這些是執行期狀況：另一個請求搶先用了同一個電郵，或你嘗試更新的那一列已被刪除。在一個正確的系統裡它們是可預期的，應該被處理，而不是當成 bug 記錄。前綴 `P` 用來區分已知的資料庫錯誤；`PrismaClientUnknownRequestError` 和 `PrismaClientInitializationError` 則涵蓋其餘情況。

值得內化的落差，是 Prisma 不驗證什麼。除非你的 schema 有宣告，它不強制字串長度。它不檢查字串是否符合電郵格式——那是你用 Zod 或類似工具的工作。它不強制數值範圍、check 約束，或像「結束日期必須晚於開始日期」這種業務規則。資料庫可能透過 `CHECK` 約束強制其中一些，Prisma 會忠實地把產生的錯誤傳遞出來，但單看 schema 檔案不會告訴你。

這造就了一個有用的紀律：把驗證錯誤當成診斷。一個 `P2002` 告訴你存在某個唯一約束且被違反了——去讀 schema。一個 `P2025` 告訴你那一列已不存在——問問為什麼你的流程假設它還在。一個 `PrismaClientValidationError` 告訴你型別與現實不符——檢查上次 schema 變更後客戶端有沒有重新生成。每個錯誤類別都指向你技術堆疊中的不同層。

一個實用習慣：在資料層的邊界捕捉錯誤，把已知代碼翻譯成領域錯誤（`EmailAlreadyTaken`、`OrderNotFound`），並讓未知錯誤向上冒泡。這讓你的應用程式碼不必認識 Prisma 的細節，同時在真正意外的事情發生時，保留代碼的診斷價值。

## Key Takeaway

Validation errors mean your code and types disagree; known request errors mean the database disagreed with your assumptions — treat them as two different signals.

## Related Concepts
- Error Codes
- Schema Validation

## Diagram
```mermaid
flowchart TD
    A[App calls Prisma] --> B[Client validation]
    B --> C[PrismaClientValidationError]
    B --> D[Query sent to DB]
    D --> E[Database constraint check]
    E --> F[PrismaClientKnownRequestError]
    E --> G[Data returned]
    F --> H[Handle as runtime condition]
    C --> I[Fix code or types]
```
