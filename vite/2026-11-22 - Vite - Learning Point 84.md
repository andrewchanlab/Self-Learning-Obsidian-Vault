---
title: "2026-11-22 - Vite - Learning Point 84"
tags:
  - learning
  - vite
created: 2026-11-22
---

# The Optimize Deps Decision: Why Some Imports Get Bundled and Others Don't

## English

Dependency pre-bundling (often called 'optimize deps') is the step where Vite takes your bare-specifier imports like import React from 'react' and replaces them with a single bundled file under node_modules/.vite/deps/. But not every import gets this treatment, and understanding the boundary is genuinely useful when something misbehaves.

The rule Vite applies is roughly: an import is a 'dependency' if it resolves to a file inside node_modules and is not itself a linked workspace package or a source file. Bare specifiers that resolve into your own src/ (via a path alias, for example) are treated as source, not dependencies. Files inside a monorepo workspace that are symlinked (npm/yarn/pnpm workspaces, or link:) are also treated as source by default, because they are presumed to be under active development — pre-bundling them would mean you lose HMR on those files. You can override this with the optimizeDeps.include and optimizeDeps.exclude arrays when the default guess is wrong.

The reasons pre-bundling exists are threefold. First, many packages ship hundreds of tiny internal modules (think lodash-es, which has one file per function). Without pre-bundling, importing lodash-es/debounce would trigger hundreds of HTTP requests in dev. Second, some packages ship CommonJS (require/exports), which the browser cannot execute; Vite converts them to ESM as part of pre-bundling. Third, packages sometimes have inconsistent internal import specifiers that only resolve correctly after being flattened into one file.

Pre-bundling is done with esbuild (or in newer Vite versions, Rolldown/Oxc) precisely because it is fast — fast enough to redo the whole thing in a second or two when it discovers a new dependency mid-session. The discovery mechanism is the import analysis pass: whenever Vite sees a bare import it hasn't seen before, it adds it to the dep set and, if the dep cache is stale, triggers a re-bundle and a page reload. This is why you sometimes see 'new dependencies optimized: X' in the terminal and the page reloads by itself.

Two practical consequences. First, if you edit a file inside node_modules directly (say, to patch a bug), pre-bundling will not pick it up until you clear node_modules/.vite or force a re-optimize. Second, if you are developing a local package alongside your app, you almost certainly want it excluded from pre-bundling so that HMR works on it — otherwise every save triggers a full re-bundle of that package. The force flag on the CLI (vite --force) wipes the dep cache and starts fresh, which is the fastest way to recover from a stale-optimize mystery.

## 中文

依賴預打包（常稱 optimize deps）是 Vite 把像 import React from 'react' 這種裸識別符（bare specifier）import 換成 node_modules/.vite/deps/ 下單一打包檔案的步驟。但不是每個 import 都會被這樣處理，理解這條界線在東西出錯時真的很有用。

Vite 套用的規則大致是：一個 import 算「依賴」，若它解析到 node_modules 內的檔案，而且本身不是被連結的 workspace 套件或原始碼檔案。解析到你自己的 src/ 的裸識別符（例如透過路徑別名）會被當作原始碼，不是依賴。monorepo workspace 裡被 symlink 的檔案（npm/yarn/pnpm workspaces 或 link:）預設也被當作原始碼，因為它們被假定正在積極開發中——預打包它們會讓你失去那些檔案的 HMR。當預設猜測錯誤時，你可以用 optimizeDeps.include 與 optimizeDeps.exclude 陣列覆寫。

預打包存在有三個理由。第一，很多套件出貨時包含數百個微小的內部模組（想想 lodash-es，每個函式一個檔案）。沒有預打包的話，import lodash-es/debounce 在開發模式會觸發數百個 HTTP 請求。第二，有些套件出貨時是 CommonJS（require/exports），瀏覽器無法執行；Vite 在預打包時把它們轉成 ESM。第三，套件有時有內部不一致的 import 識別符，只有被攤平成單一檔案後才正確解析。

預打包用 esbuild（或在較新的 Vite 版本用 Rolldown/Oxc）正是因為它快——快到當它在工作階段中途發現新依賴時，能在一兩秒內重做整件事。發現機制是 import 分析這一步：每當 Vite 看到一個沒見過的裸 import，就把它加入依賴集合，若依賴快取已過期，就觸發重新打包並重新載入頁面。這就是為什麼你有時會在終端看到「new dependencies optimized: X」然後頁面自己重新載入。

兩個實務後果。第一，如果你直接編輯 node_modules 內的檔案（比如為了修補一個 bug），預打包不會拾取它，直到你清掉 node_modules/.vite 或強制重新最佳化。第二，如果你在應用程式旁邊開發一個本地套件，你幾乎一定想把它排除在預打包之外，這樣 HMR 才能在它上面運作——否則每次儲存都會觸發那個套件的完整重新打包。CLI 的 force 旗標（vite --force）會清空依賴快取並重新開始，是從「過期最佳化」謎團中恢復最快的方法。

## Key Takeaway

Pre-bundling applies to node_modules dependencies but not to linked workspace packages or aliased source, and the include/exclude arrays are how you correct the guess.

## Related Concepts
- Bare specifiers
- Workspace symlinks

## Diagram
```mermaid
flowchart TD
    A[Import statement found] --> B{Resolves inside node_modules}
    B -->|No| C[Source code handled by dev server]
    B -->|Yes| D{Linked workspace or symlink}
    D -->|Yes| C
    D -->|No| E{Excluded by optimizeDeps exclude}
    E -->|Yes| C
    E -->|No| F[Prebundle with esbuild]
    F --> G[Single bundled file in vite deps]
    G --> H[Browser loads one ESM request]
```
