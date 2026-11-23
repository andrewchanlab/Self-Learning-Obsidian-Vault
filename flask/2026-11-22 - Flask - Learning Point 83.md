---
title: "2026-11-22 - Flask - Learning Point 83"
tags:
  - learning
  - flask
created: 2026-11-22
---

# HTTP Methods, Method Not Allowed, and the 405 You Never Debugged

## English

Every Flask route declares a set of HTTP methods — the verbs that describe intent: GET means 'give me a representation', POST means 'here is data, act on it', PUT and PATCH mean 'replace or partially update', DELETE means 'remove it', and HEAD and OPTIONS are the quiet ones that browsers and proxies send on your behalf. If you write @app.route("/thing") with no methods argument, Flask registers GET, HEAD, and OPTIONS only. A form that POSTs to that URL gets a 405 Method Not Allowed, not a 404 — a crucial distinction: 404 says 'no such resource', 405 says 'this resource exists but not for that verb'. The response to a 405 should include an Allow header listing the verbs that are legal, and Flask does this for you automatically. When you see a 405 in the wild, the first thing to check is the methods= list on the route, and the second is whether a proxy or load balancer rewrote the request.

A subtle trap is that HEAD is implicitly supported wherever GET is: Flask (via Werkzeug) runs your view and then throws away the body, keeping the headers. That means a HEAD request to an expensive endpoint still does all the expensive work — it just does not send the bytes back. If you have a route that generates a large PDF, a HEAD probe from a monitoring system will cost you the same CPU as a full GET. Similarly, OPTIONS is answered automatically with an Allow header, which is what makes CORS preflight requests work: the browser sends OPTIONS first, checks the Allow and Access-Control-* headers, and only then sends the real request. If your CORS setup is broken, the preflight OPTIONS request is where you will see it fail in the browser's network tab.

Method semantics also affect caching and idempotency. GET, HEAD, PUT, and DELETE are supposed to be idempotent — calling them twice should leave the server in the same state as calling them once — while POST is not. Flask does not enforce any of this; it is a contract you keep. A common bug is building a 'delete' endpoint as a GET link in an email, so that a mail scanner prefetching links silently deletes records. The fix is to make state-changing actions POST (or DELETE) and to require a CSRF token, which is exactly why Flask-WTF exists.

You can also register the same view for multiple methods and branch inside it, which is idiomatic for small apps: @app.route("/item/<int:id>", methods=["GET", "PUT", "DELETE"]) and then look at request.method. For larger apps this branching gets ugly fast, which is why MethodView exists — it dispatches by verb automatically. But even with MethodView, remember that the method list is fixed at import time when the URL map is built, so adding a verb later means redeploying.

Finally, method handling interacts with redirects. A 301 or 302 redirect after a POST will cause the browser to re-issue the request as a GET to the new URL, which is why the Post/Redirect/Get pattern exists: after a successful form submission, redirect to a GET page so that hitting refresh does not resubmit the form. Flask's redirect() and url_for() make this a two-line pattern, but forgetting it is one of the most common sources of duplicate orders and duplicate rows in a database.

## 中文

每個 Flask 路由都會宣告一組 HTTP 方法——也就是描述意圖的動詞：GET 代表「給我一份表示」，POST 代表「這是資料，對它採取動作」，PUT 與 PATCH 代表「取代或部分更新」，DELETE 代表「移除它」，而 HEAD 與 OPTIONS 則是安靜的那兩個，由瀏覽器與代理幫你送出。如果你寫 @app.route("/thing") 而不加 methods 參數，Flask 只會註冊 GET、HEAD 與 OPTIONS。一個對該 URL 發出 POST 的表單會拿到 405 Method Not Allowed，而不是 404——這個區別至關重要：404 說「沒有這個資源」，405 說「資源存在，但不接受這個動詞」。405 的回應應該附上 Allow 標頭列出合法動詞，而 Flask 會自動幫你做這件事。在真實世界看到 405，第一件事是檢查路由上的 methods= 清單，第二件事是檢查是否有代理或負載平衡器改寫了請求。

一個微妙的陷阱是：凡是支援 GET 的地方都隱含支援 HEAD。Flask（透過 Werkzeug）會執行你的檢視函式，然後丟掉主體、只保留標頭。這意味著對一個昂貴端點發出 HEAD 請求，仍然會做完所有昂貴的工作——只是不把位元組送回去。如果你有路由要產生大型 PDF，監控系統的一次 HEAD 探測會花掉跟完整 GET 一樣的 CPU。同樣地，OPTIONS 會自動以 Allow 標頭回應，這正是 CORS 預檢請求能運作的關鍵：瀏覽器先送 OPTIONS，檢查 Allow 與 Access-Control-* 標頭，然後才送出真正的請求。如果你的 CORS 設定壞了，預檢的 OPTIONS 請求就是你在瀏覽器網路面板裡看到失敗的地方。

方法語意也影響快取與冪等性。GET、HEAD、PUT 與 DELETE 理應是冪等的——呼叫兩次對伺服器狀態的影響應該與呼叫一次相同——而 POST 不是。Flask 完全不強制這些，它是一份你自己遵守的契約。常見的錯誤是把「刪除」端點做成電子郵件裡的 GET 連結，結果郵件掃描器預取連結時就悄悄刪掉了紀錄。修正方式是讓會改變狀態的動作走 POST（或 DELETE），並要求 CSRF 權杖，這正是 Flask-WTF 存在的原因。

你也可以把同一個檢視函式註冊給多個方法，並在裡面分支，這對小型應用很道地：@app.route("/item/<int:id>", methods=["GET", "PUT", "DELETE"])，然後看 request.method。對較大的應用，這種分支很快會變醜，這正是 MethodView 存在的原因——它會依動詞自動分派。但即使使用 MethodView，也要記得方法清單是在 import 時、URL 地圖建立時就固定的，所以之後要新增動詞就意味著要重新部署。

最後，方法處理會與重導向互動。POST 之後的 301 或 302 重導向，會讓瀏覽器以 GET 重新向新 URL 發出請求，這就是 Post/Redirect/Get 模式存在的原因：表單成功送出後，重導向到一個 GET 頁面，這樣按重新整理就不會重送表單。Flask 的 redirect() 與 url_for() 讓這件事只要兩行，但忘記它卻是重複訂單與資料庫重複列最常見的來源之一。

## Key Takeaway

HTTP verbs are a contract, not decoration — declaring the right methods, returning 405 with Allow, and using Post/Redirect/Get prevents a whole class of production bugs.

## Related Concepts
- HTTP method semantics and idempotency
- Post/Redirect/Get pattern

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Route Found}
    B -->|No| C[404 Not Found]
    B -->|Yes| D{Method Allowed}
    D -->|No| E[405 Method Not Allowed]
    E --> F[Allow Header Lists Verbs]
    D -->|Yes| G[Run View]
    G --> H[Return Response]
    D -->|OPTIONS| F
    D -->|HEAD| G
```
