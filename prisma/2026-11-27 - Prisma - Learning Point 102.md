---
title: "2026-11-27 - Prisma - Learning Point 102"
tags:
  - learning
  - prisma
created: 2026-11-27
---

# Prisma and the Shape of a Request: Tracing a Single API Call Through the ORM

## English

Most learning material describes Prisma at the level of individual features: this is how you select fields, this is how you filter, this is how you paginate. In real applications, the interesting questions are about composition. A single HTTP request to an API route might touch several Prisma calls, each with its own filters, includes and ordering, and the performance and correctness of the response depend on how those calls interact. Tracing one request end to end is a useful exercise because it forces you to see the ORM as a participant in a larger pipeline rather than as an isolated query builder.

Start with the request boundary. An API handler receives a request, parses and validates input, and then builds a Prisma query. The validation step matters: if you pass user-controlled values straight into a where clause, you may be constructing a query whose shape changes based on input — for example, a filter that is sometimes present and sometimes undefined. Prisma treats undefined in a where clause as "not specified" rather than as a SQL NULL comparison, which is convenient but can hide bugs. Being explicit about which filters are active, and rejecting unknown parameters, keeps the query shape predictable and makes it easier to reason about indexes later. This is also the point where you decide what the response should contain, which drives your select and include choices.

Next, consider the fan-out. A single response often needs data from multiple related tables: the user, their recent posts, the count of unread notifications, and a list of tags. You can express this as one Prisma call with nested includes, as several sequential calls, or as a transaction. Each has trade-offs. Nested includes let the ORM decide how to fetch relations, which may be a join or a series of separate queries depending on the relation type and the client's strategy. Sequential calls give you explicit control but multiply round trips. A transaction groups them for consistency but holds locks longer. The right answer depends on whether the data must be mutually consistent (for example, a balance and its ledger entries) or merely related (a user and their display preferences).

Then consider the write path. A POST handler that creates a resource often needs to create the resource, update a counter, and write an audit record. These are three statements that must succeed or fail together, which is exactly what an interactive transaction provides. But interactive transactions hold a connection for their duration, and under load they can become the bottleneck. A common pattern is to keep the transaction short and do non-critical work (analytics, notifications) outside it, accepting eventual consistency for those side effects. Another pattern is to make the write itself idempotent — using a unique constraint and an upsert, or a conditional update — so that retries after a timeout do not create duplicates. This is the same reasoning that makes seed scripts idempotent, applied to live traffic.

Finally, consider observability. When a request is slow, you need to know which Prisma call was slow and why. Structured logging around each call, with the model, operation, duration and a correlation ID, turns a vague "the endpoint is slow" into "the posts query with a relation filter took 800ms." Prisma's query event logging gives you the SQL and parameters; your own timing around the call gives you the business context. Pair this with the query plan (EXPLAIN) for the slow statement and you have a complete picture. Without this, you are guessing, and guessing about database performance is usually wrong.

The broader lesson is that Prisma is a boundary object: it sits between your application's intent and the database's execution. Understanding a request means understanding both sides of that boundary — what you asked for, and what the database was asked to do. The ORM makes the first part pleasant and type-safe; the second part still requires reading query plans, checking indexes, and thinking about concurrency. Neither side alone is sufficient, and the developers who debug fastest are the ones who can move fluidly between them.

## 中文

大多數教材都以個別功能來描述 Prisma：這是如何選取欄位、這是如何過濾、這是如何分頁。在真實應用中，有趣的問題在於組合。一個送往 API 路由的 HTTP 請求可能牽涉好幾個 Prisma 呼叫，每個都有自己的過濾條件、include 與排序，而回應的效能與正確性取決於這些呼叫如何互動。把一個請求從頭到尾追蹤一遍是很有用的練習，因為它強迫你把 ORM 看成更大管線中的一個參與者，而不是孤立的查詢建構器。

從請求邊界開始。API 處理函式接收請求、解析並驗證輸入，然後建構 Prisma 查詢。驗證步驟很重要：如果你把使用者控制的值直接放進 where 子句，你可能正在建構一個形狀會隨輸入改變的查詢——例如一個有時存在、有時是 undefined 的過濾條件。Prisma 把 where 子句中的 undefined 視為「未指定」，而不是 SQL 的 NULL 比較，這很方便，但也可能藏住 bug。明確說明哪些過濾條件是啟用的，並拒絕未知參數，能讓查詢形狀可預測，也讓之後推斷索引更容易。這同時也是你決定回應該包含什麼的時機，而這會驅動你對 select 與 include 的選擇。

接著考慮扇出（fan-out）。一個回應往往需要來自多個相關資料表的資料：使用者、他最近的文章、未讀通知的數量，以及一組標籤。你可以用一次帶巢狀 include 的 Prisma 呼叫、數次循序呼叫，或一個交易來表達。每種都有取捨。巢狀 include 讓 ORM 決定如何抓取關聯，視關聯型別與 client 策略而定，可能是 join，也可能是一連串獨立查詢。循序呼叫給你明確控制，但會增加往返次數。交易把它們綁在一起以保證一致性，但會持有鎖更久。正確答案取決於資料是否必須互相一致（例如餘額與其帳本分錄），或只是彼此相關（例如使用者與其顯示偏好）。

然後考慮寫入路徑。一個建立資源的 POST 處理函式，往往需要建立資源、更新計數器、寫入稽核記錄。這是三個必須一起成功或一起失敗的語句，而這正是互動式交易提供的。但互動式交易在其期間會持有一條連線，在高負載下可能成為瓶頸。常見模式是讓交易保持簡短，把非關鍵工作（分析、通知）放在交易外，並接受這些副作用的最終一致性。另一種模式是讓寫入本身冪等——使用唯一約束搭配 upsert，或條件式更新——這樣逾時後的重試就不會產生重複資料。這與讓種子腳本冪等的推理相同，只是套用到線上流量。

最後考慮可觀測性。當請求很慢時，你需要知道是哪個 Prisma 呼叫慢、為什麼慢。在每次呼叫周圍加上結構化日誌，記錄模型、操作、耗時與關聯 ID，能把模糊的「端點很慢」變成「帶關聯過濾的文章查詢花了 800 毫秒」。Prisma 的查詢事件日誌給你 SQL 與參數；你自己在呼叫周圍計時則給你業務脈絡。再搭配針對慢語句的查詢計畫（EXPLAIN），你就有了完整圖像。沒有這些，你只是在猜，而對資料庫效能用猜的通常是錯的。

更廣泛的教訓是：Prisma 是一個邊界物件，它坐在應用程式意圖與資料庫執行之間。理解一個請求，意味著理解這條邊界的兩側——你要求了什麼，以及資料庫被要求做什麼。ORM 讓第一部分愉快且型別安全；第二部分仍然需要閱讀查詢計畫、檢查索引、思考並行。單靠任何一側都不夠，而除錯最快的開發者，就是能在兩側之間流暢移動的人。

## Key Takeaway

Tracing one request through Prisma shows that the ORM is a boundary between application intent and database execution, and understanding both sides is what makes debugging fast.

## Related Concepts
- Observability
- Interactive transactions

## Diagram
```mermaid
flowchart TD
    A[HTTP Request] --> B[Parse and Validate Input]
    B --> C[Build Prisma Query]
    C --> D[Decide Select and Include]
    D --> E[Fan Out Related Data]
    E --> F[Nested Includes]
    E --> G[Sequential Calls]
    E --> H[Transaction]
    F --> I[Response]
    G --> I
    H --> I
```
