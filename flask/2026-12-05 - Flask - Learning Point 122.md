---
title: "2026-12-05 - Flask - Learning Point 122"
tags:
  - learning
  - flask
created: 2026-12-05
---

# The Session Object Is a Dict-Like View, Not a Storage Engine

## English

When you write session['user_id'] = 42 in a Flask view, it feels like you are writing to a dictionary. And in a narrow sense you are: flask.session is a SessionMixin subclass of a plain dict, so item assignment, get, pop, and in all behave exactly as you expect. But that dictionary is not where the data lives between requests. It is a scratchpad that Flask serialises at the end of the request and deserialises at the beginning of the next one, with a signature wrapped around it. Understanding that gap between 'dict you mutate' and 'bytes on the wire' explains almost every confusing session bug.

The lifecycle is roughly this. At the start of a request, Flask asks its session interface (by default SecureCookieSessionInterface) to open a session. That interface reads the cookie named by SESSION_COOKIE_NAME, verifies the signature using the app's secret key, and if valid, decodes the payload (by default with itsdangerous, which uses a URL-safe base64 encoding of a JSON blob plus an HMAC signature). The result is placed on the request context as a plain dict-like object. Your view mutates it freely. At the end of the request, after_response callbacks run, Flask asks the interface to save the session: it re-serialises the dict, re-signs it, and sets a Set-Cookie header if (and only if) the session was marked modified.

That 'only if modified' detail is important. Flask tracks a modified flag on the session object; if you never write to it, no cookie is sent, which saves bytes and avoids resetting expiry on every request. But it also means that mutating a nested object in place — session['prefs']['theme'] = 'dark' — will not reliably mark the session as modified, because the outer dict never saw a __setitem__ call. The classic fix is to reassign: prefs = session['prefs']; prefs['theme'] = 'dark'; session['prefs'] = prefs. Or use a mutable-tracking structure, but most projects just reassign and move on. If you have ever wondered why your preference change 'sometimes doesn't stick', this is usually why.

Because the whole session is a cookie, it has hard practical limits. Browsers commonly cap a single cookie around 4 KB; exceed that and the cookie is silently dropped, so the user appears logged out with no error anywhere. This is why sessions are meant for small identifiers (a user id, a CSRF token, a flash message queue), never for large objects or anything secret. The cookie is signed, not encrypted: anyone can base64-decode it and read the contents. If you put a role or a price in the session, treat it as user-supplied input, because a determined user can forge a validly-signed cookie only if they have your secret key — but they can read everything you put there.

Finally, remember the session is per-browser, not per-user. Two tabs share it; a private window does not; a phone and a laptop do not. If you need server-side state that survives cookie loss, cross-device login, or revocation (logging a user out everywhere), the session cookie alone cannot do it — you need a server-side store keyed by an opaque id, which is exactly what the pluggable session interface exists to let you build. The dict-like ergonomics are a convenience layer over a signed blob; keep that mental model and the surprises mostly disappear.

## 中文

當你在 Flask 的 view 裡寫 session['user_id'] = 42，感覺就像在寫一個 dictionary。狹義來說你確實是：flask.session 是一個繼承自普通 dict 的 SessionMixin 子類，所以項目賦值、get、pop、in 全部如你所願。但那個 dictionary 並不是資料在請求之間存放的地方。它只是一個草稿紙：Flask 在請求結束時把它序列化，在下一個請求開始時反序列化，外面再包一層簽名。理解「你改動的 dict」與「實際上線的 bytes」之間的落差，就能解釋幾乎所有令人困惑的 session bug。

生命週期大致如此。請求開始時，Flask 要求它的 session interface（預設是 SecureCookieSessionInterface）開啟一個 session。該 interface 讀取由 SESSION_COOKIE_NAME 指定的 cookie，用 app 的 secret key 驗證簽名，若有效就解碼 payload（預設用 itsdangerous，把 JSON blob 做 URL-safe base64 編碼，再加 HMAC 簽名）。結果以一個 dict-like 物件放在 request context 上。你的 view 自由改動它。請求結束時，after_request 回呼跑完，Flask 要求 interface 儲存 session：重新序列化、重新簽名，並且——只有當 session 被標記為 modified 時——才送出 Set-Cookie header。

「只有 modified 才送」這個細節很重要。Flask 在 session 物件上追蹤一個 modified 旗標；若你從未寫入，就不會送 cookie，省 bytes 又不會每次請求都重置過期時間。但這也意味著：就地改動巢狀物件——session['prefs']['theme'] = 'dark'——不會可靠地把 session 標記為 modified，因為外層 dict 從未收到 __setitem__ 呼叫。經典解法是重新賦值：prefs = session['prefs']; prefs['theme'] = 'dark'; session['prefs'] = prefs。或者用能追蹤變動的結構，但多數專案就是重新賦值了事。如果你曾疑惑為何偏好設定「有時不會存下來」，通常就是這個原因。

因為整個 session 就是一個 cookie，它有很實際的硬限制。瀏覽器一般把單一 cookie 上限設在 4 KB 左右；超過就被默默丟棄，使用者看起來就像登出了，而且任何地方都不會報錯。這就是為什麼 session 只該放小型識別碼（user id、CSRF token、flash message 佇列），絕不該放大型物件或任何機密。這個 cookie 是簽名，不是加密：任何人都能 base64 解碼看內容。若你把角色或價格放進 session，就要當成使用者輸入來對待——除非對方握有你的 secret key，否則無法偽造有效簽名，但他們可以讀到你放進去的一切。

最後，記得 session 是「每個瀏覽器」而非「每個使用者」。兩個分頁共用它；無痕視窗不共用；手機與筆電不共用。若你需要能承受 cookie 遺失、跨裝置登入或撤銷（讓使用者在所有地方登出）的伺服器端狀態，單靠 session cookie 做不到——你需要一個以不透明 id 為鍵的伺服器端儲存，而這正是可插拔 session interface 存在的目的。dict-like 的順手只是簽名 blob 外面的一層便利；守住這個心智模型，意外就大致消失。

## Key Takeaway

flask.session is a signed, serialised cookie you mutate like a dict — small, readable, not encrypted, and only re-sent when marked modified.

## Related Concepts
- Cookies, Domains, and Paths: The Scope Rules That Break Login
- The Session Interface Is Pluggable: How Flask Decides Where Session Data Lives

## Diagram
```mermaid
flowchart TD
    A[Request starts] --> B[Interface reads cookie]
    B --> C[Verify signature]
    C --> D[Decode payload to dict]
    D --> E[View mutates session]
    E --> F[Modified flag tracked]
    F --> G[Save reserialise resign]
    G --> H[Set Cookie if modified]
```
