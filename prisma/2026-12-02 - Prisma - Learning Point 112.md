---
title: "2026-12-02 - Prisma - Learning Point 112"
tags:
  - learning
  - prisma
created: 2026-12-02
---

# Environment Variables and the Prisma Client's Runtime Configuration

## English

Prisma's schema declares a datasource block, and inside it you write `url = env("DATABASE_URL")`. That `env()` call is not a runtime lookup — it is a placeholder that Prisma resolves when the client is generated and when the CLI runs. The generated client embeds the name of the variable, not the value, so the actual connection string is read from `process.env` at the moment a query runs. This distinction matters enormously in practice: the same compiled client can point at a local Postgres in development, a staging cluster in CI, and a primary in production, purely by changing what `DATABASE_URL` holds. It also means a missing or malformed variable fails at connection time, not at build time, which is a frequent source of confusing deploy failures.

The CLI has its own environment story. When you run `prisma migrate dev` or `prisma db seed`, the CLI loads `.env` files from the project root automatically, in a defined order, and merges them into the process environment. But the Prisma Client at runtime does not do this for you in most setups — it expects whatever process hosts it (Node, a serverless function, a container) to have already populated `process.env`. That asymmetry is why a migration can succeed locally while the deployed app crashes with a connection error: the CLI found `.env`, the runtime never did.

You can pass configuration explicitly instead of relying on the implicit environment. The `datasource` block can be overridden at construction time by passing `datasources: { db: { url: "..." } }` to `new PrismaClient()`, which is useful for tests that spin up a throwaway database per suite, or for multi-tenant setups where a single process must reach several databases. This override is a deliberate escape hatch: it keeps the schema declarative while letting the host application decide where queries actually go.

Secrets hygiene follows from the same mechanics. Because the URL lives in the environment, it should never be committed; `.env` belongs in `.gitignore`, and production values belong in your platform's secret store. A useful mental model is that the schema is a template with holes, and the environment fills the holes. Anything that fills a hole must be present wherever the client runs — not just wherever the CLI runs.

Finally, remember that the connection string is more than an address. It can carry query parameters like `connection_limit`, `pool_timeout`, and `sslmode`, which the client's connection pool reads and honours. Tuning those parameters is often the difference between an app that survives a traffic spike and one that exhausts database connections. Treat the URL as configuration, not just a credential.

## 中文

Prisma 的 schema 會宣告一個 datasource 區塊，裡面寫 `url = env("DATABASE_URL")`。這個 `env()` 呼叫並不是執行時期的查詢，而是一個佔位符，Prisma 會在產生 client 時以及 CLI 執行時解析它。產生的 client 內嵌的是變數的名稱，而不是值，所以真正的連線字串是在查詢執行的那一刻才從 `process.env` 讀取。這個區別在實務上極為重要：同一份編譯好的 client 可以指向開發環境的本機 Postgres、CI 的 staging 叢集、以及生產環境的主庫，全靠改變 `DATABASE_URL` 的內容。這也意味著變數缺失或格式錯誤會在連線時才失敗，而不是在建置時，這是部署失敗常見又令人困惑的來源。

CLI 有它自己的環境故事。當你執行 `prisma migrate dev` 或 `prisma db seed` 時，CLI 會自動從專案根目錄載入 `.env` 檔案，依既定順序合併進 process 環境。但執行時期的 Prisma Client 在大多數設定下不會替你這樣做——它期望宿主 process（Node、serverless function、容器）已經填好 `process.env`。這種不對稱正是為何遷移可以在本機成功，部署後的應用卻因連線錯誤而崩潰：CLI 找到了 `.env`，執行環境卻從未找到。

你可以明確傳入設定，而不依賴隱含的環境。`datasource` 區塊可以在建構時被覆寫，方式是傳 `datasources: { db: { url: "..." } }` 給 `new PrismaClient()`，這對每個測試套件都啟動一個用完即丟的資料庫很有用，也適用於單一 process 需要連多個資料庫的多租戶情境。這個覆寫是刻意的逃生口：它讓 schema 保持宣告式，同時讓宿主應用決定查詢實際去向。

機密衛生也源自同一套機制。因為 URL 存在環境裡，它就不該被提交；`.env` 應列入 `.gitignore`，生產值則應放在平臺的機密儲存中。一個有用的心智模型是：schema 是一份帶洞的範本，環境負責填洞。任何填洞的東西，都必須存在於 client 執行的每一處——不只是 CLI 執行的地方。

最後，記得連線字串不只是位址。它可以攜帶像 `connection_limit`、`pool_timeout`、`sslmode` 這類查詢引數，client 的連線池會讀取並遵守它們。調整這些引數，往往就是應用能否撐過流量尖峰的關鍵。把 URL 當成設定，而不只是憑證。

## Key Takeaway

The schema holds placeholders, the environment holds values, and the client only reads them when a query actually runs.

## Related Concepts
- Connection Pooling
- The Prisma CLI's Environment

## Diagram
```mermaid
flowchart TD
    A[Schema datasource env DATABASE_URL] --> B[Prisma generate]
    B --> C[Generated client stores variable name]
    C --> D[Runtime query executes]
    D --> E[Client reads process env DATABASE_URL]
    E --> F[Connection string resolved]
    F --> G[Database connects]
    A --> H[CLI loads dotenv files]
    H --> G
    C --> I[Constructor datasources override]
    I --> G
```
