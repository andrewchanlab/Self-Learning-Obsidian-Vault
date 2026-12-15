---
title: "2026-12-15 - Vite - Learning Point 153"
tags:
  - learning
  - vite
created: 2026-12-15
---

# The Package.json Boundary: How Vite Decides Whether a Module Is Yours or a Dependency's

## English

Vite's behaviour depends heavily on a distinction that is invisible in your source code: is this module part of your application, or is it a dependency? The boundary is drawn by where the module's resolved path lands: a file inside `node_modules` is a dependency, and anything else — including packages linked from a monorepo outside `node_modules` — is source. That single decision cascades into a surprising number of consequences, which is why understanding it explains a lot of otherwise mysterious behaviour.

For a dependency, Vite assumes the code is already in a browser-ready module format and does not want to transform it on every request, so it pre-bundles it into the dependency cache. For your own source, Vite assumes it may contain JSX, TypeScript, CSS imports, and other things that need transforming, so it processes it per request. This is why editing a file in `node_modules` rarely has the effect you expect: the change may not invalidate anything because the dependency cache is keyed on a hash of the lockfile and config, not on file contents. It is also why a linked package in a monorepo can behave oddly — Vite detects a dependency that is not resolved from `node_modules` and treats the linked package as source code, so it is transformed on request instead of being pre-bundled; if that package ships TypeScript source rather than compiled ESM, you get raw TypeScript in the browser until you add it to `optimizeDeps.include` or ship built output.

The boundary interacts with `optimizeDeps.exclude` and `optimizeDeps.include`. Excluding a package tells Vite to leave it alone and let the browser load it as native ESM, which only works if it is genuinely browser-ready, meaning it has no CommonJS `require` calls and no bare specifiers it cannot resolve. Including a package forces it through pre-bundling even if Vite would not have discovered it, which is the standard fix for a dependency that Vite cannot find in the source at all — for example one injected by a plugin transform, or one that is only reachable through a variable. These two options are not performance tweaks so much as corrections to Vite's guess about what a package is.

There is a subtler consequence for resolution. Because Vite resolves bare specifiers using the package's `exports` field and the `browser` field, the file that wins can differ between development and production, and can differ between a bundler and Node.js. A package that ships separate browser and Node entry points may resolve to the browser build in your app and the Node build in a test runner, producing behaviour that looks impossible until you check which condition was matched. Reading the `exports` map of a suspicious package is often the fastest way to understand why Vite picked one file over another.

Finally, the boundary explains a class of bugs that look like caching problems. If you change a dependency's version, install, and still see old behaviour, the dependency cache hash likely did not change in a way that triggered a rebuild, or the browser still holds the old pre-bundled file. Deleting the cache directory and restarting is the reliable reset. Knowing that the two trees are cached and invalidated by different rules turns this from superstition into a predictable procedure.

## 中文

Vite 的行為高度依賴一個在你的原始碼中看不見的區分：這個模組是屬於你的應用程式，還是屬於某個相依套件？這個界線是按模組解析出來的路徑位置畫的：路徑落在 `node_modules` 之內的檔案是相依套件，其餘一切——包括從 monorepo 連結、但不在 `node_modules` 內的套件——都是原始碼。這單一決定會連鎖影響到出乎意料多的後果，因此理解它能解釋許多原本神秘的現象。

對於相依套件，Vite 假設程式碼已經是可供瀏覽器使用的模組格式，且不希望每次請求都轉換它，因此將其預先打包（pre-bundle）進相依快取。對於你自己的原始碼，Vite 假設其中可能含 JSX、TypeScript、CSS 匯入等需要轉換的東西，因此逐次請求處理。這就是為何編輯 `node_modules` 中的檔案很少產生你預期的效果：變更可能不會使任何東西失效，因為相依快取的鍵是 lockfile 與設定的雜湊，而不是檔案內容。這也解釋了 monorepo 中被連結的套件為何行為古怪——Vite 會偵測到某個相依套件並非由 `node_modules` 解析而來，於是把被連結的套件當成原始碼，逐次請求轉換而不是預先打包；如果該套件派發的是 TypeScript 原始碼而非編譯好的 ESM，瀏覽器就會收到原始 TypeScript，直到你把它加進 `optimizeDeps.include` 或者改為派發建置後的產物。

這個界線與 `optimizeDeps.exclude` 和 `optimizeDeps.include` 互動。排除某套件等於告訴 Vite 別碰它，讓瀏覽器以原生 ESM 載入；這只有在該套件確實可供瀏覽器使用時才成立，也就是沒有 CommonJS 的 `require` 呼叫，也沒有無法解析的裸指定符（bare specifier）。納入某套件則強制它經過預先打包，即使 Vite 本來不會發現它——這是「Vite 在原始碼裡根本搵唔到」嘅相依套件（例如由外掛轉換注入、或者只能透過變數到達）嘅標準修正法。這兩個選項與其說是效能微調，不如說是對「Vite 對該套件屬性的猜測」的修正。

對解析還有一個更細微的後果。由於 Vite 使用套件的 `exports` 欄位與 `browser` 欄位來解析裸指定符，勝出的檔案在開發與生產之間可能不同，在打包工具與 Node.js 之間也可能不同。一個同時提供瀏覽器與 Node 入口點的套件，在你的應用中可能解析到瀏覽器版本，在測試執行器中卻解析到 Node 版本，產生看起來不可能的怪行為，直到你檢查究竟匹配了哪個條件。閱讀可疑套件的 `exports` 對映，往往是理解 Vite 為何選了某個檔案的最快方法。

最後，這個界線解釋了一類看起來像快取問題的缺陷。若你改了相依套件版本、安裝了，卻仍看到舊行為，很可能是相依快取的雜湊沒有以觸發重建的方式改變，或瀏覽器仍持有舊的預先打包檔案。刪除快取目錄並重新啟動是最可靠的歸零方式。知道這兩棵樹以不同規則被快取與失效，能把這件事從迷信變成可預測的程式。

## Key Takeaway

Vite splits your code into two trees by whether the resolved path lands inside node_modules, and that split decides what gets pre-bundled, what gets transformed per request, and which entry file a package resolves to.

## Related Concepts
- Dependency pre-bundling
- Package exports resolution

## Diagram
```mermaid
flowchart TD
    A[Importing File] --> B[Walk Up To package json]
    B --> C{Under node modules}
    C -->|Yes| D[Dependency]
    C -->|No| E[Your Source]
    D --> F[Prebundle Into Dep Cache]
    E --> G[Transform Per Request]
    F --> H[Cache Keyed On Lockfile And Config]
    G --> H
```
