---
title: "2026-11-30 - Prisma - Learning Point 111"
tags:
  - learning
  - prisma
created: 2026-11-30
---

# What Happens Between `await prisma.user.findMany()` and the Rows You Get Back

## English

It is easy to treat `await prisma.user.findMany()` as a single magic step, but it is really a pipeline with several stations. Understanding the stations helps you reason about latency, errors and where to look when something is slow or wrong.

First, the client validates the arguments against the generated TypeScript types at compile time, and against runtime checks for things like unknown fields or malformed operators. Second, the query is translated into an internal representation, essentially a structured description of a SQL query: which table, which columns, which joins, which filters, which ordering. Third, depending on your setup, that representation either goes to a query engine process or is compiled by the client itself when a driver adapter is in use. Fourth, the database executes the query and returns rows over the wire. Fifth, the client deserialises those rows into JavaScript objects, converting database types into Prisma's runtime types such as `Decimal`, `BigInt` and `Date`.

Each station can fail in its own way. A validation error is a programming mistake and shows up before any network call. A connection error happens at the engine boundary, often because the pool is exhausted or the database is unreachable. An execution error comes back from the database with a Prisma error code wrapped around it, so you can distinguish a unique-constraint violation from a timeout. A deserialisation surprise happens when a column holds a value that does not fit the declared type, which is more common than people expect on legacy schemas.

Knowing this pipeline changes how you debug. If a request is slow but the database reports the query finished in two milliseconds, the bottleneck is probably in serialisation, in the number of round trips, or in the application code between queries. If the error message mentions a Prisma error code, the failure happened at the database boundary, not in your TypeScript. If the error is a TypeScript error, nothing ever left your editor.

A useful exercise: pick one real query in your app and trace it through these five stations out loud. You will usually discover you were wrong about at least one of them, and that discovery is exactly the kind of intuition that separates people who debug quickly from people who guess.

## 中文

我們很容易把 `await prisma.user.findMany()` 當成一個神奇的單一步驟，但它其實是一條有多個站點的流水線。理解這些站點，可以幫你推理延遲、錯誤，以及在事情變慢或出錯時該往哪裡看。

第一站，client 在編譯期會用生成的 TypeScript 型別驗證參數，執行期則會檢查未知欄位或格式錯誤的運算子之類的東西。第二站，查詢會被翻譯成一個內部表示，本質上就是一段結構化的 SQL 查詢描述：哪個表、哪些欄位、哪些 join、哪些過濾、哪種排序。第三站，視你的設定而定，這個表示會送到 query engine 進程，或者在使用 driver adapter 時由 client 自己編譯。第四站，資料庫執行查詢，經網絡回傳資料列。第五站，client 把這些資料列反序列化成 JavaScript 物件，把資料庫型別轉成 Prisma 的執行期型別，例如 `Decimal`、`BigInt` 和 `Date`。

每一站都可以用各自的方式出錯。驗證錯誤是程式設計上的錯誤，在任何網絡呼叫之前就出現。連線錯誤發生在引擎邊界，通常是連線池耗盡或資料庫無法連上。執行錯誤由資料庫回傳，外面包著一個 Prisma 錯誤碼，讓你可以區分唯一約束違反和逾時。反序列化的意外，則發生在某個欄位存著與宣告型別不符的值時，這在舊有 schema 上比人們想像中常見。

了解這條流水線會改變你除錯的方式。如果一個請求很慢，但資料庫報告查詢在兩毫秒內完成，瓶頸大概在序列化、在往返次數，或在兩次查詢之間的應用程式碼。如果錯誤訊息提到 Prisma 錯誤碼，失敗發生在資料庫邊界，而不是你的 TypeScript 裡。如果是 TypeScript 錯誤，那根本沒有任何東西離開過你的編輯器。

一個有用的練習：挑你應用程式裡一個真實查詢，出聲地把它走過這五站。你通常會發現自己對其中至少一站的理解是錯的，而那個發現，正是區分「快速除錯的人」和「靠猜的人」的那種直覺。

## Key Takeaway

A single Prisma call is a five-station pipeline: validate, translate, compile, execute, deserialise; knowing which station failed tells you where to look.

## Related Concepts
- Query compilation pipeline
- Prisma error taxonomy

## Diagram
```mermaid
flowchart TD
    A[Call findMany] --> B[Validate Arguments]
    B --> C[Build Query Representation]
    C --> D[Send To Query Engine]
    D --> E[Database Executes Query]
    E --> F[Return Rows Over Wire]
    F --> G[Deserialise Into JS Objects]
    G --> H[Application Receives Rows]
```
