---
title: "2026-11-25 - Vite - Learning Point 92"
tags:
  - learning
  - vite
created: 2026-11-25
---

# The Dependency Pre-Bundle Cache and the Browser's Own Cache: Two Layers You Must Not Confuse

## English

When you run Vite, two entirely separate caches exist and they fail in completely different ways. The first is Vite's own dependency pre-bundle cache, stored under node_modules/.vite. It is a directory on disk containing pre-bundled copies of your dependencies plus a metadata file that records what was optimized. The second is the browser's HTTP cache, which stores responses keyed by URL and headers. Understanding that these are independent is the key to diagnosing the classic 'I changed something and nothing happened' bug.

The Vite cache is invalidated by checking a few sources: the content of your package manager lockfile (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, and similar), the modification time of the patches folder, the relevant fields in your `vite.config.js`, and the `NODE_ENV` value. When one of those changes, Vite re-runs the pre-bundling step; that is why editing a lockfile, or adding a plugin that changes resolution, can trigger a slow first reload. The cache is not tracked per source file; it is re-bundled as a set.

The browser cache, by contrast, is governed by HTTP headers. Vite's dev server serves pre-bundled dependencies with long max-age and immutable caching, because their URLs include a version query (for example /node_modules/.vite/deps/react.js?v=abc123) that changes when a different version of the dependency is installed, as reflected in your lockfile. Your own source files are served with no-cache so the browser always revalidates. This asymmetry is deliberate: dependencies rarely change, your code changes constantly.

When you see stale behaviour, ask which cache is stale. If the URL in the network panel still shows an old ?v= hash, the browser is serving a cached response and Vite never saw the request. If the hash is new but the code is old, Vite's own pre-bundle is stale and you should delete node_modules/.vite and restart. A hard reload (Ctrl+Shift+R) clears only the browser side; it does nothing to the disk cache.

A practical habit: when a dependency upgrade seems not to take effect, first check the ?v= query parameter in DevTools, then stop the server, remove node_modules/.vite, and start again. That sequence distinguishes the two layers cleanly and saves you from chasing phantom bugs in your own code.

## 中文

當你執行 Vite 的時候，其實同時存在兩個完全獨立的快取，而它們失效的方式也截然不同。第一個是 Vite 自己的依賴預打包快取，存放在 node_modules/.vite 之下。它是一個磁碟目錄，裡面有你依賴項的預打包副本，加上一個記錄了「哪些相依被最佳化」的 metadata 檔案。第二個是瀏覽器的 HTTP 快取，以 URL 和標頭為鍵來儲存回應。明白這兩者互不相干，就是診斷「我明明改了東西卻毫無反應」這個經典問題的關鍵。

Vite 的快取失效，是依據幾個來源來判斷：套件管理器 lockfile 的內容（`package-lock.json`、`yarn.lock`、`pnpm-lock.yaml`、`bun.lock` 等）、patches 資料夾的修改時間、`vite.config.js` 中的相關欄位，以及 `NODE_ENV` 的值。當其中一項改變，Vite 就會重新執行預打包步驟；這就是為何改動 lockfile，或者加入一個會改變解析結果的外掛，會觸發一次緩慢的首次重新載入。這個快取並不是逐檔追蹤，而是以整組預打包重新打包。

相對地，瀏覽器快取由 HTTP 標頭控制。Vite 的開發伺服器會以很長的 max-age 和 immutable 快取來提供預打包的依賴，因為它們的 URL 含有版本查詢參數（例如 /node_modules/.vite/deps/react.js?v=abc123）；當依賴安裝了不同版本時（以 lockfile 為準），這個參數就會改變。你自己的原始碼則以 no-cache 提供，讓瀏覽器每次都重新驗證。這種不對稱是刻意設計的：依賴很少變，你的程式碼則不斷在變。

當你見到過時的行為，先問是哪一層快取過時了。如果網路面板中的 URL 仍然顯示舊的 ?v= 雜湊，那就是瀏覽器在提供快取回應，Vite 根本沒收到請求。如果雜湊是新的但程式碼是舊的，那就是 Vite 自己的預打包過時了，你應該刪掉 node_modules/.vite 然後重新啟動。強制重新載入（Ctrl+Shift+R）只會清掉瀏覽器那一邊，對磁碟快取毫無作用。

一個實用的習慣：當依賴升級似乎沒有生效，先在開發者工具中檢查 ?v= 查詢引數，然後停止伺服器、移除 node_modules/.vite，再重新啟動。這個次序能清楚區分兩層快取，讓你不用再追逐自己程式碼中的幽靈錯誤。

## Key Takeaway

Vite's disk pre-bundle cache and the browser's HTTP cache are independent layers; check the ?v= hash first, then delete node_modules/.vite, to know which one is stale.

## Related Concepts
- Dependency pre-bundling
- HTTP caching headers

## Diagram
```mermaid
flowchart TD
    A[Change in lockfile config or NODE_ENV] --> B[Vite checks cache sources]
    B --> C{Any source changed}
    C -->|no| D[Reuse Vite cache]
    C -->|yes| E[Re-run prebundling]
    E --> F[Rebundle dependencies]
    F --> G[New version query URLs served]
    D --> H[Browser cache decides]
    G --> H
    H --> I[Stale bug diagnosed]
```
