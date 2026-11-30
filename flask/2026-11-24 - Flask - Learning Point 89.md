---
title: "2026-11-24 - Flask - Learning Point 89"
tags:
  - learning
  - flask
created: 2026-11-24
---

# Automatic OPTIONS and HEAD: The Methods Flask Implements For You

## English

When you write @app.route('/items', methods=['GET', 'POST']), you are not declaring the complete set of methods that URL will answer. Flask (via Werkzeug's routing layer) automatically adds OPTIONS to every rule, and automatically adds HEAD whenever GET is present. This is not a convenience hack; it is required by HTTP. The OPTIONS method exists so a client can ask the server which methods a resource supports, and the response carries an Allow header listing them. HEAD is defined as GET with the body stripped, so a client can check whether a resource changed (via Content-Length, ETag, or Last-Modified) without downloading it. If you had to remember to add these yourself, half the web would be broken for caches and crawlers.

A practical consequence: if you write a route with methods=['POST'] only, Flask will still answer OPTIONS on that URL, but a GET to it produces 405 Method Not Allowed, and the 405 response will include an Allow header naming the methods that are legal. That Allow header is generated from the rule's method set, which is why you should trust it when debugging 'why is my client getting 405?' questions — it tells you what the route actually registered, not what you thought you registered. If you see OPTIONS in that list, that is Flask doing the right thing.

HEAD handling is subtler than it looks. Flask does not call your view function twice or write a separate HEAD handler; it runs your normal GET handler, builds the full response, and then Werkzeug's response layer discards the body before it hits the wire. That means any side effects in your GET handler — incrementing a view counter, logging, triggering a cache refresh — happen on HEAD requests too. Usually that is fine, but if you have a GET endpoint that is expensive or has side effects, HEAD is not a free probe. Conversely, if your GET handler streams a large file, a HEAD request still goes through your generator setup, though the body is dropped.

You can override the automatic behaviour. Passing provide_automatic_options=False to @app.route disables the automatic OPTIONS rule, which is useful if you want to write your own OPTIONS handler with custom CORS headers or a specific Allow list. You can also register a view explicitly for HEAD if you want different behaviour from GET, though this is rare and easy to get wrong. For most applications, the right move is to leave the defaults alone and remember that they exist, because they are exactly the behaviour that well-behaved HTTP clients, CDNs, and link checkers expect.

The mental model: a Flask route is not 'the function I wrote'. It is a rule with a set of methods, and Flask quietly completes that set to satisfy the HTTP specification. When something behaves unexpectedly around OPTIONS or HEAD, the answer is almost always in the rule's method set, not in your view code.

## 中文

當你寫 @app.route('/items', methods=['GET', 'POST']) 時，你其實並不是在宣告這個 URL 會回應的完整方法集合。Flask（透過 Werkzeug 的路由層）會自動為每條規則加上 OPTIONS，並且只要規則有 GET，就自動加上 HEAD。這不是甚麼方便用的取巧手法，而是 HTTP 規範要求。OPTIONS 方法存在的目的，是讓客戶端可以問伺服器某個資源支援哪些方法，而回應會帶一個 Allow 標頭列出它們。HEAD 的定義就是「GET 但去掉 body」，讓客戶端可以在不下載內容的情況下，透過 Content-Length、ETag 或 Last-Modified 判斷資源有沒有變。如果要你自己記得加這兩個，半個網絡都會對快取和爬蟲壞掉。

一個實際後果是：如果你只寫 methods=['POST'] 的路由，Flask 仍然會回應那個 URL 的 OPTIONS，但對它發 GET 會得到 405 Method Not Allowed，而這個 405 回應會附上 Allow 標頭，列出合法的方法。那個 Allow 標頭是根據規則的方法集合產生的，所以當你debug「為甚麼客戶端收到 405？」時，應該信它——它告訴你路由實際註冊了甚麼，而不是你以為自己註冊了甚麼。如果你在清單裡看到 OPTIONS，那是 Flask 做對了事。

HEAD 的處理比表面看來更微妙。Flask 不會把你的 view function 呼叫兩次，也不會另外寫一個 HEAD handler；它會執行你正常的 GET handler，建好完整回應，然後 Werkzeug 的回應層在資料送出前丟掉 body。意思是：你 GET handler 裡的任何副作用——遞增瀏覽次數、寫 log、觸發快取刷新——在 HEAD 請求時一樣會發生。通常這沒問題，但如果你的 GET endpoint 很貴或有副作用，HEAD 就不是免費的探測。反過來說，如果你的 GET handler 串流一個大檔案，HEAD 請求仍然會走到你的 generator 設定，只是 body 被丟掉。

你可以覆寫這個自動行為。在 @app.route 傳 provide_automatic_options=False 可以關掉自動 OPTIONS 規則，如果你想自己寫一個帶自訂 CORS 標頭或特定 Allow 清單的 OPTIONS handler，這就有用。你也可以明確為 HEAD 註冊一個 view，讓它跟 GET 行為不同，但這很罕見也很容易出錯。對大多數應用來說，正確做法是保留預設值，並記住它們存在，因為這正是行為良好的 HTTP 客戶端、CDN 和連結檢查器所期望的。

心智模型是：一條 Flask 路由不是「我寫的那個函數」，而是一條規則加一組方法，而 Flask 會悄悄補齊那組方法以符合 HTTP 規範。當 OPTIONS 或 HEAD 附近出現意外行為時，答案幾乎總在規則的方法集合裡，而不在你的 view 程式碼裡。

## Key Takeaway

Flask silently adds OPTIONS and HEAD to your routes to satisfy HTTP; the Allow header on a 405 tells you what was actually registered.

## Related Concepts
- Werkzeug routing rules
- HTTP method semantics

## Diagram
```mermaid
flowchart TD
    A[Client sends request] --> B{Route registered methods}
    B -->|GET present| C[Flask adds HEAD automatically]
    B -->|any rule| D[Flask adds OPTIONS automatically]
    C --> E[GET handler runs builds full response]
    E --> F[Werkzeug strips body for HEAD]
    D --> G[Allow header lists all methods]
    B -->|method not allowed| H[405 response includes Allow header]
```
