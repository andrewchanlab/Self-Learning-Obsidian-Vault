---
title: "2026-11-29 - Vite - Learning Point 108"
tags:
  - learning
  - vite
created: 2026-11-29
---

# How Vite Handles a Bare Import: Resolution, Conditions, and the Package Entry Problem

## English

When you write `import { createApp } from 'vue'`, you have written what is called a bare import: a specifier that is not a relative path and not an absolute URL. Browsers do not understand bare imports. A browser only knows how to fetch `./foo.js` or `https://example.com/foo.js`. So somewhere between your source and the browser, `'vue'` has to become a real URL. That translation is one of Vite's core jobs, and it is more subtle than it looks.

First, Vite resolves the package name to a location on disk. It looks inside `node_modules`, but not naively: it honours the package's `exports` field in `package.json`, which is a map of subpath patterns to files, often with conditions like `import`, `require`, `browser`, `node`, and `default`. Vite picks the condition that matches the current environment. In the browser dev server it favours `browser` and `import`; in an SSR build it may favour `node`. This is why the same import can resolve to different files in different contexts, and why a package that works in Node can fail in the browser if its `exports` map has no browser-friendly entry.

Second, Vite decides whether the resolved file is something it should pre-bundle or serve directly. Most dependencies go through dependency pre-bundling: Vite runs a bundler (esbuild historically, Rolldown in newer versions) over the dependency and produces a single file in `node_modules/.vite/deps`. That file is then served to the browser under a URL like `/node_modules/.vite/deps/vue.js?v=abc123`. The `?v=` query is a version hash so the browser cache is invalidated when the pre-bundle changes. Your source, by contrast, is served as-is, one file per module.

Third, the import in your source is rewritten. The literal string `'vue'` is replaced with the URL of the pre-bundled file. This rewriting is done by the import analysis step, and it is why the Network tab shows requests to `/node_modules/.vite/deps/...` rather than to your source tree. If the import cannot be resolved, Vite throws a resolution error at transform time, and the error points at the file and line where the bare import appeared, not at the package. That distinction matters: a missing dependency and a broken transform are different classes of problem.

A practical consequence is that adding or removing a dependency can trigger a re-optimisation. Vite notices a new bare import, decides the pre-bundle is stale, and re-runs the optimiser, sometimes reloading the page. This is why installing a package mid-session can cause a brief flash. Understanding the chain — bare specifier, package `exports`, condition selection, pre-bundle, URL rewrite — turns a confusing class of errors into a predictable pipeline you can reason about.

## 中文

當你寫 `import { createApp } from 'vue'`，你寫下的是一個所謂 bare import（裸引入）：一個既不是相對路徑、也不是絕對 URL 的 specifier。瀏覽器不明白裸引入。瀏覽器只懂得抓取 `./foo.js` 或 `https://example.com/foo.js`。所以在你的原始碼與瀏覽器之間，`'vue'` 必須變成一個真實的 URL。這個翻譯是 Vite 的核心工作之一，而且比表面看來微妙得多。

第一，Vite 把套件名稱解析到磁碟上某個位置。它會在 `node_modules` 裡找，但不是天真地找：它會遵循 `package.json` 裡的 `exports` 欄位，那是一份把子路徑模式對應到檔案的映射，通常附帶 `import`、`require`、`browser`、`node`、`default` 等條件。Vite 會挑選符合當前環境的條件。在瀏覽器的 dev server 中，它偏好 `browser` 與 `import`；在 SSR 建置中，它可能偏好 `node`。這就是為何同一個 import 在不同情境下可以解析到不同檔案，也是為何一個在 Node 能跑的套件，若它的 `exports` 映射沒有對瀏覽器友善的入口，就會在瀏覽器裡失敗。

第二，Vite 決定解析出來的檔案應該被預先打包，還是直接提供。大部分依賴都會經過 dependency pre-bundling（依賴預打包）：Vite 用一個打包器（歷史上用 esbuild，較新版本用 Rolldown）處理該依賴，並在 `node_modules/.vite/deps` 產生單一檔案。那個檔案之後會以類似 `/node_modules/.vite/deps/vue.js?v=abc123` 的 URL 提供給瀏覽器。那個 `?v=` 查詢字串是版本雜湊，令預打包內容改變時瀏覽器快取會失效。相反，你的原始碼會原樣提供，一個模組一個檔案。

第三，你原始碼裡的 import 會被改寫。字面字串 `'vue'` 會被換成預打包檔案的 URL。這個改寫由 import analysis 步驟完成，這就是為何 Network 面板顯示的是對 `/node_modules/.vite/deps/...` 的請求，而不是對你原始碼樹的請求。若 import 無法解析，Vite 會在 transform 階段拋出解析錯誤，而錯誤會指向裸引入出現的檔案與行號，而不是指向該套件。這個區別很重要：缺少依賴與 transform 出錯，是兩類不同的問題。

一個實際後果是：新增或移除依賴可以觸發重新優化。Vite 察覺到新的裸引入，判斷預打包已過時，於是重跑優化器，有時會重新載入頁面。這就是為何在開發中途安裝套件，會造成一閃。理解這條鏈——裸 specifier、套件 `exports`、條件選擇、預打包、URL 改寫——就能把一類令人困惑的錯誤，變成你可以推理的可預測流程。

## Key Takeaway

A bare import is translated through package exports conditions into a pre-bundled URL, so resolution errors and transform errors are distinct problems with distinct fixes.

## Related Concepts
- Dependency Pre-Bundling
- Package Exports field

## Diagram
```mermaid
flowchart TD
    A[Bare import vue] --> B[Resolve package on disk]
    B --> C[Read exports field conditions]
    C --> D[Pick browser import condition]
    D --> E{Prebundle or serve}
    E --> F[Prebundle dependency file]
    F --> G[Rewrite import to URL]
    G --> H[Serve versioned URL to browser]
```
