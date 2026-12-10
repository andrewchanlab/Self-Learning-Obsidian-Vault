---
title: "2026-12-11 - Prisma - Learning Point 141"
tags:
  - learning
  - prisma
created: 2026-12-11
---

# Prisma in a Request Handler: The Lifecycle of One API Call

## English

It is easy to learn Prisma method by method and never see how a single request flows through it. Trace one: an HTTP `GET /users/42/posts` arrives, your handler extracts the ID, and calls `prisma.user.findUnique({ where: { id: 42 }, include: { posts: { orderBy: { createdAt: 'desc' }, take: 10 } } })`. That one call passes through several distinct layers, and knowing them helps you reason about latency, errors and correctness.

First, Prisma Client validates the arguments against the generated types at compile time (TypeScript) and against its runtime schema at call time. A malformed `where` — say, `{ id: '42' }` when `id` is an `Int` — throws a `PrismaClientValidationError` before any SQL is sent. Second, the query is compiled into an internal query plan: Prisma decides which relations to load and in what order, and builds the SQL for each. Third, the plan is sent to the query engine (or, with driver adapters, directly through the driver), which opens or reuses a connection from the pool, sends the SQL with parameterised values, and reads back the result rows.

Fourth, the rows are deserialised into JavaScript values: `DateTime` columns become `Date` objects, `Decimal` columns become `Prisma.Decimal` instances, `BigInt` columns become `BigInt`. This is where a lot of subtle bugs live — a `Decimal` compared with `===` to a number will always be false, because they are different types. Fifth, the nested `posts` are attached to each user object according to the include, and the whole result is returned as a plain object typed to the shape you asked for.

Along the way, errors can occur at each layer, and they are distinguishable. A validation error means your code is wrong; a `PrismaClientKnownRequestError` with code `P2025` means the record was not found; a connection error means the pool is exhausted or the database is unreachable; a timeout means the query took too long. Reading the error class and code tells you which layer failed, which is often more useful than the message text.

Finally, the request finishes and the handler returns. The client is not closed — it is a long-lived singleton, and closing it per request would defeat connection pooling. Understanding this lifecycle turns Prisma from a black box into a stack you can debug: when a request is slow, you know whether to look at the query plan, the pool, the database, or your own deserialisation. When it fails, you know which layer to inspect first.

## 中文

很容易逐個 method 學 Prisma，卻從未看清一個請求如何流經它。追蹤一個：HTTP `GET /users/42/posts` 到達，你的 handler 抽出 ID，呼叫 `prisma.user.findUnique({ where: { id: 42 }, include: { posts: { orderBy: { createdAt: 'desc' }, take: 10 } } })`。這一個呼叫經過幾個不同層次，認識它們有助你推理延遲、錯誤與正確性。

第一，Prisma Client 在編譯時（TypeScript）按生成型別驗證參數，並在呼叫時按其執行期 schema 驗證。一個格式錯誤的 `where`——例如 `id` 是 `Int` 時寫 `{ id: '42' }`——會在發出任何 SQL 前拋出 `PrismaClientValidationError`。第二，查詢被編譯成內部查詢計劃：Prisma 決定載入哪些關聯、以什麼順序，並為每個建立 SQL。第三，計劃送到 query engine（或使用 driver adapter 時直接經 driver），它從池中開啟或重用連線，以參數化值送出 SQL，讀回結果行。

第四，行被反序列化成 JavaScript 值：`DateTime` 欄變成 `Date` 物件、`Decimal` 欄變成 `Prisma.Decimal` 實例、`BigInt` 欄變成 `BigInt`。許多微妙的 bug 就住在這裡——用 `===` 把 `Decimal` 與數字比較永遠為 false，因為型別不同。第五，巢狀 `posts` 按 include 附到每個 user 物件，整個結果以符合你所要求形狀的純物件回傳。

沿途每一層都可能出錯，而且可區分。驗證錯誤代表你的程式碼錯了；`PrismaClientKnownRequestError` 帶 code `P2025` 代表找不到記錄；連線錯誤代表池耗盡或資料庫不可達；timeout 代表查詢太久。讀錯誤類別與 code 就知哪層失敗，往往比訊息文字更有用。

最後，請求結束、handler 回傳。Client 不會關閉——它是長壽的 singleton，逐請求關閉會破壞連線池。理解這個生命週期，就把 Prisma 從黑盒變成可除錯的堆疊：請求慢時，你知道該看查詢計劃、池、資料庫，還是自己的反序列化。失敗時，你知道先查哪一層。

## Key Takeaway

Tracing one Prisma call through validation, planning, execution, deserialisation and error mapping tells you which layer to inspect when something is slow or broken.

## Related Concepts
- Prisma and the Shape of a Request: Tracing a Single API Call Through the ORM
- The Prisma Client Lifecycle: Instantiation, Connection Pooling and Graceful Shutdown

## Diagram
```mermaid
flowchart TD
    A[HTTP GET request] --> B[Handler extracts id]
    B --> C[prisma user findUnique call]
    C --> D[Validate args against types]
    D --> E[Compile internal query plan]
    E --> F[Query engine sends SQL]
    F --> G[Deserialize rows to JS values]
    G --> H[Attach nested posts and return]
```
