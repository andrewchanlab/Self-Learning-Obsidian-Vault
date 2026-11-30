---
title: "2026-11-24 - Vite - Learning Point 91"
tags:
  - learning
  - vite
created: 2026-11-24
---

# The Preview Server: What vite preview Is, What It Is Not, and When It Lies to You

## English

`vite preview` is a small, deliberately minimal static file server that serves whatever is in your `build.outDir` (usually `dist`) so you can check a production build locally. It is not the dev server, and it is not a production server. Internally it reuses the same HTTP stack as the dev server — the same middleware framework — but with a completely different middleware set: no module transform, no HMR websocket, no dependency pre-bundling, no source rewriting. It reads files off disk, applies the configured `base` path, and serves them. That is essentially all it does.

This makes `vite preview` genuinely useful for one specific job: verifying that your built output actually works when served as static files. It will catch broken asset paths, missing files that the build forgot to copy, `base` misconfiguration (serving from a subfolder), and SPA fallback problems. If a route works in `vite dev` but 404s in `vite preview`, that is a strong signal your routing assumes a dev-server-only fallback, and the fix belongs in your deployment config, not in Vite.

But `vite preview` also lies to you in specific, predictable ways. It does not apply production-grade caching headers, so you will not see the effects of long-lived immutable caching on hashed assets. It does not compress responses, so you will not notice a missing gzip/brotli step. It does not enforce HTTPS, CSP headers, or any security policy you might have at the edge. It serves files from local disk with no CDN in front, so latency and range-request behaviour differ from production. And it does not run your server-side code — if you have SSR or an API layer, `vite preview` is serving only the client half.

The most common mistake is treating a successful `vite preview` as "ready to deploy". It is a smoke test, not a deployment rehearsal. The gap between preview and production is exactly the set of things a real web server or CDN does: compression, caching headers, redirects, rewrites, TLS, and routing rules. If your app depends on any of those, preview cannot tell you whether they are correct.

A good workflow: run `vite preview` after every build to catch the obvious breakage, then run a second check against a real server configured the way production is — even a local nginx or a static host emulator. Treat preview as the cheapest possible test, not the last one. And if you find yourself adding middleware or config to make preview behave like production, stop: you are building a second production server, and it will drift from the real one. Keep preview dumb, and test the real thing separately.

## 中文

`vite preview` 是一個小型、刻意極簡的靜態檔案伺服器，用來把 `build.outDir`（通常是 `dist`）裡的內容提供出來，讓你在本機檢查生產建置。它不是開發伺服器，也不是生產伺服器。在內部，它重用與開發伺服器相同的 HTTP 堆疊——同樣的中介軟體框架——但中介軟體集合完全不同：沒有模組轉換、沒有 HMR websocket、沒有依賴預打包、沒有原始碼改寫。它從磁碟讀取檔案、套用設定的 `base` 路徑，然後提供出去。基本上它就只做這些。

這讓 `vite preview` 對一件特定工作真正有用：驗證你的建置輸出在被當作靜態檔案提供時確實能運作。它能抓到壞掉的資源路徑、建置忘記複製的檔案、`base` 設定錯誤（從子資料夾提供），以及 SPA fallback 的問題。如果某個路由在 `vite dev` 能用但在 `vite preview` 卻 404，那強烈表示你的路由依賴了只有開發伺服器才有的 fallback，而修正應該落在你的部署設定，而不是 Vite。

但 `vite preview` 也會以特定、可預期的方式騙你。它不套用生產等級的快取標頭，所以你看不到長效 immutable 快取對雜湊資源的效果。它不做壓縮，所以你不會注意到少了 gzip/brotli 這一步。它不強制 HTTPS、CSP 標頭，或任何你在邊緣層可能有的安全策略。它從本機磁碟提供檔案、前面沒有 CDN，所以延遲與 range 請求行為都和生產不同。而且它不執行你的伺服器端程式碼——如果你有 SSR 或 API 層，`vite preview` 只提供用戶端那一半。

最常見的錯誤，是把成功的 `vite preview` 當成「可以部署了」。它是煙霧測試，不是部署演練。preview 與生產之間的落差，正好就是真實網頁伺服器或 CDN 會做的那一整套事：壓縮、快取標頭、重新導向、改寫、TLS 與路由規則。如果你的應用依賴其中任何一項，preview 無法告訴你它們是否正確。

好的工作流程：每次建置後跑 `vite preview` 抓明顯的損壞，然後再對一個依照生產方式設定的真實伺服器做第二次檢查——即使只是本機的 nginx 或靜態主機模擬器。把 preview 當成最便宜的測試，而不是最後一個。如果你發現自己為了讓 preview 行為像生產而不斷加中介軟體或設定，停下來：你正在打造第二個生產伺服器，而它終將與真正的伺服器產生偏差。讓 preview 保持單純，另外測試真正的東西。

## Key Takeaway

vite preview is a minimal static server that catches broken asset paths and base misconfiguration, but it omits compression, caching headers, TLS, and server-side code — so treat it as a smoke test, never as a deployment rehearsal.

## Related Concepts
- Base Path and Deployment
- The Build Output Contract

## Diagram
```mermaid
flowchart TD
    A[Run vite preview] --> B[Read build outDir]
    B --> C[Serve static files from disk]
    C --> D[Apply base path]
    D --> E[No module transform]
    D --> F[No HMR websocket]
    D --> G[No dependency prebundling]
    E --> H[Smoke test only not deploy ready]
    F --> H
    G --> H
```
