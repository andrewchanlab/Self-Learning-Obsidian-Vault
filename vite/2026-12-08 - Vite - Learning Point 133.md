---
title: "2026-12-08 - Vite - Learning Point 133"
tags:
  - learning
  - vite
created: 2026-12-08
---

# The Cost of the First Run: Why Vite Feels Slow Once and Fast Forever

## English

Vite's reputation for speed comes with an asterisk that trips up newcomers: the very first `npm run dev` on a fresh clone, or after deleting `node_modules/.vite`, is noticeably slower than every subsequent run. This is the dependency pre-bundling step. Vite crawls your entry HTML, follows imports, finds every bare specifier (like `import React from 'react'`), and bundles each dependency into a single ESM file using Rolldown (Vite 5–7 used esbuild for this; in Vite 8 the optimizer switched to Rolldown, and `optimizeDeps.esbuildOptions` is deprecated in favour of `optimizeDeps.rolldownOptions`). This step is what makes the rest of development fast, because a package that ships hundreds of internal CommonJS files becomes one request. But it is work that must happen at least once, and on a cold machine with a large dependency tree, it can take several seconds.

The key insight is that this cost is amortised, not repeated. Vite hashes the dependency set (based on `package.json`, the lockfile, and the config) and stores the result in `node_modules/.vite`. On the next start, if the hash matches, Vite skips the crawl and the bundle entirely. This is why the second start feels instant. It is also why deleting that directory is the universal fix for "my dependency changed but Vite is still serving the old version": you are invalidating the cache manually because something about the hash did not capture your change. The cache is keyed on a hash, not on a timestamp, so it is conservative about what counts as "changed".

There is a second, subtler cost: the browser's own cold start. Even with a warm Vite cache, the first page load requests many modules, and the browser must parse and execute them. On a fast local machine this is imperceptible, but on a slow laptop or when the project has thousands of modules, the first load can take a noticeable moment. The difference between "Vite is slow" and "the browser is slow" is worth distinguishing, because the fixes are different: the first is about dependency pre-bundling and transforms, the second is about module count and request waterfalls.

A practical implication is that CI pipelines and Docker builds should cache `node_modules/.vite` between runs when possible. In a Dockerfile, this means copying `package.json` and the lockfile first, running `npm ci`, and only then copying source, so the layer that contains the dependency cache is reused across builds. In CI, a cache keyed on the lockfile hash achieves the same effect. Without this, every CI run pays the cold-start cost, which can add minutes to a pipeline that runs many times a day. This is not a Vite-specific trick; it is the same principle as caching `node_modules`, but the `.vite` directory is easy to forget because it lives inside `node_modules` and is not usually committed.

Finally, understanding this cost changes how you interpret "Vite is fast". Vite is fast at steady-state development: editing a file and seeing the change is near-instant because only that file is re-transformed. It is not fast at cold start, and it does not claim to be. The design bets that you start the dev server once and edit for hours, so the one-time cost is amortised over a long session. If your workflow involves starting and stopping the server frequently, or running many short-lived CI jobs, the cold-start cost dominates and Vite's advantage shrinks. Knowing this helps you set expectations and design workflows that play to the tool's strengths.

## 中文

Vite 以速度聞名，但有一個會讓新手困惑的星號：在全新 clone 的專案上，或刪除 `node_modules/.vite` 之後，第一次 `npm run dev` 明顯比之後每一次都慢。這就是相依套件預先打包步驟。Vite 爬梳你的入口 HTML、跟隨 import、找出每個裸指定符（例如 `import React from 'react'`），並用 Rolldown 把每個相依套件打包成單一 ESM 檔案（Vite 5–7 在這一步用 esbuild；Vite 8 的相依最佳化改用 Rolldown，`optimizeDeps.esbuildOptions` 已棄用，應改用 `optimizeDeps.rolldownOptions`）。這一步讓其餘的開發變快，因為一個內部有數百個 CommonJS 檔案的套件變成一個請求。但這至少得做一次，在冷機器上搭配龐大的相依樹，可能要花好幾秒。

關鍵洞見是這個成本是被攤提的，不是重複的。Vite 對相依集合做雜湊（基於 `package.json`、lockfile 與設定），並把結果存在 `node_modules/.vite`。下次啟動時若雜湊相符，Vite 完全跳過爬梳與打包。這就是第二次啟動感覺瞬間完成的原因。這也是為何刪除該目錄是「我的相依套件變了但 Vite 還在提供舊版本」的萬用解法：你手動讓快取失效，因為雜湊的某個環節沒捕捉到你的變更。快取以雜湊為鍵，不是時間戳，所以對「什麼算變更」相當保守。

還有第二個更微妙的成本：瀏覽器自身的冷啟動。即使 Vite 快取是熱的，第一次頁面載入仍會請求許多模組，瀏覽器必須解析並執行它們。在快的本機機器上幾乎察覺不到，但在慢的筆電上，或專案有數千個模組時，首次載入可能明顯有感覺。區分「Vite 慢」與「瀏覽器慢」值得花力氣，因為解法不同：前者關於相依預打包與轉換，後者關於模組數量與請求瀑布。

實務上的意涵是：CI 管線與 Docker 建置應盡可能快取 `node_modules/.vite`。在 Dockerfile 中，這意味著先複製 `package.json` 與 lockfile、執行 `npm ci`，然後才複製原始碼，讓包含相依快取的層在多次建置間被重用。在 CI 中，以 lockfile 雜湊為鍵的快取達到同樣效果。沒有這個，每次 CI 執行都付冷啟動成本，可能讓一天跑很多次的管線多花幾分鐘。這不是 Vite 專屬技巧，它與快取 `node_modules` 是同一原則，但 `.vite` 目錄容易被忘記，因為它住在 `node_modules` 裡且通常不進版本控制。

最後，理解這個成本會改變你如何詮釋「Vite 很快」。Vite 在穩態開發中很快：編輯檔案並看到變更幾乎瞬間完成，因為只有那個檔案被重新轉換。它在冷啟動時不快，也沒有聲稱如此。設計賭的是你啟動開發伺服器一次，然後編輯好幾個小時，所以一次性成本被長工作階段攤提。如果你的工作流程頻繁啟動與停止伺服器，或執行許多短命的 CI 工作，冷啟動成本會主導，Vite 的優勢就縮小。知道這點有助於設定期待，並設計能發揮工具長處的工作流程。

## Key Takeaway

Vite's cold start pays a one-time dependency pre-bundling cost that is cached and amortised, so its speed advantage is about steady-state editing, not first launch.

## Related Concepts
- Dependency pre-bundling cache
- CI and Docker caching strategies

## Diagram
```mermaid
flowchart TD
    A[Run npm run dev] --> B{Cache hash matches}
    B -->|No| C[Crawl entry HTML imports]
    C --> D[Find bare specifiers]
    D --> E[Prebundle deps with Rolldown]
    E --> F[Store cache in node modules vite]
    F --> G[Serve fast dev]
    B -->|Yes| G
    G --> H[Browser cold load parses modules]
```
