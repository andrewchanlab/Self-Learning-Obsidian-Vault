---
title: "2026-12-13 - Vite - Learning Point 148"
tags:
  - learning
  - vite
created: 2026-12-13
---

# The Barrel File Problem: Why Re-Exports Slow Down Both Dev and Build

## English

A barrel file is an `index.js` that does nothing but re-export things from sibling files: `export { Button } from './Button.js'`, `export { Card } from './Card.js'`, and so on for fifty components. It is a beloved convention because it lets consumers write `import { Button, Card } from './components'` instead of remembering deep paths. It is also one of the most reliable ways to make a Vite project feel slow, in both development and production, for reasons that are entirely mechanical.

In development, Vite serves modules one request at a time. When your app imports `./components`, the browser must fetch `index.js`, and then — because `index.js` re-exports from fifty files — the browser must fetch all fifty of those files as separate HTTP requests, even though you only wanted one component. Each of those files is then transformed by Vite individually. The waterfall is not Vite's fault; it is the ESM spec faithfully doing what you asked. But the result is that a single import of a barrel file can trigger a hundred requests on first load, and every one of them has to complete before your first component renders.

The production story is different but no less painful. Bundlers like Rolldown — which replaced Rollup as Vite's bundler in Vite 8 — try to tree-shake unused re-exports, and they are quite good at it when the barrel is simple. But tree-shaking requires the bundler to prove that a re-export has no side effects. If any file in the barrel has a top-level side effect — a `console.log`, a global registration, a polyfill that runs on import — the bundler must keep it, and once it keeps one file, it often has to keep the whole chain because the re-export graph is now considered live. A single side-effectful file in a barrel of fifty can pull all fifty into your production bundle.

The fix is not to abolish barrels but to treat them as a public API surface rather than an internal convenience. If your app is the only consumer, import directly from the file you need — `import { Button } from './components/Button.js'` — and let your editor's auto-import do the typing. Reserve barrels for the entry point of a published library, where the convenience for external consumers is worth the cost. Some teams go further and configure their linter to forbid importing from a directory index inside the same package, which makes the rule enforceable rather than aspirational.

There is a middle path worth knowing: some bundlers and Vite plugins can be configured to treat barrel files as transparent during tree-shaking, so that a re-export is inlined at the import site rather than materialised as a module. That helps production but does nothing for development, because the dev server still has to serve each file individually. The only real cure for the dev-side waterfall is to reduce the number of files a single import pulls in — which means fewer, or narrower, barrels.

## 中文

Barrel file（桶檔）就是一個只負責把隔壁檔案重新匯出的 `index.js`：`export { Button } from './Button.js'`、`export { Card } from './Card.js'`，五十個元件就這樣列下去。這是個很受歡迎的慣例，因為使用端可以寫 `import { Button, Card } from './components'`，不必記住很深的路徑。但它同時也是讓 Vite 專案在開發和生產兩邊都感覺變慢最可靠的方法之一，原因完全是機械性的。

在開發時，Vite 一次只服務一個模組請求。當你的應用 import `./components`，瀏覽器必須抓 `index.js`，接著——因為 `index.js` 從五十個檔案重新匯出——瀏覽器必須把這五十個檔案當成五十個獨立 HTTP 請求抓下來，即使你只要一個元件。每一個檔案之後還要被 Vite 個別轉換。這個瀑布不是 Vite 的錯，是 ESM 規範忠實地做了你要求的事。但結果就是：一次對 barrel file 的 import，在首次載入時可能觸發上百個請求，而且每一個都要完成，你的第一個元件才會渲染。

生產端的故事不一樣，但一樣痛。像 Rolldown 這樣的打包器（自 Vite 8 起取代咗 Rollup 做 Vite 嘅打包器）會試著 tree-shake 掉沒用到的重新匯出，而當 barrel 很單純時，它們做得相當好。但 tree-shaking 要求打包器能證明某個重新匯出沒有副作用。如果 barrel 裡任何一個檔案有頂層副作用——一個 `console.log`、一次全域註冊、一個在 import 時就執行的 polyfill——打包器就必須保留它；而一旦保留了一個檔案，它往往得保留整條鏈，因為重新匯出的圖現在被視為活的。五十個檔案的 barrel 裡只要有一個帶副作用，就可能把五十個全部拉進你的生產 bundle。

解法不是廢掉 barrel，而是把它當成公開 API 的表面，而不是內部的方便工具。如果只有你自己的應用在用，就直接從你需要的檔案 import——`import { Button } from './components/Button.js'`——讓編輯器的自動 import 幫你打字。把 barrel 留給已釋出函式庫的入口點，那裡對外部使用者的方便值得這個成本。有些團隊更進一步，設定 linter 禁止在同一個套件內從目錄的 index 匯入，讓規則可被強制執行，而不是隻靠口號。

還有一條值得知道的中間路線：某些打包器和 Vite 外掛可以設定成在 tree-shaking 時把 barrel file 視為透明，讓重新匯出在使用點被內聯，而不是實體化成一個模組。這對生產有幫助，但對開發毫無作用，因為 dev server 還是得一個一個檔案服務。開發端瀑布唯一的真正解藥，是減少單一次 import 拉進來的檔案數量——也就是更少、或更窄的 barrel。

## Key Takeaway

Barrel files multiply module requests in development and can defeat tree-shaking in production, so reserve them for public package entry points rather than internal convenience.

## Related Concepts
- Tree Shaking
- ES Modules

## Diagram
```mermaid
flowchart TD
    A[App imports components] --> B[Browser fetches index js]
    B --> C[Index reexports fifty files]
    C --> D[Browser fetches all fifty]
    D --> E[Vite transforms each file]
    E --> F[First component renders]
    C --> G[Rollup treeshakes]
    G --> H[Side effect keeps whole chain]
```
