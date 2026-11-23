---
title: "2026-11-20 - Vite - Learning Point 77"
tags:
  - learning
  - vite
created: 2026-11-20
---

# Why Vite's Dev Server Needs a Browser: The Bootstrapping Handshake

## English

When you run `vite` and open the printed URL, the HTML the server sends is almost empty. It contains a `<script type="module" src="/@vite/client">` tag and a tag pointing at your entry file. Everything else — your components, your CSS, your imports — is fetched by the browser afterwards. This is the fundamental inversion of the old webpack model: instead of the bundler walking your code and producing one big file, the browser itself becomes the module loader, and Vite acts as a translator sitting between the browser's requests and the files on disk. The dev server is, in effect, a request-driven compiler. Nothing is compiled until the browser asks for it.

That design has a consequence people often miss: Vite's dev server cannot work without a real browser (or something that behaves like one). The first request is for the HTML shell; the browser parses it, sees the module script, and issues a second request for `/@vite/client`. That client script is what opens the WebSocket, installs the HMR runtime, and then requests your entry module. Your entry module is transformed on the fly, and its import statements are rewritten to absolute URLs pointing back at the dev server — `/src/App.vue`, `/node_modules/.vite/deps/vue.js`, and so on. Each of those triggers another request, which triggers another transform, which reveals more imports. The module graph grows breadth-first, one HTTP round trip at a time.

This is why the very first page load in a large app can feel slower than subsequent ones, and why the network tab looks like a waterfall of dozens or hundreds of small requests. The browser is doing the crawling, not the server. Vite never reads your whole project at startup; it only reads what the browser has asked for so far. That is also why editing a file deep in the tree does not slow startup — the server had never looked at that file until someone navigated to a page that needed it.

There is a subtle bootstrapping problem here. If the browser requests `/src/main.ts` before Vite has finished pre-bundling its dependencies, the server has to either wait or return a placeholder that triggers a full page reload once the bundle is ready. This is the origin of the familiar message about new dependencies being optimised and the page reloading. It is not a bug; it is the handshake catching up with itself. The same handshake is why `curl http://localhost:5173/` returns an HTML shell that looks useless on its own — the interesting work only happens when a module-aware client follows the links.

Understanding this handshake reframes debugging. If a module never loads, the question is not "did the bundler include it?" but "did anything request it?" A missing import, a typo in a dynamic path, or a conditional that never evaluates true will simply never appear in the network tab, because nothing asked for it. Conversely, a module that loads twice usually means two different URLs resolved to the same file — a classic symptom of inconsistent import specifiers or a misconfigured alias.

## 中文

當你執行 `vite` 並打開終端機印出的網址時，伺服器送出的 HTML 幾乎是空的。裡面只有一個 `<script type="module" src="/@vite/client">` 標籤，以及一個指向你入口檔案的標籤。其餘的一切——你的元件、CSS、import——全部由瀏覽器在之後自行抓取。這是對舊有 webpack 模型的根本性反轉：不再是打包器走訪你的程式碼並產出一個大檔案，而是瀏覽器本身成為模組載入器，Vite 則扮演坐在瀏覽器請求與磁碟檔案之間的翻譯員。開發伺服器實際上就是一個由請求驅動的編譯器。沒有人要求，就不會編譯任何東西。

這個設計有一個常被忽略的後果：Vite 的開發伺服器不能沒有真正的瀏覽器（或行為像瀏覽器的東西）而運作。第一個請求是 HTML 外殼；瀏覽器解析它、看到 module script，於是發出第二個請求去拿 `/@vite/client`。這個 client 腳本正是開啟 WebSocket、安裝 HMR runtime，然後再請求你入口模組的東西。你的入口模組被即時轉換，其中的 import 語句被改寫成指向開發伺服器的絕對 URL——`/src/App.vue`、`/node_modules/.vite/deps/vue.js` 等等。每一個都會觸發另一個請求，觸發另一次轉換，揭露更多 import。模組圖就這樣以廣度優先的方式，一次一個 HTTP 往返地長大。

這就是為什麼大型應用程式的第一次頁面載入，感覺上會比之後的載入慢，也是為什麼 network 面板看起來像幾十甚至幾百個小請求組成的水瀑。爬取程式碼的是瀏覽器，不是伺服器。Vite 啟動時從不讀取你整個專案；它只讀瀏覽器到目前為止要求過的東西。這也是為什麼編輯目錄樹深處的檔案不會拖慢啟動——伺服器在你導航到需要它的頁面之前，根本沒看過那個檔案。

這裡有個微妙的啟動難題。如果瀏覽器在 Vite 完成依賴預打包之前就請求 `/src/main.ts`，伺服器就必須選擇等待，或回傳一個佔位符，並在 bundle 就緒後觸發整頁重載。這正是那句「發現新依賴、已重新優化、頁面即將重載」訊息背後的來源。它不是 bug，而是握手協議在追趕自己。同樣的握手也解釋了為什麼 `curl http://localhost:5173/` 只會拿回一個看起來毫無用處的 HTML 外殼——真正有趣的事只有在具備模組意識的客戶端沿著連結跟進時才會發生。

理解這個握手會改變你除錯的框架。如果某個模組始終沒有載入，問題不是「打包器有沒有把它包含進去？」而是「有任何東西要求過它嗎？」漏掉的 import、動態路徑裡的錯字，或永遠不會為真的條件，都會乾脆不出現在 network 面板裡，因為根本沒有人要求它。反過來說，一個模組載入兩次，通常代表兩個不同的 URL 解析到同一個檔案——這是不一致的 import specifier 或設定錯誤的 alias 的經典症狀。

## Key Takeaway

Vite's dev server compiles nothing until the browser requests it, so debugging starts with asking which request should have existed rather than which file the bundler missed.

## Related Concepts
- Native ES Modules
- Hot Module Replacement

## Diagram
```mermaid
flowchart TD
    A[User opens URL] --> B[Server sends HTML shell]
    B --> C[Browser parses module script]
    C --> D[Browser requests vite client]
    D --> E[Client opens WebSocket and HMR runtime]
    E --> F[Browser requests entry module]
    F --> G[Server transforms and rewrites imports]
    G --> H[Browser requests each import]
    H --> G
```
