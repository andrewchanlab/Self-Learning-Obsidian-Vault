---
title: "2026-11-28 - Vite - Learning Point 104"
tags:
  - learning
  - vite
created: 2026-11-28
---

# The Plugin Container: How Vite Reuses a Rollup-Compatible Hook Pipeline in the Dev Server

## English

The word "plugin" hides a neat trick: Vite does not invent its own plugin interface from scratch. It runs a plugin container, a small object that wraps every plugin and calls their hooks in a fixed sequence, and that container speaks the Rollup-compatible plugin API. Since Vite 8 (released March 2026) the underlying bundler is Rolldown, a Rust re-implementation that keeps the same plugin interface, so "Rollup-style hook" still describes the API even though the engine behind it has changed. When you write a plugin with a `transform(code, id)` hook, the same function is invoked by the dev server on each HTTP request and by the production build. That is why a plugin written once works in both worlds, and why the docs warn that some build-phase hooks (like `generateBundle` or `writeBundle`) only make sense at build time, while Vite-specific hooks (like `configureServer` or `handleHotUpdate`) only make sense in dev.

The container is best imagined as a relay race. Each plugin receives the output of the previous one. For a single module request, Vite calls `resolveId` to find the file on disk, then `load` to read its contents, then `transform` to rewrite the source, and finally `renderChunk` only during builds. If a plugin returns `null` from a hook, the container passes control to the next plugin. If it returns a value, that value becomes the new state. This chaining is exactly how `@vitejs/plugin-vue` turns a `.vue` single-file component into JavaScript, and how `vite-plugin-svgr` turns an `.svg` import into a React component.

What makes the container more than a glorified for-loop is that it also carries metadata. Each hook call receives a context object with methods like `this.addWatchFile`, `this.resolve`, and `this.emitFile`. `addWatchFile` tells Vite's watcher that this module depends on some external file (say, a template partial), so editing that file invalidates the module. `this.resolve` lets a plugin ask the container to run the resolution chain again, which is how aliases and conditional exports get applied inside plugins without duplicating logic.

There is an important subtlety about ordering. Vite sorts plugins into three buckets: pre-plugins (enforced with `enforce: 'pre'`), normal plugins, and post-plugins. Alias resolution runs as a pre-plugin, so your custom `resolveId` hooks see already-aliased paths. Framework plugins like Vue and Svelte usually sit in the normal bucket. Minifiers run as post-plugins so they see fully transformed code. If a plugin behaves differently in dev versus build, the first thing to check is where it sits in this order.

The container also explains a common surprise: a Vite dev transform is not the same as a production build transform. In dev, the container is invoked per request, and the result is cached in memory. In build, the container is invoked once per module as the bundler walks the graph. Same hooks, different cadence. Understanding this cadence is what lets you write a plugin that is honest about what it does in each environment, rather than one that quietly works in dev and breaks in production.

## 中文

「Plugin」這個字眼背後藏了一個巧妙的設計：Vite 並不是從零發明自己的插件介面。它跑一個 plugin container（插件容器），這個小物件把每個插件包起來並以固定順序呼叫它們的 hook，而容器講的是與 Rollup 相容的插件 API。自 Vite 8（2026 年 3 月發布）起，底層打包器改為 Rolldown —— 一個用 Rust 重新實作、但保留同一套插件介面的打包器，所以「Rollup 風格的 hook」仍然準確描述 API，即使背後的引擎已經換了。當你寫一個帶有 `transform(code, id)` hook 的插件時，同一個函式會在開發伺服器每次收到 HTTP 請求時被呼叫，也會在生產建置時被呼叫。這就是為什麼寫一次的插件能同時在兩個世界運作，也是為什麼文件會提醒：某些建置階段的 hook（例如 `generateBundle` 或 `writeBundle`）只在建置時有意義，而 Vite 專屬的 hook（例如 `configureServer` 或 `handleHotUpdate`）只在開發時有意義。

把容器想像成一場接力賽。每個插件接收前一個插件的輸出。對單一模組請求而言，Vite 會呼叫 `resolveId` 在磁碟上找到檔案，再呼叫 `load` 讀取內容，接著用 `transform` 改寫原始碼，最後只在建置時呼叫 `renderChunk`。如果某個插件在 hook 中回傳 `null`，容器就把控制權交給下一個插件。如果它回傳一個值，那個值就成為新的狀態。這種鏈式傳遞正是 `@vitejs/plugin-vue` 把 `.vue` 單檔元件轉成 JavaScript 的方式，也是 `vite-plugin-svgr` 把 `.svg` 匯入轉成 React 元件的方式。

讓容器不只是「高級 for 迴圈」的關鍵，在於它還攜帶中介資料。每次 hook 呼叫都會收到一個 context 物件，裡面有 `this.addWatchFile`、`this.resolve`、`this.emitFile` 等方法。`addWatchFile` 告訴 Vite 的 watcher 這個模組依賴某個外部檔案（例如一個模板片段），因此編輯那個檔案就會讓模組失效。`this.resolve` 讓插件請容器再跑一次解析鏈，這就是別名與條件匯出能在插件內部套用的原因，而不必重複實作邏輯。

關於順序有一個重要細節。Vite 把插件分成三類：pre 插件（用 `enforce: 'pre'` 強制）、一般插件、post 插件。別名解析是作為 pre 插件執行的，所以你自訂的 `resolveId` hook 看到的是已經套用別名的路徑。Vue、Svelte 這類框架插件通常落在一般分類。壓縮器作為 post 插件執行，因此它看到的是完全轉換過的程式碼。如果某個插件在開發與建置時行為不同，首先要檢查的就是它在這個順序中的位置。

容器也解釋了一個常見的意外：Vite 開發時的 transform 跟生產建置時的 transform 並不是同一回事。在開發時，容器是每個請求觸發一次，結果存在記憶體中。在建置時，容器是打包器走訪模組圖時每個模組觸發一次。同樣的 hook，不同的節奏。理解這個節奏，才能寫出對每個環境都誠實的插件，而不是一個在開發時偷偷能跑、上線卻壞掉的插件。

## Key Takeaway

Vite's plugin container runs a Rollup-compatible hook pipeline in both dev and build, but with different cadence, which is why some hooks only make sense in one environment.

## Related Concepts
- Rollup-compatible plugin hooks (now powered by Rolldown in Vite 8)
- enforce: 'pre' and 'post' ordering

## Diagram
```mermaid
flowchart TD
    A[HTTP Request] --> B[Plugin Container]
    B --> C[resolveId]
    C --> D[load]
    D --> E[transform]
    E --> F[renderChunk Build Only]
    C --> G[Context addWatchFile this.resolve this.emitFile]
    E --> G
    F --> H[Output]
    G --> D
```
