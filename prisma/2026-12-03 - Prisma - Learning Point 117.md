---
title: "2026-12-03 - Prisma - Learning Point 117"
tags:
  - learning
  - prisma
created: 2026-12-03
---

# Comments, Formatting and the `prisma format` Habit: Reading a Schema as Prose

## English

The Prisma Schema Language supports two kinds of comments: `//` for a single line and `///` for a documentation comment. The difference is not cosmetic. A `///` comment attached to a model or field is preserved by the generator and surfaces as a docstring in your editor when you hover over the field on the generated client. That means a well-placed `///` — say, `/// Stored in UTC; render in the user's timezone` above a `createdAt` field — travels from the schema into the developer experience of everyone who queries that field. A plain `//` stays in the schema file and nowhere else.

This turns the schema into a lightweight documentation artefact. Because the schema is the one file every developer on the team reads, comments there have unusually high leverage. Explaining why a field exists, what an enum value means in business terms, or why a column is nullable is far more useful in the schema than in a wiki that drifts. The one discipline worth keeping: comments should record intent and constraints the type system cannot express, not restate the obvious. `/// The user's email` above `email String` adds nothing; `/// Lowercased before storage; uniqueness enforced by the DB` adds a great deal.

Alongside comments, `prisma format` is the unsung command. It normalises alignment of field types and attributes, sorts nothing aggressively but tidies whitespace, and makes diffs readable. Running it before committing is the schema equivalent of running a code formatter: it prevents noisy whitespace-only diffs that obscure the one line that actually changed. Many teams wire it into a pre-commit hook or a CI check so the schema stays consistently formatted regardless of who edited it.

The schema language is also whitespace-tolerant in ways that reward consistency. Attributes like `@id`, `@default` and `@relation` can appear in any order on a field, and the generator does not care, but humans do. Adopting a house style — ids first, then defaults, then relations, then indexes — makes a large schema skimmable. On a model with thirty fields, consistent ordering is the difference between a five-second scan and a five-minute hunt.

Finally, block-level attributes like `@@index` and `@@map` sit at the bottom of a model by convention, and grouping them there makes it obvious at a glance which models carry extra indexes or legacy table names. None of this is enforced by Prisma, which is precisely why it is a team decision worth writing down. A schema read as prose — commented, formatted, consistently ordered — is one of the cheapest forms of documentation a backend team can maintain.

## 中文

Prisma Schema Language 支援兩種註解：`//` 是單行註解，`///` 是文件註解。這個分別並非裝飾。附在 model 或欄位上的 `///` 註解會被產生器保留，並在你於已產生的客戶端上懸停該欄位時，以 docstring 形式出現在編輯器中。這意味著一個放得好的 `///`——例如在 `createdAt` 欄位上方寫 `/// 以 UTC 儲存；顯示時轉為使用者時區`——會由 schema 走進每位查詢該欄位的開發者的體驗之中。普通的 `//` 只留在 schema 檔案裡，別處沒有。

這令 schema 成為一件輕量的文件成品。因為 schema 是團隊每位開發者都會讀的唯一檔案，那裡的註解有異常高的槓桿作用。解釋某個欄位為何存在、某個 enum 值在業務上代表什麼，或某欄為何可為空，寫在 schema 裡遠比寫在會漂移的 wiki 裡有用。值得保持的一項紀律：註解應該記錄型別系統無法表達的意圖與限制，而不是重述顯而易見的事。在 `email String` 上方寫 `/// 使用者的電郵` 毫無增益；寫 `/// 儲存前轉為小寫；唯一性由數據庫強制` 則增益良多。

除了註解，`prisma format` 是默默無聞卻重要的指令。它會統一欄位型別與屬性的對齊、不會激進地排序但會整理空白，令 diff 更易讀。提交前執行它，就等於為 schema 執行代碼格式化工具：它防止只有空白的雜訊 diff 掩蓋真正改動的那一行。許多團隊把它接入 pre-commit hook 或 CI 檢查，令 schema 無論由誰編輯都保持一致格式。

schema 語言在空白方面也頗為寬容，而一致性會帶來回報。像 `@id`、`@default` 和 `@relation` 這類屬性可以以任何次序出現在欄位上，產生器不在乎，但人卻在乎。採用一套內部風格——先 id，再 default，再 relation，再 index——會令大型 schema 一目了然。在一個有三十個欄位的 model 上，一致的排序就是五秒掃描與五分鐘尋覓之間的分別。

最後，像 `@@index` 和 `@@map` 這類區塊層級屬性，慣例上放在 model 的底部，把它們集中在那裡，一眼就能看出哪些 model 帶有額外索引或舊資料表名稱。這些都不是 Prisma 強制的，正因如此，它是值得寫下來的團隊決定。把 schema 當散文來讀——有註解、有格式、排序一致——是後端團隊能維持的最便宜文件形式之一。

## Key Takeaway

`///` doc comments travel from the schema into editor tooltips, and `prisma format` plus a house style turn the schema into readable, reviewable documentation.

## Related Concepts
- The schema as documentation
- Reading a Prisma schema as a review document

## Diagram
```mermaid
flowchart TD
    A[Write Prisma schema] --> B[Add comments]
    B --> C[Single line comment]
    B --> D[Doc comment]
    D --> E[Generator preserves docstring]
    E --> F[Editor hover shows docstring]
    A --> G[Run prisma format]
    G --> H[Clean readable diffs]
```
