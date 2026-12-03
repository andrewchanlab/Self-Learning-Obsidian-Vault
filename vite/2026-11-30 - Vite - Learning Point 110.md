---
title: "2026-11-30 - Vite - Learning Point 110"
tags:
  - learning
  - vite
created: 2026-11-30
---

# The Anatomy of a Vite Transform: Parse, Rewrite, Regenerate

## English

When you ask Vite for a module, the server does not hand back your file byte-for-byte. It runs the source through a pipeline that roughly looks like: read from disk, run each plugin's transform hook in order, and finally produce a string of JavaScript the browser can execute. The key mental model is that a transform is a pure function from (code, id) to (newCode, sourceMap). The `id` is Vite's internal name for a module — usually an absolute file path, sometimes with a query suffix like `?raw` or `?url`. Because the function is pure, Vite can memoise it, which is exactly what the transform result cache does.

Consider a small example. You write `import styles from './button.module.css'`. Vite first resolves the specifier to an absolute path plus a query, then calls the plugin container. The CSS plugin sees the `id` ends in `.module.css`, parses the file, hashes the class names, stores the mapping, and returns a JavaScript module whose default export is that mapping object, plus a side-effect import that injects the stylesheet. What reaches the browser is not CSS at all — it is a tiny JS module. That is why `console.log(styles)` shows you an object, not a string.

The same shape applies to TypeScript (esbuild or Oxc strips types and lowers syntax), JSX (transformed to `createElement` or the automatic runtime calls), JSON (wrapped as `export default {...}` with named exports if statically analysable), and `.vue` or `.svelte` files (the framework plugin splits one file into multiple virtual modules). Each of these is a plugin returning a string. Vite itself does very little of the heavy lifting; it orchestrates.

The output of a transform must be valid ES module syntax, because the browser will `import` it directly. This is the constraint that shapes everything else. A plugin cannot emit CommonJS, cannot rely on `require`, and cannot assume any bundler will later concatenate files. If a plugin needs to emit helper code (like the CSS injection function), it must emit it as an import from a Vite-provided virtual module, or inline it as a string in the returned code.

Finally, every transform must produce a source map, or at least declare that it does not. Vite chains these maps together so that when you set a breakpoint in DevTools, the debugger jumps to your original TypeScript line, not the emitted JavaScript. If a plugin forgets to return a map, Vite warns you, and your stack traces will point at the wrong place. This is one of the most common sources of confusing debugging sessions.

## 中文

當你向 Vite 請求一個模組時，伺服器並不是原封不動地把檔案回傳給你。它會把原始碼送進一條管線，大致流程是：從磁碟讀取、依序執行每個外掛的 transform 鉤子，最後產出一段瀏覽器可以執行的 JavaScript 字串。關鍵的心智模型是：transform 是一個純函數，輸入是 (code, id)，輸出是 (newCode, sourceMap)。`id` 是 Vite 內部的模組名稱——通常是絕對檔案路徑，有時會帶查詢字尾，例如 `?raw` 或 `?url`。因為它是純函數，Vite 就可以做記憶化（memoise），這正是 transform 結果快取在做的事。

舉個小例子。你寫 `import styles from './button.module.css'`。Vite 先把這個 specifier 解析成絕對路徑加查詢字串，然後呼叫外掛容器。CSS 外掛看到 `id` 以 `.module.css` 結尾，就解析檔案、把 class 名稱雜湊、記下對應表，然後回傳一個 JavaScript 模組，其 default export 就是那個對應物件，另外附上一個會注入樣式表的副作用 import。真正送到瀏覽器的根本不是 CSS——而是一個小小的 JS 模組。這就是為什麼 `console.log(styles)` 印出來的是物件而不是字串。

同樣的形狀適用於 TypeScript（由 esbuild 或 Oxc 剝除型別並降級語法）、JSX（轉成 `createElement` 或自動 runtime 呼叫）、JSON（包成 `export default {...}`，若可靜態分析則加上具名匯出），以及 `.vue` 或 `.svelte` 檔（框架外掛把單一檔案拆成多個虛擬模組）。以上每一個都是外掛回傳字串。Vite 自己其實做得不多，它主要是編排者。

transform 的輸出必須是合法的 ES module 語法，因為瀏覽器會直接 `import` 它。這個限制塑造了其他一切。外掛不能輸出 CommonJS、不能依賴 `require`、也不能假設之後會有打包器把檔案串接起來。如果外掛需要輸出輔助程式碼（例如 CSS 注入函式），它必須以從 Vite 提供的虛擬模組 import 的形式輸出，或者直接內嵌成字串。

最後，每個 transform 都必須產生 source map，或至少宣告它不產生。Vite 會把這些 map 串接起來，所以當你在 DevTools 設中斷點時，除錯器會跳到原本的 TypeScript 行，而不是輸出的 JavaScript。如果外掛忘了回傳 map，Vite 會警告你，而你的 stack trace 就會指到錯誤的位置。這是除錯時最常見的困惑來源之一。

## Key Takeaway

A Vite transform is a pure (code, id) to (newCode, map) function, and every plugin in the chain must respect ES module output and source map chaining.

## Related Concepts
- Plugin Container
- Source Maps

## Diagram
```mermaid
flowchart TD
    A[Request Module] --> B[Read From Disk]
    B --> C[Resolve Id With Query]
    C --> D[Plugin Container Transform Hooks]
    D --> E[Pure Function Code And Id]
    E --> F[Transform Result Cache]
    F --> G[New Code And SourceMap]
    G --> H[Valid ES Module To Browser]
```
