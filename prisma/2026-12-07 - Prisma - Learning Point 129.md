---
title: "2026-12-07 - Prisma - Learning Point 129"
tags:
  - learning
  - prisma
created: 2026-12-07
---

# Preview Features: Opting Into the Future of Prisma, Carefully

## English

Prisma ships features behind a `previewFeatures` list in the `generator` block. The syntax looks innocuous — `previewFeatures = ["someFeature"]` — but it is a contract: you are telling Prisma "I accept that this behaviour may change, break, or be removed between minor versions." Understanding what that contract means in practice is the difference between a smooth upgrade path and a Friday-afternoon incident.

Why does Prisma gate features this way? Because the client's public API is enormous and changing it is expensive. A preview flag lets the team ship a new capability — a new relation loading strategy, a new driver adapter, a new transaction mode — to real users, gather feedback, and iterate on the shape before committing to it forever. From your side, the flag is a way to access capability you need today without waiting for a stable release. The trade-off is that the flag is the price of admission: while a feature is in preview, its exact behaviour, its option names, and even whether it exists at all can change in a patch or minor release, and the changelog will tell you but your tests might not.

The practical discipline is to treat every preview feature as a tracked dependency. Note in your project's documentation which flags you have enabled and why. When you upgrade Prisma, read the release notes specifically for changes to those features — a renamed option or a changed default will usually surface as a TypeScript error (good) or as a silent behavioural shift (bad). If a feature graduates to stable, remove the flag from `previewFeatures` and let the default behaviour take over; leaving a graduated flag in place is usually harmless but sometimes produces a deprecation warning, and it obscures the fact that you no longer need to opt in.

Preview features also interact with version pinning. If you use a preview flag in production, pinning Prisma to an exact version in `package.json` (rather than a caret range) is the prudent choice, because a minor bump that changes the preview feature's semantics is exactly the kind of change semver permits for unstable APIs. In CI, a lockfile plus a pinned version plus a test that exercises the preview feature is the minimum viable safety net. If your test suite does not touch the feature, you have opted into instability without any detection mechanism.

One more angle: preview features are not just about new syntax. Some of them change *runtime* behaviour in ways that affect performance and correctness — relation loading strategies being the canonical example. Enabling such a flag can change the number and shape of SQL queries your application issues, which means your query logs, your connection pool sizing, and your N+1 assumptions all need re-checking. The right mental model is not "I turned on a flag" but "I changed how the ORM executes queries, and I should verify the consequences." Treat the flag as a hypothesis to be tested, not a switch to be flipped.

## 中文

Prisma 將功能放在 `generator` 區塊的 `previewFeatures` 清單後面。語法看似無害——`previewFeatures = ["someFeature"]`——但它是一份契約：你在告訴 Prisma「我接受這個行為可能在次版本之間改變、損壞或被移除」。理解這份契約在實務上的意義，就是順利升級與週五下午事故之間的分別。

為何 Prisma 要用這種方式把功能鎖起來？因為 client 的公開 API 非常龐大，改動它代價高昂。preview 旗標讓團隊可以將新能力——新的關聯載入策略、新的 driver adapter、新的事務模式——交給真實使用者，收集意見，並在承諾永遠支援之前調整它的形狀。從你的角度，旗標是取得你今日所需能力、而不必等穩定版的方法。代價是旗標就是入場費：功能在 preview 期間，它的確切行為、選項名稱、甚至是否存在，都可以在修補或次版本中改變，變更日誌會告訴你，但你的測試未必會。

實務紀律是將每個 preview 功能當作受追蹤的依賴。在專案文件中記錄你啟用了哪些旗標、為何啟用。升級 Prisma 時，特別閱讀那些功能的發行說明——選項改名或預設值改變，通常會以 TypeScript 錯誤浮現（好事），或是以靜默的行為轉變浮現（壞事）。如果功能畢業成為穩定版，就從 `previewFeatures` 移除旗標，讓預設行為接手；把已畢業的旗標留在原處通常無害，但有時會產生棄用警告，而且會掩蓋你已不再需要選擇加入這件事。

Preview 功能亦與版本釘選互動。如果你在生產環境使用 preview 旗標，將 Prisma 在 `package.json` 中釘選到確切版本（而非 caret 範圍）是審慎之舉，因為改變 preview 功能語意的次版本升級，正是 semver 允許不穩定 API 發生的那種變更。在 CI 中，lockfile 加上釘選版本，再加上一個實際演練該 preview 功能的測試，是最低限度的安全網。如果你的測試套件沒有觸及該功能，你就是選擇了不穩定，卻沒有任何偵測機制。

還有一個角度：preview 功能不只是新語法。有些會改變*執行期*行為，影響效能與正確性——關聯載入策略就是典型例子。啟用這類旗標可以改變你的應用程式發出的 SQL 查詢數目和形狀，這意味著你的查詢日誌、連線池大小、N+1 假設全部需要重新檢查。正確的心智模型不是「我打開了一個旗標」，而是「我改變了 ORM 執行查詢的方式，我應該驗證後果」。請將旗標視為待驗證的假設，而不是隨手撥動的開關。

## Key Takeaway

Preview features are an explicit trade of stability for capability — track them as dependencies, pin versions, test the behaviour they change, and remove the flag when the feature graduates.

## Related Concepts
- Generator Block
- Semantic Versioning

## Diagram
```mermaid
flowchart TD
    A[Enable previewFeatures flag] --> B[Accept unstable contract]
    B --> C[Use new capability today]
    B --> D[Track as dependency]
    D --> E[Upgrade Prisma]
    E --> F[Read release notes]
    F --> G[Fix TypeScript errors]
    F --> H[Detect silent shifts]
    C --> I[Feature graduates]
    I --> J[Remove flag]
    E --> I
```
