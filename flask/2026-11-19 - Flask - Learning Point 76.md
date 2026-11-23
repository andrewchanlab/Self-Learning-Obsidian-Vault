---
title: "2026-11-19 - Flask - Learning Point 76"
tags:
  - learning
  - flask
created: 2026-11-19
---

# Error Handlers That Do Not Swallow Bugs: Distinguishing 404, 500, and Programming Errors

## English

Flask lets you register error handlers with `@app.errorhandler(SomeException)`, and the temptation is to register a catch-all for `Exception` so users never see a stack trace. That instinct is right for production but wrong for debugging, and it hides a crucial distinction: an HTTP error (like a 404 or 403) is a normal, expected outcome that you want to render nicely; an unhandled exception (like a `KeyError` from a typo) is a bug that you want to surface loudly in development and log with full context in production. Flask's built-in `HTTPException` class covers the first category — `abort(404)` raises an `HTTPException` subclass, and a handler for `HTTPException` catches all of them. The second category is everything else, and Flask's default behavior is to let it propagate: in debug mode you get the interactive debugger, in production you get a plain 500 page and a traceback in the log. Overriding that default with a catch-all handler is fine, but only if you preserve the logging.

The pattern that works is two handlers, not one. Register `@app.errorhandler(HTTPException)` to render a nice page for 4xx and 5xx HTTP errors, using `error.code` and `error.description` to fill the template. Register `@app.errorhandler(Exception)` as a last resort that logs the exception with `app.logger.exception(...)` (which includes the traceback) and then returns a generic 500 page. The critical detail is that the `Exception` handler must call `app.logger.exception` before returning — otherwise you have silently swallowed the bug and your only evidence is a user complaint. Many production incidents are prolonged because a catch-all handler returned a friendly page and nobody noticed the errors piling up in the absence of logs.

A second subtlety: `HTTPException` handlers and `Exception` handlers are dispatched from the same error-handling path in `Flask.handle_user_exception()` (with `handle_http_exception()` resolving the HTTP-specific case), and `after_request` hooks run for both. If you register an `after_request` that adds security headers, it will run on error responses too — which is usually what you want, but it means an error handler that returns a bare string can end up with headers you did not intend. Always return a proper `Response` object (or a `(body, status, headers)` tuple) from error handlers so the response pipeline behaves predictably. Returning a plain string from an error handler gives you a 200 status by default, which is a classic bug: the error page renders, but the HTTP status says success, and monitoring tools never notice.

A third subtlety is that `abort()` inside an error handler is a trap. If your `HTTPException` handler calls `abort(500)` when it cannot render the template, you can end up in a recursive loop that Flask will eventually stop, but the error messages are confusing. The safer pattern is to have a minimal fallback: if template rendering fails, return a static string with the correct status code. Similarly, `abort()` inside a `before_request` hook raises before the view runs, and the handler still fires — that is fine, but and note that `request.endpoint` is already set to the matched endpoint (it is `None` only when no route matched at all), so endpoint-dependent handler logic is safe here.

A concrete debugging recipe: in development, do not register the `Exception` handler at all — let Flask's debug mode show the interactive debugger. In production, register it, log with `app.logger.exception`, and include a request ID in both the log line and the response body so you can correlate a user complaint with a specific log entry. The request ID can be generated in a `before_request` hook and stored on `g`, then attached to the error page. This turns a generic 500 into a traceable incident, and it is the difference between "the site is broken" and "here is exactly what happened at 14:32:07 for user session abc123".

## 中文

