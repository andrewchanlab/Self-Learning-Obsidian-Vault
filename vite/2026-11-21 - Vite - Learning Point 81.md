---
title: "2026-11-21 - Vite - Learning Point 81"
tags:
  - learning
  - vite
created: 2026-11-21
---

# Pre-Bundling and the Two-Tree Split: Why Your Dependencies Live in a Different World

## English

Open your project's node_modules/.vite directory after running the dev server for a moment and you will find compiled bundles of your dependencies. This is not a cache of your source code — it is a separate tree of modules that Vite builds for a specific reason: most packages on npm were authored for bundlers, not for browsers loading native ES modules one request at a time.

Consider a library like lodash-es, which is published as hundreds of tiny module files. If the browser requested each one individually, a single page load could fire hundreds of HTTP requests, and each request carries latency even on localhost. Worse, many CommonJS packages use patterns that a browser cannot execute at all: require() calls, module.exports assignments, and dynamic requires that only resolve at runtime. Vite's pre-bundling step runs these dependencies through a fast bundler once, converting CommonJS to ESM and collapsing hundreds of files into a handful of chunks. The result is cached, so the cost is paid on first run and then skipped.

This creates a two-tree model. Your source code lives in one tree: served as individual transformed modules, updated precisely by HMR, and re-transformed on every edit. Your dependencies live in another tree: pre-bundled, cached, and almost never rebuilt. The two trees meet at import boundaries, where Vite rewrites bare specifiers like 'import { debounce } from "lodash-es"' into URLs pointing at the pre-bundled chunk. That rewriting happens during import analysis, and it is why the browser never sees a bare package name.

The split has practical consequences. When you add a new dependency and start the server, Vite may discover it mid-session, re-run pre-bundling, and reload the page — that is the mid-session re-bundle. When you edit a dependency's source (say, while debugging a patched package), Vite usually will not notice, because the pre-bundled copy is cached; deleting node_modules/.vite forces a rebuild. And because the two trees are separate, a dependency that ships broken ESM can behave differently in dev than in a production build, where a single bundler pass (Rolldown, the Rust-based bundler that replaced Rollup in Vite 8) treats everything uniformly.

The design principle is: optimise the two populations differently because they have different shapes. Your code changes constantly and is small; dependencies change rarely and are enormous. Serving both the same way would either make startup slow (bundling your code too) or make the browser drown in requests (not bundling dependencies). Pre-bundling is the compromise that makes both fast.

## 中文

跑一會兒開發伺服器之後，開啟專案的 node_modules/.vite 目錄，你會發現依賴套件被編譯成了一些 bundle。這不是你的原始碼快取——它是 Vite 為了一個特定理由而建立的另一棵模組樹：npm 上大多數套件是為打包器而寫的，不是為了一次一個請求載入原生 ES 模組的瀏覽器而寫的。

想想 lodash-es 這類函式庫，它釋出成幾百個細小的模組檔案。如果瀏覽器逐個請求，一次頁面載入可能觸發幾百個 HTTP 請求，而每個請求即使在 localhost 也有延遲。更糟的是，很多 CommonJS 套件用了瀏覽器根本無法執行的模式：require() 呼叫、module.exports 賦值，以及只在執行時才解析的動態 require。Vite 的預打包（pre-bundling）步驟會用一個快速的打包器把這些依賴跑一次，將 CommonJS 轉成 ESM，並把幾百個檔案壓成少數幾個 chunk。結果會被快取，所以成本只在首次執行時付出，之後就跳過。

這就形成了雙樹模型。你的原始碼在一棵樹：以個別轉換後的模組形式提供、由 HMR 精準更新、每次編輯都重新轉換。你的依賴在另一棵樹：已預打包、已快取、幾乎從不重建。兩棵樹在匯入邊界交會，Vite 會把像 'import { debounce } from "lodash-es"' 這樣的裸指定符（bare specifier）改寫成指向預打包 chunk 的 URL。這個改寫發生在匯入分析期間，也是瀏覽器永遠看不到裸套件名稱的原因。

這個分割有實際後果。當你新增依賴並啟動伺服器，Vite 可能在會話中途才發現它，於是重跑預打包並重新載入頁面——這就是會話中途的重新打包。當你編輯依賴的原始碼（例如除錯一個打了補丁的套件），Vite 通常不會察覺，因為預打包的副本已快取；刪除 node_modules/.vite 會強制重建。而且因為兩棵樹是分開的，一個釋出了壞 ESM 的依賴，在開發時與在生產建置（單一打包器過程統一處理一切——Vite 8 起換成咗 Rust 編寫嘅 Rolldown，取代咗 Rollup）時的行為可能不同。

設計原則是：用不同方式最佳化這兩群模組，因為它們形狀不同。你的程式碼不斷變動而且細小；依賴很少變動而且巨大。用同一種方式服務兩者，要麼令啟動變慢（連你的程式碼也打包），要麼令瀏覽器淹沒在請求中（不打包依賴）。預打包就是令兩者都快的折衷方案。

## Key Takeaway

Vite keeps your source and your pre-bundled dependencies as two separate trees because they change at completely different rates and shapes.

## Related Concepts
- CommonJS to ESM conversion
- The mid-session re-bundle

## Diagram
```mermaid
flowchart TD
    A[Source Code Tree] --> B[Import Analysis]
    C[Dependency Tree] --> B
    B --> D[Rewrite Bare Specifiers]
    D --> E[Browser Requests Chunk]
    C --> F[Pre Bundle Once]
    F --> G[Cache In vite Dir]
    G --> C
    E --> H[HMR Updates Source]
```
