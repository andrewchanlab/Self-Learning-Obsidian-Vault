---
title: "2026-12-04 - Vite - Learning Point 120"
tags:
  - learning
  - vite
created: 2026-12-04
---

# The Optimize-Deps Cache Is Keyed on a Hash, Not on Your Intentions

## English

When Vite starts, it pre-bundles your dependencies into a small number of files under `node_modules/.vite`, and it decides whether to trust that cache by computing a hash. That hash is derived from things like your lockfile contents, the relevant parts of `package.json`, your Vite config, and the version of Vite itself. If the hash matches the value recorded in the cache directory, Vite reuses the pre-bundled output and starts in milliseconds. If it differs, Vite throws the cache away and re-bundles. Understanding this is the difference between treating `node_modules/.vite` as a mysterious folder you occasionally delete and treating it as a cache with a precise invalidation rule.

The practical consequence is that some changes silently trigger a full re-bundle even though you did not touch any dependency. Editing your `vite.config.js` — say, adding an alias or changing `optimizeDeps.include` — changes the config portion of the hash, so the cache is discarded. Upgrading Vite itself changes the version portion, so the cache is discarded. A `npm install` that rewrites your lockfile, even if every installed version is identical, changes the lockfile portion. None of these are bugs; they are the cache being conservative. The cost is a slower first start, not incorrect output.

Conversely, some changes that feel significant do not invalidate the cache at all. Editing your own source files never touches the hash, because pre-bundling only concerns dependencies — your source is transformed per request, not pre-bundled. This is why you can edit application code all day with instant restarts, while a single `npm install` of an unrelated package forces a re-bundle. The two worlds — your code and your dependencies — have completely separate caching strategies, which is the same two-tree split that governs the module graph.

The hash also explains a frustrating symptom: a dependency that you edited by hand inside `node_modules` (patching a library, for instance) may not be picked up. The hash is computed from metadata, not from the file contents of every dependency, so a hand-edited file inside an already-cached package will not necessarily invalidate the pre-bundle. If you are patching a dependency, either use a tool that records the patch in the lockfile (so the hash changes) or delete the cache directory to force a rebuild. This is one of the few cases where manual deletion is the correct answer rather than a superstition.

You can also influence the hash deliberately. `optimizeDeps.include` and `optimizeDeps.exclude` change the config hash and change which dependencies are pre-bundled, so they are a legitimate lever for steering behaviour. If a dependency misbehaves when pre-bundled (a CommonJS library with unusual dynamic requires, say), excluding it forces Vite to serve it differently. The lesson is to think of `node_modules/.vite` as derived data with a documented key, not as state you need to protect — it can always be regenerated, and regenerating it is cheap compared to debugging a stale cache.

## 中文

Vite 啟動時會把依賴預先打包成 `node_modules/.vite` 下的少數檔案，並透過計算雜湊來決定是否信任該快取。雜湊由鎖檔內容、`package.json` 的相關部分、你的 Vite 設定，以及 Vite 本身的版本等推導而來。若雜湊與快取目錄中記錄的值相符，Vite 就重用預打包輸出，毫秒內啟動；若不同，就丟棄快取並重新打包。理解這點，決定你是把 `node_modules/.vite` 當成偶爾刪掉的神秘資料夾，還是當成有精確失效規則的快取。

實務後果是：有些變更會悄悄觸發完整重新打包，即使你沒碰任何依賴。編輯 `vite.config.js`——比如加別名或改 `optimizeDeps.include`——會改變雜湊的設定部分，快取被丟棄。升級 Vite 本身會改變版本部分，快取被丟棄。一次改寫鎖檔的 `npm install`，即使每個已安裝版本都相同，也會改變鎖檔部分。這些都不是 bug，而是快取在保守行事；代價是首次啟動變慢，不是輸出錯誤。

反過來，某些感覺重大的變更完全不會使快取失效。編輯你自己的原始碼從不觸及雜湊，因為預打包只涉及依賴——你的原始碼是逐請求轉換，不是預打包。這就是為何你能整天編輯應用程式碼而重啟依然瞬時，卻因為安裝一個無關套件就強制重新打包。兩個世界——你的程式碼與你的依賴——有完全分離的快取策略，這與支配模組圖的兩棵樹切分是同一個道理。

雜湊也解釋了一個惱人的症狀：你手動編輯 `node_modules` 內的依賴（例如修補某個函式庫）可能不被察覺。雜湊是從中介資料算出，而非逐一讀取每個依賴的檔案內容，所以已快取套件內的手改檔案未必會使預打包失效。若你在修補依賴，要麼用會把修補記錄進鎖檔的工具（讓雜湊改變），要麼刪掉快取目錄強制重建。這是少數手動刪除是正確答案、而非迷信的場合。

你也可以刻意影響雜湊。`optimizeDeps.include` 與 `optimizeDeps.exclude` 會改變設定雜湊，也改變哪些依賴被預打包，因此是引導行為的合法槓桿。若某依賴在預打包時出問題（例如帶有奇怪動態 require 的 CommonJS 函式庫），排除它會迫使 Vite 以不同方式供應。教訓是：把 `node_modules/.vite` 當成有明文記載鍵值的衍生資料，而不是需要保護的狀態——它永遠可以重新產生，而重新產生的成本遠低於除錯一個過期快取。

## Key Takeaway

The pre-bundle cache is invalidated by a hash over your lockfile, config, and Vite version — so config edits and installs force re-bundles while source edits never do.

## Related Concepts
- Dependency pre-bundling
- Lockfile-driven cache invalidation

## Diagram
```mermaid
flowchart TD
    A[Vite start] --> B[Compute hash]
    B --> C[Hash inputs]
    C --> D[Lockfile]
    C --> E[Package json]
    C --> F[Vite config]
    C --> G[Vite version]
    B --> H[Compare with cache]
    H --> I[Match reuse cache]
    H --> J[Mismatch rebuild cache]
```