Flask 讓你用 `@app.errorhandler(SomeException)` 註冊錯誤處理器，誘惑在於為 `Exception` 註冊一個萬用攔截器，讓使用者永遠看不到 stack trace。這個直覺在生產環境是對的，在除錯時卻是錯的，而且它掩蓋了一個關鍵區別：HTTP 錯誤（如 404 或 403）是正常、預期的結果，你想把它漂亮地呈現；未處理的例外（如打錯字造成的 `KeyError`）是 bug，你想在開發時大聲浮現、在生產時連同完整上下文記錄。Flask 內建的 `HTTPException` 類別涵蓋第一類——`abort(404)` 會拋出 `HTTPException` 的子類，而為 `HTTPException` 註冊的處理器會攔截全部。第二類是其他所有例外，Flask 的預設行為是讓它往上拋：除錯模式給你互動式除錯器，生產環境給你樸素的 500 頁面與日誌中的 traceback。用萬用處理器覆寫這個預設沒問題，但前提是你保留記錄。

行得通的模式是兩個處理器，不是一個。註冊 `@app.errorhandler(HTTPException)` 為 4xx 與 5xx HTTP 錯誤呈現漂亮頁面，用 `error.code` 與 `error.description` 填模板。註冊 `@app.errorhandler(Exception)` 作為最後防線，先用 `app.logger.exception(...)`（會包含 traceback）記錄例外，再回傳通用 500 頁面。關鍵細節是：`Exception` 處理器必須在回傳前呼叫 `app.logger.exception`——否則你就默默吞掉了 bug，唯一的證據只剩使用者抱怨。許多生產事故之所以拖很久，就是因為萬用處理器回傳了友善頁面，而沒有人注意到錯誤在缺乏日誌的情況下不斷累積。

第二個微妙點：`HTTPException` 處理器與 `Exception` 處理器是從同一條錯誤處理路徑（`Flask.handle_user_exception()`，其中 `handle_http_exception()` 處理 HTTP 專屬情況）分派的，而 `after_request` hook 對兩者都會執行。若你註冊了一個加安全標頭的 `after_request`，它也會跑在錯誤回應上——這通常正是你要的，但也意味著回傳裸字串的錯誤處理器可能被加上你沒預期的標頭。永遠從錯誤處理器回傳完整的 `Response` 物件（或 `(body, status, headers)` 元組），讓回應管線行為可預測。從錯誤處理器回傳純字串預設會給你 200 狀態，這是經典 bug：錯誤頁面渲染了，但 HTTP 狀態說成功，監控工具永遠不會察覺。

第三個微妙點：在錯誤處理器裡呼叫 `abort()` 是個陷阱。若你的 `HTTPException` 處理器在無法渲染模板時呼叫 `abort(500)`，可能陷入遞迴迴圈，Flask 最終會停下來，但錯誤訊息令人困惑。更安全的模式是準備最小備援：若模板渲染失敗，回傳帶正確狀態碼的靜態字串。同樣地，在 `before_request` hook 裡呼叫 `abort()` 會在 view 執行前拋出，處理器仍會觸發——這沒問題，但要注意此時 `request.endpoint` 已經是配對到的端點（只有完全沒有路由配對時才會是 `None`），所以依賴端點的處理器邏輯在這裡是安全的。

具體除錯處方：開發時乾脆不要註冊 `Exception` 處理器——讓 Flask 除錯模式顯示互動式除錯器。生產時註冊它，用 `app.logger.exception` 記錄，並在日誌行與回應 body 裡都放入 request ID，讓你能把使用者抱怨對應到特定日誌條目。request ID 可在 `before_request` hook 產生並存在 `g` 上，再附加到錯誤頁面。這把通用 500 變成可追蹤的事故，也是「網站壞了」與「這是 14:32:07 對 session abc123 使用者發生的確切情況」之間的差別。

## Key Takeaway

Separate HTTPException handlers from Exception handlers, always log before returning a 500, and return real Response objects so status codes and headers stay honest.

## Related Concepts
- HTTPException and abort
- app.logger.exception and traceback logging

## Diagram
```mermaid
flowchart TD
    A[Request raises error] --> B{Is it HTTPException}
    B -->|yes| C[HTTPException handler]
    C --> D[Render nice page using code and description]
    B -->|no| E[Exception handler last resort]
    E --> F[Call app logger exception to log traceback]
    F --> G[Return generic 500 page]
    D --> H[Response sent]
    G --> H
```
