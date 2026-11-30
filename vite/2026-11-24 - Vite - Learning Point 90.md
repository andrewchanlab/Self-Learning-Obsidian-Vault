---
title: "2026-11-24 - Vite - Learning Point 90"
tags:
  - learning
  - vite
created: 2026-11-24
---

# The Config Env Function: Reading Mode and Command Before Your Config Even Loads

## English

A Vite config file is not a static object — it can be a function that receives an environment describing how Vite was invoked. The shape is `defineConfig(({ command, mode, isSsrBuild, isPreview }) => ({ ... }))`, where `command` is either `'serve'` (dev server) or `'build'`, and `mode` is the mode string (`'development'`, `'production'`, or whatever you passed with `--mode`). This matters because it lets you branch config on the *invocation*, not on `process.env.NODE_ENV`, which is a common source of confusion: `NODE_ENV` is set by Vite itself based on `mode` and `command`, not the other way around, and reading it early in the config can give you a stale or unexpected value.

The distinction between `command` and `mode` is the part people trip on. `command` answers "what is Vite doing right now" — serving or building. `mode` answers "which environment profile am I in" — which controls `.env` file loading and the default value of `import.meta.env.MODE`. They are independent. You can run `vite build --mode staging` to get a production build with staging environment variables, or `vite --mode production` to run the dev server against production-mode env files (useful for debugging a prod-only bug locally, though be careful with anything that assumes a real production network).

A concrete example: a config that enables the legacy-browser plugin only on `command === 'build'`, because the legacy build doubles build time and is irrelevant to the dev server. Or one that swaps the API proxy target based on `mode`, so `--mode staging` points the dev proxy at a staging backend. Or one that adds a bundle-visualizer plugin only when `mode === 'analyse'`, so your normal builds stay fast. All of these are cleaner as config branches than as separate config files duplicated with slight differences.

The function form also has a subtlety: it can be async. Vite awaits the returned promise, so you can `await` a file read, a network call to fetch feature flags, or a dynamic `import()` of a config fragment. That is powerful but dangerous — a slow await in the config delays every dev server start and every build, and a network failure turns into a config-loading error that is hard to diagnose. Prefer synchronous reads (like `fs.readFileSync`) or cache the result.

Finally, remember that config is evaluated once per process. If you spawn multiple Vite instances (in tests, in a monorepo script, or via the Node API), each one evaluates the config function independently with its own `command` and `mode`. That is usually what you want, but it means any side effects in the config function — writing files, mutating globals, starting timers — will happen once per instance. Keep the config function pure and side-effect-free, and push side effects into plugins where they belong.

## 中文

Vite 的設定檔並非靜態物件——它可以是函式，接收一個描述 Vite 如何被呼叫的環境物件。形式是 `defineConfig(({ command, mode, isSsrBuild, isPreview }) => ({ ... }))`，其中 `command` 是 `'serve'`（開發伺服器）或 `'build'`，而 `mode` 是模式字串（`'development'`、`'production'`，或你透過 `--mode` 傳入的任何值）。這很重要，因為它讓你依據「呼叫方式」分支設定，而不是依據 `process.env.NODE_ENV`——後者是常見的混淆來源：`NODE_ENV` 是 Vite 自己根據 `mode` 與 `command` 設定的，而不是反過來，在設定檔早期讀取它可能拿到過期或非預期的值。

`command` 與 `mode` 的區別正是大家容易搞錯的地方。`command` 回答「Vite 現在在做什麼」——服務或建置。`mode` 回答「我處於哪個環境設定檔」——它控制 `.env` 檔案的載入，以及 `import.meta.env.MODE` 的預設值。兩者是獨立的。你可以用 `vite build --mode staging` 得到一個使用 staging 環境變數的生產建置，或用 `vite --mode production` 讓開發伺服器載入 production 模式的環境檔（適合在本機除錯只在生產環境出現的 bug，但對任何假設真實生產網路的東西要小心）。

具體例子：一個設定只在 `command === 'build'` 時啟用舊瀏覽器外掛，因為舊版建置會讓建置時間加倍，且對開發伺服器毫無意義。或者一個依 `mode` 切換 API 代理目標的設定，讓 `--mode staging` 把開發代理指向 staging 後端。又或者一個只在 `mode === 'analyse'` 時加入 bundle 視覺化外掛的設定，讓平常的建置保持快速。這些寫成設定分支，都比複製成多個僅有細微差異的設定檔乾淨得多。

函式形式還有一個微妙之處：它可以是 async。Vite 會 await 回傳的 promise，所以你可以 `await` 檔案讀取、抓取功能旗標的網路呼叫，或動態 `import()` 一段設定片段。這很強大但危險——設定裡一個緩慢的 await 會延遲每一次開發伺服器啟動與每一次建置，而網路失敗會變成難以診斷的設定載入錯誤。優先使用同步讀取（例如 `fs.readFileSync`），或把結果快取起來。

最後，記住設定在每個行程中只會被求值一次。如果你啟動多個 Vite 實例（在測試中、在 monorepo 腳本中，或透過 Node API），每個實例都會以自己的 `command` 與 `mode` 獨立求值設定函式。這通常正是你要的，但也意味著設定函式中的任何副作用——寫檔案、改動全域變數、啟動計時器——都會每個實例發生一次。讓設定函式保持純粹、無副作用，並把副作用推進外掛裡，那才是它們該待的地方。

## Key Takeaway

A Vite config can be a function of command and mode, letting you branch on how Vite was invoked rather than on NODE_ENV — but keep it synchronous and side-effect-free, because it runs once per Vite instance.

## Related Concepts
- Environment Modes
- Vite CLI and Config Resolution

## Diagram
```mermaid
flowchart TD
    A[Vite invoked] --> B[Read command and mode]
    B --> C{command}
    C -->|serve| D[Dev server branch]
    C -->|build| E[Build branch]
    B --> F{mode}
    F -->|development| G[Dev env files]
    F -->|production| H[Prod env files]
    F -->|custom| I[Custom env files]
    D --> J[Config function returns object]
    E --> J
    G --> J
    H --> J
    I --> J
```
