---
title: "2026-12-07 - Vite - Learning Point 128"
tags:
  - learning
  - vite
created: 2026-12-07
---

# The Server-Side Transform Pipeline: What Actually Happens Between Disk and Browser

## English

When you request a `.vue`, `.ts`, or `.jsx` file from the Vite dev server, the bytes on disk are almost never what the browser receives. Vite runs the file through a chain of plugins — each one implementing hooks like `transform`, `load`, or `resolveId` — and the output of one plugin becomes the input of the next. Think of it like an assembly line: a TypeScript plugin strips type annotations, a Vue plugin compiles the SFC into a JavaScript module, a CSS plugin extracts `<style>` blocks into separate requests, and finally Vite's own import-analysis plugin rewrites every `import` statement into a URL the browser can actually fetch (e.g. `import './foo.ts'` becomes `import '/src/foo.ts?t=1699999999'`).

The order of this chain is not arbitrary. Plugins declare an `enforce` field with values like `'pre'` or `'post'`, and Vite sorts them into buckets: pre-plugins run before its core plugins, normal plugins run in the middle, post-plugins run after. Additionally, each hook can carry an `order` option (`'pre'`, `'post'`, or omitted/`null`) that sorts within the bucket — note that `'normal'` is a plugin-level `enforce` bucket, not a valid hook `order` value. This is why a plugin that needs to see raw source (like a macro processor) must declare `enforce: 'pre'`, while a plugin that wants to see final JavaScript must use `'post'`. Getting this wrong is one of the most common sources of "my plugin doesn't seem to run" bugs.

Crucially, the dev server does this per request, on demand. If you edit one file, only that file (and files that import it, thanks to the module graph) get re-transformed. The result is cached in memory keyed by the file's content, so a browser refresh serves the same transform again without redoing the work. This is the fundamental difference from a bundler like Webpack: there is no single pass over the whole project, only a stream of individual transform jobs triggered by HTTP requests.

The `transform` hook receives two arguments: the source code string and an `id` (usually the file path, possibly with a query suffix like `?raw`). It can return a string, an object with `{ code, map }`, or `null` to indicate no change. Returning `null` is meaningful — it lets Vite know the plugin didn't handle this file, and the pipeline continues to the next plugin. If every plugin returns `null`, the file is served as-is (or fails, depending on the file type).

Understanding this pipeline demystifies a lot of Vite behaviour. When you wonder why your `.tsx` file works in dev without a Babel config, the answer is that Vite's own transform runs as part of this chain — in Vite 8 that transformation is done by Oxc, not esbuild (the `esbuild` option is deprecated in favour of `oxc`). When you wonder why a CSS import shows up as a separate `<style>` tag, it's because the CSS plugin emitted a JS module that calls a helper to inject the style. Every "magic" feature in Vite is a plugin somewhere in this chain, and knowing the chain's shape is the key to debugging and extending it.

## 中文

當你向 Vite 開發伺服器請求一個 `.vue`、`.ts` 或 `.jsx` 檔案時，磁碟上的位元組幾乎永遠不是瀏覽器最終收到的內容。Vite 會把檔案送進一條外掛鏈——每個外掛實作 `transform`、`load`、`resolveId` 等鉤子——某個外掛的輸出就是下一個外掛的輸入。可以想像成一條生產線：TypeScript 外掛剝掉型別標註，Vue 外掛把單檔案元件編譯成 JavaScript 模組，CSS 外掛把 `<style>` 區塊抽成獨立請求，最後 Vite 自己的 import 分析外掛把每個 `import` 語句改寫成瀏覽器真的能抓取的 URL（例如 `import './foo.ts'` 變成 `import '/src/foo.ts?t=1699999999'`）。

這條鏈的順序不是隨意的。外掛會宣告 `enforce` 欄位，值可以是 `'pre'` 或 `'post'`，Vite 會把它們分桶排序：pre 外掛在核心外掛之前跑，normal 外掛跑中間，post 外掛在最後。此外，每個鉤子還可以帶一個 `order` 選項（`'pre'`、`'post'`，或省略／`null`），負責桶內的細部排序——請注意 `'normal'` 是外掛層級的 `enforce` 分桶，並不是合法的鉤子 `order` 值。這就是為什麼需要看到原始碼的外掛（例如巨集處理器）必須宣告 `enforce: 'pre'`，而想看到最終 JavaScript 的外掛要用 `'post'`。搞錯這點是「我的外掛好像沒跑」這類 bug 最常見的來源之一。

關鍵在於，開發伺服器是逐請求、按需執行這條鏈的。你改了一個檔案，只有那個檔案（以及透過模組圖匯入它的檔案）會被重新轉換。結果會以檔案內容為鍵快取在記憶體中，所以瀏覽器重新整理時可以直接拿到同一份轉換結果，不必重做。這正是與 Webpack 這類打包器的根本差異：沒有對整個專案的一次性掃描，只有一連串由 HTTP 請求觸發的個別轉換工作。

`transform` 鉤子收到兩個參數：原始碼字串與 `id`（通常是檔案路徑，可能附帶像 `?raw` 這樣的查詢後綴）。它可以回傳字串、帶 `{ code, map }` 的物件，或回傳 `null` 表示不變更。回傳 `null` 是有意義的——它讓 Vite 知道這個外掛沒處理這個檔案，流程繼續交給下一個外掛。如果所有外掛都回傳 `null`，檔案就原樣送出（或依檔案類型失敗）。

理解這條管線能解開很多 Vite 行為之謎。當你納悶為什麼 `.tsx` 在開發時不用 Babel 設定就能跑，答案是 Vite 自己的轉換是這條鏈的一部分——在 Vite 8 裡，這個轉換由 Oxc 負責，而不是 esbuild（`esbuild` 選項已棄用，改用 `oxc`）。當你納悶為什麼 CSS 匯入會變成獨立的 `<style>` 標籤，是因為 CSS 外掛送出一個會呼叫輔助函式注入樣式的 JS 模組。Vite 每一個「魔法」功能，某處都是這條鏈上的一個外掛；掌握這條鏈的形狀，就是除錯與擴充它的鑰匙。

## Key Takeaway

Every byte the browser sees in dev has passed through an ordered chain of plugin hooks, and knowing that order is the key to debugging and extending Vite.

## Related Concepts
- Plugin enforce and order
- On-demand transformation

## Diagram
```mermaid
flowchart TD
    A[Request for file] --> B[ResolveId hooks]
    B --> C[Load hooks]
    C --> D[Pre plugins transform]
    D --> E[Core plugins transform]
    E --> F[Post plugins transform]
    F --> G[Import analysis rewrite]
    G --> H[Cache and serve to browser]
```
