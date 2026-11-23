---
title: "2026-11-23 - Vite - Learning Point 88"
tags:
  - learning
  - vite
created: 2026-11-23
---

# Package Exports and the 'browser' Field: How Vite Picks Which Entry to Load

## English

When you write import { debounce } from 'lodash-es', something has to decide which file on disk that string means. Node.js and bundlers follow a resolution algorithm with a defined order: first the package.json 'exports' field, then fallbacks like 'module', 'browser', and 'main'. Vite implements this via its resolver, and the conditions it passes matter enormously, because a package can expose different files for different environments — a browser build, a Node build, a development build with extra warnings.

A modern package.json might declare an exports map with a 'browser' condition that points at an ESM file, a 'node' condition that points at a CJS file, and a 'default' fallback. When Vite resolves an import for the browser, it passes conditions like 'browser', 'import', and 'module', plus 'development' or 'production' depending on the mode. If the package author wired these up correctly, you get the right file automatically. If they did not — say the browser build imports 'fs' — you get a resolution error that looks like Vite is broken when it is really the package's metadata.

The older 'browser' field is a separate, blunter mechanism: it is an object mapping module paths to replacements, historically used to swap a Node module for a browser shim (for example, mapping './lib/node.js' to './lib/browser.js'). Some packages also use it to map a dependency to false, meaning 'pretend this module is empty'. Vite honours this field, which is why a package that works in Node can suddenly behave differently under Vite — a feature you expected may be a no-op stub because the browser field told the bundler to replace it.

This is also where the 'dual package hazard' bites. If a dependency ships both ESM and CJS builds, and some of your code resolves the ESM entry while another part (perhaps a CJS-only dependency) pulls in the CJS entry, you can end up with two copies of the library in the bundle, each with its own module-level state. Singletons break: two caches, two event emitters, two React copies. Vite's dependency pre-bundling usually collapses these into one, but only for dependencies it pre-bundles; a linked workspace package may escape that treatment.

Practically, when an import resolves to something surprising, inspect the package's package.json before assuming a Vite bug. Look at 'exports', 'module', 'browser', and 'main', and check whether the conditions Vite passes will match what you expect. The resolve.conditions and resolve.mainFields options in the config let you adjust the order, which is occasionally necessary for a stubborn package. Understanding this layer turns a class of baffling 'module not found' or 'two instances of X' bugs into a five-minute metadata check.

## 中文

當你寫 import { debounce } from 'lodash-es'，必須有東西決定那個字串在磁碟上指哪個檔案。Node.js 與打包器遵循一套有既定順序的解析演算法：先看 package.json 的 'exports' 欄位，再看 'module'、'browser'、'main' 等後備。Vite 透過其解析器實作這套規則，而它傳入的條件（conditions）至關重要，因為一個套件可以為不同環境暴露不同檔案——瀏覽器版、Node 版、帶額外警告的開發版。

一個現代 package.json 可能宣告 exports 映射，其中 'browser' 條件指向 ESM 檔、'node' 條件指向 CJS 檔，並有 'default' 後備。當 Vite 為瀏覽器解析 import 時，它會傳入 'browser'、'import'、'module' 等條件，並依模式加上 'development' 或 'production'。若套件作者正確接好這些，你會自動拿到對的檔案。若他們沒接好——比如瀏覽器版卻 import 'fs'——你會得到一個看起來像 Vite 壞掉的解析錯誤，但其實是該套件的中繼資料問題。

較舊的 'browser' 欄位是另一個更粗糙的機制：它是一個把模組路徑映射到替代品的物件，歷史上用來把 Node 模組換成瀏覽器墊片（例如把 './lib/node.js' 映射到 './lib/browser.js'）。有些套件也用它把某個依賴映射為 false，意思是「假裝這個模組是空的」。Vite 尊重這個欄位，這就是為何一個在 Node 中可用的套件在 Vite 下可能突然行為不同——你期待的功能可能只是個 no-op 空殼，因為 browser 欄位叫打包器替換掉它。

「雙套件危害」（dual package hazard）也在這裡咬人。若某依賴同時提供 ESM 與 CJS 建置，而你部分程式碼解析到 ESM 入口、另一部分（也許是某個只支援 CJS 的依賴）拉進 CJS 入口，你最終可能在 bundle 裡有兩份該函式庫，各自持有模組層級狀態。單例就破了：兩個快取、兩個事件發射器、兩份 React。Vite 的依賴預打包通常會把它們收斂成一份，但只限於它預打包的依賴；一個被 link 的工作區套件可能逃過這道處理。

實務上，當某個 import 解析到令人意外的東西，先檢查該套件的 package.json，再假設是 Vite 的錯。看 'exports'、'module'、'browser'、'main'，並確認 Vite 傳入的條件會符合你的預期。設定中的 resolve.conditions 與 resolve.mainFields 選項讓你調整順序，偶爾對某個固執的套件是必要的。理解這一層，能把一整類令人困惑的「找不到模組」或「X 有兩個實例」的 bug，變成五分鐘的中繼資料檢查。

## Key Takeaway

Which file an import resolves to is decided by package metadata and the conditions Vite passes, so read package.json before blaming the bundler.

## Related Concepts
- Package exports map
- Dual package hazard

## Diagram
```mermaid
flowchart TD
    A[Import statement] --> B[Vite resolver]
    B --> C[Read package json]
    C --> D[Exports field]
    D --> E[Conditions browser import module]
    E --> F[Browser ESM file]
    C --> G[Browser field fallback]
    G --> H[Replacement or stub]
```
