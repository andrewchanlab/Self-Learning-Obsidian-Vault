---
title: "2026-12-02 - Flask - Learning Point 113"
tags:
  - learning
  - flask
created: 2026-12-02
---

# CORS in Flask: Why the Browser Blocks Your Fetch and How to Answer It

## English

Cross-Origin Resource Sharing (CORS) is a browser-enforced policy, not a server one. When JavaScript running on https://app.example.com calls fetch('https://api.example.com/users'), the browser first sends a preflight OPTIONS request with an Origin header and an Access-Control-Request-Method header, asking the server whether the actual request is allowed. Flask, by default, answers OPTIONS for any route automatically, but it does not add any CORS headers — so the browser sees a response with no Access-Control-Allow-Origin and refuses to hand the body to your JavaScript. The request reached the server and executed; the browser simply threw the response away. That is why CORS failures look like mysterious network errors while the server logs show a perfectly healthy 200.

The core headers are few. Access-Control-Allow-Origin names which origin may read the response (a single origin, or * which forbids credentials). Access-Control-Allow-Methods lists the verbs allowed on preflight. Access-Control-Allow-Headers lists custom request headers the browser may send. Access-Control-Allow-Credentials: true permits cookies, but then the origin cannot be a wildcard. Access-Control-Max-Age caches the preflight so the browser does not repeat it on every call. A correct response to a preflight is a bare 204 with those headers and no body.

Doing this by hand in Flask means an after_request hook that inspects request.headers.get('Origin'), checks it against an allowlist, and attaches the right headers. That is fragile because it must apply to every route including error handlers and the automatic OPTIONS response, and because a mismatched allowlist silently breaks in production. The common extension flask-cors wraps this: CORS(app, resources={r'/api/*': {'origins': ['https://app.example.com']}}) applies the headers consistently and handles the preflight for you. Configuration is still your responsibility — a wildcard origin with credentials is rejected by the browser, and reflecting any Origin without a check is effectively turning off the same-origin policy for everyone.

A frequent trap is CORS for a same-origin app. If your frontend and API share a domain, you do not need CORS at all; adding a permissive CORS policy then weakens security for no benefit. Another trap is testing with curl, which never sends an Origin header and never enforces CORS, so the endpoint looks fine from the terminal and fails in the browser. The fix is to test with an actual browser fetch, or to reproduce the preflight with curl -X OPTIONS -H 'Origin: ...' -H 'Access-Control-Request-Method: POST' and inspect the response headers.

Finally, remember that CORS is not authentication and not a firewall. It limits what a browser will let a page read from another origin; it does not stop a server-side client, a curl script, or a malicious actor with their own tooling. Your real access control lives in your Flask views — tokens, sessions, and authorization checks. Treat CORS as a browser courtesy layer whose mistakes produce confusing console errors, and always verify it in a browser, not just in a terminal.

## 中文

跨來源資源共享（CORS）是瀏覽器強制執行的政策，不是伺服器的。當 https://app.example.com 上的 JavaScript 呼叫 fetch('https://api.example.com/users')，瀏覽器會先送出一個帶有 Origin 標頭與 Access-Control-Request-Method 標頭的預檢（preflight）OPTIONS 請求，詢問伺服器是否允許真正的請求。Flask 預設會為任何路由自動回應 OPTIONS，但它不會加上任何 CORS 標頭——所以瀏覽器看到一個沒有 Access-Control-Allow-Origin 的回應，就拒絕把內容交給你的 JavaScript。請求其實已經到達伺服器並執行完畢；只是瀏覽器把回應丟掉了。這就是為何 CORS 失敗看起來像神秘的網路錯誤，而伺服器日誌卻顯示一切正常的 200。

核心標頭其實不多。Access-Control-Allow-Origin 指定哪個來源可以讀取回應（單一來源，或用 * 代表萬用，但萬用時不能帶認證）。Access-Control-Allow-Methods 列出預檢允許的動詞。Access-Control-Allow-Headers 列出瀏覽器可送出的自訂請求標頭。Access-Control-Allow-Credentials: true 允許 Cookie，但此時來源不能是萬用字元。Access-Control-Max-Age 會快取預檢結果，避免每次呼叫都重送。對預檢的正確回應是一個乾淨的 204，帶上這些標頭，沒有內容。

在 Flask 裡手動做這件事，就是寫一個 after_request 勾子：檢查 request.headers.get('Origin')、比對允許清單、附上正確標頭。這很脆弱，因為它必須套用到每個路由，包括錯誤處理器與自動的 OPTIONS 回應，而且允許清單一旦對不上，在正式環境會悄悄壞掉。常見的擴充套件 flask-cors 把這件事包起來：CORS(app, resources={r'/api/*': {'origins': ['https://app.example.com']}}) 會一致地套用標頭並替你處理預檢。設定仍然是你的責任——萬用來源加上認證會被瀏覽器拒絕，而無條件反射任何 Origin 等於對所有人關掉了同源政策。

常見的陷阱是為同源應用加 CORS。若你的前端與 API 共用同一個網域，你根本不需要 CORS；此時加上寬鬆的 CORS 政策只會削弱安全性而毫無好處。另一個陷阱是用 curl 測試——curl 從不送 Origin 標頭，也從不執行 CORS，所以從終端機看端點一切正常，在瀏覽器裡卻失敗。解法是用真正的瀏覽器 fetch 測試，或用 curl -X OPTIONS -H 'Origin: ...' -H 'Access-Control-Request-Method: POST' 重現預檢，再檢查回應標頭。

最後要記住：CORS 不是認證，也不是防火牆。它限制的是瀏覽器讓某個頁面讀取另一個來源的內容；它擋不住伺服器端使用者端、curl 指令碼，或帶著自己工具來的惡意行為者。真正的存取控制住在你的 Flask 檢視函式裡——權杖、工作階段、授權檢查。把 CORS 當成瀏覽器的禮貌層，它的錯誤會產生令人困惑的主控臺訊息，而且永遠要在瀏覽器裡驗證，不要只在終端機裡看。

## Key Takeaway

CORS is enforced by the browser after the server responds, so a missing or wrong Access-Control-Allow-Origin header makes a successful request look like a network failure — always test it in a real browser, not curl.

## Related Concepts
- Content Negotiation and the Accept Header
- Content Security Policy and Security Headers in Flask

## Diagram
```mermaid
flowchart TD
    A[JavaScript fetch cross origin] --> B[Browser sends preflight OPTIONS]
    B --> C[Flask auto answers OPTIONS]
    C --> D[No CORS headers added]
    D --> E[Browser blocks response]
    E --> F[Network error in console]
    F --> G[Server logs healthy 200]
    G --> H[Fix with flask cors allowlist]
```
