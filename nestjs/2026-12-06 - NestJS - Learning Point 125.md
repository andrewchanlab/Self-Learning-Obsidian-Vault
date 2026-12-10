---
title: "2026-12-06 - NestJS - Learning Point 125"
tags:
  - learning
  - nestjs
created: 2026-12-06
---

# Global Prefixes and Proxy Awareness: Making Your App Live at a Path

## English

Almost every production NestJS app ends up behind something: an nginx location block, a Kubernetes ingress, an API gateway, or a CDN. That means your routes may be served at `/api/v1/users` from the outside while your controller still says `@Get('users')`. NestJS gives you two tools for this and they do different jobs. `app.setGlobalPrefix('api')` rewrites the route table itself — the router literally matches `/api/users`, and a request to `/users` returns 404. `app.use()` with an Express router mounted at a sub-path, or the reverse-proxy stripping a prefix before forwarding, changes what the app sees rather than what it declares. Knowing which one you are relying on matters because they fail differently: a global prefix is visible in Swagger, in logs, and in every generated URL, while a proxy strip is invisible to the app and will bite you the moment you generate an absolute link.

A concrete trap: you set `setGlobalPrefix('api')`, deploy behind nginx that forwards `/api/...` unchanged, and everything works. Six months later someone adds a second prefix at the gateway, so the app now receives `/v2/api/users`. Your router is still matching `/api/users`, so you get 404s that look like routing bugs but are really a mismatch between what the outside world calls you and what you think your name is. `app.setGlobalPrefix('api', { exclude: ['health', 'metrics'] })` is the standard fix for the operational endpoints that must stay at the root, because your load balancer's health probe will not know about your prefix.

The subtler issue is `X-Forwarded-*` headers. Express (the default adapter) does not trust them unless you tell it to. If your app sits behind a proxy and you call `req.ip`, you get the proxy's IP — every rate limiter now sees one client. `app.set('trust proxy', 1)` (or the appropriate hop count) tells Express to read `X-Forwarded-For` and `X-Forwarded-Proto`. The number matters: `true` trusts the whole chain and lets a client spoof its own IP by sending a fake header; a hop count trusts exactly that many proxies from the right. Similarly, `req.secure` and `req.protocol` are wrong until you trust `X-Forwarded-Proto`, which breaks secure-cookie logic and OAuth redirect URLs in ways that are maddening to debug.

Redirects are where this bites hardest. If your app thinks it is at `http://internal-service:3000` but the user is at `https://example.com/api`, any `res.redirect('/login')` sends them to a host they cannot reach. NestJS does not magically rewrite these. Either build absolute URLs from a configured public base URL, or make sure your proxy sets the forwarded headers and Express trusts them so `req.protocol` and `req.get('host')` reflect reality. The rule of thumb: the app should know its public identity from configuration, not guess it from the socket.

Finally, remember that a global prefix is applied at bootstrap, so anything that inspects routes before `listen()` — Swagger generation, health check registration, some test harnesses — must run after `setGlobalPrefix` is called. The order in `main.ts` is not cosmetic; it is the order in which the route table is built.

## 中文

幾乎所有正式環境的 NestJS 應用最終都會躲在某層東西後面：nginx 的 location 區塊、Kubernetes ingress、API gateway，或者 CDN。也就是說，對外你的路由可能是 `/api/v1/users`，但你的 controller 仍然寫著 `@Get('users')`。NestJS 給你兩件工具處理這件事，而它們做的是不同的事。`app.setGlobalPrefix('api')` 會改寫路由表本身——路由器真的去比對 `/api/users`，而對 `/users` 的請求會回 404。用 `app.use()` 把 Express router 掛在某個子路徑，或者由反向代理在轉發前剝掉前綴，改變的是「應用看到什麼」，而不是「應用宣告什麼」。搞清楚你依賴的是哪一種很重要，因為它們出錯的方式不同：global prefix 在 Swagger、log、以及每一個生成的 URL 裡都看得見；而代理剝前綴對應用來說是隱形的，一旦你要生成絕對連結就會咬你一口。

一個具體的陷阱：你設了 `setGlobalPrefix('api')`，部署在 nginx 後面，nginx 原封不動轉發 `/api/...`，一切正常。半年後有人在 gateway 又加了一層前綴，於是應用現在收到的是 `/v2/api/users`。你的路由器仍然在比對 `/api/users`，所以你得到一堆 404，看起來像路由 bug，其實是「外界怎麼稱呼你」和「你以為自己叫什麼」之間的不一致。`app.setGlobalPrefix('api', { exclude: ['health', 'metrics'] })` 是讓維運端點留在根路徑的標準做法，因為你的負載平衡器健康檢查根本不知道你有前綴。

更微妙的問題是 `X-Forwarded-*` 這組標頭。Express（預設 adapter）除非你明講，否則不會信任它們。如果你的應用躲在代理後面而你去讀 `req.ip`，你拿到的是代理的 IP——於是每個 rate limiter 都只看到同一個客戶端。`app.set('trust proxy', 1)`（或適當的 hop 數）告訴 Express 去讀 `X-Forwarded-For` 和 `X-Forwarded-Proto`。那個數字有意義：`true` 信任整條鏈，客戶端可以自己塞假標頭冒充 IP；hop 數則只信任從右邊數來的這麼多層代理。同樣地，在你信任 `X-Forwarded-Proto` 之前，`req.secure` 和 `req.protocol` 都是錯的，這會弄壞 secure cookie 的判斷和 OAuth 的轉址 URL，而且除錯起來令人抓狂。

轉址是最容易出事的地方。如果你的應用以為自己在 `http://internal-service:3000`，但使用者其實在 `https://example.com/api`，任何 `res.redirect('/login')` 都會把他們送到一個連不上的主機。NestJS 不會自動幫你改寫這些。要嘛從設定檔組出以公開 base URL 為準的絕對網址，要嘛確保你的代理有設 forwarded 標頭、而 Express 有信任它們，讓 `req.protocol` 和 `req.get('host')` 反映真實情況。經驗法則：應用應該從設定知道自己的公開身分，而不是從 socket 去猜。

最後，記住 global prefix 是在 bootstrap 時套用的，所以任何在 `listen()` 之前就檢視路由的東西——Swagger 生成、健康檢查註冊、某些測試 harness——都必須在 `setGlobalPrefix` 之後才跑。`main.ts` 裡的順序不是裝飾，那就是路由表被建立起來的順序。

## Key Takeaway

Decide deliberately whether your public path is declared in the app (global prefix) or hidden by a proxy, and configure trust proxy so IPs, protocols and redirects reflect the real client.

## Related Concepts
- Reverse proxy and ingress routing
- Express trust proxy and forwarded headers

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Proxy or Gateway]
    B --> C[Forwarded Path]
    C --> D{Path Matches Prefix}
    D -->|yes| E[Global Prefix Router]
    D -->|no| F[404 Not Found]
    E --> G[Controller Route]
    G --> H[Response]
    B --> I[Forwarded Headers]
    I --> H
```
