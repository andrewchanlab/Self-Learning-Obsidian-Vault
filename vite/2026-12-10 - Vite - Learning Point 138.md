---
title: "2026-12-10 - Vite - Learning Point 138"
tags:
  - learning
  - vite
created: 2026-12-10
---

# Vite and the Browser's Module Resolution: Why Extensionless and Directory Imports Fail in the Raw Browser

## English

One of the most instructive ways to understand what Vite actually does is to strip it away. Take a file with `import { thing } from './utils'` and try to load it directly in a browser with a plain `<script type="module">`. It fails. The browser's native ES module loader is deliberately strict: it requires a full URL or a relative path with an explicit file extension, and it does not perform Node-style resolution. It will not try `./utils.js`, `./utils/index.js`, or `./utils/package.json`. It asks the network for exactly what you wrote, and if the server 404s, the import fails.

This strictness is not a bug; it is a security and simplicity decision baked into the ES module spec. Browsers have no filesystem, no notion of a package, and no business guessing which of a dozen candidate paths you meant. Node.js, by contrast, grew up with a resolution algorithm that happily appends extensions and reads directory indexes. Vite's job is to be the translator between the two worlds: it accepts Node-style imports in your source, resolves them against the filesystem, and rewrites them into URLs the browser can actually fetch.

So when you write `import './styles/main.css'` or `import Comp from './Comp'`, Vite's import analysis step (and the underlying resolver) figures out the real file, applies any configured aliases or extensions, and emits a rewritten specifier like `/src/Comp.vue?t=1699999999` or `/src/styles/main.css`. The browser then requests that exact URL, and Vite serves the transformed module. Without this rewrite, the raw browser would simply fail.

Bare imports make the gap even more obvious. `import React from 'react'` means nothing to a browser: it is not a URL and cannot be fetched. Vite handles bare specifiers by resolving them through node_modules and pre-bundling them into a single file with a real URL, which is precisely why dependency pre-bundling and bare-import handling are inseparable topics. The browser never sees the string 'react'; it sees something like `/node_modules/.vite/deps/react.js?v=abc123`.

Understanding this boundary is genuinely useful when debugging. If you see a browser error like 'Failed to resolve module specifier', you are looking at a raw browser trying to do resolution it was never designed to do, which usually means Vite's transform did not run on that file (perhaps it was served from public/ or a CDN script tag). Knowing that the browser is strict and Vite is the lenient layer tells you immediately where to look.

## 中文

要理解 Vite 到底做了什麼，最有啟發性的方法之一是把它拿掉。拿一個寫著 `import { thing } from './utils'` 的檔案，用純 `<script type="module">` 直接在瀏覽器載入，它會失敗。瀏覽器的原生 ES 模組載入器刻意嚴格：它要求完整 URL 或帶明確副檔名的相對路徑，而且不做 Node 式解析。它不會去試 `./utils.js`、`./utils/index.js` 或 `./utils/package.json`。你寫什麼，它就向網路要什麼，伺服器 404，匯入就失敗。

這種嚴格不是 bug，而是寫進 ES 模組規範裡的安全與簡潔決定。瀏覽器沒有檔案系統、沒有套件概念，也沒理由去猜你指的是十幾個候選路徑中的哪一個。反觀 Node.js，它從小就有一套解析演算法，會自動補副檔名、讀目錄索引。Vite 的工作就是在兩個世界之間當翻譯：它接受你原始碼裡的 Node 式匯入，對檔案系統解析，再改寫成瀏覽器真的能抓的 URL。

所以當你寫 `import './styles/main.css'` 或 `import Comp from './Comp'`，Vite 的匯入分析步驟（以及底層解析器）會找出真正的檔案，套用你設定的別名或副檔名，然後輸出改寫後的指定符，例如 `/src/Comp.vue?t=1699999999` 或 `/src/styles/main.css`。瀏覽器接著請求那個確切 URL，Vite 再送出轉換後的模組。沒有這層改寫，原生瀏覽器只會直接失敗。

裸匯入（bare import）讓這個落差更明顯。`import React from 'react'` 對瀏覽器毫無意義：它不是 URL，抓不到。Vite 處理裸指定符的方式，是透過 node_modules 解析並預打包成一個有真實 URL 的檔案——這正是為何依賴預打包與裸匯入處理是不可分割的課題。瀏覽器從頭到尾看不到 'react' 這個字串，它看到的是像 `/node_modules/.vite/deps/react.js?v=abc123` 的東西。

理解這條界線在除錯時真的有用。如果你看到瀏覽器報「Failed to resolve module specifier」，你看到的就是原生瀏覽器在做它從未被設計來做的解析，通常意味著 Vite 的轉換沒跑到那個檔案（也許它是從 public/ 或 CDN script 標籤來的）。知道瀏覽器嚴格、Vite 寬容，就能立刻知道該往哪裡查。

## Key Takeaway

Browsers only accept fully specified URLs with extensions, so Vite exists partly to translate Node-style and bare imports into fetchable URLs the native loader can handle.

## Related Concepts
- ES module resolution
- Bare import handling

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B[Import Statement]
    B --> C{Specifier Type}
    C -->|Relative| D[Node Style Resolution]
    C -->|Bare| E[node modules Resolution]
    D --> F[Vite Rewrite]
    E --> F
    F --> G[Browser Fetchable URL]
    G --> H[Browser Loads Module]
```
