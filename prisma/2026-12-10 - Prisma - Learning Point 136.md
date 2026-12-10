---
title: "2026-12-10 - Prisma - Learning Point 136"
tags:
  - learning
  - prisma
created: 2026-12-10
---

# The Query You Cannot See: What Prisma Sends Before Your Query Runs

## English

When you call `prisma.user.findMany()`, the SQL you eventually see in the log is rarely the whole story. A single Prisma call can produce several round trips: the client may first check its connection pool, possibly issue a `BEGIN` for an interactive transaction, and — depending on the connector and the database — send setup statements such as setting the search path or the statement timeout. These are the invisible preamble that your query rides on. Knowing they exist changes how you read a slow query log: a 40ms query on a local Postgres may be 3ms of actual work and 37ms of connection acquisition and handshake.

The most important invisible cost is connection checkout. Prisma Client maintains a pool (default size is typically `num_cpus * 2 + 1`, configurable via the `connection_limit` URL parameter). If all connections are busy, your query waits — silently, in the pool queue — before any SQL is sent. Under load this dominates latency far more than the query itself. A `findMany` that takes 2ms in isolation can take 200ms when ten concurrent requests are queued behind a slow transaction that is holding a connection open.

Second, Prisma may batch or split work. A nested `create` with children becomes multiple `INSERT`s inside a transaction. A `findMany` with `include` on a to-one relation may become a `JOIN` or a separate query depending on the relation loading strategy and whether the `relationJoins` preview is enabled. The point is that the number of statements is not one-to-one with the number of Prisma calls, and the ordering is not always obvious from your code.

Third, the query engine adds its own layer. Even with driver adapters, the client serialises parameters, applies type coercion (Decimal, BigInt, DateTime) and deserialises rows back into JavaScript objects. For large result sets this CPU cost can be non-trivial. If you fetch 100,000 rows with `findMany` and only use two columns, the deserialisation of the other columns is pure waste — a strong argument for `select`.

Practically: enable `log: ['query']` in development and read the log as a timeline, not a list. Count the statements per request, look for repeated patterns (the N+1 smell), and measure pool wait separately from query time using your database's own monitoring. The query you wrote is the tip; the machinery around it is the iceberg.

## 中文

當你呼叫 `prisma.user.findMany()` 時，你在日誌裡最終看到的那條 SQL，往往不是故事的全部。一次 Prisma 呼叫可以產生好幾次往返：客戶端可能先檢查連線池、可能為互動式交易發出 `BEGIN`，並且——視乎連接器和資料庫——送出一些設定語句，例如設定 search path 或 statement timeout。這些都是你的查詢所依附的、看不見的前奏。知道它們存在，會改變你閱讀慢查詢日誌的方式：一條在本機 Postgres 上耗時 40ms 的查詢，可能只有 3ms 是真正的工作，其餘 37ms 是取得連線與握手。

最關鍵的隱形成本是連線取出（connection checkout）。Prisma Client 維護一個連線池（預設大小通常是 `num_cpus * 2 + 1`，可透過 URL 參數 `connection_limit` 調整）。如果所有連線都在忙，你的查詢就會在連線池的佇列裡無聲地等待——在任何 SQL 送出之前。在高負載下，這對延遲的影響遠大於查詢本身。一條單獨執行時只要 2ms 的 `findMany`，當十個並行請求排在一個長時間佔用連線的慢交易後面時，可能要 200ms。

第二，Prisma 可能會把工作批次化或拆開。一個帶有子項的巢狀 `create` 會變成交易內的多個 `INSERT`。一個在對一關係上帶 `include` 的 `findMany`，可能會變成一個 `JOIN`，或變成另一條獨立查詢，取決於關係載入策略以及是否啟用了 `relationJoins` 預覽功能。重點是：語句的數量與 Prisma 呼叫的數量並非一對一，而且順序未必能從你的程式碼明顯看出。

第三，查詢引擎本身也加了一層。即使使用 driver adapters，客戶端仍會序列化參數、套用型別轉換（Decimal、BigInt、DateTime），並把資料列反序列化回 JavaScript 物件。對大型結果集而言，這個 CPU 成本不可忽視。如果你用 `findMany` 抓了十萬列，卻只用到兩個欄位，其餘欄位的反序列化就是純粹的浪費——這是支持使用 `select` 的有力論據。

實務上：在開發環境啟用 `log: ['query']`，並把日誌當成一條時間線來讀，而不是一份清單。數一數每個請求產生幾條語句，尋找重複的模式（N+1 的味道），並用資料庫自身的監控把連線池等待時間與查詢時間分開量度。你寫的那條查詢只是冰山一角；圍繞它的機械結構才是整座冰山。

## Key Takeaway

A Prisma call is not one SQL statement — pool waits, transactions and deserialisation all live between your method call and the rows you get back.

## Related Concepts
- Connection Pooling
- N+1 Problem

## Diagram
```mermaid
flowchart TD
    A[Prisma Call] --> B[Connection Pool Checkout]
    B --> C{Connection Available}
    C -->|no| D[Wait In Pool Queue]
    C -->|yes| E[Session Setup Statements]
    D --> B
    E --> F[Transaction Begin If Needed]
    F --> G[SQL Statements Sent]
    G --> H[Rows Serialized Back]
```
