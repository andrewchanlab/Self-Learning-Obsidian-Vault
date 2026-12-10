---
title: "2026-12-06 - Prisma - Learning Point 125"
tags:
  - learning
  - prisma
created: 2026-12-06
---

# Prisma's Interactive Transactions and the Timeout You Forgot About

## English

A batch `$transaction([a, b, c])` sends several operations to the database as one unit and returns an array of results. An interactive `$transaction(async (tx) => { ... })` is different: it opens a transaction, hands you a client-like `tx` object, and lets you run arbitrary code — including `await`s, conditionals, and loops — before committing. The distinction matters because the interactive form holds a database connection open for the duration of your callback, and Prisma enforces a default timeout of five seconds on it. Exceed that and the transaction is rolled back with an error, even if your code was about to finish.

The timeout exists because a long-held transaction blocks other work. In PostgreSQL, every open transaction pins a snapshot and prevents vacuum from cleaning up rows older than that snapshot; a forgotten interactive transaction can quietly bloat a table. In MySQL's InnoDB, long transactions hold row locks that block writers. Prisma's five-second default is a safety net, not a performance target — if your transaction legitimately needs longer (a bulk import, a slow external API call inside the transaction), you pass `{ timeout: 30000 }` as the second argument and accept the consequences consciously.

The subtler trap is what you do inside the callback. Any `await` on a non-database promise — an HTTP call to a payment provider, a file read, a message queue publish — extends the transaction's lifetime by however long that call takes. If the external service is slow, your transaction is slow, and your connection pool drains. The usual pattern is to keep the transaction strictly about database writes and do the external calls before or after. If you must call out, do it at the end, right before the commit, to minimise the window.

Another detail: the `tx` object inside an interactive transaction is not the same as your top-level `prisma` client. It lacks `$connect`, `$disconnect`, and `$transaction` itself (you cannot nest transactions this way), and it is bound to the single connection the transaction holds. Passing `prisma` instead of `tx` into a helper function is a classic bug — the helper's queries run outside the transaction and are not rolled back when the transaction fails. Type your helpers to accept the transaction client type so the compiler catches this.

Finally, isolation levels. Prisma lets you pass `isolationLevel` to `$transaction`, mapping to the database's own levels (`ReadCommitted`, `RepeatableRead`, `Serializable`, and so on). The default is whatever the database defaults to, which for PostgreSQL is `ReadCommitted`. If your transaction reads a value, decides based on it, and writes, you may need `Serializable` or an explicit row lock (`SELECT ... FOR UPDATE` via `$queryRaw`) to avoid a lost update. Prisma does not choose this for you; the schema cannot express it.

## 中文

批量 `$transaction([a, b, c])` 把多個操作作為一個單元發送給資料庫，並返回一個結果陣列。互動式 `$transaction(async (tx) => { ... })` 則不同：它開啟一個事務，交給你一個類似 client 的 `tx` 物件，讓你在提交之前執行任意代碼——包括 `await`、條件判斷和循環。這個區別很重要，因為互動式形式會在你的回調執行期間保持一個資料庫連接開啟，而 Prisma 對它強制執行五秒的默認超時。超過這個時間，事務就會被回滾並報錯，即使你的代碼本來馬上就要完成了。

超時的存在是因為長時間持有的事務會阻塞其他工作。在 PostgreSQL 中，每個開啟的事務都會釘住一個快照，並阻止 vacuum 清理比該快照更舊的行；一個被遺忘的互動式事務可以悄悄地讓一張表膨脹。在 MySQL 的 InnoDB 中，長事務會持有行鎖，阻塞寫入者。Prisma 的五秒默認值是一張安全網，不是性能目標——如果你的事務確實需要更長時間（批量導入、事務內部的慢速外部 API 調用），你傳入 `{ timeout: 30000 }` 作為第二個參數，並有意識地接受後果。

更微妙的陷阱是你在回調內部做什麼。任何對非資料庫 promise 的 `await`——對支付提供商的 HTTP 調用、讀取文件、發佈消息到隊列——都會把事務的生命週期延長該調用所需的時間。如果外部服務很慢，你的事務就慢，你的連接池就會被抽乾。通常的模式是讓事務嚴格地只關乎資料庫寫入，把外部調用放在事務之前或之後。如果你必須調用外部服務，就把它放在最後、緊接提交之前，以最小化這個窗口。

另一個細節：互動式事務內部的 `tx` 物件與你頂層的 `prisma` client 不是同一個東西。它缺少 `$connect`、`$disconnect` 和 `$transaction` 本身（你不能用這種方式嵌套事務），而且它綁定到事務持有的那條單一連接。把 `prisma` 而不是 `tx` 傳進輔助函數是一個經典的 bug——輔助函數的查詢在事務之外執行，事務失敗時不會被回滾。給你的輔助函數標註事務 client 類型，讓編譯器抓住這個問題。

最後是隔離級別。Prisma 允許你向 `$transaction` 傳入 `isolationLevel`，映射到資料庫自身的級別（`ReadCommitted`、`RepeatableRead`、`Serializable` 等等）。默認值是資料庫自身的默認值，對 PostgreSQL 來說是 `ReadCommitted`。如果你的事務讀取一個值、基於它做決定、然後寫入，你可能需要 `Serializable` 或一個顯式的行鎖（透過 `$queryRaw` 執行 `SELECT ... FOR UPDATE`）來避免丟失更新。Prisma 不會替你選擇這個；schema 無法表達它。

## Key Takeaway

An interactive transaction holds a connection and a database snapshot for the whole callback, so keep it short, keep external calls outside it, and choose an isolation level deliberately.

## Related Concepts
- Prisma's `$transaction` API: Interactive vs Batch, and What Isolation Actually Buys You
- The Prisma Client Lifecycle: Instantiation, Connection Pooling and Graceful Shutdown

## Diagram
```mermaid
flowchart TD
    A[Call interactive transaction] --> B[Open database transaction]
    B --> C[Prisma starts five second timer]
    C --> D[Run callback with tx client]
    D --> E{Callback finished in time}
    E -->|Yes| F[Commit transaction]
    E -->|No| G[Rollback with timeout error]
    D --> H[External await extends lifetime]
    H --> C
```
