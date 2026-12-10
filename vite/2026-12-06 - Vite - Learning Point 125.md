---
title: "2026-12-06 - Vite - Learning Point 125"
tags:
  - learning
  - vite
created: 2026-12-06
---

# Vite's Dev Server vs the Build: Two Different Compilers Wearing One Name

## English

It helps to picture Vite as two programs that happen to share a config file. In dev, Vite is a request-driven compiler: a browser asks for /src/App.vue, the server transforms that one file on the spot, and hands back JavaScript the browser can execute. Nothing is written to disk, nothing is minified, and no bundling happens across files. In build, Vite is an ahead-of-time compiler: it walks the whole module graph from the HTML entry, resolves every import, and emits a set of optimised chunks. The same source file passes through both worlds, but the surrounding machinery, the plugins that fire, and even the code you see can differ.

A concrete example: the dev server keeps each module as a separate HTTP response so the browser's own module loader can stitch them together. The production build, by contrast, concatenates modules into chunks and uses tree shaking to drop exports nobody imports. That is why a named export that looks unused in dev can vanish entirely in production, and why a circular import that limps along in dev (each module fetched separately, evaluated lazily) can produce a different evaluation order after bundling.

The transform pipeline is also not identical. Some plugins behave differently under the `serve` command versus the `build` command; a plugin can inspect `config.command` and branch. Features like `import.meta.glob` are expanded at transform time in both modes, but the resulting code can look different because production adds hashed asset URLs and preload hints while dev keeps plain paths. Environment variables are another split: `import.meta.env` values are inlined as literals during build, while in dev they are served through the client runtime.

The practical takeaway is to treat `vite dev` as a fast feedback loop, not as proof that production will work. If a bug only appears after `vite build`, suspect the differences: minification (which can rename or reorder things), tree shaking (which can delete side-effect-free-looking code), chunk splitting (which changes load order), and asset URL rewriting. Running `vite preview` after a build is the cheapest way to catch these; it serves the real output, though it is still a local static server, not your production CDN.

Finally, remember that this duality is intentional. Dev prioritises startup speed and precise HMR over fidelity; build prioritises small, cacheable files. When you write code, aim for the intersection: avoid relying on evaluation order, avoid side effects hidden in module scope, and test the built output before shipping.

## 中文

可以這樣理解：Vite 其實是兩個程式，只是共用同一份設定檔。在開發模式下，Vite 是一個由請求驅動的編譯器：瀏覽器要求 /src/App.vue，伺服器即場轉換這一個檔案，回傳瀏覽器可執行的 JavaScript。過程中不寫入磁碟、不壓縮，也不會跨檔案打包。在建置模式下，Vite 是一個預先編譯器：它由 HTML 入口出發，走遍整個模組圖，解析每一個 import，然後輸出一組優化過的 chunk。同一份原始碼會經過這兩個世界，但周邊的機制、觸發的 plugin，甚至你看到的程式碼都可能不同。

舉個具體例子：開發伺服器把每個模組當成獨立的 HTTP 回應，讓瀏覽器自己的模組載入器把它們串起來。生產建置則把模組合併成 chunk，並用 tree shaking 刪掉沒有人 import 的 export。這就是為何在開發時看似未被使用的具名 export，在生產環境可以完全消失；也解釋了為何循環 import 在開發時勉強能跑（每個模組分開抓取、延遲求值），打包後卻可能出現不同的求值順序。

轉換管線也不完全相同。有些 plugin 在 `serve` 指令與 `build` 指令下的行為不一樣，plugin 可以讀取 `config.command` 再分支處理。像 `import.meta.glob` 這類功能在兩種模式下都會在轉換時展開，但產生的程式碼可能不同：生產環境會加入帶 hash 的資源 URL 與 preload 提示，開發環境則保留普通路徑。環境變數也是另一個分界：`import.meta.env` 的值在建置時被內嵌成字面值，開發時則透過 client runtime 提供。

實用的結論是：把 `vite dev` 當成快速回饋迴圈，而不是生產環境一定無事的證明。如果 bug 只在 `vite build` 之後出現，就要懷疑這些差異：壓縮（可能改名或重排）、tree shaking（可能刪掉看似無副作用的程式碼）、chunk 分割（改變載入順序）、以及資源 URL 改寫。建置後執行 `vite preview` 是成本最低的檢查方法；它提供真正的輸出，雖然仍只是本機靜態伺服器，並非你的生產 CDN。

最後要記住，這種雙重性是刻意的。開發模式優先考慮啟動速度與精準的 HMR，而非保真度；建置模式優先考慮細小、可快取的檔案。寫程式時應盡量落在兩者的交集：不要依賴求值順序、不要把副作用藏在模組頂層、並在上線前測試建置後的輸出。

## Key Takeaway

Treat vite dev as a fast feedback loop and vite build as the real compiler, and always test the built output before shipping.

## Related Concepts
- Tree Shaking in Vite
- The Dev/Prod Divide in Practice

## Diagram
```mermaid
flowchart TD
    A[Source file App.vue] --> B{Command mode}
    B -->|serve| C[Dev server request driven]
    C --> D[Transform one file on demand]
    D --> E[Separate HTTP module responses browser stitches]
    B -->|build| F[Ahead of time compiler walks module graph]
    F --> G[Bundle resolve imports tree shake chunks]
    G --> H[Optimised output with hashed URLs]
    E --> I[Fast feedback loop not proof of product]
    H --> I
```
