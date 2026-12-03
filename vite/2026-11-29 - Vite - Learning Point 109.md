---
title: "2026-11-29 - Vite - Learning Point 109"
tags:
  - learning
  - vite
created: 2026-11-29
---

# Vite's Build-Time Versus Serve-Time Split: What Runs Once and What Runs Per Request

## English

A useful way to understand Vite is to ask, for any piece of work, whether it happens once or many times. The build is a one-shot job: you run `vite build`, it reads your entry HTML, walks the module graph, transforms every file, and writes a set of hashed files to `dist`. The dev server is the opposite: it starts, then waits. Every browser request triggers a small amount of work — resolve, transform, cache — and then the server goes idle again. This split explains a lot of behaviour that otherwise looks arbitrary.

Consider a plugin. A plugin's `config` hook runs once at startup. Its `buildStart` hook runs once per build. Its `transform` hook runs once per module per build, but in dev it runs once per module per request (unless the transform cache has a hit). That is why a plugin that does expensive work in `transform` can feel fine in production and sluggish in development: the same code runs a different number of times. A well-written plugin caches its own work keyed on the file contents and options, so the dev server does not pay for the same transform twice.

Environment variables follow the same logic. `import.meta.env.MODE` and the values from `.env` files are read when the config is loaded. In a build, they are substituted into the output as literal strings, so the final JavaScript contains the value, not a lookup. In dev, the same substitution happens during the transform of each module. Either way, the value is frozen at the moment of transformation, which is why changing `.env` requires restarting the dev server or rebuilding. There is no runtime lookup; the value is baked in.

File watching is another serve-time concern. The dev server watches your project root and, when a file changes, invalidates the modules that depend on it. The build has no watcher at all: it reads the tree once and exits. This is why `vite build --watch` exists as a separate mode — it re-runs the build on change, but it is still a build, not a dev server. The two modes share the transform pipeline but differ in lifecycle.

A practical rule follows: anything you want to happen once belongs in config or a build hook; anything that must react to a request belongs in the dev server or a middleware. When you are debugging, first ask whether the problem is in the one-shot path or the per-request path. A stale value in production points at build-time substitution; a stale value in dev points at the transform cache or a missing restart. Naming the phase is half the diagnosis.

## 中文

理解 Vite 的一個有用方法，是對任何一項工作問：它是一次性發生，還是重複發生？建置是一次性的工作：你執行 `vite build`，它讀取入口 HTML、走訪模組圖、轉換每個檔案，並把一組帶雜湊的檔案寫到 `dist`。dev server 則相反：它啟動，然後等待。每個瀏覽器請求會觸發少量工作——解析、轉換、快取——然後伺服器再次閒置。這個劃分解釋了很多本來看似任意的行為。

以 plugin 為例。plugin 的 `config` hook 在啟動時執行一次。它的 `buildStart` hook 每次建置執行一次。它的 `transform` hook 在建置中每個模組執行一次，但在開發中則是每個模組每個請求執行一次（除非 transform 快取命中）。這就是為何一個在 `transform` 做昂貴工作的 plugin，在生產感覺正常，在開發卻遲滯：同一段程式碼執行的次數不同。寫得好的 plugin 會以自己的快取，按檔案內容與選項作鍵，令 dev server 不必為同一個 transform 付兩次代價。

環境變數遵循同一邏輯。`import.meta.env.MODE` 以及 `.env` 檔案的值，在載入 config 時被讀取。在建置中，它們會以字面字串代入輸出，所以最終的 JavaScript 包含的是值本身，而不是一次查詢。在開發中，同樣的代入在每個模組被轉換時發生。無論哪種情況，值都在轉換那一刻被凍結，這就是為何更改 `.env` 需要重啟 dev server 或重新建置。沒有執行期查詢；值已被烘焙進去。

檔案監看是另一項 serve-time 關注點。dev server 監看你的專案根目錄，當檔案改變，就令依賴它的模組失效。建置完全沒有 watcher：它讀取一次目錄樹然後結束。這就是為何 `vite build --watch` 作為獨立模式存在——它在改變時重跑建置，但它仍然是建置，不是 dev server。兩個模式共用 transform 流程，但生命週期不同。

由此可得一條實用規則：任何你想只發生一次的事，屬於 config 或 build hook；任何必須對請求作出反應的事，屬於 dev server 或 middleware。當你除錯時，首先問問題出在一次性路徑，還是每請求路徑。生產中的過時值指向建置期代入；開發中的過時值指向 transform 快取或缺少重啟。說出階段名稱，就是診斷的一半。

## Key Takeaway

Naming whether a piece of work is one-shot (build, config) or per-request (dev server, transform cache) turns many confusing Vite behaviours into predictable ones.

## Related Concepts
- Build lifecycle hooks
- Transform result cache

## Diagram
```mermaid
flowchart TD
    A[Project Source] --> B[Build Command]
    A --> C[Dev Server Start]
    B --> D[Read Entry HTML]
    D --> E[Transform All Modules Once]
    E --> F[Write Hashed Files To Dist]
    C --> G[Wait For Requests]
    G --> H[Resolve Transform Cache Per Request]
    H --> G
```
