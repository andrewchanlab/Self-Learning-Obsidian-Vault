---
title: "2026-12-04 - Prisma - Learning Point 120"
tags:
  - learning
  - prisma
created: 2026-12-04
---

# Prisma's Client as a Build Artefact: What Regeneration Really Changes

## English

Prisma Client is not a library you import from npm in the usual sense. The `@prisma/client` package you install is largely a placeholder; the real client — the one with your models, your types, and your query methods — is generated into `node_modules/.prisma/client` (or a custom output path) by running `prisma generate`. This distinction matters more than it first appears, because it means your client is a build artefact tied to a specific schema, not a fixed dependency with a fixed API.

When you run `prisma generate`, Prisma reads your schema and emits JavaScript and TypeScript declaration files describing every model, every field, every relation, and every query method. The generated types are what make your editor autocomplete `prisma.user.findMany` and reject `prisma.user.findManyy`. They are also what make `select` and `include` produce precise return shapes. If you add a field to the schema but forget to regenerate, your editor will not know about it, and your code will either fail to compile or silently miss the new field. This is why `prisma generate` is usually wired into `postinstall` and into your build pipeline.

In a monorepo or CI environment, this has practical consequences. Two developers on different schema versions will have different generated clients even if their `package.json` lockfiles are identical, because the client is derived from the schema, not the lockfile. A CI job that installs dependencies but skips generation will fail at type-check time or, worse, at runtime. A Docker image built before a schema change will ship an outdated client. The generated client is a dependency in spirit, but it does not appear in `package-lock.json`, so it can drift silently unless you treat `prisma generate` as a mandatory build step.

There is also a subtler point about what regeneration does not change. It does not touch your database. It does not run migrations. It does not validate that your database matches your schema. Regeneration is purely a code-generation step from schema to TypeScript. If your schema says a field exists but your database does not have it, the generated client will happily compile and then fail at runtime with a database error. This is the gap between type safety and database reality that trips up newcomers.

A useful mental model: think of the schema as source code, the generated client as compiled output, and the database as the runtime environment. In a well-run project, all three stay in sync through a pipeline — schema change, migration, regeneration, then application code. When they drift, the symptoms are confusing: type errors that seem impossible, runtime errors that the types promised would not happen, or fields that appear in autocomplete but return `undefined`. Knowing that the client is generated, and knowing exactly when it regenerates, turns those mysteries into ordinary debugging.

## 中文

Prisma Client 並不是你平常從 npm 匯入的那種函式庫。你安裝的 `@prisma/client` 套件大致上是佔位符；真正的 client —— 帶著你的模型、型別與查詢方法的那個 —— 是由 `prisma generate` 產生到 `node_modules/.prisma/client`（或自訂輸出路徑）。這個區別比乍看之下重要，因為它意味著你的 client 是綁定特定 schema 的建置產物，而非固定 API 的固定依賴。

當你執行 `prisma generate`，Prisma 讀取你的 schema，產生描述每個模型、欄位、關聯與查詢方法的 JavaScript 與 TypeScript 宣告檔。正是這些生成的型別讓編輯器能自動補全 `prisma.user.findMany` 並拒絕 `prisma.user.findManyy`。它們也讓 `select` 與 `include` 產生精確的回傳形狀。若你在 schema 加了欄位卻忘了重新產生，編輯器不會知道，你的程式碼不是編譯失敗就是靜默漏掉新欄位。這就是為何 `prisma generate` 通常被接進 `postinstall` 與建置流程。

在 monorepo 或 CI 環境，這有實務後果。兩位開發者即使 `package.json` 的 lockfile 完全相同，只要 schema 版本不同就會有不同生成的 client，因為 client 是從 schema 衍生，不是從 lockfile。跳過產生步驟的 CI 工作會在型別檢查時失敗，或更糟，在執行時失敗。在 schema 變更前建好的 Docker 映像會帶著過時的 client。生成的 client 精神上是依賴，卻不出現在 `package-lock.json`，所以除非你把 `prisma generate` 當成強制建置步驟，它會靜默漂移。

還有一個更微妙的點：重新產生不會改變什麼。它不碰你的資料庫。它不執行遷移。它不驗證資料庫是否與 schema 相符。重新產生純粹是 schema 到 TypeScript 的程式碼產生步驟。若 schema 說某欄位存在但資料庫沒有，生成的 client 會愉快地編譯，然後在執行時以資料庫錯誤失敗。這就是型別安全與資料庫現實之間的落差，也是新手常跌倒的地方。

一個有用的心智模型：把 schema 想成原始碼，生成的 client 想成編譯輸出，資料庫想成執行環境。在管理良好的專案裡，三者透過一條管線保持同步 —— schema 變更、遷移、重新產生、然後應用程式碼。當它們漂移，症狀會令人困惑：看似不可能的型別錯誤、型別保證不會發生的執行時錯誤，或自動補全出現卻回傳 `undefined` 的欄位。知道 client 是生成的，並確切知道它何時重新產生，就能把這些謎團變成普通的除錯。

## Key Takeaway

Prisma Client is generated from your schema rather than shipped from npm, so regeneration must be a mandatory build step — and it never touches your database, which is why type safety and database reality can drift apart.

## Related Concepts
- prisma generate in CI
- Type safety vs database reality

## Diagram
```mermaid
flowchart TD
    A[Schema file] --> B[prisma generate]
    B --> C[Generated client in node_modules]
    C --> D[Models and types]
    C --> E[Query methods]
    D --> F[Editor autocomplete]
    E --> G[Runtime queries]
    B --> H[Build step postinstall CI]
```
