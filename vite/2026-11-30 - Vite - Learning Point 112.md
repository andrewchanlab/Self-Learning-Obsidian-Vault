---
title: "2026-11-30 - Vite - Learning Point 112"
tags:
  - learning
  - vite
created: 2026-11-30
---

# Vite's Optimize-Deps Crawl: How the First Page Load Discovers What to Bundle

## English

On a cold start, Vite does not yet know which dependencies your app imports. It could scan every file eagerly, but that would be slow on a large repo. Instead, it does something clever: it starts the dev server, opens your `index.html`, and lets the browser do the crawling. As the browser requests modules, Vite's import analysis rewrites bare imports into URLs under `/node_modules/.vite/deps/...` and, crucially, records every bare specifier it encounters. If a bare import is not yet in the pre-bundle, Vite adds it to a queue, and after a short debounce it re-runs the pre-bundler (esbuild or, in newer versions, Rolldown) to produce a fresh bundle containing the new dependency.

When that re-bundle happens mid-session, Vite has to invalidate the affected modules and ask the browser to reload. You will sometimes see the page flicker or the console log a full reload right after the first navigation. That is the optimize-deps lifecycle in action: discovery, crawling, re-bundle, reload. On the second load, the pre-bundle already contains everything and the page loads cleanly. This is why the first `vite` run on a fresh clone feels slower than subsequent ones — you are paying the discovery cost once.

The pre-bundle's cache key is a hash derived from several inputs: the lockfile, the config (especially `optimizeDeps.include` and `exclude`), the Vite version, and the resolved dependency versions. Change any of these and the hash changes, so the old `node_modules/.vite/deps` directory is considered stale and rebuilt. This is why deleting `node_modules/.vite` after a dependency update is not magic — it just forces the hash to be recomputed and the pre-bundle to be regenerated from scratch.

You can steer the crawler. `optimizeDeps.include` tells Vite to pre-bundle a dependency even if the crawler has not seen it yet. This is essential for dependencies that are imported dynamically with a variable (so static analysis cannot see them) or that are only imported by an HTML `<script>` tag. Conversely, `optimizeDeps.exclude` tells Vite to leave a dependency alone — useful for packages that ship their own ESM and do not benefit from bundling, or that break when bundled (some native or WASM packages). Both options are escape hatches from the crawler's guesses.

A subtle point: the crawler only sees what the browser requests. If a route is lazy-loaded and the user never visits it during the first session, its dependencies will not be discovered until that route is visited — and then a re-bundle will fire. For large apps with many lazy routes, it is worth running the app once through all routes, or listing the heavy dependencies explicitly in `optimizeDeps.include`, so the pre-bundle is complete before users hit the slow path. This is the practical bridge between Vite's lazy philosophy and the reality that some dependencies are expensive to discover late.

## 中文

冷啟動時，Vite 還不知道你的應用程式 import 了哪些相依套件。它可以積極掃描每個檔案，但在大型 repo 上會很慢。所以它做了件聰明的事：啟動 dev server、打開你的 `index.html`，讓瀏覽器去做爬取。當瀏覽器請求模組時，Vite 的 import 分析會把裸 import 改寫成 `/node_modules/.vite/deps/...` 下的 URL，並且——關鍵是——記下它遇到的每個裸 specifier。如果某個裸 import 還不在 pre-bundle 裡，Vite 就把它加入佇列，短暫 debounce 之後重跑 pre-bundler（esbuild，或較新版本的 Rolldown），產出包含新相依套件的新 bundle。

當這個中途重新打包發生時，Vite 必須讓受影響的模組失效，並請瀏覽器重新載入。你有時會看到第一次導覽後頁面閃一下，或 console 記錄了一次完整重載。那就是 optimize-deps 生命週期在運作：探索、爬取、重新打包、重載。第二次載入時，pre-bundle 已經包含所有東西，頁面就乾淨地載入了。這就是為什麼在全新 clone 上第一次跑 `vite` 感覺比之後慢——你付了一次性的探索成本。

pre-bundle 的快取鍵是從幾個輸入衍生的雜湊：lockfile、設定（特別是 `optimizeDeps.include` 和 `exclude`）、Vite 版本，以及解析後的相依版本。改動其中任何一項，雜湊就變，舊的 `node_modules/.vite/deps` 目錄就被視為過期並重建。這就是為什麼相依更新後刪掉 `node_modules/.vite` 不是魔法——它只是強迫雜湊重算、pre-bundle 從頭重生。

你可以引導爬蟲。`optimizeDeps.include` 告訴 Vite 即使爬蟲還沒看到某個相依套件，也要先 pre-bundle 它。對於用變數動態 import（靜態分析看不到）或只被 HTML `<script>` 標籤 import 的相依套件，這不可或缺。反之，`optimizeDeps.exclude` 告訴 Vite 不要碰某個相依套件——對自帶 ESM 且打包無益的套件，或打包後會壞掉的套件（某些原生或 WASM 套件）很有用。這兩個選項都是逃離爬蟲猜測的逃生口。

一個微妙的重點：爬蟲只看得到瀏覽器請求的東西。如果某個路由是延遲載入的，而使用者在第一次 session 從未造訪它，它的相依套件就不會被發現——直到那個路由被造訪，然後重新打包就會觸發。對於有許多延遲路由的大型應用，值得把應用跑過所有路由一次，或在 `optimizeDeps.include` 裡明確列出重的相依套件，讓 pre-bundle 在使用者踩到慢路徑之前就完整。這就是 Vite 的懶惰哲學與「某些相依套件晚發現很貴」的現實之間的實務橋樑。

## Key Takeaway

Vite discovers dependencies by watching what the browser requests, so lazy routes and dynamic imports can trigger mid-session re-bundles unless you pre-declare them in optimizeDeps.include.

## Related Concepts
- Dependency Pre-Bundling
- optimizeDeps.include

## Diagram
```mermaid
flowchart TD
    A[Start dev server] --> B[Open index html]
    B --> C[Browser requests modules]
    C --> D[Import analysis rewrites bare imports]
    D --> E[Record bare specifiers]
    E --> F[Add missing to queue]
    F --> G[Debounce re bundle with esbuild]
    G --> H[Invalidate and reload page]
```
