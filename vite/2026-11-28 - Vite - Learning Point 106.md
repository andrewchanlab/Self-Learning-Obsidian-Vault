---
title: "2026-11-28 - Vite - Learning Point 106"
tags:
  - learning
  - vite
created: 2026-11-28
---

# Why Vite Has No Loader: Convention Over Configuration in the Transform Chain

## English

If you come from webpack, you carry a mental model: every file type needs a loader, and you list those loaders in `module.rules`. CSS needs `css-loader` plus `style-loader`. TypeScript needs `ts-loader` or `babel-loader`. Images need `file-loader` or `asset-module`. The config file grows before the first line of app code is written. Vite deliberately does not have this concept. There is no `loaders` array, no `module.rules`, no rule-matching by file extension. Instead, Vite ships with a default set of transforms baked into the pipeline, and plugins add more when you need them.

Out of the box, Vite understands `.js`, `.ts`, `.jsx`, `.tsx`, `.css`, `.json`, `.svg`, `.wasm`, and a handful of others. A `.ts` file is stripped of types by esbuild (or Oxc in newer versions) without any configuration. A `.css` file becomes a JavaScript module that injects a style tag in dev and is extracted in build. A `.json` file becomes an ES module. A `.svg` import becomes a URL string by default; add `?raw` to get the source, or install a plugin to turn it into a component. The default transforms are not magic — they are simply pre-registered in the plugin container, and you can override them.

The reason this works is that Vite's transform pipeline is keyed on the file extension and the query string, not on user-written rules. The pipeline asks: "What is the extension? Is there a query suffix? Is there a plugin that claims this file?" If no plugin claims it, Vite falls back to treating it as an asset URL. This means adding a new file type is a two-step operation: install a plugin (or write one), and import the file. You never edit a central config to register a loader. The plugin's `transform` hook matches on the file id and does the work.

This design has trade-offs worth naming. The upside is that a new Vite project works on day one with TypeScript, CSS, JSON, and SVG without a config file at all — the "zero-config" promise is real for the common cases. The downside is that when something goes wrong, there is no config file to inspect. If a `.md` file fails to import, the answer is not "look at your rules" but "install `vite-plugin-md` or write a plugin". The mental model shifts from "I declare what I want" to "Vite already knows most things; I only intervene when it doesn't".

There is a subtle gotcha for people migrating from webpack: a Vite plugin is not the same as a loader. A loader transforms a file; a Vite plugin can also hook into resolution, server middleware, HMR, and the build output. A single plugin often does what several loaders did in webpack. If you find yourself wanting a `chainWebpack`-style API, the answer is usually to write a small plugin with a `transform` hook and a `resolveId` hook, and let the container wire it up. The absence of loaders is not a missing feature — it is a deliberate choice to keep the config surface small and the defaults sensible.

## 中文

如果你從 webpack 過來，你帶著一套心智模型：每一種檔案型別都需要一個 loader，而你在 `module.rules` 裡列出那些 loader。CSS 需要 `css-loader` 加 `style-loader`。TypeScript 需要 `ts-loader` 或 `babel-loader`。圖片需要 `file-loader` 或 asset module。應用程式碼還沒寫一行，設定檔就已經膨脹了。Vite 刻意沒有這個概念。沒有 `loaders` 陣列、沒有 `module.rules`、沒有依副檔名比對規則。取而代之，Vite 自帶一組預設轉換，內建在管線中，而插件只在你需要時才加入更多。

開箱即用，Vite 就懂 `.js`、`.ts`、`.jsx`、`.tsx`、`.css`、`.json`、`.svg`、`.wasm` 以及其他一些格式。`.ts` 檔會被 esbuild（或較新版本的 Oxc）剝掉型別，不需任何設定。`.css` 檔會變成一個 JavaScript 模組，在開發時注入 style 標籤、在建置時被抽取。`.json` 檔會變成 ES 模組。`.svg` 匯入預設變成 URL 字串；加上 `?raw` 取得原始碼，或安裝插件把它變成元件。預設轉換不是魔法——它們只是預先註冊在插件容器裡，你可以覆寫。

這能運作的原因是：Vite 的轉換管線是以副檔名與查詢字串為鍵，而不是以使用者寫的規則為鍵。管線會問：「副檔名是什麼？有沒有查詢後綴？有沒有插件認領這個檔案？」如果沒有插件認領，Vite 就退回把這個檔案當作資源 URL 處理。這表示新增一種檔案型別是兩步驟操作：安裝插件（或自己寫一個），然後匯入檔案。你永遠不用編輯中央設定來註冊 loader。插件的 `transform` hook 會依檔案 id 比對並完成工作。

這個設計有值得點名的取捨。好處是：新的 Vite 專案第一天就能處理 TypeScript、CSS、JSON、SVG，完全不需要設定檔——「零設定」的承諾在常見情況下是真的。壞處是：出錯時沒有設定檔可以檢查。如果 `.md` 檔匯入失敗，答案不是「看你的規則」，而是「安裝 `vite-plugin-md` 或寫一個插件」。心智模型從「我宣告我要什麼」轉變成「Vite 已經懂大部分東西；我只在它不懂時介入」。

對從 webpack 遷移過來的人有個微妙陷阱：Vite 插件不等於 loader。loader 轉換一個檔案；Vite 插件還能掛進解析、伺服器中介軟體、HMR 和建置輸出。一個插件常常做了 webpack 裡好幾個 loader 的事。如果你發現自己想要 `chainWebpack` 風格的 API，答案通常是寫一個帶 `transform` hook 與 `resolveId` hook 的小插件，讓容器幫你接線。沒有 loader 不是少了功能——而是刻意選擇，讓設定面積小、預設值合理。

## Key Takeaway

Vite replaces webpack's loader rules with a convention-based transform pipeline keyed on file extension and query string, trading explicit config for sensible defaults.

## Related Concepts
- webpack loader rules
- Vite's default transforms

## Diagram
```mermaid
flowchart TD
    A[Import file] --> B[Vite pipeline]
    B --> C{Extension known}
    C -->|yes| D[Default transform]
    C -->|no| E{Plugin claims id}
    E -->|yes| F[Plugin transform]
    E -->|no| G[Asset URL fallback]
    D --> H[Module output]
    F --> H
    G --> H
```
