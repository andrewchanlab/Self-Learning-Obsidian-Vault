---
title: "2026-11-22 - Vite - Learning Point 83"
tags:
  - learning
  - vite
created: 2026-11-22
---

# Vite's Dev Server Is a Compiler That Runs in Reverse: On-Demand Transformation vs Ahead-of-Time Build

## English

Most build tools are ahead-of-time compilers: they take your whole source tree, run every file through every transform, and emit a finished bundle. Vite's dev server inverts this. It is a just-in-time compiler that transforms a file only when the browser actually asks for it, and only the files the browser has asked for so far. When you load the page, the browser requests /index.html, sees a <script type="module" src="/src/main.ts">, and requests that module. Vite's middleware receives that HTTP request, resolves it to a file on disk, runs the transform pipeline (TypeScript stripping, JSX, CSS injection, plugin hooks), and returns JavaScript with rewritten import specifiers. Nothing else in your project is touched. This is why startup is instant regardless of project size and why a 5000-file repo opens as fast as a 5-file one.

The consequence is that the set of files Vite has transformed at any moment is exactly the transitive closure of what the browser has executed. If you have a lazily-loaded route that nobody has visited, its files have never been read from disk. This is a profound difference from webpack-style dev servers, which must at minimum crawl the whole graph to know what to serve. It also means the dev server's memory footprint grows with your browsing, not with your repository.

But the reversal has costs. Because transforms happen per-request, Vite cannot do whole-program optimisations in dev: it cannot tree-shake (remove unused exports), cannot hoist constants across modules, cannot merge small modules into one file. It can only look at one module at a time (plus its immediate imports for rewriting). So the code the browser executes in dev is a faithful but unoptimised translation of your source. That is the right trade: you want fast feedback and accurate source locations, not a fast page in dev.

The second cost is the cold-start waterfall. A module that imports ten others triggers ten more requests, each of which triggers more. Vite mitigates this with dependency pre-bundling (collapsing node_modules into single files) and the preload helper (emitting <link rel="modulepreload"> for statically-known imports), but for your own source files the waterfall is real. That is why a page with deep import chains can feel slow on first load in dev and instant on reload — the browser's HTTP cache and Vite's transform cache have warmed up.

A useful mental model: the production build is a compiler that runs once and produces an artefact; the dev server is an interpreter that runs on every request. Both consume the same source and the same plugins, but they answer different questions. The build answers 'what is the smallest, fastest thing I can ship?'. The dev server answers 'what is the fastest way to show this developer the effect of their last keystroke?'. Keeping those two questions separate is the core design insight, and it explains almost every dev/prod difference you will encounter.

## 中文

大多數構建工具都是「提前編譯器」（ahead-of-time compiler）：它們把你整棵原始碼樹拿過來，將每個檔案跑過每一個轉換步驟，最後吐出一個完成的 bundle。Vite 的開發伺服器把這件事反轉過來。它是一個「即時編譯器」（just-in-time compiler），只有在瀏覽器真正要求某個檔案時，才轉換那個檔案，而且只轉換瀏覽器到目前為止要求過的檔案。當你載入頁面，瀏覽器請求 /index.html，看到 <script type="module" src="/src/main.ts">，然後請求那個模組。Vite 的中介軟件（middleware）收到這個 HTTP 請求，解析成磁碟上的檔案，跑轉換管線（TypeScript 剝殼、JSX、CSS 注入、plugin hooks），然後回傳一段 JavaScript，裡面重寫過的 import specifier。你專案裡其他東西完全沒被碰過。這就是為什麼啟動時間與專案大小無關，以及為什麼五千個檔案的 repo 跟五個檔案的 repo 開起來一樣快。

這個設計的後果是：任何時刻 Vite 已經轉換過的檔案集合，恰好等於瀏覽器已經執行過的模組的遞移閉包（transitive closure）。如果你有某個延遲載入的路由，從來沒有人拜訪過，它的檔案就從未被從磁碟讀取。這跟 webpack 風格的開發伺服器有根本差異——後者至少必須爬完整個依賴圖，才知道要伺服什麼。這也意味著開發伺服器的記憶體佔用是隨著你瀏覽的範圍增長，而不是隨著你的 repository 增長。

但反轉是有代價的。因為轉換是逐請求發生，Vite 在開發模式無法做整程式最佳化：它不能 tree-shake（移除未使用的 export）、不能跨模組提升常數、不能把小模組合併成一個檔案。它一次只能看一個模組（加上為了重寫路徑而看的直接 import）。所以瀏覽器在開發模式執行的程式碼，是你的原始碼忠實但未最佳化的翻譯。這正是正確的取捨：你要的是快速回饋與準確的原始碼位置，而不是開發時頁面跑得快。

第二個代價是冷啟動的瀑布效應（waterfall）。一個 import 十個模組的模組，會觸發十個額外請求，每個又再觸發更多。Vite 用依賴預打包（把 node_modules 壓成單一檔案）與 preload helper（對靜態已知的 import 發出 <link rel="modulepreload">）來緩解，但對你自己的原始碼檔案，瀑布效應是真實存在的。這就是為什麼 import 鏈很深的頁面在開發模式首次載入會覺得慢，重新載入卻瞬間完成——瀏覽器的 HTTP 快取與 Vite 的轉換快取已經暖機了。

一個有用的心智模型：生產構建是一個只跑一次、產出成品的編譯器；開發伺服器是一個每次請求都跑一次的直譯器。兩者消耗同一份原始碼、同一套 plugin，但回答不同的問題。構建回答「我能出貨的最小、最快的東西是什麼？」；開發伺服器回答「用最快的方式讓開發者看到他上一次敲鍵盤的效果是什麼？」。把這兩個問題分開，是核心設計洞見，也幾乎解釋了你會遇到的所有 dev/prod 差異。

## Key Takeaway

Vite's dev server is a per-request JIT compiler, not a whole-program build, which is why it starts instantly but cannot tree-shake in dev.

## Related Concepts
- Ahead-of-time compilation
- Transitive dependency closure

## Diagram
```mermaid
flowchart TD
    A[Browser requests index html] --> B[Vite middleware receives request]
    B --> C[Resolve module to file on disk]
    C --> D[Run transform pipeline]
    D --> E[Rewrite import specifiers]
    E --> F[Return JavaScript to browser]
    F --> G[Browser requests imported modules]
    G --> B
    F --> H[Unvisited files untouched]
```
