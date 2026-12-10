---
title: "2026-12-11 - Vite - Learning Point 141"
tags:
  - learning
  - vite
created: 2026-12-11
---

# Vite's Config Is Loaded Before Your Code Exists

## English

There is a subtle ordering fact about Vite that trips people up: vite.config.ts is not part of your app's module graph. It is loaded by Vite itself, in Node.js, before the dev server starts or the build begins. That means the config file runs in a different runtime, with different globals, different module resolution, and a different set of available APIs than your application code. Understanding this boundary explains a whole class of confusing errors.

When you run vite or vite build, the CLI locates your config file, transpiles it (Vite can read TypeScript configs without a separate tsc step), and evaluates it in Node. The result is a plain JavaScript object — or, if the config exports a function, that function is called with a context object containing command ('serve' or 'build'), mode (the current mode string), isSsrBuild, and isPreview. Only after this object is produced does Vite know where your root is, which plugins to load, what aliases to apply, and which environment variables to inject. Everything downstream depends on this single evaluation.

Because the config runs in Node, it has access to Node APIs: fs, path, process.env, and any npm package you install. That is how plugins like vite-plugin-svgr or config helpers that read a directory listing work. But it also means the config cannot import your application source and expect it to behave — your source may import .css, .vue, or other files that only Vite's transform pipeline knows how to handle. If your config imports a file that imports a .css, Node will throw a syntax error trying to parse CSS as JavaScript.

The config also runs exactly once per CLI invocation. If you change vite.config.ts while the dev server is running, Vite does not hot-reload the config; you must restart the server. Some plugins register a watcher and trigger a restart themselves, but that is the plugin's behaviour, not Vite's. Similarly, define and env values computed inside the config are frozen at startup — changing an environment variable in your shell after the server starts has no effect until you restart.

A practical rule follows: keep the config pure and fast. Avoid heavy filesystem scans, network calls, or expensive computations at the top level of the config unless you truly need them at startup; every millisecond there delays the first request. Prefer reading environment variables through the loadEnv helper or the config function's mode argument rather than process.env directly, because loadEnv respects your .env files and prefixes. And when a config error mentions Node internals or a syntax error in a file you did not think was JavaScript, remember: the config is a Node program, not a Vite module.

## 中文

Vite 有一個容易被忽略的順序事實：vite.config.ts 並不屬於你應用程式的模組圖。它是由 Vite 自己在 Node.js 裡載入的，發生在 dev server 啟動或 build 開始之前。也就是說，設定檔跑在不同的 runtime、有著不同的全域物件、不同的模組解析方式，以及與應用程式碼不同的可用 API。理解這條界線，就能解釋一整類令人困惑的錯誤。

當你執行 vite 或 vite build，CLI 會找到你的設定檔、轉譯它（Vite 可以直接讀取 TypeScript 設定，不需要另外跑 tsc），然後在 Node 裡求值。結果是一個純 JavaScript 物件——或者，如果設定檔匯出的是函式，該函式會收到一個 context 物件，內含 command（'serve' 或 'build'）、mode（當前的 mode 字串）、isSsrBuild 與 isPreview。只有在這個物件產生之後，Vite 才知道你的 root 在哪、要載入哪些外掛、套用哪些 alias、注入哪些環境變數。下游的一切都依賴這次求值。

因為設定在 Node 裡執行，它可以使用 Node API：fs、path、process.env，以及任何你安裝的 npm 套件。像 vite-plugin-svgr 這類外掛，或需要讀取目錄列表的設定輔助函式，就是靠這一點運作。但反過來說，設定檔不能 import 你的應用程式原始碼並期待它正常運作——你的原始碼可能 import .css、.vue 或其他只有 Vite 轉換管線才認得的檔案。如果設定檔 import 了一個又 import .css 的檔案，Node 會試圖把 CSS 當成 JavaScript 解析，然後丟擲語法錯誤。

設定檔在每次 CLI 呼叫時也只執行一次。如果你在 dev server 執行中修改 vite.config.ts，Vite 不會熱過載設定；你必須重啟伺服器。有些外掛會自己註冊 watcher 並觸發重啟，但那是外掛的行為，不是 Vite 的。同樣地，設定檔裡計算出來的 define 與 env 值在啟動時就凍結了——伺服器啟動後在 shell 改環境變數不會生效，除非重啟。

由此可得一條實用規則：讓設定檔保持純粹而快速。除非真的需要，避免在設定頂層做大量檔案掃描、網路請求或昂貴運算；那裡每多一毫秒，第一個請求就晚一毫秒。讀取環境變數時，優先用 loadEnv 輔助函式或設定函式的 mode 引數，而不是直接讀 process.env，因為 loadEnv 會尊重你的 .env 檔案與字首。而當設定錯誤提到 Node 內部模組，或某個你以為不是 JavaScript 的檔案出現語法錯誤時，請記得：設定檔是一支 Node 程式，不是 Vite 模組。

## Key Takeaway

vite.config.ts is a Node program evaluated once before anything else, which is why it cannot import your app source and why config changes require a restart.

## Related Concepts
- The Config Env Function
- Why Vite Has Two Config Languages

## Diagram
```mermaid
flowchart TD
    A[Run vite or vite build] --> B[CLI locates config file]
    B --> C[Transpile TypeScript config]
    C --> D[Evaluate config in Node]
    D --> E[Config exports object or function]
    E --> F[Function called with command mode isSsrBuild isPreview]
    F --> G[Plain config object produced]
    G --> H[Vite knows root plugins aliases env and starts]
```
