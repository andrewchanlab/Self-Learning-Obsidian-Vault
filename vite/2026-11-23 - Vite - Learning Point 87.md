---
title: "2026-11-23 - Vite - Learning Point 87"
tags:
  - learning
  - vite
created: 2026-11-23
---

# Why Vite Rewrites import.meta.url and How to Use It Correctly

## English

In a native ES module running in the browser, import.meta.url is a string holding the absolute URL of the current module — for example 'http://localhost:5173/src/utils/loader.js'. It is the module's own address, and it is the standard way to locate a sibling asset at runtime: new URL('./data.json', import.meta.url) resolves relative to wherever the module actually lives. This works in Vite's dev server because modules really are served from their source paths over HTTP.

In production, though, that path no longer exists. Your source has been bundled into something like /assets/index-a1b2c3.js, and a naive import.meta.url would point at the bundle, not at your original file. Vite handles this by rewriting the pattern: it detects new URL('./x', import.meta.url) at build time, emits x as a hashed asset, and replaces the expression with a reference to the final emitted URL. The result is that the same source line produces a working URL in both dev and prod, but through completely different mechanisms — a real relative resolution in dev, a compile-time substitution in prod.

The catch is that this only works when Vite can see the pattern statically. If you write const base = import.meta.url; const u = new URL(path, base); with path in a variable, the bundler cannot know which file you mean, so nothing is emitted and nothing is rewritten. At runtime the URL resolves against the bundle's location, which is usually wrong. The same applies to template strings that compute a filename: Vite cannot enumerate the possibilities. This is the asset equivalent of the static-analysis limit that also affects dynamic import().

A second subtlety: import.meta.url in production points at the JavaScript chunk, so relative paths from it are relative to the assets directory, not your source tree. If you rely on a directory layout that mirrors src/, it will break silently. The safe habit is to treat new URL('./file', import.meta.url) as an instruction to the bundler ('please emit this file and give me its URL'), not as a runtime filesystem query. Anything that must be looked up at runtime — a user-supplied filename, a config-driven path — belongs in the public directory and should be fetched with a plain string path built from import.meta.env.BASE_URL.

Finally, remember that import.meta itself is not universally available. In CommonJS output, or inside some worker and legacy build targets, import.meta may be undefined or stripped. Vite's worker handling and legacy plugin each have their own rules for what import.meta means in that context. If a library you publish uses import.meta.url, document the assumption, because consumers bundling it into a CJS target will see it fail in ways that are hard to trace back to your code.

## 中文

在瀏覽器中執行的原生 ES 模組裡，import.meta.url 是一個字串，持有目前模組的絕對 URL——例如 'http://localhost:5173/src/utils/loader.js'。它是模組自己的位址，也是在執行期定位兄弟資產的標準做法：new URL('./data.json', import.meta.url) 會相對於模組實際所在的位置解析。這在 Vite 的開發伺服器中行得通，因為模組確實是從其原始路徑經 HTTP 提供的。

然而在生產環境，那條路徑已不存在。你的原始碼被打包成像 /assets/index-a1b2c3.js 這樣的東西，天真的 import.meta.url 會指向 bundle，而不是你原本的檔案。Vite 透過改寫這個模式來處理：它在建置時偵測 new URL('./x', import.meta.url)，把 x 作為帶雜湊的資產輸出，並把該運算式替換成對最終輸出 URL 的引用。結果是同一行程式碼在開發與生產都產生可用的 URL，但透過完全不同的機制——開發時是真實的相對解析，生產時是編譯期替換。

陷阱在於，這只在 Vite 能靜態看見該模式時才有效。如果你寫 const base = import.meta.url; const u = new URL(path, base); 而 path 是變數，打包器無法知道你指哪個檔案，於是什麼都不輸出、什麼都不改寫。執行期該 URL 會相對於 bundle 的位置解析，通常就是錯的。對計算出檔名的模板字串也一樣：Vite 無法列舉所有可能性。這是資產層面與動態 import() 相同的靜態分析限制。

第二個微妙之處：生產環境的 import.meta.url 指向 JavaScript chunk，所以從它出發的相對路徑是相對於 assets 目錄，而不是你的原始碼樹。如果你依賴一個鏡像 src/ 的目錄結構，它會無聲地壞掉。安全的習慣是把 new URL('./file', import.meta.url) 當成給打包器的指令（「請輸出這個檔案並給我它的 URL」），而不是執行期的檔案系統查詢。任何必須在執行期查找的東西——使用者提供的檔名、由設定驅動的路徑——都應放進 public 目錄，並用由 import.meta.env.BASE_URL 組出的純字串路徑來取得。

最後，記住 import.meta 本身並非處處可用。在 CommonJS 輸出、或某些 worker 與舊版建置目標中，import.meta 可能是 undefined 或被剝除。Vite 的 worker 處理與 legacy 外掛對該情境下 import.meta 的意義各有自己的規則。如果你發布的函式庫用到 import.meta.url，請把這個假設寫進文件，因為把它打包進 CJS 目標的使用者會看到它以難以追溯回你程式碼的方式失敗。

## Key Takeaway

new URL('./file', import.meta.url) is a build-time instruction to emit an asset, not a runtime lookup — keep it static or it silently breaks in production.

## Related Concepts
- Static asset emission
- import.meta semantics

## Diagram
```mermaid
flowchart TD
    A[Source line new URL relative to import meta url] --> B{Build mode}
    B -->|Dev| C[Serve real source module over HTTP]
    B -->|Prod| D[Bundle source into hashed chunk]
    C --> E[Browser resolves URL relative to real module path]
    D --> F{Pattern static}
    F -->|Yes| G[Emit asset and substitute final URL]
    F -->|No| H[No rewrite so URL resolves against bundle location]
```
