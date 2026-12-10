---
title: "2026-12-09 - Vite - Learning Point 136"
tags:
  - learning
  - vite
created: 2026-12-09
---

# What Happens When Vite Cannot Load a Module

## English

Module resolution is the act of turning a specifier—the string inside `import ... from '...'`—into an actual file path on disk. It sounds mechanical, but it is the single most common source of confusing errors in a Vite project, because the browser and the bundler resolve specifiers by different rules, and Vite sits between them translating one into the other. Understanding what Vite can and cannot resolve turns a wall of red text into a diagnosis.

The browser understands exactly two kinds of specifier: absolute URLs (starting with `/`, or a full `https://` URL) and relative paths (`./foo.js`, `../bar.js`). It does not understand bare specifiers like `import React from 'react'`, because it has no notion of node_modules. Vite's job in dev is to rewrite every bare specifier into an absolute URL that the browser can fetch, usually pointing at the pre-bundled copy in node_modules/.vite/deps. When that rewrite fails, you get an error like 'Failed to resolve import "react" from "src/App.jsx"'. The message tells you the specifier and the importer; the fix is almost always that the package is not installed, is misspelled, or is installed in a place Vite is not looking (a hoisted monorepo layout, for instance).

A second class of failures is the extension problem. Node's resolution algorithm will happily try `.js`, `.jsx`, `.ts`, `.tsx`, and directory index files in order, but the browser will not: `import './utils'` in a browser is a request for a file literally named `utils` with no extension. Vite bridges this by resolving extensions itself during the rewrite, using the `resolve.extensions` list in your config. If you import `./utils` and the file is `utils.tsx`, Vite finds it; but if you import `./utils` from a file that is itself loaded by the browser without going through Vite (a raw script tag, say), it will 404. This is why the safest habit is to write explicit extensions in imports, even though Vite lets you omit them.

A third class is the package-exports problem. Modern packages declare an `exports` field in package.json that maps subpaths to files, and may restrict which subpaths are importable at all. If a package says `"./foo": "./dist/foo.js"`, then `import 'pkg/foo'` works and `import 'pkg/dist/foo.js'` may be blocked, or vice versa. Vite honours `exports` and the `browser` field, and it also applies conditions like `import`, `require`, `development`, and `production`. A package that resolves fine in Node but fails in Vite usually has an `exports` map that does not include the condition Vite is asking for. The error message will mention the specifier and the package; the fix is to look at the package's `exports` field and see which conditions it declares.

The last class is the one that is not really a resolution failure at all: the file exists, Vite resolves it, but the transform throws. This can look similar because the browser reports it as a failed module load, but the stack trace points into your code or a plugin, not into the resolver. Learning to distinguish 'could not find' from 'found but could not compile' is half the battle. If the error names a specifier and an importer, it is resolution. If it names a line and a column inside a file you can open, it is a transform. The two have completely different fixes, and conflating them is the most common reason people spend an hour on a five-minute problem.

## 中文

模組解析（module resolution）係將 specifier——即係 `import ... from '...'` 入面嗰串字——變成磁碟上真實檔案路徑嘅動作。聽落好機械化，但佢係 Vite 專案裡面最常見嘅困惑錯誤來源，因為瀏覽器同 bundler 用唔同規則解析 specifier，而 Vite 就坐喺中間，將一邊翻譯成另一邊。明白 Vite 解析得到啲乜、解析唔到啲乜，就可以將一牆紅字變成診斷。

瀏覽器只明白兩種 specifier：絕對 URL（以 `/` 開頭，或者完整嘅 `https://` URL）同相對路徑（`./foo.js`、`../bar.js`）。佢唔明白 `import React from 'react'` 呢類裸 specifier（bare specifier），因為佢根本冇 node_modules 呢個概念。Vite 喺 dev 環境嘅工作，就係將每個裸 specifier 改寫成瀏覽器抓得到嘅絕對 URL，通常指向 node_modules/.vite/deps 裡面預先打包好嘅副本。當改寫失敗，你就會見到類似「Failed to resolve import "react" from "src/App.jsx"」嘅錯誤。訊息會話你知個 specifier 同 importer；解決方法幾乎總係個 package 未安裝、串錯字、或者安裝喺 Vite 唔會望嘅位置（例如 monorepo 嘅 hoisting 佈局）。

第二類失敗係副檔名問題。Node 嘅解析演算法會樂意依次試 `.js`、`.jsx`、`.ts`、`.tsx` 同目錄 index 檔案，但瀏覽器唔會：`import './utils'` 喺瀏覽器裡面，係要求一個字面上叫 `utils`、冇副檔名嘅檔案。Vite 喺改寫期間用你 config 嘅 `resolve.extensions` 清單自己解析副檔名，從而搭通兩邊。如果你 import `./utils` 而檔案係 `utils.tsx`，Vite 搵得到；但如果你喺一個唔經 Vite、由瀏覽器直接載入嘅檔案（例如原始 script tag）裡面 import `./utils`，就會 404。呢個就係點解最安全嘅習慣係喺 import 寫明副檔名，即使 Vite 容許你省略。

第三類係 package exports 問題。現代 package 喺 package.json 宣告 `exports` 欄位，將子路徑對應到檔案，而且可能限制邊啲子路徑根本 import 唔到。如果個 package 寫 `"./foo": "./dist/foo.js"`，咁 `import 'pkg/foo'` 行得通，而 `import 'pkg/dist/foo.js'` 可能被封鎖，或者反過來。Vite 尊重 `exports` 同 `browser` 欄位，亦會套用 `import`、`require`、`development`、`production` 等條件。一個喺 Node 解析得好、但喺 Vite 失敗嘅 package，通常係佢嘅 `exports` map 冇包含 Vite 要求嘅條件。錯誤訊息會提到 specifier 同 package；解決方法係睇個 package 嘅 `exports` 欄位，睇佢宣告咗邊啲條件。

最後一類其實根本唔係解析失敗：檔案存在、Vite 解析得到，但轉換嗰陣拋錯。呢個睇落好似，因為瀏覽器都係報模組載入失敗，但 stack trace 指向你嘅程式碼或者外掛，唔係指向解析器。學識分辨「搵唔到」同「搵到但編譯唔到」，就係贏咗一半。如果錯誤提到 specifier 同 importer，就係解析問題。如果佢提到你可以打開嘅檔案裡面某一行某一列，就係轉換問題。兩者嘅解決方法完全唔同，而將佢哋混為一談，就係人們喺一個五分鐘問題上面花一個鐘嘅最常見原因。

## Key Takeaway

Most Vite errors are resolution failures (a specifier that cannot be turned into a file path) rather than transform failures, and telling the two apart by reading whether the message names a specifier or a line of code is the fastest route to a fix.

## Related Concepts
- The Two Kinds of Failures: Resolution Errors vs Transform Errors
- Package Exports and the 'browser' Field

## Diagram
```mermaid
flowchart TD
    A[Import specifier in source] --> B{Specifier kind}
    B -->|Bare| C[Vite rewrites to prebundled URL]
    B -->|Relative or absolute| D[Vite resolves extensions]
    C --> E{Resolve succeeded}
    D --> E
    E -->|Yes| F[Browser fetches module]
    E -->|No| G[Failed to resolve import error]
    G --> H[Check install spelling or layout]
```
