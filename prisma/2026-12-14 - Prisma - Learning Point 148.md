---
title: "2026-12-14 - Prisma - Learning Point 148"
tags:
  - learning
  - prisma
created: 2026-12-14
---

# Query Timeouts and Cancellation: The Knobs That Stop a Runaway Query

## English

Every query you send through Prisma is a promise that eventually resolves, rejects, or hangs. Most of the time you never think about the third case, but it is the one that takes down production. Prisma exposes a few separate timeout concepts, and confusing them is a classic source of "why did my request take 30 seconds and then fail with a confusing error?"

The first is the connection pool acquire timeout. When Prisma Client wants to run a query, it must first borrow a connection from its internal pool. If all connections are busy — because a slow query is holding them, or because your serverless function opened more clients than the database allows — the request waits in a queue. If the wait exceeds the pool timeout, Prisma rejects with a pool timeout error (P2024 in the Prisma error taxonomy). That error is not about your query being slow; it is about your query never having started. This distinction matters enormously when debugging: a P2024 tells you to look at concurrency and pool sizing, not at your SQL.

The second is the interactive transaction timeout. When you call `prisma.$transaction(async (tx) => { ... })`, Prisma opens a transaction and holds it open for the duration of your callback. There is a default timeout (five seconds in recent versions) and a default max wait for a connection. If your callback does more than a few round trips — say, it fetches a user, calls an external HTTP API, then writes — you can easily blow the timeout and get an error that looks like a database problem but is really a design problem: you are holding a transaction open across network I/O, which is exactly what you should not do.

The third is the query-level timeout you set yourself. Prisma does not have a per-query `timeout` option in the query API in the way some drivers do; instead you configure statement timeouts at the database level (for PostgreSQL, `statement_timeout`; for MySQL, `max_execution_time`) or via driver adapter options. This is the layer that actually cancels a query on the server. Without it, a `findMany` that hits a missing index can run for minutes, and Prisma will faithfully wait, because from its perspective the query is still in flight.

The practical lesson is to treat these as three separate budgets. Pool timeout answers "how long may I wait for a connection?" Transaction timeout answers "how long may I hold one?" Statement timeout answers "how long may the database work on this?" If you only set one, you will eventually be surprised by the other two. A useful habit is to set the statement timeout slightly below the transaction timeout, and the transaction timeout below your HTTP request timeout, so failures happen in the layer that can explain them clearly.

## 中文

你透過 Prisma 發出的每一個查詢，都是一個承諾：它最終會成功、會失敗，或者會卡住。大部分時候你根本不會想到第三種情況，但偏偏就是它會拖垮生產環境。Prisma 有幾個彼此獨立的逾時（timeout）概念，把它們混為一談，就是「為何我的請求跑了三十秒然後噴出一個看不懂的錯誤」這類問題的經典來源。

第一個是連線池取得連線的逾時（connection pool acquire timeout）。當 Prisma Client 想執行查詢時，必須先從內部連線池借一條連線。如果所有連線都忙著——可能是一條慢查詢佔住了，或者你的 serverless 函式開了太多 client 超出資料庫上限——請求就會在佇列裡排隊。排隊時間超過 pool timeout，Prisma 就會以 pool timeout 錯誤（在 Prisma 錯誤分類中是 P2024）拒絕請求。這個錯誤不是說你的查詢很慢，而是說你的查詢根本還沒開始。這個區別在除錯時非常重要：看到 P2024，你應該去看併發量和連線池大小，而不是去看你的 SQL。

第二個是互動式交易逾時（interactive transaction timeout）。當你呼叫 `prisma.$transaction(async (tx) => { ... })`，Prisma 會開啟一個交易，並在你 callback 執行期間一直持有它。近期版本有預設逾時（五秒），以及等待連線的預設最長時間。如果你的 callback 做了好幾次往返——比如先查使用者、再呼叫外部 HTTP API、然後才寫入——你很容易就超過逾時，然後收到一個看起來像資料庫問題、但其實是設計問題的錯誤：你把交易開著跨越網路 I/O，而這正是你不應該做的事。

第三個是你自己設定的查詢層級逾時。Prisma 的查詢 API 並不像某些 driver 那樣有逐查詢的 `timeout` 選項；你要在資料庫層設定 statement timeout（PostgreSQL 是 `statement_timeout`，MySQL 是 `max_execution_time`），或透過 driver adapter 選項設定。這一層才是真正會在伺服器端取消查詢的機制。沒有它，一個撞上缺失索引的 `findMany` 可以跑好幾分鐘，而 Prisma 會忠實地等下去，因為從它的角度來看，查詢還在進行中。

實務上的教訓，是把這三者當成三個獨立的預算。連線池逾時回答「我最多可以等連線多久？」交易逾時回答「我最多可以持有連線多久？」statement timeout 回答「資料庫最多可以為這條查詢工作多久？」如果你只設了其中一個，總有一天會被另外兩個嚇到。一個好習慣是：把 statement timeout 設得比交易逾時略短，交易逾時再設得比你的 HTTP 請求逾時短，這樣失敗就會發生在能夠清楚解釋它的那一層。

## Key Takeaway

Prisma has three separate timeout budgets — pool acquire, transaction, and database statement — and setting them in a deliberate ladder is what turns mysterious hangs into self-explaining errors.

## Related Concepts
- Connection pooling
- Interactive transactions

## Diagram
```mermaid
flowchart TD
    A[Query request] --> B[Acquire connection from pool]
    B --> C{Pool slot free}
    C -->|yes| D[Run query]
    C -->|no| E[Wait in queue]
    E --> F{Pool timeout exceeded}
    F -->|yes| G[Reject P2024 pool timeout]
    F -->|no| B
    D --> H[Resolve or reject]
```
