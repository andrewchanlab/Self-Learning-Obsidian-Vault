---
title: "2026-12-02 - Vite - Learning Point 115"
tags:
  - learning
  - vite
created: 2026-12-02
---

# The Migration Contract: Moving a Webpack or CRA Project to Vite Without Silent Breakage

## English

Migrating to Vite is rarely a matter of swapping one command for another, because the two tools disagree about what a project is. Webpack is an everything-is-a-module system: `require()` and `import` both work, any file type can be a module if a loader is configured, and the dev server bundles on the fly. Vite is an ESM-first system: `import` only (no `require` in source), native ESM in dev, Rollup in prod, and a much smaller set of built-in file types. That difference is the source of almost every migration surprise.

The first class of breakage is CommonJS in your own source. `require('./x')` and `module.exports` do not work in Vite's browser-facing code, because the browser has no `require`. Vite can handle CommonJS in dependencies through its dep pre-bundling (esbuild converts them), but your own source is expected to be ESM. If you have a large CRA app littered with `require`, you either convert them or accept that the migration is a real refactor, not a config change.

The second class is environment variables. CRA exposes `process.env.REACT_APP_*` at build time; Vite exposes `import.meta.env.VITE_*`. There is no automatic translation. Every `process.env.REACT_APP_FOO` must become `import.meta.env.VITE_FOO`, every `.env` key must be renamed with the `VITE_` prefix (or you must set `envPrefix`), and any code that reads `process.env.NODE_ENV` must switch to `import.meta.env.MODE` or `import.meta.env.PROD` / `DEV`. This is mechanical but easy to miss in a corner of the codebase, and the failure is silent: the variable is simply `undefined`.

The third class is asset and file imports. Webpack's `file-loader` / `url-loader` let you `import img from './x.png'` and get a URL string. Vite handles this natively for common asset types, but the semantics differ: small assets may be inlined as base64 (governed by `build.assetsInlineLimit`), and the URL you get back is a resolved path, not a module. If your code did `require('./x.svg')` expecting a component (via `svg-react-loader` or similar), you need a plugin such as `vite-plugin-svgr` and a different import form. Similarly, `import.meta.url` and `new URL('./x', import.meta.url)` behave differently from Webpack's `require.resolve`, and code that relied on the old behaviour will break.

The fourth class is aliases and resolution. Webpack's `resolve.alias` and `resolve.extensions` map to Vite's `resolve.alias` and `resolve.extensions`, but the defaults differ (Vite includes `.mjs`, `.js`, `.mts`, `.ts`, `.jsx`, `.tsx`, `.json`), and Webpack's `modules` array (extra `node_modules` roots) has no direct equivalent. Path aliases that 'just worked' under Webpack because of a `jsconfig.json` or `tsconfig.json` `paths` entry do not automatically work in Vite unless you replicate them in `resolve.alias` or use a plugin.

The fifth class is the dev server itself. CRA's dev server is a Webpack dev server with its own proxy config; Vite's is a Connect middleware stack with `server.proxy`. Proxy rules that used `changeOrigin`, `pathRewrite`, or `ws: true` need to be translated — Vite supports these keys, but the shape of the config object is different. And the SPA fallback, which CRA did for you, is on by default in Vite's dev server but must be configured on your production host. The safe migration path is incremental: get the dev server running first, then the production build, then the deployment config, and test each stage in a real browser rather than trusting the green checkmark.

## 中文

搬到 Vite 很少只是把一個指令換成另一個指令，因為這兩個工具對「專案是什麼」的看法不同。Webpack 是「萬物皆模組」的系統：`require()` 和 `import` 都能用，只要設定了 loader，任何檔案類型都能是模組，開發伺服器即時打包。Vite 是 ESM 優先的系統：原始碼只用 `import`（不能用 `require`），開發時用原生 ESM，生產用 Rollup，內建支援的檔案類型少得多。這個差異，幾乎是所有搬遷意外的來源。

