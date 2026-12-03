---
title: "2026-12-02 - Vite - Learning Point 114"
tags:
  - learning
  - vite
created: 2026-12-02
---

# Preview, Not Production: Why vite preview Is a Smoke Test, Not a Deployment

## English

After `vite build` finishes, Vite offers `vite preview`, a tiny static file server that serves the contents of `dist/` on a local port (5173 by default, same as dev, though it will pick another if taken). It is the single most misunderstood command in the Vite CLI, because it looks like a production server and behaves like one in the happy path — and then diverges in ways that bite you at deploy time. Understanding exactly what it does and does not do is the difference between 'works on my machine' and 'works in production'.

First, what it does: it serves the built files with correct MIME types, applies the `base` path you configured, and — importantly — implements the SPA fallback, rewriting unknown paths to `index.html` so client-side routing works. It also respects `build.outDir` and `preview.port` / `preview.strictPort` / `preview.proxy` options, which is why you can point it at a backend the same way you do in dev. That is genuinely useful for a quick post-build sanity check: does the app boot, do assets load, does a deep link resolve.

What it does not do is the long list of things a real production setup does. It does not compress responses with gzip or brotli. It does not set cache headers the way a CDN or nginx would — no `Cache-Control: max-age=31536000, immutable` on hashed assets, no `no-cache` on `index.html`. It does not do HTTP/2, TLS termination, or connection pooling. It does not run your reverse proxy rules, your rewrite rules, your auth middleware, or your rate limiter. It does not serve a different `index.html` per route, and it does not handle the case where your app is served from a subpath unless you set `base` correctly and rebuild.

The most common trap is the SPA fallback itself. `vite preview` rewrites unknown paths to `index.html` by default, which makes deep links work locally. But your production host may not do that — nginx, for example, will return 404 for `/dashboard/settings` unless you add a `try_files` rule. So a deep link that 'works in preview' can 404 in production, and the preview server gave you false confidence. The fix is to test against the actual production server configuration (or a container that mimics it), not just preview.

A second trap is environment. `vite preview` serves the already-built files, so `import.meta.env` values are frozen at build time — you cannot change them by restarting preview. If you built with `--mode staging` and then preview, you are previewing staging, not production, no matter what `NODE_ENV` you set. Treat preview as a smoke test for the build artifact, not as a rehearsal of the deployment environment. For a real rehearsal, run the same container image, the same proxy config, and the same cache headers you will ship.

## 中文

`vite build` 跑完之後，Vite 提供 `vite preview`——一個極小的靜態檔案伺服器，把 `dist/` 的內容在本地埠上供應（預設 5173，跟 dev 一樣，被佔用時會換一個）。它是 Vite CLI 裡最容易被誤解的命令，因為它看起來像生產伺服器，在順利路徑上也表現得像，然後在部署時以各種方式分歧，讓你踩坑。清楚知道它做什麼、不做什麼，就是「在我機器上能跑」和「在生產環境能跑」之間的差別。

先說它做什麼：它以正確的 MIME 型別供應建置後的檔案，套用你設定的 `base` 路徑，而且——重要的是——實作了 SPA fallback，把未知路徑重寫到 `index.html`，讓客戶端路由能運作。它也尊重 `build.outDir` 以及 `preview.port`、`preview.strictPort`、`preview.proxy` 等選項，所以你可以像在 dev 那樣把它指向後端。這對建置後的快速健檢確實有用：應用能不能啟動、資源能不能載入、深層連結能不能解析。

它不做的事，則是一長串真實生產環境會做的事。它不做 gzip 或 brotli 壓縮。它不設 CDN 或 nginx 那種快取標頭——雜湊過的資源不會有 `Cache-Control: max-age=31536000, immutable`，`index.html` 也不會有 `no-cache`。它不做 HTTP/2、TLS 終止或連線池。它不跑你的反向代理規則、重寫規則、認證中介層或限流器。它不會為每個路由供應不同的 `index.html`，除非你把 `base` 設對並重新建置，否則它也處理不了應用被放在子路徑下的情況。

最常見的陷阱就是 SPA fallback 本身。`vite preview` 預設把未知路徑重寫到 `index.html`，讓深層連結在本地能運作。但你的生產主機可能不會這樣做——例如 nginx 對 `/dashboard/settings` 會回 404，除非你加 `try_files` 規則。於是「在 preview 能跑」的深層連結到了生產就 404，preview 給了你錯誤的信心。解法是對著真正的生產伺服器設定（或模擬它的容器）測試，而不是隻測 preview。

第二個陷阱是環境。`vite preview` 供應的是已經建置好的檔案，所以 `import.meta.env` 的值在建置時就凍結了——你無法靠重啟 preview 改變它。如果你用 `--mode staging` 建置然後 preview，你 preview 的是 staging，不是 production，不管你 `NODE_ENV` 設成什麼。把 preview 當成建置產物的健檢，而不是部署環境的預演。要真正預演，就執行你將上線的同一個容器映像、同一份代理設定、同一組快取標頭。

## Key Takeaway

vite preview is a static smoke-test server for dist/, not a production server: it lacks compression, cache headers, TLS, and your proxy rules, and its SPA fallback can hide a 404 that only appears on your real host.

## Related Concepts
- SPA fallback and history routing
- cache headers for hashed assets

## Diagram
```mermaid
flowchart TD
    A[vite build finishes] --> B[vite preview starts]
    B --> C[Serves dist files]
    C --> D[Correct MIME types]
    C --> E[Applies base path]
    C --> F[SPA fallback to index html]
    B --> G[No compression caching TLS or proxy rules]
    D --> H[Smoke test only]
    E --> H
    F --> H
    G --> H
```
