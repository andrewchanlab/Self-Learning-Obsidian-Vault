---
title: "2026-12-12 - Vite - Learning Point 143"
tags:
  - learning
  - vite
created: 2026-12-12
---

# Vite's Dependency Scanner: How Vite Reads Your Code Without Running It

## English

Before Vite can pre-bundle your dependencies, it has to know which dependencies you actually import. It does this with a dependency scanner — a fast, best-effort static pass that reads your entry HTML and JavaScript files, follows relative imports, and pulls out bare specifiers (imports like `import React from 'react'` that don't start with `./` or `/`). The scanner is deliberately shallow: it uses a fast parser (esbuild historically, Oxc in the Rolldown-based era) rather than a full type-aware compiler, because the goal is to collect a set of package names within milliseconds, not to prove anything about your program. Anything it misses, it can recover from later.

The scanner is optimistic and forgiving by design. It does not need to resolve every import to a real file; it just needs to recognise the shape of a bare specifier. When it sees `import { debounce } from 'lodash-es'`, it records `lodash-es` as a dependency to pre-bundle. When it sees `import './utils/format'`, it adds `utils/format.js` to the crawl queue and keeps walking. Dynamic imports like `import('chart.js')` are also picked up when the specifier is a string literal — but a variable like `import(pkgName)` is invisible to the scanner, because there is nothing static to read.

This is why Vite sometimes seems to know about dependencies you haven't yet triggered in the browser. On the very first `vite` run, the scanner walks your source tree ahead of time and produces a candidate list, so the pre-bundler can warm up `react`, `vue`, `lodash-es`, and friends in one go. If your app later imports a package that the scanner missed — say, one that only appears behind a runtime condition — Vite detects the new bare import during the per-request transform, triggers a re-bundle, and reloads the page. That mid-session re-bundle is the visible symptom of the scanner's blind spot.

The scanner also handles HTML entry points specially. It parses `<script type="module" src="...">` tags and follows them, which is why your `index.html` is effectively the root of the crawl. Inline module scripts are read too. This is the reason a freshly scaffolded Vite project can pre-bundle dependencies referenced only from HTML before you have opened a single JavaScript file in the editor.

Understanding the scanner helps you diagnose the classic 'new dependency requires a full reload' experience. If you add an import to a file that is only reachable through a code path the scanner did not walk — a file behind a dynamic import with a computed path, a template string, or a plugin-generated virtual module — Vite will discover it later and pay the re-bundle cost. Keeping imports statically visible (literal specifiers, no computed package names) is the practical way to stay inside the scanner's field of view.

## 中文

Vite 要預先打包你的依賴之前，必須先知道你實際 import 了哪些依賴。它靠的是一個「依賴掃描器」（dependency scanner）——一次快速、盡力而為的靜態掃描，會讀取你的入口 HTML 與 JavaScript 檔案，沿著相對 import 往下走，並挑出裸模組指定符（bare specifier，即像 `import React from 'react'` 這種不以 `./` 或 `/` 開頭的 import）。這個掃描器刻意做得淺：它用快速的解析器（歷史上係 esbuild，Rolldown 時代係 Oxc），而唔係完整、帶型別資訊的編譯器，因為目標係喺幾毫秒內收集一堆套件名，而唔係證明你程式嘅任何性質。佢漏咗嘅嘢，之後可以補救。

掃描器嘅設計係樂觀而且寬容嘅。佢唔需要將每個 import 都解析到真實檔案；佢只需要認得出裸模組指定符嘅形狀。當佢見到 `import { debounce } from 'lodash-es'`，就會記低 `lodash-es` 係要預先打包嘅依賴。當佢見到 `import './utils/format'`，就會將 `utils/format.js` 加入爬行隊列繼續行。動態 import 例如 `import('chart.js')` 只要指定符係字串字面量都會被捉到——但係 `import(pkgName)` 呢種變數就對掃描器隱形，因為冇靜態嘢可以讀。

呢個就係點解 Vite 有時好似知道你未喺瀏覽器觸發過嘅依賴。喺第一次 `vite` 啟動時，掃描器會預先行一次你嘅原始碼樹，產生候選清單，令預先打包器可以一次過預熱 `react`、`vue`、`lodash-es` 等等。如果你嘅 app 之後 import 咗一個掃描器漏咗嘅套件——例如只喺某個執行期條件後面出現嘅——Vite 會喺每次請求嘅轉換過程中偵測到新嘅裸 import，觸發重新打包，然後重新載入頁面。呢個「中途重新打包」就係掃描器盲點嘅可見症狀。

掃描器亦會特別處理 HTML 入口。佢會解析 `<script type="module" src="...">` 標籤並跟住行，所以你的 `index.html` 實際上係爬行嘅根。內聯 module script 都會被讀取。呢個就係點解一個啱啱 scaffold 出嚟嘅 Vite 專案，可以喺你連一個 JavaScript 檔案都未喺編輯器打開之前，就已經預先打包好只喺 HTML 引用嘅依賴。

理解掃描器有助你診斷典型嘅「新增依賴要完整重新載入」體驗。如果你喺一個掃描器行唔到嘅路徑加入 import——例如喺一個用計算路徑嘅動態 import 後面、喺模板字串裡面、或者喺 plugin 產生嘅虛擬模組裡面——Vite 會遲啲才發現，然後要付重新打包嘅代價。保持 import 喺靜態上可見（字面量指定符、唔好用計算出嚟嘅套件名），係留喺掃描器視野之內嘅實際做法。

## Key Takeaway

Vite's dependency scanner is a fast, shallow static pass over your source that collects bare import specifiers so dependencies can be pre-bundled before the browser asks for them.

## Related Concepts
- Dependency Pre-Bundling
- Static Analysis Limits

## Diagram
```mermaid
flowchart TD
    A[Entry HTML] --> B[Scanner]
    B --> C[Read JS files]
    C --> D[Follow relative imports]
    C --> E[Collect bare specifiers]
    D --> C
    E --> F[Candidate dependency list]
    F --> G[Prebundle dependencies]
    G --> H[Browser serves app]
    H --> I[Missed import triggers rebundle]
```
