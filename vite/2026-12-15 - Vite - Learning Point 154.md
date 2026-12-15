---
title: "2026-12-15 - Vite - Learning Point 154"
tags:
  - learning
  - vite
created: 2026-12-15
---

# Proxying and Rewriting: The Dev Server as a Stand-In for Your API

## English

In development you usually want your frontend on one origin and your real backend on another, and the browser's same-origin policy will block your `fetch` calls. Vite solves this with the `server.proxy` option, which is a thin configuration layer over the `http-proxy-3` library (the maintained fork of `http-proxy` that Vite now depends on). Each entry maps a path prefix to a target URL, and the dev server forwards matching requests to that target, returning the response as if it had come from the dev server itself. To your code, the API appears to live on the same origin, so no CORS headers, no credentials gymnastics, and no environment-specific base URL.

The configuration has a few knobs worth knowing precisely. `target` is the origin to forward to. `changeOrigin` rewrites the `Host` header to the target's host, which matters because many backends route on the Host header and will reject or misroute requests otherwise. `rewrite` lets you strip or replace a prefix, so `/api/users` can become `/v2/users` at the backend. `secure` controls whether self-signed TLS certificates are accepted for an HTTPS target, and `ws` enables proxying of WebSocket upgrades, which you need if your backend speaks WebSocket on the same prefix. Setting a prefix to `false` explicitly disables proxying for that path, which is useful when a broader rule would otherwise swallow a route the dev server should handle itself.

How Vite matches proxy rules is deterministic: each key is a path prefix, or a regular expression if it starts with `^`, and a request that matches is forwarded as-is and never transformed by Vite's module pipeline. So the risk with proxy rules is not ambiguous ordering but an overly broad pattern — a rule like `/` will swallow source-file and HMR requests and produce confusing errors. The safe habit is to use a distinctive prefix such as `/api` or `/graphql` rather than `/`, and to verify with the network panel that the request is actually leaving the dev server rather than being answered locally.

A common trap is assuming the proxy behaves like the deployed environment. It does not: the proxy exists only in the dev server, so a production build has no proxy at all. If your code relies on requests being same-origin, you will need your production setup (a reverse proxy, a CDN rule, or a backend that serves the app) to reproduce that arrangement. Likewise, path rewriting done by the proxy is invisible to your production server, so any prefix munging must be duplicated there or moved into the backend's own routing. Treating the proxy as a development convenience rather than an architectural fact prevents a whole class of "works locally, 404s in production" surprises.

One more practical note: because the proxy forwards to a real server, errors from that server surface as ordinary HTTP responses through the dev server, and their bodies are usually passed through unchanged. That is helpful for debugging, but it also means a proxy misconfiguration often looks like a backend bug. If a request returns an unexpected 404 or a connection refused message, check first whether the target URL is reachable and whether the prefix matched, before assuming the backend is broken.

## 中文

在開發時，你通常希望前端在一個來源（origin）、真實後端在另一個來源，而瀏覽器的同源政策會阻擋你的 `fetch` 呼叫。Vite 以 `server.proxy` 選項解決此事，它是在 `http-proxy-3` 函式庫（Vite 目前依賴的 `http-proxy` 維護分叉）之上的一層薄設定。每個項目把一個路徑前綴映射到目標 URL，開發伺服器便把符合的請求轉發到該目標，並把回應當成來自開發伺服器本身般回傳。對你的程式碼而言，API 彷彿位於同一來源，因此不需要 CORS 標頭、不需要憑證的繁瑣處理，也不需要依環境而異的基礎 URL。

這個設定有幾個值得精確了解的旋鈕。`target` 是要轉發到的來源。`changeOrigin` 會把 `Host` 標頭改寫成目標的主機名稱，這很重要，因為許多後端依 Host 標頭路由，否則會拒絕或錯誤路由請求。`rewrite` 讓你剝除或替換前綴，例如 `/api/users` 可在後端變成 `/v2/users`。`secure` 控制是否接受 HTTPS 目標的自簽 TLS 憑證，而 `ws` 啟用 WebSocket 升級的代理，若你的後端在同一前綴上講 WebSocket 就需要它。把某個前綴設為 `false` 則明確停用該路徑的代理，當較寬的規則會吞掉本應由開發伺服器處理的路由時很有用。

Vite 匹配代理規則的方式係決定性的：每個 key 係一個路徑前綴，或者以 `^` 開頭嘅正則表達式；符合嘅請求會被原樣轉發，唔會經 Vite 嘅模組管線轉換。所以代理規則嘅風險唔係順序含糊，而係模式過寬——一條像 `/` 咁嘅規則會吞埋原始碼檔案同 HMR 請求，並產生令人困惑嘅錯誤。安全的習慣是使用具識別性的前綴如 `/api` 或 `/graphql`，而不是 `/`，並在網路面板確認請求確實離開了開發伺服器，而非在本地被回答。

常見的陷阱是假設代理的行為等同於部署環境。並非如此：代理只存在於開發伺服器中，生產建置完全沒有代理。若你的程式碼依賴請求為同源，你的生產配置（反向代理、CDN 規則，或由後端同時提供應用）就必須重現這個安排。同樣地，代理所做的路徑改寫對生產伺服器是不可見的，因此任何前綴的變形必須在那裡重複，或移入後端自身的路由。把代理視為開發便利而非架構事實，可以避免一整類「本機正常、生產 404」的意外。

再補充一個實務要點：由於代理轉發到真實伺服器，該伺服器的錯誤會以普通 HTTP 回應形式經開發伺服器浮現，且回應主體通常原樣傳遞。這對除錯有幫助，但也意味著代理設定錯誤常常看起來像後端的缺陷。若某請求回傳意外的 404 或連線被拒的訊息，先檢查目標 URL 是否可達、前綴是否匹配，再假設後端壞了。

## Key Takeaway

server.proxy is a dev-only middleware that makes your API look same-origin, so it must be mirrored by real infrastructure in production and kept behind a distinctive path prefix.

## Related Concepts
- Dev server middleware stack
- Same-origin policy

## Diagram
```mermaid
flowchart TD
    A[Browser fetch request] --> B[Vite dev server]
    B --> C[Proxy middleware]
    C --> D[Path prefix match]
    D --> E[Rewrite path]
    E --> F[Forward to target]
    F --> G[Backend API]
    G --> H[Response returned as same origin]
```
