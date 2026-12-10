---
title: "2026-12-08 - Vite - Learning Point 132"
tags:
  - learning
  - vite
created: 2026-12-08
---

# Why Vite Serves Source, Not Bundles, and What That Means for Debugging

## English

In a Webpack-based workflow, what the browser downloads during development is a bundle: your modules are concatenated and wrapped in Webpack's runtime, and stack traces point at line 4,000 of `bundle.js` unless source maps are configured perfectly. Vite flips this. In dev, the browser requests your actual source files one at a time, each transformed in isolation. When an error is thrown, the stack trace in DevTools points at the real file and the real line number, because the browser is literally executing that file. This is one of the least-discussed but most practically valuable consequences of the ESM-first design: debugging is no longer an act of translation.

But "the real file" is not quite the whole truth. Every file the browser receives has been through Vite's transform pipeline: TypeScript is stripped by the Oxc transformer (types erased, not checked), JSX is compiled to function calls, `import.meta.env` references are replaced with literal values, and imports are rewritten to absolute URLs. So the file in the Sources panel is your source with comments often preserved but syntax already lowered. If you write `const x: number = 1`, the browser sees `const x = 1`. If you write `import.meta.env.DEV`, the browser sees `true`. This means breakpoints work intuitively, but the code you read in the debugger is not byte-for-byte what is on disk. Understanding this gap explains why some debugging tricks (like evaluating an expression that relies on a TypeScript type) do not work in the console.

This per-file model also changes how you diagnose performance. In a bundled world, "the app is slow to load" usually means "the bundle is big". In Vite dev, the Network panel shows hundreds of small requests, and the question becomes "which of these is slow, and why?" Usually the answer is one of three things: a dependency that was not pre-bundled and is now causing a waterfall of relative imports, a transform that is genuinely expensive (a large file going through many plugins), or a browser limitation on concurrent connections per origin. The DevTools waterfall is the primary diagnostic tool, and learning to read it is a skill that pays off immediately.

There is a deeper implication for how you write code. Because each file is fetched independently, the cost of adding a new module is roughly the cost of one HTTP request plus one transform, not the cost of growing a bundle. This encourages fine-grained module structure during development. But it also means that code which is cheap in dev (many tiny modules) may be expensive in production if tree shaking cannot eliminate the unused ones. The dev/prod divide is not just about output format; it is about which costs are visible to you while you work. In dev, you feel request count. In prod, you feel bundle size. Neither view alone tells the whole story.

Finally, this design explains a class of confusing bugs. If you import a file that does not exist, the browser gets a 404 for that exact URL, and the error message names the path you wrote, not some internal module ID. If a circular import exists, the browser's own ESM semantics decide the order of evaluation, and you may see a `ReferenceError: Cannot access before initialization` that would have been masked by a bundler's hoisting. These errors are more honest, but they require you to understand native ESM. Vite is not hiding the module system from you; it is exposing it, and that exposure is both the source of its speed and the source of its occasionally surprising error messages.

## 中文

在以 Webpack 為基礎的工作流程中，開發時瀏覽器下載的是一個打包檔：你的模組被串接並包在 Webpack 的執行環境裡，除非 source map 設定得完美無缺，否則堆疊追蹤會指向 `bundle.js` 的第 4000 行。Vite 把這件事翻轉過來。開發時，瀏覽器一次請求一個你真正的原始檔，每個檔案獨立被轉換。發生錯誤時，DevTools 中的堆疊追蹤指向真實的檔案與真實的行號，因為瀏覽器真的在執行那個檔案。這是 ESM 優先設計中最少被討論、但實務上最有價值的後果之一：除錯不再是一場翻譯工作。

但「真實的檔案」並不完全正確。瀏覽器收到的每個檔案都經過 Vite 的轉換管線：TypeScript 被 Oxc 轉換器剝除（型別被抹去，不是被檢查）、JSX 被編譯成函式呼叫、`import.meta.env` 的引用被替換成字面值、import 被改寫成絕對 URL。所以 Sources 面板中的檔案是你的原始碼，註解通常保留，但語法已經被降級。如果你寫 `const x: number = 1`，瀏覽器看到的是 `const x = 1`。如果你寫 `import.meta.env.DEV`，瀏覽器看到的是 `true`。這代表中斷點運作得很直覺，但你在除錯器中讀到的程式碼並非逐位元組等同磁碟上的內容。理解這個落差，就能解釋為何某些除錯技巧（例如在主控臺求值一個依賴 TypeScript 型別的運算式）行不通。

這種逐檔模型也改變了你診斷效能的方式。在打包的世界裡，「應用載入很慢」通常意味著「打包檔很大」。在 Vite 開發模式下，Network 面板顯示數百個小請求，問題變成「哪一個慢，為什麼？」答案通常是三者之一：某個相依套件沒有被預先打包，現在造成一連串相對匯入的瀑布；某個轉換真的昂貴（大檔案經過許多外掛）；或瀏覽器對同一來源的並行連線數限制。DevTools 的瀑布圖是主要診斷工具，學會讀它是立刻有回報的技能。

對撰寫程式碼的方式有更深的意涵。因為每個檔案獨立抓取，新增一個模組的成本大約是一個 HTTP 請求加一次轉換，而不是讓打包檔變大的成本。這在開發時鼓勵細粒度的模組結構。但它也意味著在開發時便宜的程式碼（許多微小模組）在生產環境可能很貴，如果 tree shaking 無法消除未使用的部分。開發與生產的分野不只是輸出格式，而是你工作時看得見哪些成本。開發時你感受到請求數量，生產時你感受到打包大小。單獨任何一個視角都說不出完整故事。

最後，這個設計解釋了一類令人困惑的錯誤。如果你匯入一個不存在的檔案，瀏覽器會對那個確切 URL 得到 404，錯誤訊息寫的是你寫的路徑，而不是某個內部模組 ID。如果存在迴圈匯入，瀏覽器自身的 ESM 語意決定求值順序，你可能看到 `ReferenceError: Cannot access before initialization`，而打包器的作用域提升原本會掩蓋它。這些錯誤更誠實，但要求你理解原生 ESM。Vite 沒有對你隱藏模組系統，而是把它暴露出來，而這個暴露既是它速度的來源，也是它偶爾令人意外的錯誤訊息的來源。

## Key Takeaway

In dev, Vite serves transformed source files directly, so stack traces point at real lines, but the code you debug is post-transform, not byte-identical to disk.

## Related Concepts
- Dev/prod debug differences
- Source maps in Vite

## Diagram
```mermaid
flowchart TD
    A[Source Files on Disk] --> B[Vite Transform Pipeline]
    B --> C[Oxc Strips Types]
    B --> D[JSX Compiled]
    B --> E[Env Vars Replaced]
    B --> F[Imports Rewritten to URLs]
    C --> G[Browser Requests Each File]
    D --> G
    E --> G
    F --> G
    G --> H[DevTools Stack Trace Points to Real File]
```
