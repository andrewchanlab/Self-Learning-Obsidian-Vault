---
title: "2026-12-01 - Vite - Learning Point 98"
tags:
  - learning
  - vite
created: 2026-12-01
---

# Vite's Out-of-the-Box Support for Web Workers, WebAssembly, and Web Components

## English

Vite treats a handful of browser-native technologies as first-class citizens rather than afterthoughts, and understanding how each one is wired up tells you a lot about the tool's design philosophy. Web Workers are the clearest example. In plain browser JavaScript you would write `new Worker('./worker.js')`, but that path resolves relative to the page's URL, not the module's file, which breaks as soon as you move files around or deploy under a subfolder. Vite lets you write `new Worker(new URL('./worker.js', import.meta.url), { type: 'module' })` and then statically analyses that pattern at build time. It recognises the `new URL(..., import.meta.url)` shape, rewrites it to point at a separate bundled chunk, and in development serves the worker as its own module graph entry. The worker gets its own dependency graph, its own HMR boundary (workers can accept updates too), and its own output file with a content hash in production. If you use the older `?worker` query suffix — `import MyWorker from './worker.js?worker'` — Vite hands you a constructor you can call with `new MyWorker()`, and `?worker&inline` embeds the worker source as a base64 string so no extra HTTP request is made. Each variant has trade-offs: inline workers avoid a network round-trip but bloat the main bundle and defeat caching, so they suit tiny workers only.

WebAssembly follows a similar 'just works' pattern. If you `import init from './module.wasm'`, Vite treats the .wasm file as an asset, emits it with a hashed name, and gives you a URL you can pass to `WebAssembly.instantiateStreaming(fetch(url))`. The older `?init` suffix returns a function that fetches and instantiates for you, and `?url` gives you the raw URL if you want to handle instantiation yourself. The key insight is that Vite refuses to inline wasm into the JavaScript bundle by default — it knows the browser's streaming compiler needs a real URL with the correct `application/wasm` MIME type, and base64 blobs defeat that optimisation. In development the dev server serves .wasm files with the right content type so `instantiateStreaming` works identically in dev and prod.

Web Components are handled more subtly. Vite does not have a special 'web component' mode, but it does understand that custom elements are registered by side effect — calling `customElements.define('my-element', MyElement)` at module top level. That means a module that only defines a custom element has no exports, so naive tree shaking would drop it entirely. Vite's build (via Rolldown, which replaced Rollup in Vite 8) treats modules with side effects as live by default unless your package.json declares `"sideEffects": false`, which is why a component library that forgets to mark its entry points correctly can silently lose its element definitions in production. The practical rule: if you publish web components, list your entry files in `sideEffects` so bundlers keep the `define` call.

The common thread across all three is that Vite encodes browser-platform knowledge into its transform and bundling rules. It knows workers need separate graphs, wasm needs a URL not a blob, and custom elements need side-effect preservation. You do not have to configure any of this — but you do have to know it exists, because when something goes wrong (a worker silently failing to load, a custom element undefined in prod but fine in dev) the cause is almost always a mismatch between what Vite inferred and what you actually wrote.

A useful debugging habit: run `vite build` and inspect the output directory. Workers appear as separate hashed files, wasm appears alongside them, and any custom element module that vanished is a strong signal your side-effects declaration is wrong. In development, open the Network tab and confirm the worker request has `type: module` in its response — if it is served as classic script, your `new URL` pattern was not recognised and Vite fell back to treating it as a plain asset.

## 中文

