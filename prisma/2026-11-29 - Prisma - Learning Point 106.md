---
title: "2026-11-29 - Prisma - Learning Point 106"
tags:
  - learning
  - prisma
created: 2026-11-29
---

# The Prisma Schema as a Single Source of Truth: What It Drives and What Drifts

## English

A Prisma schema file looks like a description of your database, but it is really a description of a contract that several different tools read in different ways. Understanding what actually consumes the schema — and what silently ignores it — is the key to trusting it. The Prisma CLI reads it to generate migrations and to introspect an existing database. Prisma Client generation reads it to produce TypeScript types and the runtime query builder. Prisma Studio reads it to render its browser UI. Each consumer interprets the same file, but each one cares about different parts. For example, a `@default(now())` attribute matters to migrations (it becomes a column default) and to Client (it tells the type system the field can be omitted on create), but a `///` doc comment only surfaces in editor tooltips and Studio labels.

The most important mental model is that the schema is a *description of intent*, not a *description of reality*. Your database can drift from the schema in ways the schema cannot express. A PostgreSQL `CHECK` constraint, a partial index, a trigger, a generated column, a custom enum type with a specific ordering — none of these have first-class representations in Prisma's schema language. If you add them by hand with raw SQL in a migration, Prisma Migrate will happily keep them, but the schema file will not mention them. The next developer who reads the schema will not know they exist.

A practical discipline follows from this: treat the schema as the part of the database you can see, and treat everything else as the part you must document elsewhere. Many teams keep a `README` next to the schema folder listing every database feature that lives outside Prisma's reach. Others use the schema's comment syntax (`///` for documentation, `//` for plain comments) to annotate fields that have hidden behaviour. Neither approach is enforced by the tool, which is exactly why it matters — the tool will not remind you, so the team has to.

There is also a subtle asymmetry in how the schema is read during `prisma migrate dev` versus `prisma db pull`. When migrating, Prisma treats the schema as authoritative and computes a diff against the shadow database. When introspecting, Prisma treats the database as authoritative and rewrites the schema to match, dropping comments and any attributes it does not understand. Running `db pull` against a schema you have hand-edited is therefore destructive — it is not a merge, it is a replacement. Knowing which direction the truth flows in each command prevents a whole class of accidents.

Finally, remember that the schema is a text file in version control, which means it participates in code review, `git blame`, and merge conflicts just like any other source file. A one-line change to a field type can mean a table rewrite; a renamed relation can cascade into dozens of generated types. Reading a schema diff is a skill distinct from reading a schema, and it is worth practising deliberately.

## 中文

一份 Prisma schema 檔案看起來像是在描述你的資料庫，但它實際上描述的是一份契約，而這份契約會被好幾個不同的工具以不同方式解讀。理解究竟有哪些東西會讀取 schema、又有哪些東西會默默忽略它，是信任它的關鍵。Prisma CLI 讀它來產生遷移，也用來 introspect 既有的資料庫。Prisma Client 的產生流程讀它來生成 TypeScript 型別和執行期的查詢建構器。Prisma Studio 讀它來繪製瀏覽介面。每個消費者都解讀同一份檔案，但各自在意不同的部分。例如 `@default(now())` 這個屬性對遷移有意義（它會變成欄位的預設值），對 Client 也有意義（它告訴型別系統這個欄位在 create 時可以省略），但 `///` 文件註解只會出現在編輯器的 tooltip 和 Studio 的標籤裡。

最重要的心智模型是：schema 描述的是「意圖」，而不是「現實」。你的資料庫可以用 schema 無法表達的方式偏離 schema。PostgreSQL 的 `CHECK` 約束、部分索引（partial index）、觸發器、生成欄位（generated column）、帶有特定排序的自訂 enum 型別——這些在 Prisma 的 schema 語言裡都沒有第一級的表示法。如果你在遷移裡用原生 SQL 手動加上它們，Prisma Migrate 會欣然保留，但 schema 檔案不會提到它們。下一個讀 schema 的開發者不會知道它們存在。

由此可以推出一套實務紀律：把 schema 當成「你看得到的資料庫那一部分」，把其他一切當成「你必須在別處記錄下來的部分」。很多團隊會在 schema 資料夾旁放一份 `README`，列出所有 Prisma 觸及不到的資料庫功能。也有人用 schema 的註解語法（`///` 是文件註解，`//` 是普通註解）去標註那些有隱藏行為的欄位。兩種做法都不是工具強制的，而這正是重點——工具不會提醒你，所以只能靠團隊自己記得。

還有一個微妙的非對稱：`prisma migrate dev` 和 `prisma db pull` 讀 schema 的方向是相反的。遷移時，Prisma 把 schema 當成權威，對 shadow database 計算差異。Introspect 時，Prisma 把資料庫當成權威，改寫 schema 去迎合它，過程中會丟掉註解和任何它不認得的屬性。因此對一份你手動編輯過的 schema 執行 `db pull` 是具有破壞性的——它不是合併，而是取代。搞清楚每個指令裡「真相」往哪個方向流，可以避免一整類的意外。

最後，請記得 schema 是版本控制裡的一個文字檔，所以它跟其他原始碼檔案一樣，會參與 code review、`git blame` 和合併衝突。改一個欄位型別的一行程式碼，可能代表一次整表重寫；重新命名一個關聯，可能連鎖影響數十個生成的型別。讀 schema 的 diff 是一項獨立於「讀 schema」的技能，值得刻意練習。

## Key Takeaway

The Prisma schema is a contract read by several tools, but it is not a complete description of your database — treat what it cannot express as documentation you owe your team.

## Related Concepts
- Prisma Schema Language
- Schema Drift

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema File] --> B[Prisma CLI]
    A --> C[Prisma Client Generation]
    A --> D[Prisma Studio]
    B --> E[Migrations and Introspection]
    C --> F[TypeScript Types and Query Builder]
    D --> G[Browser UI]
    E --> H[Database Drift and Hidden Features]
```
