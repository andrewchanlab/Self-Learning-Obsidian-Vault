---
title: "2026-11-26 - Vite - Learning Point 95"
tags:
  - learning
  - vite
created: 2026-11-26
---

# The Dev Server's URL Grammar: How Vite Decides What a Request Means

## English

Every request the browser makes to Vite's dev server is a URL, and Vite has to decide what kind of thing that URL refers to before it can respond. The first thing to understand is that a dev-server URL is not a file path — it is an instruction. A request for `/src/main.js` means 'run the transform pipeline on this module and give me JavaScript'; a request for `/src/style.css` means 'give me the CSS, but if the importer asked for a module, wrap it in a tiny script that injects a style tag'. The extension is a signal, not a promise about the bytes returned.

Vite reserves a few URL prefixes for itself. Paths beginning with `/@vite/` serve the client runtime that sets up the WebSocket and handles hot updates. Paths beginning with `/@fs/` are how Vite reaches files outside the project root — the browser cannot ask for `/home/you/other-package/index.js` directly because the dev server only serves a controlled root, so Vite rewrites such imports to `/@fs/` plus the absolute path and then checks that path against its allow list. Paths beginning with `/@id/` are an escape hatch: when a module specifier contains characters that are awkward in a URL (a virtual module name, a bare dependency identifier), Vite encodes it behind `/@id/` so the browser can request it without the URL parser mangling it.

Query strings carry meaning too. A suffix like `?raw` or `?url` tells Vite to return the file's contents as a string or as a URL instead of executing it as a module. A `?t=` timestamp parameter is appended during hot updates to defeat the browser's module cache — the browser caches ES modules by URL, so the only way to force a re-fetch is to make the URL look new. This is why you sometimes see numbers glued onto import paths in the network panel and why they are harmless.

The practical consequence is that 'the file exists on disk' and 'the dev server will serve it' are different questions. A file outside the root is invisible unless it is reached through `/@fs/` and permitted. A file inside the root is still transformed rather than served raw, so what arrives in the browser is not what is on your disk. When a request 404s in dev, the useful question is not 'is the file there?' but 'what did Vite think this URL meant, and did that interpretation resolve to something it is willing to serve?'

Once you internalise the grammar, debugging gets much faster. A 404 on something that looks like a normal path usually means a resolution failure upstream — the importer asked for a specifier Vite could not map to a file. A 504 'outdated optimize dep' means the pre-bundled dependency changed underneath a page that was already loaded. Reading the URL shape tells you which subsystem is answering, and therefore which subsystem to blame.

## 中文

瀏覽器向 Vite 開發伺服器發出的每一個請求都是一條 URL，而 Vite 必須先判斷這條 URL 指向的是哪一類東西，才能回應。首先要理解的是：開發伺服器的 URL 並不是檔案路徑，而是一道指令。請求 `/src/main.js` 的意思是「對這個模組執行轉換管線，然後給我 JavaScript」；請求 `/src/style.css` 的意思是「給我 CSS，但如果匯入方要的是模組，就把它包成一段會插入 style 標籤的小指令碼」。副檔名是一個訊號，而不是對回傳位元組的承諾。

Vite 保留了幾個 URL 字首給自己用。以 `/@vite/` 開頭的路徑提供的是客戶端執行環境，負責建立 WebSocket 連線和處理熱更新。以 `/@fs/` 開頭的路徑，是 Vite 觸及專案根目錄以外檔案的方式——瀏覽器不能直接要求 `/home/you/other-package/index.js`，因為開發伺服器只服務一個受控的根目錄，所以 Vite 會把這類匯入改寫成 `/@fs/` 加上絕對路徑，再拿這個路徑去比對允許清單。以 `/@id/` 開頭的路徑則是一道逃生門：當模組識別字含有在 URL 中很麻煩的字元（虛擬模組名稱、裸依賴識別字），Vite 會把它編碼在 `/@id/` 之後，讓瀏覽器可以請求它而不會被 URL 解析器搞亂。

查詢字串也帶有語意。像 `?raw` 或 `?url` 這類字尾，告訴 Vite 回傳檔案內容的字串或檔案的 URL，而不是把它當模組執行。熱更新時會附加一個 `?t=` 時間戳引數，用來擊破瀏覽器的模組快取——瀏覽器會以 URL 為鍵永久快取 ES 模組，所以唯一能強制重新抓取的方法，就是讓 URL 看起來是新的。這就是為什麼你有時會在網路面板看到匯入路徑後面黏著數字，而它們本身無害。

實際的後果是：「檔案存在於磁碟上」和「開發伺服器會服務它」是兩個不同的問題。根目錄以外的檔案除非經由 `/@fs/` 且被允許，否則不可見。根目錄以內的檔案仍然會被轉換而不是原樣送出，所以抵達瀏覽器的東西並不是你磁碟上的東西。當開發時出現 404，有用的問題不是「檔案在不在？」，而是「Vite 認為這條 URL 是什麼意思，而那個解讀有沒有解析到它願意服務的東西？」

一旦你把這套文法內化，除錯就會快得多。一條看起來很正常的路徑出現 404，通常代表上游的解析失敗——匯入方要求了一個 Vite 無法對應到檔案的識別字。504「outdated optimize dep」則代表預先打包的依賴在頁面已載入之後變了。讀 URL 的形狀，就能知道是哪個子系統在回應，也就知道該怪哪個子系統。

## Key Takeaway

A dev-server URL is an instruction to a subsystem, not a file path, so reading its prefix and query string tells you which part of Vite is answering.

## Related Concepts
- Query Suffixes and Raw Imports
- Import Analysis in Depth

## Diagram
```mermaid
flowchart TD
    A[Browser Request URL] --> B{URL Prefix}
    B -->|vite| C[Client Runtime WebSocket HMR]
    B -->|fs| D[File Outside Root Allow List Check]
    B -->|id| E[Encoded Virtual or Bare Specifier]
    B -->|normal| F{Query String}
    F -->|raw or url| G[Return String or URL]
    F -->|t timestamp| H[Re-fetch Defeat Module Cache]
    F -->|none| I[Transform Pipeline Returns Module]
```