Vite 將幾種瀏覽器原生技術視為一等公民，而非事後補救，理解每一種的接線方式，能讓你更清楚這套工具的設計哲學。Web Worker 是最清楚的例子。在純瀏覽器 JavaScript 裡你會寫 `new Worker('./worker.js')`，但那個路徑是相對於頁面 URL 解析，而非相對於模組檔案，一旦你搬動檔案或在子資料夾下部署就會失效。Vite 讓你寫 `new Worker(new URL('./worker.js', import.meta.url), { type: 'module' })`，然後在建置時靜態分析這個模式。它認得 `new URL(..., import.meta.url)` 這個形狀，將其改寫成指向獨立的打包 chunk，開發時則把 worker 當成自己的模組圖入口來服務。worker 擁有自己的依賴圖、自己的 HMR 邊界（worker 也可以接受更新），生產環境下則輸出成帶內容雜湊的獨立檔案。如果你用較舊的 `?worker` 查詢字尾——`import MyWorker from './worker.js?worker'`——Vite 會交給你一個可用 `new MyWorker()` 呼叫的建構子，而 `?worker&inline` 會把 worker 原始碼以 base64 字串內嵌，省掉額外的 HTTP 請求。每種變體都有取捨：內嵌 worker 免去網路往返，但會讓主 bundle 膨脹並破壞快取，所以只適合極小的 worker。

WebAssembly 遵循類似的「開箱即用」模式。如果你 `import init from './module.wasm'`，Vite 會把 .wasm 檔當成資源，以雜湊名稱輸出，並給你一個 URL 可傳給 `WebAssembly.instantiateStreaming(fetch(url))`。較舊的 `?init` 字尾會回傳一個幫你抓取並例項化的函式，`?url` 則給你原始 URL，讓你自己處理例項化。關鍵洞見是：Vite 預設拒絕把 wasm 內嵌進 JavaScript bundle——它知道瀏覽器的串流編譯器需要帶正確 `application/wasm` MIME 型別的真實 URL，而 base64 blob 會破壞那個最佳化。開發時 dev server 會以正確的 content type 提供 .wasm 檔，所以 `instantiateStreaming` 在開發與生產環境行為一致。

Web Components 的處理更細膩。Vite 沒有特別的「web component」模式，但它理解自訂元素是靠副作用註冊的——在模組頂層呼叫 `customElements.define('my-element', MyElement)`。這意味著一個只定義自訂元素、沒有匯出的模組，在樸素的 tree shaking 下會被整個丟掉。Vite 的建置（透過 Rolldown，Vite 8 起取代 Rollup）預設把有副作用的模組視為存活，除非你的 package.json 宣告 `"sideEffects": false`，這就是為什麼一個忘了正確標記入口點的元件庫，可能在生產環境悄悄失去它的元素定義。實務守則：如果你釋出 web components，把入口檔列進 `sideEffects`，讓打包器保留 `define` 呼叫。

這三者共同的線索是：Vite 把瀏覽器平臺的知識編碼進它的轉換與打包規則裡。它知道 worker 需要獨立圖、wasm 需要 URL 而非 blob、自訂元素需要副作用保留。你不需要設定任何一項——但你必須知道它存在，因為出錯時（worker 悄悄載入失敗、自訂元素在生產環境 undefined 但開發時正常），原因幾乎總是 Vite 推斷的內容與你實際寫的不一致。

一個實用的除錯習慣：執行 `vite build` 並檢查輸出目錄。worker 會以獨立雜湊檔出現，wasm 在旁邊，而任何消失的自訂元素模組，都是你的副作用宣告寫錯的強烈訊號。開發時開啟 Network 面板，確認 worker 請求的回應帶有 `type: module`——如果它以傳統指令碼提供，代表你的 `new URL` 模式沒被認出，Vite 退回把它當成普通資源處理。

## Key Takeaway

Vite bakes browser-platform knowledge (workers need their own graph, wasm needs a real URL, custom elements need side-effect preservation) into its rules, so knowing those rules is how you debug the cases where the inference misfires.

## Related Concepts
- Worker Imports and ?worker Query Suffixes
- Tree Shaking and sideEffects Declarations

## Diagram
```mermaid
flowchart TD
    A[Source code new Worker new URL import meta url] --> B[Vite static analysis at build time]
    B --> C[Rewrite to bundled chunk]
    B --> D[Dev serves worker as module graph entry]
    C --> E[Worker own dependency graph]
    C --> F[Worker own HMR boundary]
    C --> G[Production output file with content hash]
    D --> E
    D --> F
```
