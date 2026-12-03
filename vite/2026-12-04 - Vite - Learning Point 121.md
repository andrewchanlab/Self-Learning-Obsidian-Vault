---
title: "2026-12-04 - Vite - Learning Point 121"
tags:
  - learning
  - vite
created: 2026-12-04
---

# Why Vite Needs a Real Browser to Start: The Bare Import Problem

## English

A browser understands relative and absolute URLs in an `import` statement, but it has no idea what `import React from 'react'` means. That is a bare import — a package name with no path — and resolving it requires walking `node_modules`, reading `package.json`, applying the `exports` field and its conditions, and picking one file out of possibly dozens. Browsers deliberately do not do this: the spec says bare specifiers are for import maps or bundlers, not for the network. So when Vite serves your source untouched apart from import rewriting, something has to turn every bare specifier into a URL the browser can fetch. That something is the pre-bundler, and it is why Vite's first start is not instant the very first time.

On a cold start, Vite crawls your HTML entry and the modules it can reach, collects every bare import it finds, and bundles those dependencies into a handful of files under `node_modules/.vite`. It then rewrites your imports to point at those files — typically something like `/node_modules/.vite/deps/react.js?v=abc123`. Now the browser sees a plain URL and is happy. The crawl is static: Vite parses import statements and does not execute your code, so a dependency that only appears inside a conditional or a dynamic expression may be discovered late, triggering a mid-session re-bundle and a full page reload.

This is the deeper reason Vite's dev server needs a browser at all. Vite cannot know the full set of dependencies until it has seen your entry and followed the graph, and the graph is discovered by the browser requesting modules one at a time. The server transforms on demand; the browser's requests are the crawl. That handshake — server serves a stub, browser asks for imports, server rewrites and serves more — is the bootstrapping loop. It is why the second start is fast (the cache is warm) and the first is not (the crawl must happen).

Pre-bundling also solves a second problem: request amplification. A single library like a UI framework may internally import hundreds of small files. Served as-is, that is hundreds of HTTP requests and hundreds of transforms. Bundling them into one file collapses the waterfall into a single request. It also normalises module formats: many packages ship CommonJS, and browsers only speak ES modules, so the pre-bundler converts them. Both jobs — specifier resolution and format conversion — fall out of the same step.

A useful mental model: in dev, Vite is not a bundler for your code, it is a bundler for your dependencies. Your source stays as many small modules, transformed one at a time so edits are cheap. Your dependencies get collapsed, because they change rarely and there are many of them. When something goes wrong at startup — a missing package, a resolution error, a dependency that fails to convert — the error usually surfaces during this crawl, which is why startup errors often name a package rather than a line of your code.

## 中文

瀏覽器看得懂 `import` 述句中的相對與絕對 URL，但完全不知道 `import React from 'react'` 是什麼意思。那是裸匯入——沒有路徑的套件名稱——解析它需要走訪 `node_modules`、讀 `package.json`、套用 `exports` 欄位及其條件，再從可能數十個檔案中挑一個。瀏覽器刻意不做這件事：規範說裸指定子是給 import map 或打包器用的，不是給網路用的。所以當 Vite 幾乎原封不動地供應你的原始碼、只改寫匯入時，必須有東西把每個裸指定子變成瀏覽器可抓取的 URL。那個東西就是預打包器，也是 Vite 首次啟動並非瞬時的原因。

冷啟動時，Vite 爬梳你的 HTML 進入點與可達的模組，收集所有裸匯入，把那些依賴打包成 `node_modules/.vite` 下的少數檔案，然後改寫你的匯入指向那些檔案——通常像 `/node_modules/.vite/deps/react.js?v=abc123`。現在瀏覽器看到的是普通 URL，就開心了。爬梳是靜態的：Vite 解析 import 述句而不執行你的程式碼，所以只出現在條件式或動態運算式裡的依賴可能很晚才被發現，觸發中途重新打包與整頁重載。

這才是 Vite 開發伺服器需要瀏覽器的更深層原因。在看見你的進入點並沿圖追蹤之前，Vite 無法知道完整的依賴集合，而圖是靠瀏覽器逐一請求模組才被發現的。伺服器按需轉換；瀏覽器的請求就是爬梳。這個握手——伺服器供應雛形、瀏覽器索取匯入、伺服器改寫並供應更多——就是啟動迴圈。這解釋了為何第二次啟動很快（快取已暖），第一次卻不然（爬梳必須發生）。

預打包還解決第二個問題：請求放大。像 UI 框架這樣的單一函式庫，內部可能匯入數百個小檔案。原樣供應就是數百個 HTTP 請求與數百次轉換；把它們打包成一個檔案，瀑布就塌縮成單一請求。它同時正規化模組格式：許多套件以 CommonJS 出貨，而瀏覽器只說 ES 模組，預打包器會轉換它們。兩個工作——指定子解析與格式轉換——都出自同一步。

一個有用的心智模型：開發時，Vite 不是你程式碼的打包器，而是你依賴的打包器。你的原始碼維持為許多小模組，逐一轉換，所以編輯便宜；你的依賴被塌縮，因為它們很少變且數量多。啟動出錯時——找不到套件、解析錯誤、依賴轉換失敗——錯誤通常在這場爬梳中浮現，這就是為何啟動錯誤往往點名某個套件，而不是你程式碼的某一行。

## Key Takeaway

Browsers cannot resolve bare package imports, so Vite pre-bundles dependencies into fetchable URLs during a browser-driven crawl — which is why the first start is slow and later ones are fast.

## Related Concepts
- Bare import resolution
- Request amplification in dev

## Diagram
```mermaid
flowchart TD
    A[Browser requests HTML entry] --> B[Vite crawls modules statically]
    B --> C[Collect bare imports]
    C --> D[Prebundle deps into node modules vite deps]
    D --> E[Rewrite bare imports to URLs]
    E --> F[Browser fetches rewritten modules]
    F --> G[New imports discovered]
    G --> B
    B --> H[Cold start delay]
```
