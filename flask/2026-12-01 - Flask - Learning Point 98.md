---
title: "2026-12-01 - Flask - Learning Point 98"
tags:
  - learning
  - flask
created: 2026-12-01
---

# Error Pages for Humans and Machines: Content Negotiation on Failure

## English

Most Flask tutorials treat error handling as a single function that returns a friendly HTML page. In reality, a 404 means different things to a browser, a JavaScript fetch() call, and a mobile client. When you register an error handler with @app.errorhandler(404), Flask calls it with the HTTPException instance, and you decide the body. The interesting question is: which body? A browser hitting /orders/999 wants a styled page with navigation. A fetch() call wants JSON so the client can branch on a code. You can inspect request.accept_mimetypes and pick a branch — if the best match is application/json, return jsonify(error=..., message=...), otherwise render_template('404.html'). This is the same content negotiation you would do on a successful route, applied to the failure path. The pitfall is that any handler you write must not itself raise; if your 404 handler throws, Flask falls back to a bare 500 and you lose the original diagnosis.

A second trap is that error handlers are registered per-application or per-blueprint, and blueprint handlers only fire for requests that were routed to that blueprint. A 404 for an unmatched URL never reached any blueprint, so only the app-level handler runs. If you rely on a blueprint handler to shape JSON errors, unmatched routes will silently return HTML. The reliable pattern is to register a JSON error handler at the app level when the app is API-first, and to keep HTML error pages in a blueprint only if the app is HTML-first with an API sidecar.

There is also a distinction between HTTPException subclasses (404, 403, 405) and unhandled Python exceptions (500). The former are part of normal control flow — they carry a code, a description, and optionally a response. The latter are bugs. Registering a handler for Exception catches both unless you re-raise, which is why many teams register only for HTTPException and let bugs bubble to a 500 handler that logs a full traceback and returns a generic message. That way a KeyError in your code never leaks a stack trace to a user, but does reach your logs.

Finally, consider what error responses look like across a proxy. If Nginx intercepts a 502 because Gunicorn is down, your Flask error handler never runs, and the client sees Nginx's HTML. If you serve an API, you may want proxy_intercept_errors off or a custom error_page directive so clients see JSON even when the app is unreachable. The lesson: error handling is a contract that spans your app, your proxy, and your client — design all three together.

## 中文

大部分 Flask 教學都把錯誤處理當成「一個函式回傳一張友善的 HTML 頁面」。實際上，一個 404 對瀏覽器、對 JavaScript 的 fetch() 呼叫、對手機客戶端，意義完全不同。當你用 @app.errorhandler(404) 註冊處理器，Flask 會把 HTTPException 實例傳進來，由你決定回應內容。真正的問題是：哪一種內容？瀏覽器打開 /orders/999 想要有導覽列的漂亮頁面；fetch() 呼叫則想要 JSON，方便客戶端按錯誤碼分支。你可以檢查 request.accept_mimetypes 再決定：若最佳匹配是 application/json 就回 jsonify(error=..., message=...)，否則 render_template('404.html')。這跟成功路由上的內容協商是同一件事，只是套用在失敗路徑上。陷阱是：你寫的處理器本身不能再拋錯；若 404 處理器自己爆掉，Flask 會退回一個光禿禿的 500，你連原本的診斷線索都丟了。

第二個陷阱是：錯誤處理器可以註冊在應用層或藍圖層，而藍圖的處理器只對「被路由到該藍圖」的請求生效。一個沒對上任何 URL 規則的 404 根本沒進到任何藍圖，所以只有應用層處理器會跑。如果你靠藍圖處理器來產生 JSON 錯誤，未匹配的路由會默默回傳 HTML。可靠的做法是：API 優先的應用就把 JSON 錯誤處理器註冊在應用層；HTML 優先、API 只是附屬時，才把 HTML 錯誤頁放在藍圖裡。

還要區分 HTTPException 子類（404、403、405）與未捕捉的 Python 例外（500）。前者是正常控制流的一部分——它帶有狀態碼、描述，選擇性地帶一個 response。後者是 bug。若你註冊 Exception 的處理器，兩者都會被攔到，除非你重新拋出；這就是為什麼許多團隊只針對 HTTPException 註冊，讓 bug 冒泡到一個 500 處理器，由它記錄完整 traceback 並回傳通用訊息。這樣程式裡的 KeyError 不會把堆疊追蹤洩漏給使用者，但一定會進到你的日誌。

最後想想錯誤回應經過代理之後長什麼樣。如果 Nginx 因為 Gunicorn 掛了而直接攔截出 502，你的 Flask 錯誤處理器根本不會執行，客戶端看到的是 Nginx 的 HTML。若你在做 API，可能要關掉 proxy_intercept_errors，或用自訂的 error_page 指令，讓應用不可達時客戶端仍拿到 JSON。結論是：錯誤處理是一份橫跨應用、代理、客戶端的契約，三者要一起設計。

## Key Takeaway

Design error responses with the same content negotiation and layering discipline as success responses, remembering that handlers only fire for requests that actually reach them.

## Related Concepts
- Content negotiation
- HTTPException

## Diagram
```mermaid
flowchart TD
    A[Request fails] --> B[Flask finds handler]
    B --> C[App level handler]
    B --> D[Blueprint handler]
    C --> E[Inspect accept mimetypes]
    D --> E
    E --> F[Return JSON body]
    E --> G[Return HTML page]
    F --> H[Client branches on code]
    G --> H
    C --> I[Handler must not raise]
```
