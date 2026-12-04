---
title: "2026-12-05 - Vite - Learning Point 124"
tags:
  - learning
  - vite
created: 2026-12-05
---

# The Dev Server's Health Signals: Reading Startup Time as a Diagnostic

## English

Vite's startup is fast, but 'fast' is not a fixed number. The time between pressing enter and seeing the local URL printed is a measurement of how much work Vite did before it could serve anything, and changes in that number over a project's life are one of the most underused diagnostic signals available.

On a cold start, Vite must load and evaluate your config, resolve plugins, and — critically — perform dependency pre-bundling if the cache is missing or stale. That pre-bundling step is the dominant cost on first run: it uses a bundler (esbuild in Vite 5–7, Rolldown in Vite 8) to crawl your entry and collapse bare imports into single files under `node_modules/.vite`. A first start that takes several seconds on a small app is usually pre-bundling, not a problem. A second start should be near-instant because the cache is reused, keyed on a hash of your lockfile and config.

This gives you a clean experiment. Delete the cache directory and time the start; start again and time it. The gap between the two is your pre-bundle cost. If the warm start is also slow, the bottleneck is elsewhere: a plugin doing expensive work in its `configResolved` or `buildStart` hook, a config file performing synchronous file reads, or a very large number of files being crawled. Watching which plugin names appear in debug output narrows this down quickly.

There is a second signal in the printed output itself: the local and network URLs, and whether the port shifted. A port that moves from the default means something else is occupying it, which is harmless but worth noticing during automated testing where a fixed port matters. The network URL appearing tells you the server bound beyond loopback, which has security implications you should be deliberate about rather than accidental.

Finally, treat startup time as a regression test. If a warm start has been under a second for months and suddenly takes four, something changed — a new plugin, a config that now reads the filesystem, or a dependency that got much larger. You do not need a benchmark harness for this; a rough sense of the baseline plus the discipline to ask 'why is this slower than yesterday' catches a surprising number of problems before they become build-time mysteries.

## 中文

Vite 的啟動很快，但「快」不是一個固定數字。從按下 enter 到看見本機 URL 被印出來之間的時間，衡量的是 Vite 在能夠服務任何東西之前做了多少工作，而這個數字在專案生命週期中的變化，是現有最被低估的診斷訊號之一。

在冷啟動時，Vite 必須載入並求值你的設定、解析外掛，而且——關鍵地——在快取缺失或過期時執行依賴預打包。這個預打包步驟是首次執行的主要成本：它使用打包器（Vite 5–7 是 esbuild，Vite 8 是 Rolldown）爬梳你的進入點，並把裸匯入（bare import）壓縮成 `node_modules/.vite` 下的單一檔案。小型應用首次啟動花好幾秒，通常就是預打包，不是問題。第二次啟動應該近乎瞬間，因為快取會被重用，並以你的 lockfile 與設定的雜湊作為鍵。

這給你一個乾淨的實驗。刪掉快取目錄並計時啟動；再啟動一次並計時。兩者之差就是你的預打包成本。如果暖啟動也很慢，瓶頸就在別處：某個外掛在 `configResolved` 或 `buildStart` hook 中做昂貴的工作、設定檔執行同步檔案讀取，或是有極大量檔案被爬梳。觀察 debug 輸出中出現哪些外掛名稱，能很快縮小範圍。

印出的輸出本身還有第二個訊號：本機與網路 URL，以及埠號是否位移。埠號從預設值移動，代表有別的東西佔用了它——這無害，但在需要固定埠的自動化測試中值得留意。網路 URL 出現則告訴你伺服器綁定了 loopback 以外的位址，這有安全意涵，應該是有意為之而不是意外造成。

最後，把啟動時間當成回歸測試。如果暖啟動幾個月來都低於一秒，突然變成四秒，那就是有東西變了——新外掛、開始讀取檔案系統的設定，或某個依賴變大很多。你不需要基準測試框架；對基線的粗略感覺，加上「為什麼今天比昨天慢」的紀律，就能在問題變成建置期的謎團之前，抓到出乎意料數量的問題。

## Key Takeaway

Compare cold and warm startup times to separate pre-bundling cost from plugin and config cost, and treat a sudden slowdown as a regression worth investigating.

## Related Concepts
- Dependency Pre-Bundling
- Why Your Build Is Slow: Profiling Vite

## Diagram
```mermaid
flowchart TD
    A[Press enter to start Vite] --> B[Load and evaluate config]
    B --> C[Resolve plugins]
    C --> D{Cache missing or stale}
    D -->|yes| E[Prebundle dependencies with esbuild or Rolldown]
    D -->|no| F[Reuse cache keyed on lockfile and config]
    E --> G[Print local and network URLs]
    F --> G
    G --> H[Compare cold and warm startup times as diagnostic]
```
