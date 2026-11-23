---
title: "2026-11-21 - Flask - Learning Point 82"
tags:
  - learning
  - flask
created: 2026-11-21
---

# Streaming Responses: Generators, Chunked Transfer, and the Buffer That Isn't There

## English

Flask can return a response whose body is produced lazily by a Python generator instead of a fully built string. You do this by returning a generator from a view, or by constructing a Response with a generator as its first argument. Werkzeug wraps the generator so that each yield produces a chunk that is written to the WSGI server as it becomes available. This is the mechanism behind Server-Sent Events, progress bars that update live, and large CSV exports that would otherwise sit in memory before the first byte reaches the client.

The critical caveat is buffering. A generator response is only useful if nothing between your code and the client holds the whole body back. The WSGI server itself may buffer, the reverse proxy (Nginx, for example) buffers responses by default unless you disable it for that location, and the client's own stack may buffer. You can hint at the intent with headers: X-Accel-Buffering: no tells Nginx not to buffer, and Content-Type: text/event-stream signals an event stream. But headers are hints, not guarantees — you must test through your actual deployment chain, not just against the dev server.

There is a second trap: the application context. A generator returned from a view is consumed after the view function has returned, by which point Flask has torn down the request and application contexts. Code inside the generator that touches request, session, or g will raise a 'working outside of request context' error. The fix is to capture everything you need — the database connection, the query results, the user ID — before yielding, or to explicitly push a context with app.app_context() around the iteration. This is a common source of confusing runtime errors that only appear when streaming is actually exercised.

Error handling changes shape too. Once you have started sending the response body, the status line and headers are already on the wire; you cannot go back and change a 200 into a 500. If your generator raises halfway through, the client sees a truncated body with no error status. For long streams, you should design for this: emit an in-band error event, close the connection deliberately, or pre-validate everything you can before the first yield. The 'send headers then stream' contract means all the cheap failure checks belong before you start streaming.

Finally, resource lifetime. A generator holds whatever it references alive until it is exhausted or garbage collected. If it holds a database cursor or a file handle, that resource stays open for the duration of the stream, which could be minutes for a slow client. Use try/finally inside the generator to release resources, and be aware that a client disconnecting mid-stream may cause the generator to be closed abruptly. Streaming is a powerful tool, but it moves error handling, context management, and resource cleanup from 'obvious' to 'your responsibility.'

## 中文

Flask 可以回傳一個主體由 Python 生成器（generator）懶式產生嘅回應，而唔係一個砌好嘅字串。做法係喺 view 回傳生成器，或者用生成器做第一個引數去建構 Response。Werkzeug 會包住個生成器，令每次 yield 產生嘅 chunk 一有就寫入 WSGI 伺服器。呢個就係伺服器推送事件（Server-Sent Events）、即時更新嘅進度條，同埋唔想成個檔案擺喺記憶體先出第一個位元組嘅大型 CSV 匯出背後嘅機制。

關鍵警告係緩衝（buffering）。生成器回應只有喺你嘅程式碼同客戶端之間冇任何嘢扣住成個主體先有用。WSGI 伺服器本身可能緩衝，反向代理（例如 Nginx）預設會緩衝回應，除非你喺嗰個 location 關閉，而客戶端自己嘅堆疊都可能緩衝。你可以用標頭提示意圖：X-Accel-Buffering: no 叫 Nginx 唔好緩衝，Content-Type: text/event-stream 表示事件流。但標頭係提示，唔係保證——你要喺真正嘅部署鏈路測試，唔好淨係對住開發伺服器試。

第二個陷阱係應用語境（application context）。由 view 回傳嘅生成器，喺 view 函式回傳之後先被消費，嗰陣 Flask 已經拆咗請求同應用語境。生成器入面接觸 request、session 或 g 嘅程式碼會丟擲「working outside of request context」錯誤。解決方法係喺 yield 之前捕捉所有需要嘅嘢——資料庫連線、查詢結果、使用者 ID——或者喺迭代周圍明確用 app.app_context() 推入語境。呢個係常見嘅混亂執行期錯誤來源，而且只會喺真正串流時先出現。

錯誤處理嘅形態都變咗。一旦開始傳送回應主體，狀態行同標頭已經上咗線；你唔可以返轉頭將 200 改成 500。如果生成器中途拋錯，客戶端會見到截斷嘅主體，冇錯誤狀態。對於長串流，你要為此設計：發出帶內錯誤事件、刻意關閉連線，或者喺第一個 yield 之前預先驗證所有可以驗證嘅嘢。「先送標頭再串流」嘅合約，意味住所有便宜嘅失敗檢查都應該喺開始串流之前做。

最後係資源生命週期。生成器會將佢引用嘅嘢保持存活，直到耗盡或被垃圾回收。如果佢揸住資料庫遊標或檔案控制代碼，嗰個資源會喺整個串流期間保持開啟，對慢客戶端嚟講可能係幾分鐘。喺生成器入面用 try/finally 釋放資源，並要意識到客戶端中途斷線可能令生成器被突然關閉。串流係強大嘅工具，但佢將錯誤處理、語境管理同資源清理由「顯而易見」變成「你嘅責任」。

## Key Takeaway

Generator responses stream only if no layer buffers them, and because the request context is gone by the time the generator runs, you must capture state before the first yield and handle errors in-band.

## Related Concepts
- Server-Sent Events
- WSGI

## Diagram
```mermaid
flowchart TD
    A[View returns generator] --> B[Werkzeug wraps generator]
    B --> C[Each yield becomes a chunk]
    C --> D[WSGI server sends chunk]
    D --> E[Proxy may buffer]
    E --> F[Client may buffer]
    F --> G[Headers hint no buffering]
    G --> H[Test through real deployment]
```
