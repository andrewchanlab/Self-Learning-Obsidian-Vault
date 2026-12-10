---
title: "2026-12-08 - Prisma - Learning Point 130"
tags:
  - learning
  - prisma
created: 2026-12-08
---

# Prisma's Debug and Engine Logs: Turning on the Firehose Without Drowning

## English

Prisma has a layered logging system and most people never touch it until something breaks. The `log` option on `new PrismaClient({ log: [...] })` accepts a list of levels: `query`, `info`, `warn`, and `error`. `query` is the noisy one — it emits an event per SQL statement Prisma sends, with the rendered SQL, the parameters, and the duration in milliseconds. This is not the same as your application's logger; these are events you subscribe to with `prisma.$on('query', cb)` (or `$on('info')`, `$on('warn')`, `$on('error')`). Until you attach a listener, the events are emitted into the void, which is why people enable logging and see nothing.

There is a second, deeper layer: the query engine's own log output. The `DEBUG` environment variable (for example `DEBUG="prisma:query"` or `DEBUG="*"` to see everything) is read by the engine at startup and streams diagnostics to stderr. `prisma:query` mirrors the query events; other namespaces expose engine internals like connection acquisition and schema loading. This is the layer you reach for when the client says a query failed but the SQL in your `$on('query')` listener looks fine — the failure may be happening before or after the statement, in connection setup or result decoding.

A practical pattern is to enable `query` logging only in development or behind an env flag, and to route it through your own logger with a redaction step. Query parameters can contain passwords, tokens, and personal data; logging them raw into a shared log aggregator is a small data leak. Attach the listener conditionally, format the event into a single structured line (duration, model, operation, SQL with placeholders), and drop the parameter array unless you are actively debugging.

One more subtlety: query events are emitted per statement, not per Prisma method call. A single `findMany` with an `include` may produce more than one statement depending on how relations are loaded, and a `$transaction` produces one per operation inside it. So counting query events is a legitimate way to spot N+1 patterns in a running app, but only if you tag events with a request id — otherwise concurrent requests interleave and the count is meaningless.

Finally, remember that logging has a cost. The `query` level forces the engine to serialise SQL and parameters for every statement, and in a high-throughput service that overhead is measurable. Treat verbose logging as a diagnostic tool you switch on, not a default you leave on in production.

## 中文

Prisma 有一套分層的日誌系統，但大部分人都是等到出事才去碰它。`new PrismaClient({ log: [...] })` 的 `log` 選項接受一組等級：`query`、`info`、`warn` 同 `error`。最吵的是 `query`——Prisma 每送出一條 SQL 語句就發出一個事件，裡面有渲染好的 SQL、引數，同埋以毫秒計的執行時間。呢個同你應用程式自己嘅 logger 係兩回事；呢啲係事件，你要用 `prisma.$on('query', cb)`（或者 `$on('info')`、`$on('warn')`、`$on('error')`）去訂閱。喺你掛上監聽器之前，事件會發射去虛空，所以好多人開咗日誌卻乜都睇唔到。

仲有更深一層：查詢引擎自己嘅日誌輸出。`DEBUG` 環境變數（例如 `DEBUG="prisma:query"`，或者 `DEBUG="*"` 睇曬所有嘢）會喺啟動時被引擎讀取，將診斷資訊串流去 stderr。`prisma:query` 同 query 事件互相對應；其他 namespace 會揭露引擎內部，例如連線取得同 schema 載入。當 client 話查詢失敗、但你 `$on('query')` 監聽器見到嘅 SQL 睇落冇問題時，你要去嘅就係呢一層——失敗可能發生喺語句之前或之後，喺連線建立或者結果解碼嗰度。

一個實用嘅做法係：只喺開發環境或者喺一個環境變數開關後面才開 `query` 日誌，並且將佢送入你自己嘅 logger，加一步遮罩。查詢引數可能含有密碼、token 同個人資料；原封不動咁記錄落共用嘅日誌聚合器，係一個細細嘅資料外洩。有條件咁掛監聽器，將事件格式化成一行結構化紀錄（時長、model、操作、用佔位符嘅 SQL），除非你正在積極除錯，否則丟掉引數陣列。

仲有一個微妙之處：query 事件係逐條語句發出，唔係逐個 Prisma 方法呼叫。一個帶 `include` 嘅 `findMany`，視乎關聯點樣載入，可能產生多過一條語句；而一個 `$transaction` 入面每個操作都會產生一條。所以數 query 事件係一個正當嘅方法去喺執行中嘅應用程式度捉 N+1 模式，但前提係你要用請求 id 標記事件——否則並發請求會交錯，個數量就毫無意義。

最後，記住日誌係有成本嘅。`query` 等級會迫使引擎為每一條語句序列化 SQL 同引數，喺高吞吐量嘅服務入面，嗰個開銷係量度得到嘅。將詳細日誌當成一個你會開嘅診斷工具，而唔係生產環境嘅預設設定。

## Key Takeaway

Prisma's log option emits events you must subscribe to, and the DEBUG env var exposes the engine layer underneath — use both deliberately, redact parameters, and turn them off in production.

## Related Concepts
- Prisma in Production: Logging, Error Codes and Knowing What Went Wrong
- Reading Prisma's Query Logs and Plan Output to Find Slow Queries

## Diagram
```mermaid
flowchart TD
    A[PrismaClient log option] --> B[Levels query info warn error]
    B --> C[Events emitted per statement]
    C --> D[No listener events lost]
    C --> E[prisma on query listener]
    F[DEBUG env var] --> G[Engine logs to stderr]
    G --> H[Connection and schema internals]
    E --> I[Route to app logger with redaction]
```
