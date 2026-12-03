---
title: "2026-12-03 - Prisma - Learning Point 115"
tags:
  - learning
  - prisma
created: 2026-12-03
---

# Prisma's Datasource Block: URLs, Providers and the Environment Boundary

## English

Every Prisma schema starts with a `datasource` block, and it is worth reading slowly because it is where your application first admits that a database exists. The block names a provider (for example `postgresql`, `mysql`, `sqlite`, `sqlserver`, `mongodb` or `cockroachdb`) and a `url`. The provider is not just a label — it selects which connector the query engine uses, which native types the schema language will accept, and which features (like enums, scalar lists or `Json` fields) are available at all. A `Json` column that works on PostgreSQL may not be supported by the SQLite connector in the same way, so switching providers is rarely a one-line change.

The `url` is normally written as `env("DATABASE_URL")`, which means the schema file itself contains no secrets. Prisma resolves that environment variable at the moment the CLI or the client starts, not at generation time. That distinction matters: the same generated client can point at a local database in development and a managed cluster in production, purely because the environment differs. If the variable is missing, you get a clear startup error rather than a mysterious connection failure later.

A less obvious detail is that the URL is not only a host and password. Connection parameters such as `schema=` on PostgreSQL, `connection_limit=` for the pool size, or `sslmode=` for TLS are read from the same string. That means the datasource line is a configuration surface, and a typo in a query parameter can silently change pooling or TLS behaviour. Teams often keep separate `.env` files per environment and let a deployment platform inject the production value, so the schema file stays identical across machines.

Finally, the datasource block is where you will eventually meet `directUrl` and `shadowDatabaseUrl`. `directUrl` gives the CLI a non-pooled connection for migrations when the main URL points at a pooler like PgBouncer, and `shadowDatabaseUrl` points at a scratch database used to detect schema drift. Neither affects your everyday queries; both affect whether your deploy pipeline succeeds. Reading the datasource block as a small piece of infrastructure documentation, rather than boilerplate, pays off the first time a migration behaves differently in CI than on your laptop.

One practical habit: treat the datasource block as the single place where environment-specific facts live, and resist the temptation to hardcode a URL 'just for now'. A hardcoded URL tends to survive into a commit, and then the schema no longer describes intent — it describes one person's laptop.

## 中文

每個 Prisma schema 都由一個 `datasource` 區塊開始，這個區塊值得慢慢細讀，因為它是你的應用程式第一次承認「資料庫存在」的地方。這個區塊會指明一個 provider（例如 `postgresql`、`mysql`、`sqlite`、`sqlserver`、`mongodb` 或 `cockroachdb`）以及一個 `url`。provider 不單是一個標籤——它決定了查詢引擎使用哪個聯結器、schema 語言接受哪些原生型別，以及哪些功能（例如 enum、純量列表或 `Json` 欄位）根本可用。一個在 PostgreSQL 上可行的 `Json` 欄位，在 SQLite 聯結器上未必以同樣方式支援，所以切換 provider 很少是改一行那麼簡單。

`url` 通常寫成 `env("DATABASE_URL")`，意思是 schema 檔案本身不含任何機密。Prisma 會在 CLI 或客戶端啟動的那一刻解析這個環境變數，而不是在產生程式碼的時候。這個分別很重要：同一份已產生的客戶端，可以因為環境不同而指向開發用的本機資料庫，或生產環境的託管叢集。如果變數不存在，你會得到一個清晰的啟動錯誤，而不是稍後莫名其妙的連線失敗。

一個不太明顯的細節是，URL 不只是主機和密碼。像 PostgreSQL 的 `schema=`、連線池大小的 `connection_limit=`，或 TLS 的 `sslmode=` 這類連線引數，都是從同一個字串讀取。這意味著 datasource 這一行其實是一個設定介面，而查詢引數打錯字，可能會悄悄改變連線池或 TLS 的行為。團隊通常會為每個環境保留不同的 `.env` 檔案，並讓部署平臺注入正式環境的值，這樣 schema 檔案在各部機器上就保持一致。

最後，datasource 區塊也是你日後遇到 `directUrl` 和 `shadowDatabaseUrl` 的地方。當主要 URL 指向 PgBouncer 這類連線池時，`directUrl` 會給 CLI 一條不經連線池的連線來執行遷移；而 `shadowDatabaseUrl` 則指向一個臨時資料庫，用來偵測 schema 漂移。兩者都不影響你日常的查詢，但都影響你的部署流程是否成功。把 datasource 區塊當成一小段基礎設施檔案來讀，而不是樣板文字，當你第一次遇到遷移在 CI 與在自己電腦上行為不同時，就會明白其價值。

一個實用習慣：把 datasource 區塊視為環境相關事實的唯一所在，並抗拒「暫時先寫死一個 URL」的誘惑。寫死的 URL 往往會留在提交記錄裡，然後 schema 就不再描述意圖——它只描述某個人電腦的狀態。

## Key Takeaway

The datasource block is a configuration surface, not boilerplate: the provider picks your connector and feature set, while the URL carries secrets, pooling and TLS behaviour via environment variables.

## Related Concepts
- Connection pooling and PgBouncer
- The shadow database

## Diagram
```mermaid
flowchart TD
    A[Prisma schema] --> B[datasource block]
    B --> C[provider]
    B --> D[url env DATABASE_URL]
    C --> E[selects connector]
    C --> F[limits native types and features]
    D --> G[resolved at startup]
    G --> H[env differs dev vs prod]
    D --> I[connection params schema pool sslmode]
```
