---
title: "2026-11-24 - NestJS - Learning Point 89"
tags:
  - learning
  - nestjs
created: 2026-11-24
---

# Cookie and Session State: Where NestJS Stops and Express Begins

## English

NestJS has no opinion about cookies. Its HTTP adapter hands you the raw Express or Fastify request, and cookies arrive as an unparsed header string unless something parses them. That is why the documentation tells you to install `cookie-parser` and register it as global middleware (`app.use(cookieParser(secret))` in `main.ts`, or via `configure(consumer)` in a module implementing `NestModule`). Once registered, `req.cookies` holds plain values and `req.signedCookies` holds values whose HMAC signature was verified with the secret you passed. A signed cookie is not encrypted — anyone can read it — but the signature lets the server detect tampering, which is why the classic `express-session` pattern uses a signed session ID cookie while the actual session data lives server-side.

Sessions are the same story. NestJS does not ship a session store; you wire `express-session` (or `fastify-secure-session`) as middleware and then reach the session through the request object. Because NestJS's request-scoped providers are the idiomatic way to inject request data into services, a common pattern is a small request-scoped provider that reads `req.session` and exposes a typed interface, so your services never touch the raw object. The trade-off is real: request-scoped providers are instantiated per request, which means the container cannot reuse them, so keep them thin and lean on singleton services for the actual work.

The security defaults matter more than the plumbing. A session cookie should be `HttpOnly` (JavaScript cannot read it, blunting XSS token theft), `Secure` in production (only sent over HTTPS), and `SameSite=Lax` or `Strict` to blunt cross-site request forgery. If you rely on `SameSite=None` for a cross-origin frontend, you must also add CSRF protection, because `None` reopens the door that `Lax` closes. NestJS's `@nestjs/passport` strategies often default to bearer tokens rather than cookies, so if you are building a browser-facing app with cookie auth you are deliberately choosing a different threat model: CSRF becomes your problem, and XSS becomes less catastrophic.

A concrete mental model: think of the cookie as a claim ticket and the session store as the cloakroom. The ticket is small, signed so the cloakroom can tell a forgery from a real ticket, and useless on its own. NestJS gives you the coat-check counter (the middleware hook and the request object) but not the cloakroom (the store). Redis, a database table, or an in-memory map are all valid cloakrooms, each with different durability and scaling properties — an in-memory store dies with the process and does not survive a second instance behind a load balancer, which is exactly the mistake that bites teams the first time they scale horizontally.

Finally, stateless tokens and server sessions are not mutually exclusive. Many NestJS apps use short-lived JWT access tokens for API calls plus a long-lived, `HttpOnly`, `SameSite` refresh cookie that hits a dedicated refresh endpoint. The access token keeps the hot path stateless (no store lookup per request), while the refresh cookie gives you revocability: delete the session record server-side and the refresh fails even though the old access token is still technically valid until it expires. That expiry window is the price you pay for statelessness, and choosing it is a design decision, not a framework one.

## 中文

NestJS 對 cookie 本身沒有既定立場。它的 HTTP 適配器把原始的 Express 或 Fastify request 交給你，除非有東西去解析，否則 cookie 只是一條未解析的 header 字串。這就是為何官方文件叫你安裝 `cookie-parser` 並註冊為全域 middleware（在 `main.ts` 呼叫 `app.use(cookieParser(secret))`，或在實作 `NestModule` 的模組裡用 `configure(consumer)`）。註冊之後，`req.cookies` 存的是明文值，`req.signedCookies` 存的是用你傳入的 secret 驗證過 HMAC 簽章的值。簽章 cookie 並沒有加密——任何人都讀得到——但簽章讓伺服器能偵測竄改，這正是經典 `express-session` 模式的做法：用一個簽章過的 session ID cookie，而真正的 session 資料留在伺服器端。

Session 也是同一回事。NestJS 不自帶 session store；你要把 `express-session`（或 `fastify-secure-session`）當 middleware 接上，然後透過 request 物件取得 session。由於 NestJS 的 request-scoped provider 是把請求資料注入 service 的慣用手法，常見做法是寫一個很薄的 request-scoped provider，讀取 `req.session` 並對外暴露具型別的介面，讓你的 service 永遠不用碰原始物件。代價很實在：request-scoped provider 每個請求都要重新實例化，容器無法重用，所以要保持它很薄，真正的工作交給 singleton service。

安全預設值比接線本身更重要。session cookie 應該設定 `HttpOnly`（JavaScript 讀不到，削弱 XSS 竊取 token 的威力）、在正式環境設定 `Secure`（只經 HTTPS 傳送），以及 `SameSite=Lax` 或 `Strict` 來削弱跨站請求偽造。如果你為了跨來源前端而用 `SameSite=None`，就必須另外加上 CSRF 防護，因為 `None` 會把 `Lax` 關上的門重新打開。NestJS 的 `@nestjs/passport` 策略常常預設用 bearer token 而非 cookie，所以如果你在做瀏覽器端的 cookie 認證，你是刻意選了另一套威脅模型：CSRF 變成你的問題，而 XSS 的破壞力反而沒那麼致命。

一個具體的心智模型：把 cookie 想成寄物櫃的號碼牌，session store 想成寄物間。號碼牌很小、有簽章讓寄物間分辨真偽，單獨一張毫無用處。NestJS 給你寄物櫃檯（middleware 掛鉤與 request 物件），但不給你寄物間（store）。Redis、資料庫表、或記憶體內的 map 都是合法的寄物間，各有不同的持久性與擴展特性——記憶體 store 會隨進程死亡，也撐不過負載平衡器後面的第二個實例，而這正是團隊第一次水平擴展時踩到的坑。

最後，無狀態 token 與伺服器 session 並非互斥。很多 NestJS 應用用短命的 JWT access token 處理 API 呼叫，再加上一個長命、`HttpOnly`、`SameSite` 的 refresh cookie 去打專門的 refresh 端點。access token 讓熱路徑保持無狀態（每個請求不用查 store），refresh cookie 則給你撤銷能力：在伺服器端刪掉 session 紀錄，即使舊的 access token 名義上還沒過期，refresh 也會失敗。那段到期前的空窗，就是無狀態的代價，而選擇它是一個設計決定，不是框架的決定。

## Key Takeaway

NestJS gives you the hook for cookies and sessions but not the store, so you must consciously choose signed cookies, a session backend, and the CSRF/XSS trade-offs that come with cookie-based auth.

## Related Concepts
- Cookie-parser middleware
- CSRF protection

## Diagram
```mermaid
flowchart TD
    A[HTTP Request] --> B[Express Adapter]
    B --> C[Raw Cookie Header]
    C --> D[cookie parser middleware]
    D --> E[req cookies and signedCookies]
    E --> F[express session middleware]
    F --> G[Server Side Session Store]
    G --> H[Request Scoped Provider]
```
