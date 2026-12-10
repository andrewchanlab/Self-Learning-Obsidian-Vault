---
title: "2026-12-07 - Vite - Learning Point 129"
tags:
  - learning
  - vite
created: 2026-12-07
---

# Why Vite's Dev Server Feels Instant but Your First Build Feels Slow

## English

A common source of confusion: you run `vite` and the server is ready in under a second, but then you run `vite build` and wait thirty seconds. Why the asymmetry? The answer is that the two commands do fundamentally different amounts of work, and the dev server's speed is partly an illusion created by deferring work until it is actually needed.

When the dev server starts, it does almost nothing to your source files. It reads the config, starts an HTTP listener, and waits. The first time the browser requests `/src/main.ts`, Vite transforms just that file. The first time it requests a dependency like `react`, Vite pre-bundles it (using Rolldown in Vite 8; esbuild did this job in Vite 5–7) into a single file so the browser doesn't have to make hundreds of requests. But it doesn't touch files nobody has asked for. This lazy strategy is why startup feels instant: you are not paying for the whole project, only for the tiny slice the browser is currently loading. If you have a 5,000-file project but your landing page imports 20 files, you only transform 20 files at startup.

The build, by contrast, must visit every file reachable from the entry points, transform each one, resolve every import, run tree-shaking to remove unused exports, split the result into chunks based on dynamic-import boundaries and manual-chunk rules, hash every output filename, and write the whole thing to disk. It also has to run minification (Oxc by default in Vite 8; `build.minify: 'esbuild'` is deprecated, and Terser can be configured instead). None of this can be deferred, because the output has to be complete and self-consistent before it can be deployed.

There is a subtlety: the dev server's speed is also helped by the fact that it does not minify. Minification is expensive — it renames variables, removes whitespace, and performs dozens of AST rewrites — and it is deliberately skipped in dev so that stack traces and `console.log` output remain readable. If you have ever wondered why a function's name in a dev stack trace is `handleClick` but in production it is `a`, this is why.

Finally, the build's cost is dominated by the fact that it must be correct as a whole. Tree-shaking requires knowing every export that is used across the entire graph, which means it cannot start until the graph is complete. Code splitting requires the same. The dev server never needs this global picture, so it never pays for it. This is the trade: the dev server trades correctness-of-the-whole for latency-of-the-part, and the build does the opposite. Understanding the trade helps you interpret timing: a slow build is not a sign the dev server is lying to you — it is a sign the build is doing work the dev server was designed to skip.

## 中文

一個常見的困惑：你執行 `vite`，伺服器不到一秒就緒；但執行 `vite build` 卻要等三十秒。為什麼會有這種不對稱？答案是這兩個指令做的工作量根本不同，而開發伺服器的快，有一部分是「把工作延後到真正需要時才做」所製造的錯覺。

開發伺服器啟動時，幾乎不對你的原始碼做任何事。它讀設定、開一個 HTTP 監聽埠，然後等待。瀏覽器第一次請求 `/src/main.ts` 時，Vite 只轉換那一個檔案。第一次請求像 `react` 這樣的依賴時，Vite 會用 Rolldown（Vite 8；Vite 5–7 則是 esbuild）把它預先打包成單一檔案，讓瀏覽器不必發幾百個請求。但它不碰沒人要求的檔案。這種惰性策略就是啟動感覺瞬間完成的原因：你不是為整個專案付費，只為瀏覽器當下正在載入的那一小塊付費。如果你有五千個檔案的專案，但首頁只匯入二十個檔案，啟動時就只轉換那二十個。

相對地，建置必須走訪從進入點可達的每一個檔案，逐一轉換、解析每個 import、執行 tree-shaking 移除未使用的匯出、依動態匯入邊界與 manualChunks 規則把結果切成多個 chunk、為每個輸出檔名加上雜湊，最後全部寫到磁碟。它還得執行壓縮（Vite 8 預設用 Oxc；`build.minify: 'esbuild'` 已棄用，若設定也可以改用 Terser）。這些都不能延後，因為輸出必須完整且自洽，才能部署。

有個微妙之處：開發伺服器的快，也受惠於它不做壓縮。壓縮很貴——它會重新命名變數、移除空白、做幾十種 AST 改寫——而開發時刻意跳過，是為了讓堆疊追蹤與 `console.log` 輸出保持可讀。如果你曾納悶為什麼開發時堆疊追蹤裡的函式叫 `handleClick`，生產環境卻變成 `a`，原因就在這裡。

最後，建置的成本主要來自它必須整體正確。Tree-shaking 需要知道整個圖中每一個被使用的匯出，所以在圖完成之前無法開始；程式碼分割同理。開發伺服器永遠不需要這張全域圖，所以永遠不必付這筆帳。這就是取捨：開發伺服器用「部分的延遲」換掉「整體的正確」，建置則相反。理解這個取捨能幫你解讀計時：建置慢不代表開發伺服器在騙你，而是建置正在做開發伺服器被設計來跳過的工作。

## Key Takeaway

The dev server is fast because it defers work per request, while the build is slow because it must see the whole graph before it can be correct.

## Related Concepts
- Lazy on-demand transforms
- Whole-graph build correctness

## Diagram
```mermaid
flowchart TD
    A[Start command] --> B{Dev or Build}
    B -->|dev| C[Read config start server]
    C --> D[Transform only requested files]
    D --> E[Prebundle deps on demand]
    E --> F[No minification fast startup]
    B -->|build| G[Visit every reachable file]
    G --> H[Transform resolve tree shake chunk hash minify]
    H --> I[Write complete output to disk]
```
