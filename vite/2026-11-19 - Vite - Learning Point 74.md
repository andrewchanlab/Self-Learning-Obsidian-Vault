---
title: "2026-11-19 - Vite - Learning Point 74"
tags:
  - learning
  - vite
created: 2026-11-19
---

# Vite's SPA Fallback and History API Routing: Why Deep Links Work in Dev but 404 on Deploy

## English

A single-page application uses the browser's History API — pushState and replaceState — to change the URL without asking the server for a new document. When a user clicks a link inside the app, no network request for HTML happens; JavaScript just swaps the view. But the moment that user reloads the page, bookmarks it, or pastes the URL into a new tab, the browser sends a real HTTP GET for something like /settings/profile. A plain static file server looks for a file at that path, finds nothing, and returns 404. This is not a Vite bug; it is a fundamental mismatch between client-side routing and a server that only knows about files.

During development Vite hides this problem from you. Its dev server includes a single-page application fallback: when an incoming request does not match a real file, and does not look like a module or asset request, Vite rewrites it internally to serve index.html. That is why you can type any route into the address bar at localhost and your router takes over. The fallback is deliberately conservative — it does not hijack requests that clearly want a JavaScript module, a CSS file, or an asset with an extension, because rewriting those to HTML would produce bizarre errors like "Unexpected token '<'" when the browser tries to parse HTML as JavaScript. The appType option in the config controls this behaviour; setting it to 'mpa' or 'custom' changes or disables the fallback.

The trap is that this generous behaviour exists only in the dev server. vite build emits static files — an index.html plus hashed assets — and then steps out of the way. Whatever serves those files in production (nginx, Apache, a CDN, a Node server) has its own rules, and by default most of them do not have an SPA fallback. So the classic symptom appears: navigation inside the app works perfectly, but refreshing on a nested route returns 404. The fix is a server-side rewrite rule: "if the requested path does not correspond to an existing file, serve index.html with a 200 status." In nginx that is usually a try_files directive ending in /index.html; on many static hosts it is a single checkbox or a small config file. The important mental model is that the fallback is a property of the host, not of your bundle.

There is a second subtlety: the fallback must return index.html, not redirect to '/'. A redirect changes the URL in the address bar, which destroys the deep link the user was trying to open — your router would then start at the root instead of the intended route. Serving the HTML directly at the requested URL preserves the path so the client router can read it on boot. Similarly, assets must not be swallowed by the fallback: if a missing .js file returns index.html, the browser reports a confusing MIME type or syntax error instead of a clean 404, which makes debugging much harder. Good configurations exclude paths that look like files before falling back.

Finally, think about what the fallback implies for caching and for APIs. The HTML document should generally not be cached aggressively, because it references content-hashed assets and you want users to pick up new deployments quickly; the hashed assets themselves can be cached forever. And if your app talks to a backend under the same origin, the fallback rule must not intercept API routes — those need to reach the real server. Ordering matters: API proxy rules first, static files second, SPA fallback last. Understanding this layering turns a mysterious production-only 404 into an obvious configuration checklist.

## 中文

單頁應用（SPA）用瀏覽器的 History API——pushState 與 replaceState——去改變網址，而不向伺服器索取新的檔案。當使用者在應用內點選連結時，根本沒有發生 HTML 的網路請求；JavaScript 只是把畫面換掉。但當使用者重新載入、加入書籤，或把網址貼到新分頁時，瀏覽器就會對 /settings/profile 這類路徑發出真正的 HTTP GET。普通的靜態檔案伺服器會去找該路徑下的檔案，找不到就回傳 404。這不是 Vite 的錯誤，而是客戶端路由與「只認得檔案」的伺服器之間的根本錯配。

在開發階段，Vite 幫你把這個問題藏起來。它的開發伺服器內建單頁應用回退（SPA fallback）：當進來的請求對不上真實檔案，又不像模組或資源請求時，Vite 會在內部改寫成回傳 index.html。這就是為何你在 localhost 的網址列輸入任何路由，路由器都能接手。這個回退刻意保守——它不會攔截明顯想要 JavaScript 模組、CSS 檔或帶副檔名資源的請求，因為把那些改寫成 HTML，瀏覽器就會把 HTML 當 JavaScript 解析，出現「Unexpected token '<'」這類莫名其妙的錯誤。設定中的 appType 選項控制這個行為；設成 'mpa' 或 'custom' 就會改變或關閉回退。

陷阱在於，這種慷慨的行為只存在於開發伺服器。vite build 產出靜態檔案——一個 index.html 加上帶雜湊的資源——然後就退場了。在生產環境服務這些檔案的東西（nginx、Apache、CDN、Node 伺服器）有自己的規則，而大多數預設並沒有 SPA 回退。於是經典症狀出現：應用內導航完全正常，但在巢狀路由上重新整理就回 404。解法是一條伺服器端的改寫規則：「若請求的路徑不對應任何既有檔案，就以 200 狀態回傳 index.html。」在 nginx 通常是 try_files 指令、以 /index.html 結尾；在許多靜態託管平臺上則是一個勾選框或一小段設定檔。重要的心智模型是：回退是託管端的屬性，不是你的打包產物的屬性。

還有第二個微妙之處：回退必須直接回傳 index.html，而不是重新導向到 '/'。重新導向會改掉網址列，摧毀使用者想開啟的深層連結——路由器會從根路徑開始，而不是原本要去的路由。直接在請求的網址上回傳 HTML，才能保留路徑讓客戶端路由器在啟動時讀取。同樣地，資源不能被回退吞掉：若缺少的 .js 檔回傳 index.html，瀏覽器會報出令人困惑的 MIME 型別或語法錯誤，而不是乾淨的 404，令除錯難上加難。好的設定會在回退前排除看起來像檔案的路徑。

最後，想想回退對快取與 API 的含意。HTML 檔案一般不應激進快取，因為它引用帶內容雜湊的資源，你會希望使用者快速拿到新部署；而那些帶雜湊的資源本身則可以永久快取。若你的應用在同一來源下與後端溝通，回退規則絕不能攔截 API 路由——那些必須送到真正的伺服器。順序很重要：API 代理規則在前，靜態檔案其次，SPA 回退最後。理解這層層疊，就能把神秘的「只在生產環境出現的 404」變成顯而易見的設定檢查清單。

## Key Takeaway

The SPA fallback is a host-level rewrite that serves index.html for unknown paths; Vite's dev server does it for you, but production hosting does not unless you configure it.

## Related Concepts
- History API routing
- Static hosting configuration

## Diagram
```mermaid
flowchart TD
    A[User clicks link] --> B[History API pushState]
    B --> C[URL changes no request]
    C --> D[User reloads or pastes URL]
    D --> E[Browser sends GET for route]
    E --> F{Server finds file}
    F -->|dev fallback| G[Vite serves index html]
    F -->|deploy no fallback| H[404 not found]
```
