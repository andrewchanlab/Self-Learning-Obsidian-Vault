---
title: "2026-12-03 - Flask - Learning Point 116"
tags:
  - learning
  - flask
created: 2026-12-03
---

# The Session Interface Is Pluggable: How Flask Decides Where Session Data Lives

## English

Most people treat Flask's session as a fixed feature, but it is actually an interface: Flask talks to a `SessionInterface` object stored on the app, and the default `SecureCookieSessionInterface` just happens to serialize the whole session dict into a signed cookie. The interface contract is small — methods like `open_session`, `save_session`, and `make_null_session` — and once you understand it, you realise that 'Flask sessions' is not one thing but a family of strategies. The cookie backend is stateless and server-free, which is why it scales horizontally without shared storage, but it also means every byte you put in the session travels to the client and back on every request, and the client can read it (it is signed, not encrypted).

The practical consequence is a size and privacy budget. A session holding a user ID and a flash message is fine; a session holding a shopping cart of 200 items will bloat every response and every request header, and some proxies and servers reject oversized headers. Because the cookie is signed with `SECRET_KEY`, rotating that key invalidates every existing session at once — a useful emergency lever, but also a way to log out all your users by accident. The signature protects integrity, not confidentiality, so never store anything in the cookie session that you would not paste into a URL.

Switching to a server-side store means implementing (or installing) a session interface that writes a random session ID into the cookie and keeps the payload in Redis or a database. Now the cookie is tiny, the data never leaves your infrastructure, and you can revoke a session by deleting the server-side record. The cost is a dependency: every request that touches the session does a lookup, and you must decide on expiry, key naming, and what happens when the store is down. That trade-off — stateless and cheap versus stateful and revocable — is the real decision, and Flask leaves it to you on purpose.

You can also mix strategies per request. A `SessionInterface` sees the request before your view runs, so it can choose to open a cookie session for anonymous visitors and a Redis-backed one for logged-in users, or to skip session loading entirely for static asset routes to save a round trip. This is the micro-framework philosophy in miniature: the core defines the seam, and you decide which implementation sits behind it. Reading `SecureCookieSessionInterface` end to end is one of the shortest paths to understanding what a session really is — a dict that survives between requests because something, somewhere, carries it.

## 中文

大部分人當 Flask 嘅 session 係一個固定功能，但其實佢係一個介面：Flask 同一個掛喺 app 上面嘅 `SessionInterface` 物件溝通，而預設嘅 `SecureCookieSessionInterface` 只係碰巧將整個 session dict 序列化入一個有簽名嘅 cookie 度。呢個介面嘅合約好細 — 得 `open_session`、`save_session`、`make_null_session` 幾粒方法 — 一旦你明白呢點，就會發現「Flask session」唔係一樣嘢，而係一family策略。Cookie 後端係無狀態、唔使伺服器儲存，所以可以水平擴展而唔需要共享儲存；但代價係你放落 session 嘅每一個 byte 都會隨住每個 request 來回傳送，而且客戶端睇得到（因為佢係簽名，唔係加密）。

實際後果就係一個大小同私隱嘅預算。Session 入面放個 user ID 同一個 flash message 冇問題；但放一個有 200 件貨嘅購物車，就會令每個 response 同每個 request header 都腫脹，有啲 proxy 同伺服器會直接拒收過大嘅 header。因為 cookie 用 `SECRET_KEY` 簽名，一轉 key 就會即刻令所有現有 session 失效 — 呢個係好好用嘅緊急手段，但亦都係一個唔小心就會登出所有用戶嘅方法。簽名保嘅係完整性，唔係機密性，所以千萬唔好放任何你唔敢貼落 URL 嘅嘢入 cookie session。

轉去伺服器端儲存，即係要實作（或者安裝）一個 session interface：cookie 入面只放一個隨機 session ID，真正嘅資料就放喺 Redis 或者資料庫。咁樣 cookie 好細，資料永遠唔會離開你嘅基建，而且你可以刪咗伺服器端嗰條記錄嚟撤銷 session。代價係多一個依賴：每個掂到 session 嘅 request 都要查一次，你亦要決定過期時間、key 命名、同埋儲存掛咗嗰陣點算。呢個取捨 — 無狀態又便宜，對比有狀態但可撤銷 — 先至係真正嘅決定，而 Flask 係特登留返俾你揀。

你亦可以逐個 request 混合策略。`SessionInterface` 喺你嘅 view 執行之前就已經見到個 request，所以佢可以揀：匿名訪客用 cookie session、已登入用戶用 Redis 後端；或者索性喺靜態資源路由完全跳過 session 載入，慳一個 round trip。呢個就係 micro-framework 哲學嘅縮影：核心定義條縫，你決定邊個實作擺入去。由頭到尾讀一次 `SecureCookieSessionInterface`，係理解「session 究竟係乜」最短嘅路之一 — 佢只係一個 dict，之所以可以跨 request 生存，係因為有啲嘢喺某處幫佢帶住。

## Key Takeaway

Flask's session is a pluggable interface, not a fixed feature; the signed-cookie default trades revocability and privacy for statelessness, and you can swap it without touching your views.

## Related Concepts
- SessionInterface contract
- Server-side session stores

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Open session]
    B --> C{Session interface}
    C --> D[Secure cookie default]
    C --> E[Server side store]
    D --> F[Data signed in cookie]
    E --> G[Data kept in Redis]
    F --> H[Response sent]
    G --> H
    H --> I[Save session]
```
