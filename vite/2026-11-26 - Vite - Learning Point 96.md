---
title: "2026-11-26 - Vite - Learning Point 96"
tags:
  - learning
  - vite
created: 2026-11-26
---

# The Transform Result Cache: Why Vite Remembers Compiled Files Between Requests

## English

Vite does not recompile a module every time the browser asks for it. Inside the dev server there is a cache of transform results keyed by the module's URL plus a version derived from its content and its dependencies. When a request arrives, Vite checks whether it already has a valid compiled result; if so, it returns it immediately without touching the plugin pipeline. This is the difference between a dev server that feels instant on reload and one that re-runs Babel-style work on every keystroke.

The key is that the cache entry is not keyed on the file alone. A module's compiled output depends on its own source, on the resolved contents of anything it imports (through the module graph), and on the config — plugins, define values, aliases. Vite tracks these relationships: when a file changes, it walks the module graph to find every module whose output could be affected, marks those entries stale, and lets them be recomputed lazily on the next request. Modules that could not be affected keep their cached result and are never recompiled. This is why editing a leaf component in a large app does not cause a visible pause.

There is a second, separate cache in the browser. The browser caches ES modules by URL, so even if Vite's cache were invalidated, the browser might still hold the old module. Vite solves this with the timestamp query parameter: a stale module gets a new `?t=` value, which makes the browser treat it as a different URL and fetch it fresh. The two caches therefore have to be invalidated together, and the timestamp is the bridge between them.

The cache also explains some confusing behaviour. If a plugin's output depends on something outside the module graph — an environment variable read at transform time, a file read with `fs` inside a plugin — Vite has no way to know that dependency exists, so it will happily serve a cached result that no longer reflects reality. The fix is either to make the dependency explicit (import it, so it enters the graph) or to tell the plugin to invalidate on that file's change. Similarly, a plugin that returns non-deterministic output will appear to 'stick' on its first result.

Finally, the cache is per-server-instance and lives in memory. Restarting the dev server throws it away, which is why 'restart and see if it still happens' is such a reliable first debugging step. It also means that a bug which only appears after a hot update, but not on a fresh load, is almost always a cache invalidation problem rather than a logic problem — the code is fine, but something stale is being served.

## 中文

Vite 不會在瀏覽器每次請求時重新編譯一個模組。開發伺服器內部有一份轉換結果的快取，鍵值由模組的 URL 加上一個衍生自其內容與依賴的版本所組成。當請求抵達時，Vite 會檢查是否已有有效的編譯結果；若有，就立刻回傳，完全不碰外掛管線。這就是「重新載入感覺瞬間完成」的開發伺服器，與「每次敲鍵都重跑 Babel 式工作」的開發伺服器之間的差別。

關鍵在於，快取條目並不是只以檔案為鍵。一個模組的編譯輸出取決於它自身的原始碼、它所匯入之物的解析後內容（透過模組圖），以及設定——外掛、define 值、別名。Vite 會追蹤這些關係：當某個檔案變更，它會走訪模組圖，找出每一個輸出可能受影響的模組，把那些條目標記為過期，然後讓它們在下一次請求時惰性重算。不可能受影響的模組則保留快取結果，永遠不會被重新編譯。這就是為什麼在大型應用裡改一個葉節點元件，不會造成肉眼可見的停頓。

瀏覽器裡還有第二層、彼此獨立的快取。瀏覽器以 URL 為鍵快取 ES 模組，所以即使 Vite 的快取已失效，瀏覽器仍可能握著舊模組。Vite 用時間戳查詢參數解決這件事：過期的模組會拿到新的 `?t=` 值，讓瀏覽器把它當成不同的 URL 而重新抓取。因此兩層快取必須一起失效，而時間戳就是它們之間的橋樑。

這層快取也解釋了一些令人困惑的行為。如果某個外掛的輸出取決於模組圖以外的東西——在轉換時讀取的環境變數、在外掛內用 `fs` 讀取的檔案——Vite 無從得知那個依賴存在，於是會欣然回傳一個已不再反映現實的快取結果。解法有兩個：要麼讓依賴變成顯式的（匯入它，使它進入模組圖），要麼告訴外掛在那個檔案變更時失效。同樣地，回傳非決定性輸出的外掛，會看起來「卡」在它的第一個結果上。

最後，這層快取是每個伺服器實例各自擁有、存在記憶體中的。重啟開發伺服器就會把它丟掉，這就是為什麼「先重啟看看還重不重現」是如此可靠的第一步除錯動作。它也意味著：只在熱更新之後出現、全新載入卻不重現的 bug，幾乎總是快取失效的問題而不是邏輯問題——程式碼沒問題，只是有東西過期了。

## Key Takeaway

Vite caches transform results keyed by module version and invalidates them through the module graph, so bugs that vanish on restart are almost always stale-cache bugs.

## Related Concepts
- The Dependency Graph
- Hot Module Replacement

## Diagram
```mermaid
flowchart TD
    A[Browser Requests Module URL] --> B{Cache Valid}
    B -->|yes| C[Return Cached Transform]
    B -->|no| D[Run Plugin Pipeline]
    D --> E[Store Transform Result]
    E --> C
    F[File Changes] --> G[Walk Module Graph]
    G --> H[Mark Affected Stale]
    H --> I[Add Timestamp Query]
    I --> A
```
