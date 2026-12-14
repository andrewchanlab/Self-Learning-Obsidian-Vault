---
title: "2026-12-14 - Vite - Learning Point 150"
tags:
  - learning
  - vite
created: 2026-12-14
---

# Vite as a Library, Not Just a CLI: Embedding the Dev Server in Tests and Tools

## English

Most people meet Vite through `npm run dev` and `npm run build`, but the CLI is a thin wrapper around a JavaScript API that you can call directly. `import { createServer } from 'vite'` gives you a fully configured dev server object without spawning a child process or parsing command-line flags. You call `await server.listen()`, read `server.resolvedUrls` to find the actual port it bound to (which may not be 5173 if that port was busy), and later `await server.close()`. This is the foundation for integration tests, screenshot tools, documentation generators, and any script that needs a live Vite instance to serve modules.

The most common use is end-to-end testing. A Playwright or Cypress suite can start Vite programmatically in a `beforeAll` hook, point the browser at `server.resolvedUrls.local[0]`, and shut it down in `afterAll`. Doing this in-process rather than via `child_process.spawn` means you get real error objects instead of scraping stderr, you avoid port-race conditions (the server tells you which port it chose), and you can share the same Node process's module cache. It also lets you inject config overrides per test file — for example, a test that needs a different `base` path can pass `{ base: '/sub/' }` to `createServer` without touching the shared `vite.config.ts`.

The `build` function works the same way. `await build({ configFile: false, build: { outDir: 'dist-test' } })` runs a one-shot production build with inline configuration, useful for testing your build output or for tools that generate sites on demand. There is also `preview`, which serves a built `outDir` for smoke testing. Because these functions accept the same `InlineConfig` shape as the config file, you can build a small DSL on top of them: a script that builds your library five times with five different `define` values is a dozen lines of code.

There are subtleties worth knowing. The server object holds an open file watcher and a WebSocket server, so failing to call `close()` leaks handles and can make a test runner hang instead of exiting. `server.resolvedUrls` is `null` until `listen()` resolves. And when you embed Vite in a long-running process, you are responsible for calling `server.restart()` if config files change on disk, because the programmatic API does not watch its own config the way the CLI does. Treat the server as a resource with a lifecycle, not a fire-and-forget call.

Thinking of Vite as a library changes what you can build. Static site generators, component playgrounds, live documentation, and custom build dashboards all become feasible when you realise the dev server is an object you can hold, query, and compose. The CLI is convenient; the API is the actual product.

## 中文

大部分人透過 `npm run dev` 同 `npm run build` 認識 Vite，但 CLI 只係一層薄薄嘅包裝，包住一個你可以直接呼叫嘅 JavaScript API。`import { createServer } from 'vite'` 會俾你一個完整配置好嘅 dev server 物件，唔需要開 child process，亦唔需要解析命令列旗標。你呼叫 `await server.listen()`，讀 `server.resolvedUrls` 搵佢實際繫結咗邊個埠（如果 5173 被佔用就未必係 5173），之後再 `await server.close()`。呢個就係整合測試、截圖工具、檔案產生器，以及任何需要一個活生生 Vite 例項去 serve 模組嘅指令碼嘅基礎。

最常見嘅用途係端對端測試。Playwright 或 Cypress 測試套件可以喺 `beforeAll` hook 用程式方式啟動 Vite，將瀏覽器指向 `server.resolvedUrls.local[0]`，再喺 `afterAll` 關閉。喺同一個 process 內做，而唔係用 `child_process.spawn`，好處係你會拿到真正嘅錯誤物件，而唔係去刮 stderr；可以避開埠競爭（伺服器會話你知佢揀咗邊個埠）；亦可以共用同一個 Node process 嘅模組快取。佢仲俾你逐個測試檔案注入 config 覆寫——例如一個需要唔同 `base` 路徑嘅測試，可以傳 `{ base: '/sub/' }` 俾 `createServer`，完全唔使掂共用嘅 `vite.config.ts`。

`build` 函式都係一樣道理。`await build({ configFile: false, build: { outDir: 'dist-test' } })` 會用內聯配置跑一次過嘅生產建置，適合測試你嘅建置輸出，或者俾按需產生網站嘅工具使用。另外仲有 `preview`，會 serve 已建置嘅 `outDir` 做煙霧測試。因為呢啲函式接受同 config 檔案一樣嘅 `InlineConfig` 形狀，你可以喺佢哋上面砌一個小型 DSL：一個用五個唔同 `define` 值建置你個 library 五次嘅指令碼，都只係十幾行程式碼。

有啲細節值得知。server 物件持有開啟咗嘅檔案監看器同 WebSocket 伺服器，所以唔呼叫 `close()` 會洩漏 handle，令 test runner 卡住唔退出。`server.resolvedUrls` 喺 `listen()` resolve 之前係 `null`。而當你喺長時間執行嘅 process 嵌入 Vite，如果 config 檔案喺磁碟上改變，你有責任呼叫 `server.restart()`，因為程式化 API 唔會好似 CLI 咁監看自己嘅 config。要當 server 係一個有生命週期嘅資源，而唔係呼叫完就算。

將 Vite 當成一個 library 去諗，會改變你能夠建構啲乜。靜態網站產生器、元件遊樂場、即時檔案、自訂建置儀錶板，全部喺你意識到 dev server 係一個可以揸住、查詢、組合嘅物件之後就變得可行。CLI 好方便；API 先至係真正嘅產品。

## Key Takeaway

Vite's createServer and build functions are a real API you can embed in tests and tools, but the server is a resource with a lifecycle that you must close.

## Related Concepts
- Integration testing
- Programmatic build automation

## Diagram
```mermaid
flowchart TD
    A[import createServer from vite] --> B[createServer with inline config]
    B --> C[await server listen]
    C --> D[read server resolvedUrls]
    D --> E[point tests or tools at url]
    E --> F[await server close]
    B --> G[build function one shot]
    G --> H[preview serves outDir]
```
