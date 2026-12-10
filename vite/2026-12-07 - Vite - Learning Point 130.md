---
title: "2026-12-07 - Vite - Learning Point 130"
tags:
  - learning
  - vite
created: 2026-12-07
---

# The `?url` and `?inline` Suffixes: Asking Vite for a Different Kind of Answer

## English

By default, when you `import logo from './logo.png'`, Vite gives you back the URL of the asset as a string. But this is only one of several possible answers, and Vite lets you pick a different one by appending a query suffix to the import path. Understanding these suffixes is essential because they change the type of the value you get, and getting the type wrong leads to subtle runtime bugs.

The most important suffix is `?url`. On most assets, the default behaviour already gives you a URL, so `?url` is redundant. But for certain file types — notably JavaScript and CSS — the default is to execute or inject the module, not to give you a URL. So `import workerUrl from './worker.js?url'` tells Vite "don't transform this as a module, just give me its URL as a string." This is exactly what you need when passing a path to `new Worker(...)` or to a `<script src>` tag. Without `?url`, Vite would try to transform the file as a module and you'd get an object or a side-effect import instead of a string.

The `?raw` suffix goes the other way: it inlines the file's contents as a string. `import shader from './shader.glsl?raw'` gives you the actual GLSL source text, not a URL. This is useful for shaders, SQL queries, templates, or any text file you want to embed directly into your JavaScript. The file is read at transform time and its bytes become a JavaScript string literal in the output. Note that `?raw` bypasses any plugin that would otherwise transform the file — you get the literal bytes, not the processed version.

The `?inline` suffix is specifically for CSS. Normally, `import './style.css'` causes Vite to inject the CSS into the document as a `<style>` tag (in dev) or extract it into a separate `.css` file (in build). `import styles from './style.css?inline'` instead gives you the CSS as a string, which you can then attach wherever you like — useful for web components that need to embed their own styles in a shadow root.

There is also `?worker`, `?worker&inline`, and `?worker&url` for Web Workers, and `?init` for WebAssembly. Each suffix is a contract: it tells Vite which of several possible transformations to apply, and the value you get back has a different type depending on which you chose. A useful mental model is that the suffix is a question you are asking the resolver, and Vite answers with the appropriate kind of value. Getting the suffix wrong means getting the wrong type, and TypeScript's `vite/client` types will catch most of these — but only if you have them enabled. Without them, a missing `?url` can silently give you an object where you expected a string.

## 中文

預設情況下，當你寫 `import logo from './logo.png'`，Vite 會回傳該資源的 URL 字串。但這只是幾種可能答案之一，Vite 允許你在匯入路徑後面加上查詢後綴，選擇不同的答案。理解這些後綴很重要，因為它們會改變你拿到的值的型別，型別弄錯就會導致隱微的執行期 bug。

最重要的後綴是 `?url`。對大多數資源而言，預設行為本來就給你 URL，所以 `?url` 是多餘的。但對某些檔案類型——尤其是 JavaScript 與 CSS——預設是執行或注入該模組，而不是給你 URL。所以 `import workerUrl from './worker.js?url'` 是在告訴 Vite：「不要把它當模組轉換，只要把它的 URL 當字串給我。」這正是你要把路徑傳給 `new Worker(...)` 或 `<script src>` 時需要的。少了 `?url`，Vite 會嘗試把檔案當模組轉換，你拿到的會是物件或副作用匯入，而不是字串。

`?raw` 後綴走反方向：把檔案內容以字串內嵌。`import shader from './shader.glsl?raw'` 給你的是真正的 GLSL 原始碼文字，不是 URL。這對著色器、SQL 查詢、模板，或任何想直接嵌進 JavaScript 的文字檔都很有用。檔案會在轉換時被讀取，位元組變成輸出中的 JavaScript 字串字面量。注意 `?raw` 會繞過原本會轉換該檔案的外掛——你拿到的是字面位元組，不是處理後的版本。

`?inline` 後綴專用於 CSS。通常 `import './style.css'` 會讓 Vite 把 CSS 注入文件成為 `<style>` 標籤（開發時），或在建置時抽成獨立的 `.css` 檔。`import styles from './style.css?inline'` 則把 CSS 當字串給你，你可以自行貼到任何地方——對需要在 shadow root 裡內嵌自身樣式的 Web Component 特別好用。

另外還有給 Web Worker 用的 `?worker`、`?worker&inline`、`?worker&url`，以及給 WebAssembly 的 `?init`。每個後綴都是一份契約：它告訴 Vite 要套用哪一種轉換，而回傳值的型別會依你的選擇而不同。一個好用的心智模型是：後綴是你向解析器提出的問題，Vite 用對應的值回答。弄錯後綴就拿到錯的型別，而 TypeScript 的 `vite/client` 型別會抓到大部分這類錯誤——但前提是你有啟用它。沒啟用時，少寫一個 `?url` 可能悄悄給你一個物件，而你以為會拿到字串。

## Key Takeaway

Query suffixes like ?url, ?raw, and ?inline are contracts that change the type of value an import returns, so choosing the right one is a type-safety decision, not a stylistic one.

## Related Concepts
- Query suffixes
- Asset URL contract

## Diagram
```mermaid
flowchart TD
    A[Import statement with suffix] --> B{Which suffix}
    B --> C[Default import]
    B --> D[url suffix]
    B --> E[raw suffix]
    B --> F[inline suffix]
    C --> G[Vite decides URL or module]
    D --> H[Returns asset URL string]
    E --> I[Returns file contents string]
    F --> J[Returns CSS as string]
```