第一類是自家原始碼裡的 CommonJS。`require('./x')` 和 `module.exports` 在 Vite 面向瀏覽器的程式碼裡行不通，因為瀏覽器沒有 `require`。Vite 可以透過依賴預打包（esbuild 會轉換）處理依賴裡的 CommonJS，但你自己寫的原始碼被預期是 ESM。如果你有一個塞滿 `require` 的大型 CRA 應用，你要嘛全部轉換，要嘛承認這次搬遷是真正的重構，而不是改設定。

第二類是環境變數。CRA 在建置時暴露 `process.env.REACT_APP_*`；Vite 暴露 `import.meta.env.VITE_*`。沒有自動翻譯。每個 `process.env.REACT_APP_FOO` 都要改成 `import.meta.env.VITE_FOO`，每個 `.env` 的鍵都要加上 `VITE_` 前綴（或設定 `envPrefix`），任何讀 `process.env.NODE_ENV` 的程式碼都要改成 `import.meta.env.MODE` 或 `import.meta.env.PROD` / `DEV`。這是機械性的，但很容易在程式碼某個角落漏掉，而且失敗是無聲的：變數就是 `undefined`。

第三類是資源與檔案匯入。Webpack 的 `file-loader` / `url-loader` 讓你 `import img from './x.png'` 拿到 URL 字串。Vite 對常見資源類型原生支援，但語意不同：小資源可能被內聯成 base64（由 `build.assetsInlineLimit` 控制），你拿回的 URL 是解析後的路徑，不是模組。如果你的程式碼用 `require('./x.svg')` 期待拿到元件（透過 `svg-react-loader` 之類），你需要 `vite-plugin-svgr` 之類的外掛和不同的匯入寫法。同樣地，`import.meta.url` 和 `new URL('./x', import.meta.url)` 的行為跟 Webpack 的 `require.resolve` 不同，依賴舊行為的程式碼會壞掉。

第四類是別名與解析。Webpack 的 `resolve.alias` 和 `resolve.extensions` 對應到 Vite 的 `resolve.alias` 和 `resolve.extensions`，但預設值不同（Vite 包含 `.mjs`、`.js`、`.mts`、`.ts`、`.jsx`、`.tsx`、`.json`），而 Webpack 的 `modules` 陣列（額外的 `node_modules` 根目錄）沒有直接對應。那些在 Webpack 下靠 `jsconfig.json` 或 `tsconfig.json` 的 `paths` 就「自動能用」的路徑別名，在 Vite 裡不會自動生效，除非你在 `resolve.alias` 重現它們，或使用外掛。

第五類是開發伺服器本身。CRA 的開發伺服器是帶自己代理設定的 Webpack dev server；Vite 的是一個 Connect 中介層堆疊，用 `server.proxy`。用了 `changeOrigin`、`pathRewrite` 或 `ws: true` 的代理規則需要翻譯——Vite 支援這些鍵，但設定物件的形狀不同。而 CRA 幫你做的 SPA fallback，在 Vite 開發伺服器預設開啟，但在生產主機上必須自己設定。安全的搬遷路徑是漸進的：先讓開發伺服器跑起來，再讓生產建置跑起來，最後處理部署設定，而且每一階段都要用真實瀏覽器測試，而不是相信那個綠色勾勾。

## Key Takeaway

Migrating to Vite is a semantics change, not a command swap: CommonJS source, process.env, loader-based asset imports, Webpack aliases, and proxy config all need deliberate translation, and most failures are silent.

## Related Concepts
- import.meta.env and envPrefix
- resolve.alias configuration

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B{Module Style}
    B -->|ESM| C[Vite Works]
    B -->|CommonJS| D[Silent Breakage]
    C --> E[Env Vars]
    E --> F[REACT_APP to VITE]
    F --> G[Asset Imports]
    G --> H[Semantics Differ]
```
