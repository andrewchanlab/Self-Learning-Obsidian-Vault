---
title: "2026-12-02 - Prisma - Learning Point 114"
tags:
  - learning
  - prisma
created: 2026-12-02
---

# The Schema as Documentation: What Your Data Model Tells New Teammates

## English

A Prisma schema is often the first file a new engineer opens. Before reading a single route handler, they can see every entity, every field, every relation, and every constraint in one place, written in a language that reads almost like prose. That makes the schema a documentation artefact in its own right — not a perfect one, but a surprisingly dense one. A well-maintained schema answers questions that comments and wikis routinely fail to: what is optional, what is unique, what cascades on delete, and what the intended shape of a record is.

Read a schema the way you would read an unfamiliar map. Start with the models and their relations: which entity is the centre of gravity, and which are satellites? A `User` with relations to everything is usually the identity root; a `LineItem` hanging off an `Order` tells you the domain is transactional. Then look at the field types and modifiers. A `String` marked `@unique` is an external identifier or a natural key; a `DateTime` with `@default(now())` is an audit timestamp; a nullable `deletedAt` hints at soft deletes. These are not just implementation details — they encode intent, and intent is the thing documentation is supposed to preserve.

Schemas also document what the team has chosen not to model. A missing relation is information. If `Comment` has a `postId` but no `Post` relation, either the relation is intentionally omitted for performance, or someone forgot it. If a table has no `createdAt`, that is a signal about how the data is written. Reading for absences is a skill, and it pays off in code review: a diff that adds a nullable field to a hot table is a design decision disguised as a one-line change.

The schema is not a substitute for prose, though. It cannot tell you why a decision was made, what business rule a constraint encodes, or which fields are deprecated but kept for compatibility. That is why the healthiest projects pair the schema with comments in the schema file itself — Prisma supports `///` doc comments that surface in the generated client's editor tooltips, so the explanation travels with the field. A three-line comment above a confusing enum is worth more than a page in a wiki nobody reads.

Finally, treat the schema as something that decays. Every migration is an edit to the documentation, and every edit is a chance to leave it clearer or muddier. A team that reviews schema changes as design changes — asking what a new field says about the domain, not just whether it compiles — ends up with a schema that new engineers can trust. That trust is the real payoff: the schema becomes the shared mental model, not a file that only the database admin understands.

## 中文

Prisma schema 往往是新工程師開啟的第一個檔案。在讀任何一支路由處理函式之前，他們就能在一個地方看到每個實體、每個欄位、每個關聯、每個約束，而且用的語言讀起來幾乎像散文。這讓 schema 本身成為一種檔案產物——不是完美的檔案，但密度出奇地高。維護良好的 schema 能回答註解與 wiki 經常答不出的問題：什麼是選填的、什麼是唯一的、刪除時什麼會串聯、以及一筆紀錄的預期形狀是什麼。

讀 schema 就像讀一張不熟悉的地圖。先看模型與它們的關聯：哪個實體是重心，哪些是衛星？一個與萬物都有關聯的 `User` 通常是身分根；掛在 `Order` 下的 `LineItem` 告訴你這個領域是交易性的。接著看欄位型別與修飾子。標了 `@unique` 的 `String` 是外部識別碼或自然鍵；帶 `@default(now())` 的 `DateTime` 是稽核時間戳；可為 null 的 `deletedAt` 暗示軟刪除。這些不只是實作細節——它們編碼了意圖，而意圖正是檔案應該儲存的東西。

schema 也記錄了團隊選擇不建模的東西。缺少的關聯也是資訊。如果 `Comment` 有 `postId` 卻沒有 `Post` 關聯，要不是為了效能刻意省略，就是有人忘了。如果某張表沒有 `createdAt`，那是關於資料如何被寫入的訊號。讀出「缺席」是一項技能，而且在程式碼審查中很划算：一個對熱表新增可為 null 欄位的 diff，是偽裝成一行改動的設計決策。

不過 schema 不能取代散文。它說不出某個決策為何做出、某個約束編碼了什麼業務規則、或哪些欄位已棄用卻為了相容而保留。這就是為什麼最健康的專案會把 schema 與 schema 檔內的註解配對——Prisma 支援 `///` 檔案註解，會出現在產生 client 的編輯器提示中，讓解釋跟著欄位走。在一個令人困惑的 enum 上方寫三行註解，勝過 wiki 裡一頁沒人讀的說明。

最後，把 schema 當成會腐壞的東西。每一次遷移都是對檔案的一次編輯，每次編輯都是把它變得更清楚或更混濁的機會。一個把 schema 變更當成設計變更來審查的團隊——問新欄位對領域說了什麼，而不只是問它能不能編譯——最後會得到一份新工程師可以信任的 schema。那份信任才是真正的回報：schema 成為共享的心智模型，而不是隻有資料庫管理員看得懂的檔案。

## Key Takeaway

A well-kept Prisma schema is the densest documentation your project has, and reviewing it as design rather than syntax is what keeps it trustworthy.

## Related Concepts
- The Schema as a Contract
- Reading a Prisma Schema as a Review Document

## Diagram
```mermaid
flowchart TD
    A[Open Prisma Schema] --> B[Read Models and Relations]
    B --> C[Find Centre of Gravity]
    C --> D[Identify Satellites]
    D --> E[Inspect Field Types and Modifiers]
    E --> F[Infer Intent]
    F --> G[Read for Absences]
    G --> H[Schema as Documentation]
```
