---
title: "2026-11-30 - Vite - Learning Point 111"
tags:
  - learning
  - vite
created: 2026-11-30
---

# The Virtual Module: Files That Do Not Exist on Disk

## English

One of Vite's most powerful ideas is the virtual module: a module whose `id` is not a real path on disk. Instead, the `id` is a synthetic string (often something like `virtual:my-plugin-config` or `\0my-plugin-runtime`), and a plugin's `resolveId` hook claims it while its `load` hook supplies the code. The browser sees a normal `import` URL — Vite serves the transformed code over HTTP — but the file never existed on your filesystem. This is how frameworks inject runtime helpers, how CSS modules get their injection code, and how tooling like `vite-plugin-inspect` provides a virtual UI.

The leading `\0` convention is worth knowing. In Rollup and Vite, a `\0` prefix marks a module as internal — it signals to other plugins and to Vite's own URL handling that this id should not be treated as a normal file path, should not be passed to the filesystem, and should not be exposed as a URL. If you write a plugin and want a virtual module that other plugins cannot accidentally intercept, prefix the id with `\0`. If you want it user-importable (so `import 'virtual:foo'` from source works), use a readable prefix like `virtual:` and document it. The two choices signal different intents.

A concrete use case: a plugin that reads a `config.json` at build time and exposes it as `import config from 'virtual:app-config'`. The plugin's `resolveId` returns the id when it sees that string; `load` reads the JSON, stringifies it, and returns `export default {...}`. Now every module in your app can import the same config without a relative path, and the plugin can hot-reload the config file and invalidate just that virtual module when it changes. This is cleaner than `import.meta.glob` for a single well-known file.

Another use: a plugin that generates a route table by scanning a `pages/` directory. It watches the directory, and on change it re-emits the virtual module `virtual:routes`. Because the module graph knows every file that imports it, Vite can invalidate only those importers, and HMR can update the router without a full reload. This is exactly the pattern that meta-frameworks like Nuxt and SvelteKit use under the hood.

Two pitfalls to watch. First, virtual modules do not appear in your editor's type system unless you declare them — you typically add a `declare module 'virtual:foo' { ... }` in a `.d.ts` file. Second, they do not survive a naive `tsc` or `eslint` run that does not know about Vite, so you need to either exclude them or teach the tool about them. Virtual modules are powerful but they live in a world only Vite understands, and every tool that reads your source needs to be told about them.

## 中文

Vite 最強大的概念之一是虛擬模組（virtual module）：一種 `id` 不是磁碟上真實路徑的模組。它的 `id` 是一個合成字串（通常是 `virtual:my-plugin-config` 或 `\0my-plugin-runtime` 這類形式），由外掛的 `resolveId` 鉤子認領，再由 `load` 鉤子提供程式碼。瀏覽器看到的是一般的 `import` URL——Vite 透過 HTTP 提供轉換後的程式碼——但這個檔案從未存在於你的檔案系統上。框架注入 runtime 輔助程式碼、CSS modules 取得注入程式碼、`vite-plugin-inspect` 提供虛擬 UI，靠的都是這個機制。

開頭的 `\0` 慣例值得認識。在 Rollup 和 Vite 中，`\0` 前綴代表模組是內部的——它告訴其他外掛和 Vite 自己的 URL 處理邏輯：這個 id 不應被當成一般檔案路徑、不應被送進檔案系統、也不應被暴露成 URL。如果你在寫外掛，想要一個不會被其他外掛誤攔的虛擬模組，就在 id 前面加 `\0`。如果你希望使用者能從原始碼 `import 'virtual:foo'`，就用 `virtual:` 這種可讀前綴並寫進文件。兩種選擇代表不同的意圖。

一個具體用例：某外掛在建置時讀取 `config.json`，並以 `import config from 'virtual:app-config'` 的形式暴露。外掛的 `resolveId` 看到那個字串就回傳 id；`load` 讀取 JSON、字串化、回傳 `export default {...}`。現在應用程式裡每個模組都能 import 同一份設定，不用相對路徑，而且外掛可以監看設定檔，變動時只讓那個虛擬模組失效。對於單一且眾所皆知的檔案，這比 `import.meta.glob` 更乾淨。

另一個用例：外掛掃描 `pages/` 目錄來產生路由表。它監看目錄，變動時重新發出虛擬模組 `virtual:routes`。因為模組圖知道哪些檔案 import 了它，Vite 可以只讓那些 importer 失效，HMR 就能更新 router 而不必整頁重載。Nuxt 和 SvelteKit 這類 meta-framework 底層用的正是這個模式。

有兩個坑要注意。第一，虛擬模組不會出現在編輯器的型別系統裡，除非你宣告它——通常是在 `.d.ts` 檔裡加 `declare module 'virtual:foo' { ... }`。第二，它們無法在不知道 Vite 的 `tsc` 或 `eslint` 執行下存活，所以你得排除它們或教工具認識它們。虛擬模組很強大，但它們活在只有 Vite 懂的世界裡，每個讀你原始碼的工具都需要被告知。

## Key Takeaway

Virtual modules let plugins fabricate modules that never touch disk, but they require explicit typing and tool awareness to integrate cleanly.

## Related Concepts
- ResolveId Hook
- HMR Invalidation

## Diagram
```mermaid
flowchart TD
    A[Source Import virtual app config] --> B[Plugin resolveId Hook]
    B --> C{Id Matches Virtual String}
    C -->|yes| D[Return Virtual Id]
    C -->|no| E[Pass To Next Plugin]
    D --> F[Plugin load Hook]
    F --> G[Return Generated Code]
    G --> H[Browser Receives Module Over HTTP]
```
