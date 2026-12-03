---
title: "2026-12-02 - NestJS - Learning Point 113"
tags:
  - learning
  - nestjs
created: 2026-12-02
---

# Serving a NestJS App From a Subdirectory: Global Prefixes, Mount Points and Proxy Awareness

## English

Most NestJS apps assume they own the root of a host: `/users`, `/orders`, `/health`. In reality, an app often lives behind a reverse proxy or an API gateway that mounts it at `/api/v2/payments`, and the code inside the container has no idea. NestJS gives you two knobs for this. `app.setGlobalPrefix('api')` prepends a string to every route the framework registers, so `@Get('users')` becomes `/api/users`. That is a routing concern handled at boot, not a rewrite of your controllers. The second knob is more subtle: Express supports `app.use('/mount', subApp)` and NestJS's Express adapter exposes the underlying instance, so you can mount the whole Nest app under a path. The trade-off is that `setGlobalPrefix` is visible to the framework (Swagger, route introspection, versioning) while a raw mount is invisible — the framework still thinks it lives at the root, which can confuse generated docs and links.

The real trap is what happens to the request URL as seen by your handlers. When a proxy forwards `/api/users`, it may or may not strip the prefix before passing it upstream. If it strips, your app sees `/users` and everything is fine. If it does not, your app sees `/api/users` and your route `/users` will not match unless you set the prefix. Worse, `req.url` and `req.originalUrl` diverge: `req.url` is the path the router matched against, `req.originalUrl` is what the client actually sent. Logging `req.url` behind a proxy can hide the true public path, making debugging confusing.

A related issue is `X-Forwarded-*` headers. When Express sits behind a proxy, `req.ip` will be the proxy's address unless you tell Express to trust the proxy via `app.set('trust proxy', ...)`. NestJS exposes the Express instance through `app.getHttpAdapter().getInstance()`, so you can call that setter yourself. Without it, rate limiting keyed on IP, audit logs, and geo lookups all see the load balancer instead of the client. The same applies to `req.protocol`, which will read `http` even when the client used `https`, breaking cookie `Secure` flags and absolute URL generation.

The cleanest mental model: there are three URLs in play — the public URL the client typed, the URL the proxy forwards, and the URL your router matches. NestJS only knows the third. Everything else has to be communicated through configuration (prefix, mount path) or headers (forwarded-for, forwarded-proto). If you build a small helper that reads `req.originalUrl` for logging and `req.url` for routing, and you set `trust proxy` correctly, most subdirectory pain disappears.

For health checks specifically, many teams want `/health` at the root even when the API is under `/api`. `setGlobalPrefix` accepts an `exclude` option (an array of route paths or `RouteInfo` objects) so you can carve out exceptions. That is the framework-native way to have both a prefixed API and an unprefixed probe endpoint, which is exactly what Kubernetes and most load balancers expect.

## 中文

大部分 NestJS 應用都假設自己佔據主機的根路徑：`/users`、`/orders`、`/health`。但現實中，應用往往活在反向代理或 API gateway 後面，被掛載在 `/api/v2/payments` 之下，而容器內的程式碼完全不知道。NestJS 提供兩個調節掣。第一是 `app.setGlobalPrefix('api')`，它在框架註冊的每條路由前加一段字串，於是 `@Get('users')` 就變成 `/api/users`。這是啟動時處理的路由問題，不需要改寫 controller。第二個較隱蔽：Express 支援 `app.use('/mount', subApp)`，而 NestJS 的 Express adapter 會暴露底層例項，所以你可以把整個 Nest 應用掛載在某個路徑下。取捨在於：`setGlobalPrefix` 對框架是可見的（Swagger、路由內省、版本控制都知曉），而直接掛載則不可見——框架仍以為自己住在根路徑，可能令自動產生的檔案和連結出錯。

真正的陷阱是 handler 看到的請求 URL 會變成怎樣。當代理轉發 `/api/users`，它可能剝掉字首再交給上游，也可能不剝。若剝掉，你的應用看到 `/users`，一切正常。若不剝，應用看到 `/api/users`，而你註冊的路由是 `/users`，除非你設了字首，否則不會匹配。更麻煩的是 `req.url` 與 `req.originalUrl` 會分家：`req.url` 是路由器實際用來匹配的路徑，`req.originalUrl` 才是客戶端真正送出的路徑。在代理後面記錄 `req.url`，會隱藏真正的公開路徑，令除錯變得混淆。

另一個相關問題是 `X-Forwarded-*` 標頭。當 Express 位於代理後面，除非你透過 `app.set('trust proxy', ...)` 告訴 Express 要信任代理，否則 `req.ip` 會是代理的位址。NestJS 透過 `app.getHttpAdapter().getInstance()` 暴露 Express 例項，你可以自己呼叫那個 setter。若不這樣做，以 IP 為基礎的限流、審計日誌、地理位置查詢，看到的都會是負載平衡器而非客戶端。同樣道理適用於 `req.protocol`：即使客戶端用 `https`，它仍會讀成 `http`，令 cookie 的 `Secure` 旗標和絕對 URL 的產生失效。

最清晰的心智模型是：整個過程涉及三個 URL——客戶端輸入的公開 URL、代理轉發的 URL、以及路由器匹配的 URL。NestJS 只認識第三個。其餘兩個必須透過設定（字首、掛載路徑）或標頭（forwarded-for、forwarded-proto）傳達。如果你寫一個小工具，記錄時用 `req.originalUrl`、路由時用 `req.url`，並正確設定 `trust proxy`，大部分子目錄的煩惱都會消失。

特別是健康檢查，很多團隊希望即使 API 在 `/api` 之下，`/health` 仍留在根路徑。`setGlobalPrefix` 接受 `exclude` 選項（一個路由路徑或 `RouteInfo` 物件的陣列），讓你可以開例外。這是框架原生的做法，同時擁有帶字首的 API 和不帶字首的探測端點——這正是 Kubernetes 和大多數負載平衡器所期望的。

## Key Takeaway

NestJS only knows the URL your router matched; the public URL and the proxied URL must be reconciled through global prefixes, mount paths, and correct `trust proxy` settings.

## Related Concepts
- Global prefix and route exclusion
- Reverse proxy and X-Forwarded headers

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Reverse Proxy]
    B --> C{Strip Prefix}
    C -->|Strips| D[App Sees Users]
    C -->|Keeps| E[App Sees Api Users]
    D --> F[Route Matches]
    E --> G[Set Global Prefix]
    G --> F
    F --> H[Handler Runs]
```
