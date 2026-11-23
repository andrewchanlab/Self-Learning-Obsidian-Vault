---
title: "2026-11-21 - Vite - Learning Point 82"
tags:
  - learning
  - vite
created: 2026-11-21
---

# The Dev/Prod Divide in Practice: Writing Code That Behaves the Same in Both

## English

Vite's development server and its production build are two different programs doing two different jobs. In dev, modules are served individually over HTTP, transformed on demand, and executed by the browser's native module loader. In production, Rollup (or Rolldown in newer versions) walks the whole graph statically, removes dead code, splits chunks, and emits files with hashed names. Most of the time the difference is invisible, but occasionally it produces a bug that only appears after deployment — the classic 'works on my machine' failure.

The root cause is usually a mismatch between what the dev server does dynamically and what the bundler must decide statically. In dev, Vite can resolve an import at request time, so a path built from a variable might still work because the request arrives with a concrete string. In a production build, the bundler must know every possible import before any code runs, so the same dynamic expression produces either a warning or a broken chunk. Similarly, code that relies on the order in which modules execute can behave differently once everything is concatenated into a single file.

Environment variables are another classic trap. Values injected through Vite's env mechanism are replaced at build time, not read at runtime, so a variable that changes between builds becomes frozen into the output. Anything that must vary after deployment — a feature flag, an API base URL — has to come from the server or from runtime configuration, not from a build-time constant. The same logic applies to code guarded by a mode check: if the guard is evaluated at build time, the branch is eliminated entirely.

CSS is a third area. In dev, styles are injected by JavaScript as modules load, so their order follows the module execution order. In production, CSS is extracted into files and linked in the HTML, and the order follows the chunk graph. A rule that happened to win in dev because it loaded later can lose in production. The fix is not to memorise the rules but to avoid relying on load order: keep specificity honest and scope your styles.

The practical discipline is simple. Build and preview locally before you ship — Vite's preview command serves the actual production output, which is the only honest test. Treat build warnings about dynamic imports as errors, not noise. And whenever you write something clever that depends on when code runs, ask whether it would still be true if all your modules were merged into one file in a different order. If the answer is no, rewrite it.

## 中文

Vite 的開發伺服器和生產建置是兩個做不同工作的不同程式。開發時，模組以個別 HTTP 請求提供、按需轉換、由瀏覽器的原生模組載入器執行。生產時，Rollup（較新版本是 Rolldown）靜態地走遍整個圖、移除死碼、切分 chunk，並輸出帶雜湊名稱的檔案。大多數時候這個差異是隱形的，但有時會產生只在部署後才出現的 bug——經典的「在我機器上沒問題」失敗。

根本原因通常是開發伺服器動態做的事，與打包器必須靜態決定的事之間的落差。開發時，Vite 可以在請求時才解析匯入，所以用變數組出來的路徑仍可能成功，因為請求帶著具體字串到達。生產建置時，打包器必須在任何程式碼執行之前就知道所有可能的匯入，同一個動態表達式於是產生警告或壞掉的 chunk。同樣地，依賴模組執行順序的程式碼，一旦所有東西被串接進單一檔案，行為就可能不同。

環境變數是另一個經典陷阱。透過 Vite 環境機制注入的值是在建置時替換，而不是執行時讀取，所以建置之間會變的變數會被凍結進輸出。任何必須在部署後才變動的東西——功能開關、API 基底網址——必須來自伺服器或執行時設定，而不是建置時常數。同一邏輯適用於由模式檢查守衛的程式碼：如果守衛在建置時求值，整個分支會被消除。

CSS 是第三個範疇。開發時，樣式由 JavaScript 在模組載入時注入，所以順序跟隨模組執行順序。生產時，CSS 被抽取成檔案並在 HTML 中連結，順序跟隨 chunk 圖。一條在開發時因為較晚載入而勝出的規則，在生產時可能落敗。解法不是背誦規則，而是避免依賴載入順序：保持特異性誠實，並為樣式加作用域。

實際的紀律很簡單。出貨前在本機建置並預覽——Vite 的 preview 指令提供真正的生產輸出，那是唯一誠實的測試。把關於動態匯入的建置警告當成錯誤，而不是噪音。而每當你寫了依賴「程式碼何時執行」的聰明技巧，就問：如果所有模組以不同順序合併成一個檔案，這還成立嗎？如果答案是否，就改寫它。

## Key Takeaway

Dev serves modules dynamically and production decides statically, so any code that depends on runtime resolution or execution order is a candidate for a deploy-only bug.

## Related Concepts
- Build-time constant replacement
- CSS extraction order

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B[Dev Server]
    A --> C[Production Build]
    B --> D[Modules Served On Demand]
    B --> E[Paths Resolved At Request Time]
    C --> F[Static Graph Analysis]
    C --> G[Build Time Constants Frozen]
    D --> H[Runtime Behavior]
    E --> H
    F --> H
    G --> H
    H --> I[Mismatch Bug]
```
