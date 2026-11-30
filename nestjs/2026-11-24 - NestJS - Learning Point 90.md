---
title: "2026-11-24 - NestJS - Learning Point 90"
tags:
  - learning
  - nestjs
created: 2026-11-24
---

# Serving Static Files and the Single-Page-App Fallback

## English

NestJS is a server framework, but most real products also need to ship HTML, JavaScript bundles and images. The first-party answer is `@nestjs/serve-static`, which wraps the static-file middleware of the underlying platform. You register it as a module with `ServeStaticModule.forRoot({ rootPath: join(__dirname, '..', 'client'), serveRoot: '/' })`, and from then on requests that match a file on disk are served directly, while everything else falls through to your controllers. The `serveRoot` option lets you mount assets under a prefix like `/static` so they do not collide with API routes, and `exclude` accepts route patterns that should never be intercepted by the static handler — typically your `/api/*` routes.

The subtlety is ordering. NestJS registers middleware and routes in a specific sequence, and a static handler that matches everything can shadow your API. If your SPA build outputs `index.html` at the root and your API lives at `/api/users`, a naive static mount will happily serve `index.html` for `/api/users` when the file does not exist, and your frontend will receive HTML where it expected JSON. The fix is either to exclude `/api` from the static handler or to mount the API under a distinct prefix and the static files under another. This is the same class of bug as a catch-all route registered before specific routes, and it is worth understanding as a routing-order problem rather than a NestJS quirk.

The second half of the story is the SPA fallback. Client-side routers (React Router, Vue Router) own URLs like `/dashboard/settings`, but the server has no file at that path. The convention is to serve `index.html` for any unmatched GET request so the client-side router can take over. With Express you would add a final middleware that sends `index.html`; with NestJS you can either configure the static module to do it or write a controller with a wildcard route that returns the file. The important detail is to only do this for GET requests and only when the request accepts HTML — an API client asking for JSON should get a proper 404, not a page of HTML that breaks its parser.

Caching is where static serving earns its keep or causes pain. Hashed filenames (the `app.3f9a2c.js` pattern emitted by modern bundlers) can be served with `Cache-Control: public, max-age=31536000, immutable`, because the content behind that URL never changes. `index.html`, by contrast, must be revalidated on every load or users will keep booting an old bundle that references assets you have already deleted. Getting this backwards — long-caching `index.html` — is a classic production incident: users see a blank page until they hard-refresh. The static module lets you set headers per path, and doing so deliberately is the difference between a fast app and a mysterious one.

In deployment, static serving is often better handled by a CDN or a reverse proxy like nginx, which can serve files without waking your Node process. Serving static files from NestJS is convenient for small apps, internal tools, or single-container deployments where you want one process to do everything. But once traffic grows, the same files served by a CDN cost almost nothing and free your application server to do the work only it can do. Knowing when to move static assets out of the NestJS process is as much a part of the framework's story as knowing how to put them in.

## 中文

NestJS 是伺服器框架，但大多數真實產品還需要送出 HTML、JavaScript bundle 和圖片。官方解答是 `@nestjs/serve-static`，它包裝了底層平臺的靜態檔案 middleware。你把它註冊成模組：`ServeStaticModule.forRoot({ rootPath: join(__dirname, '..', 'client'), serveRoot: '/' })`，之後凡是對應到磁碟上檔案的請求都直接送出，其餘的則落到你的 controller。`serveRoot` 選項讓你掛在像 `/static` 這樣的字首下，避免與 API 路由衝突；`exclude` 接受路由樣式，指定哪些路徑永遠不該被靜態處理器攔截——通常是你的 `/api/*` 路由。

微妙之處在於順序。NestJS 以特定次序註冊 middleware 與路由，一個什麼都匹配的靜態處理器會遮蔽你的 API。如果你的 SPA 建置把 `index.html` 放在根目錄，而 API 在 `/api/users`，天真的靜態掛載會在檔案不存在時，開心地對 `/api/users` 回傳 `index.html`，你的前端就在期待 JSON 的地方收到 HTML。解法是從靜態處理器排除 `/api`，或把 API 掛在獨立字首、靜態檔掛在另一個。這與「catch-all 路由註冊在具體路由之前」是同一類 bug，值得把它理解成路由順序問題，而不是 NestJS 的怪癖。

故事的另一半是 SPA fallback。客戶端路由（React Router、Vue Router）擁有像 `/dashboard/settings` 這樣的 URL，但伺服器在該路徑沒有檔案。慣例是對任何未匹配的 GET 請求送出 `index.html`，讓客戶端路由接手。用 Express 你會加一個最後的 middleware 送出 `index.html`；用 NestJS 你可以設定靜態模組來做，或寫一個帶萬用字元路由的 controller 回傳該檔案。重要細節是：只對 GET 請求這樣做，且只在請求接受 HTML 時才做——要 JSON 的 API 客戶端應該收到正正當當的 404，而不是一頁會弄壞它解析器的 HTML。

快取是靜態服務賺錢或惹禍的地方。帶雜湊的檔名（現代打包器產出的 `app.3f9a2c.js` 那種模式）可以用 `Cache-Control: public, max-age=31536000, immutable` 送出，因為那個 URL 背後的內容永遠不變。相對地，`index.html` 必須每次載入都重新驗證，否則使用者會一直啟動舊 bundle，而它引用的資源你早就刪了。把這件事搞反——長期快取 `index.html`——是經典的線上事故：使用者看到白畫面，直到強制重新整理。靜態模組讓你按路徑設定 header，刻意去做，就是快速應用與神秘應用之間的差別。

在部署上，靜態服務往往更適合交給 CDN 或像 nginx 這樣的反向代理，它們不必喚醒你的 Node 程序就能送檔案。從 NestJS 送靜態檔對小型應用、內部工具、或想讓單一程序做所有事的單容器部署很方便。但流量一大，同樣的檔案由 CDN 送出幾乎不花成本，還能讓你的應用伺服器專心做只有它能做的事。知道何時該把靜態資源移出 NestJS 程序，和知道怎麼放進去，同樣是這個框架故事的一部分。

## Key Takeaway

Static serving in NestJS is really a routing-order and caching problem: mount assets deliberately, exclude API paths, never long-cache index.html, and move to a CDN when the process should be doing other work.

## Related Concepts
- ServeStaticModule
- Cache-Control headers

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Static Handler]
    B --> C{File On Disk}
    C -->|yes| D[Serve File]
    C -->|no| E{Route Excluded}
    E -->|yes| F[API Controllers]
    E -->|no| G[SPA Fallback]
    G --> H[Send index.html]
    F --> H
```
