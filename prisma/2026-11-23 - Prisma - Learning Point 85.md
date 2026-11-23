---
title: "2026-11-23 - Prisma - Learning Point 85"
tags:
  - learning
  - prisma
created: 2026-11-23
---

# Prisma's Query Compilation Pipeline: From Method Call to Wire Protocol

## English

When you write `prisma.user.findMany({ where: { email: { endsWith: '@example.com' } } })`, a lot happens before a byte reaches the database. Prisma Client is a generated library, but the actual work of turning your call into SQL and executing it is split between the generated TypeScript (which knows your schema's shape) and the query engine (a native binary or, in newer versions, a JavaScript/WASM component invoked through a driver adapter). The generated client first validates the argument object against the schema — checking that `email` is a filterable field, that `endsWith` is a legal operator for a string, and that no unknown keys snuck in. This validation is why typos fail at compile time or immediately at runtime rather than silently returning wrong rows.

Next, the client serialises your query into an internal representation — essentially a small JSON document describing the model, the operation, the selection set, and the filters. In older Prisma versions this document was sent over a local HTTP or pipe connection to a separate Rust process (the query engine). In the newer architecture, a driver adapter talks directly to the database driver (e.g. `pg`) and a JavaScript engine builds the SQL. Either way, the key idea is that your method call becomes a data structure, not a string of SQL concatenated by hand — which is exactly why SQL injection through the ORM API is structurally hard.

The engine then maps that data structure onto your datasource's dialect. Prisma knows that PostgreSQL supports `ILIKE` and that MySQL does not, so `mode: 'insensitive'` translates differently per provider. It knows that `skip`/`take` become `OFFSET`/`LIMIT` on Postgres but may need different syntax or a subquery on other engines. It resolves relations by looking at the schema's `@relation` metadata and deciding whether to issue a `JOIN`, a separate query, or a batched `IN (...)` lookup — a decision that directly affects the N+1 behaviour you may have read about elsewhere.

The result of the SQL query is then deserialised back into JavaScript objects that match your TypeScript types. This is not a trivial step: database drivers return rows as plain objects with string or Buffer values, and Prisma must convert them into `Date`, `Decimal`, `BigInt`, and nested relation shapes according to your `select`/`include`. A `Decimal` column comes back as a `Prisma.Decimal` instance, not a JavaScript `number`, because floating-point would lose precision on monetary values. A `DateTime` comes back as a JS `Date` in UTC. Understanding this pipeline helps you reason about where bugs live: argument validation errors are client-side, SQL dialect quirks are engine-side, and type conversion surprises are deserialisation-side.

The practical payoff is that you can predict performance and debugging behaviour. If a query is slow, the SQL was slow — the pipeline itself adds fixed overhead but not per-row cost. If a query returns the wrong shape, the problem is in your selection set, not the engine. If a query throws a `PrismaClientValidationError`, no SQL was ever sent. Knowing these boundaries turns vague 'the ORM is doing something weird' feelings into precise diagnoses.

## 中文

當你寫 `prisma.user.findMany({ where: { email: { endsWith: '@example.com' } } })` 時，在有任何一個位元組到達資料庫之前，其實發生了很多事情。Prisma Client 是一份生成出來的程式庫，但真正把你的呼叫轉成 SQL 並執行的工作，是分給兩邊做的：生成出來的 TypeScript（它知道你 schema 的形狀）以及查詢引擎（一個原生二進位檔，或在較新版本中，透過 driver adapter 呼叫的 JavaScript／WASM 元件）。生成出來的 client 首先會對參數物件做驗證——檢查 `email` 是否為可篩選的欄位、`endsWith` 是否為字串的合法運算子、有沒有夾帶未知的鍵。這個驗證正是為什麼打錯字會在編譯期或執行時立即失敗，而不是默默回傳錯誤的資料列。

接著，client 會把你的查詢序列化成一個內部表示法——基本上就是一份小小的 JSON 文件，描述模型、操作、選取集與篩選條件。在較舊的 Prisma 版本中，這份文件會透過本機 HTTP 或管道連線送到另一個獨立的 Rust 程序（查詢引擎）。在較新的架構中，driver adapter 直接與資料庫驅動（例如 `pg`）對話，並由 JavaScript 引擎組出 SQL。無論哪一種，關鍵概念都是：你的方法呼叫會變成一個資料結構，而不是由人手拼接出來的一條 SQL 字串——這正是為什麼透過 ORM API 進行 SQL 注入在結構上就很困難。

然後引擎會把這個資料結構對應到你的 datasource 方言。Prisma 知道 PostgreSQL 支援 `ILIKE` 而 MySQL 不支援，所以 `mode: 'insensitive'` 在不同 provider 下會轉譯成不同的東西。它知道 `skip`／`take` 在 Postgres 上會變成 `OFFSET`／`LIMIT`，但在其他引擎上可能需要不同語法或子查詢。它會透過查看 schema 的 `@relation` 中繼資料來解析關聯，並決定要發出 `JOIN`、獨立查詢，還是批次化的 `IN (...)` 查詢——這個決定直接影響你可能在其他地方讀過的 N+1 行為。

SQL 查詢的結果接著會被反序列化回符合你 TypeScript 型別的 JavaScript 物件。這一步並不簡單：資料庫驅動回傳的資料列是帶有字串或 Buffer 值的普通物件，而 Prisma 必須依照你的 `select`／`include`，把它們轉成 `Date`、`Decimal`、`BigInt` 以及巢狀關聯形狀。`Decimal` 欄位回傳的是 `Prisma.Decimal` 實例，而不是 JavaScript 的 `number`，因為浮點數會讓金額數值失去精度。`DateTime` 回傳的是 UTC 時區的 JS `Date`。理解這條管線，能幫你判斷錯誤出在哪一層：參數驗證錯誤在 client 端、SQL 方言的怪癖在引擎端、型別轉換的意外在反序列化端。

實際的好處是，你可以預測效能與除錯行為。若查詢很慢，就是那條 SQL 慢——管線本身有固定開銷，但沒有逐列成本。若查詢回傳的形狀不對，問題在你的選取集，而非引擎。若查詢拋出 `PrismaClientValidationError`，代表根本沒送出任何 SQL。知道這些界線，就能把「ORM 好像在搞什麼鬼」這種模糊感覺，變成精準的診斷。

## Key Takeaway

A Prisma method call becomes a validated data structure, then SQL, then typed JavaScript objects — knowing which stage does what tells you where any bug actually lives.

## Related Concepts
- SQL dialect translation
- PrismaClientValidationError

## Diagram
```mermaid
flowchart TD
    A[Method Call] --> B[Generated Client Validation]
    B --> C[Serialize To Internal JSON]
    C --> D[Query Engine]
    D --> E[Dialect Mapping]
    E --> F[SQL Generation]
    F --> G[Driver Adapter]
    G --> H[Database]
```
