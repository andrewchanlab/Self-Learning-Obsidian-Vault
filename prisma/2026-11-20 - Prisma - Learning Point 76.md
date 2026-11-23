---
title: "2026-11-20 - Prisma - Learning Point 76"
tags:
  - learning
  - prisma
created: 2026-11-20
---

# The Prisma CLI's Environment: Loading .env, Multiple Datasources and Secrets

## English

The Prisma CLI reads your schema and then needs to know where your database actually is. That answer almost never lives in the schema file itself; it lives in an environment variable referenced by an `env()` call in the `datasource` block, such as `url = env("DATABASE_URL")`. When you run a command like `prisma migrate dev` or `prisma db push`, the CLI loads environment variables from a `.env` file in the project root (and in the schema's directory) before it resolves the datasource. This is why a project can work on one machine and fail on another with an error about an undefined environment variable: the schema is identical, but the `.env` file is missing or the variable name differs. The `.env` file is meant for local development convenience; in production you typically inject the variable through your platform's secret manager, container orchestrator, or CI environment, and Prisma will read whatever value is already in `process.env`.

A subtle but useful detail is that a Prisma schema can contain only one datasource block — support for multiple providers was removed back in 2.22.0 — so when you point one schema at a different database for testing versus production you override the URL at `PrismaClient` creation time (or use a shadow database) rather than declaring a second datasource. You can also reference environment variables for other things the CLI cares about, not just the URL. A common pattern is to keep a `.env.example` file checked into the repository that lists every variable name with placeholder values, while the real `.env` stays in `.gitignore`. That way a new teammate can see exactly which variables the schema expects without any secret leaking into version control. The schema becomes a kind of manifest of the environment it needs.

There is a real security angle here. Because `env()` is resolved at runtime, a misconfigured deploy can silently connect to the wrong database if a variable is inherited from a parent process or a stale container image. Treat the resolved connection string as a first-class secret: restrict who can read it, rotate credentials, and give the application's database user only the privileges it needs. Prisma does not encrypt or mask the value in logs, so if your error handler prints a connection error verbatim, the URL (with credentials) may end up in your logging pipeline. Sanitising error output before it leaves the process is a small habit with large consequences.

Finally, understand the ordering. The CLI resolves the datasource as part of reading and validating the schema, so a missing `DATABASE_URL` surfaces as a `P1012` schema validation error ("Environment variable not found: DATABASE_URL") and a malformed URL as `P1013` ("The provided database string is invalid") — both of which fail before migration planning and before any attempt to open a database connection. When a Prisma command fails with a connection error, the first question is not "is my schema wrong" but "did the CLI see the environment it expected". Running a command with an explicit environment override, or printing the resolved variable name (not the value) in a diagnostic step, is often the fastest way to separate a schema problem from a configuration problem.

## 中文

Prisma CLI 會讀取你的 schema，然後需要知道你的資料庫實際在哪裡。這個答案幾乎不會寫在 schema 檔案本身，而是寫在 `datasource` 區塊中以 `env()` 呼叫所引用的環境變數，例如 `url = env("DATABASE_URL")`。當你執行 `prisma migrate dev` 或 `prisma db push` 這類指令時，CLI 會在解析 datasource 之前，先從專案根目錄（以及 schema 所在目錄）的 `.env` 檔案載入環境變數。這就是為何同一個專案在一部機器上可行、在另一部機器上卻失敗並報「環境變數未定義」：schema 一模一樣，但 `.env` 檔案不見了，或者變數名稱不同。`.env` 檔案是為了本地開發方便而存在；在正式環境中，你通常透過平臺的金鑰管理、容器編排器或 CI 環境注入該變數，Prisma 會讀取 `process.env` 中已有的值。

一個微妙但有用的細節是，一份 Prisma schema 只可以包含一個 datasource 區塊——對多個 provider 的支援早在 2.22.0 已被移除——所以當你要讓同一份 schema 在測試與正式環境分別指向不同資料庫時，做法是在建立 `PrismaClient` 時覆寫 URL（或使用 shadow database），而不是宣告第二個 datasource。你也可以為 CLI 關心的其他事物引用環境變數，不限於 URL。常見做法是將 `.env.example` 檔案提交到版本庫，列出每個變數名稱與佔位值，而真正的 `.env` 則保留在 `.gitignore` 中。這樣新同事就能清楚看到 schema 期望哪些變數，而不會讓任何金鑰洩漏到版本控制。Schema 於是成為它所需要之環境的一份清單。

這裡有實實在在的安全考量。因為 `env()` 是在執行時解析，一個設定錯誤的部署可能因為變數從父程式或過時的容器映像繼承而來，而悄悄連上錯誤的資料庫。請把解析後的連線字串當作一等金鑰處理：限制誰能讀取它、輪換憑證，並只賦予應用程式資料庫使用者所需的許可權。Prisma 不會在日誌中加密或遮蔽該值，所以如果你的錯誤處理器原樣印出連線錯誤，URL（連同憑證）就可能進入你的日誌管道。在錯誤輸出離開程式之前先做淨化，是個小習慣、大後果。

最後，要理解順序。CLI 會在讀取與驗證 schema 的過程中解析 datasource，所以遺漏 `DATABASE_URL` 會以 `P1012` schema 驗證錯誤出現（「Environment variable not found: DATABASE_URL」），而 URL 格式錯誤則是 `P1013`（「The provided database string is invalid」）——兩者都會在遷移規劃之前、在嘗試連線資料庫之前就失敗。當 Prisma 指令以連線錯誤失敗時，第一個問題不是「我的 schema 錯了嗎」，而是「CLI 有沒有看到它預期的環境」。以明確的環境覆寫執行指令，或在診斷步驟中印出解析後的變數名稱（而非值），往往是區分 schema 問題與設定問題最快的方法。

## Key Takeaway

The Prisma CLI resolves your datasource from environment variables before it does anything else, so most mysterious command failures are configuration problems, not schema problems.

## Related Concepts
- Prisma CLI
- Environment variables and secrets management

## Diagram
```mermaid
flowchart TD
    A[Prisma CLI command] --> B[Read schema file]
    B --> C[Find env call in datasource]
    C --> D[Load dotenv files]
    D --> E[Resolve process env values]
    E --> F{Variable defined}
    F -->|yes| G[Connect to database]
    F -->|no| H[Undefined env error]
```
