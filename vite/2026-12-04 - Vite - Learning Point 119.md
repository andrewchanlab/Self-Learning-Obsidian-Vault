---
title: "2026-12-04 - Vite - Learning Point 119"
tags:
  - learning
  - vite
created: 2026-12-04
---

# The Client-Side Module Cache and Why Vite Appends a Version Query

## English

Browsers keep their own module registry: once a URL has been fetched and evaluated as an ES module, the engine will not fetch it again for the lifetime of that page. That is a feature, not a bug — it guarantees a module is evaluated exactly once, so a shared dependency is a single instance rather than several copies with separate state. But it creates a problem for a dev server: if you edit a file, the browser will happily keep serving the old, already-evaluated module from its in-memory registry, because the URL has not changed. Vite solves this by appending a query string to module URLs — something like `?t=1712345678901` — where the value is a timestamp or a content-derived token. To the browser this is a brand-new URL, so the cache misses and the fresh transform is fetched. To Vite it is the same file, because the query is stripped before the path is resolved against the module graph.

The same mechanism is what makes hot updates possible without a full page reload. When a file changes, Vite sends the new module URL over the WebSocket channel, and the HMR client imports that URL dynamically. Because the query differs, the browser evaluates the new version and hands its exports back to the HMR runtime, which then decides whether to swap a boundary or fall back to a full reload. If the query were omitted, the dynamic import would resolve to the already-cached module and nothing would change — a subtle failure that looks like HMR is simply broken.

You can see this in your network panel: the same source file will appear multiple times with different `?t=` values as you edit. It is not Vite being wasteful; it is the only way to force a re-evaluation in a system designed to never re-evaluate. Compare this with the production build, where content hashes in filenames serve a similar purpose across page loads rather than within one — a changed file gets a new name, so the browser's HTTP cache misses and the new bytes are fetched. Dev uses a query for the in-memory module registry; build uses a filename hash for the HTTP cache. Two different caches, two different tricks.

A practical consequence: if you ever see stale behaviour in dev after an edit that Vite insists it has rebuilt, check whether the URL actually changed. A hard reload clears the browser's module registry entirely and is the nuclear option. Also be aware that the query string participates in module identity for the browser but not for Vite's graph, which is why two imports of the same file with different `?t=` values still resolve to the same node in the graph and share dependency edges — the graph is keyed on file paths, not URLs.

Finally, note that this is why certain query suffixes you write yourself, like `?raw` or `?url`, produce genuinely distinct modules. Vite treats the suffix as part of the module identity, so `./data.json` and `./data.json?raw` are two nodes with two transforms and two browser-side evaluations. The cache-busting timestamp is the one query Vite adds on its own; everything else is a signal you are sending.

## 中文

瀏覽器有自己的模組登記冊：一旦某個 URL 被當成 ES 模組抓取並求值，該頁面的生命週期內引擎就不會再抓一次。這是特性而非缺陷——它保證模組只被求值一次，所以共用依賴是單一實例，而不是幾份各自持有狀態的副本。但這對開發伺服器造成問題：你若編輯檔案，瀏覽器會樂於繼續從記憶體登記冊供應舊的、已求值的模組，因為 URL 沒變。Vite 的解法是在模組 URL 後附加查詢字串——類似 `?t=1712345678901`——值是時間戳或由內容衍生的權杖。對瀏覽器而言這是全新 URL，快取未命中，於是抓取新的轉換結果；對 Vite 而言這是同一檔案，因為在對模組圖解析路徑之前查詢字串已被剝除。

同一個機制正是熱更新得以不整頁重載的關鍵。檔案變更時，Vite 透過 WebSocket 通道送出新的模組 URL，HMR 客戶端動態匯入該 URL。因為查詢字串不同，瀏覽器會求值新版本並把匯出交回 HMR 執行時，由它決定要替換邊界還是退回整頁重載。若省略查詢字串，動態匯入會解析到已快取的模組，什麼都不會變——這種隱微的失敗看起來就像 HMR 壞了。

你可以在網路面板看到：同一來源檔會隨著你編輯而以不同的 `?t=` 值出現多次。這不是 Vite 浪費，而是在一個設計上永不重複求值的系統裡強制重新求值的唯一辦法。對比生產建置：檔名中的內容雜湊是跨頁面載入發揮類似作用，而非頁面內——變更的檔案得到新名字，瀏覽器 HTTP 快取未命中而抓取新位元組。開發用查詢字串對付記憶體模組登記冊；建置用檔名雜湊對付 HTTP 快取。兩種快取，兩種手法。

實務後果：若你在開發時看到 Vite 堅稱已重建、行為卻仍是舊的，先檢查 URL 到底有沒有變。強制重載會整個清空瀏覽器模組登記冊，是最後手段。另要注意查詢字串參與瀏覽器的模組身分，卻不參與 Vite 的圖——這就是為何同一檔案以不同 `?t=` 匯入兩次，在圖中仍解析到同一節點、共用依賴邊；圖是以檔案路徑為鍵，不是 URL。

最後，這也解釋了你自己寫的某些查詢後綴（如 `?raw`、`?url`）為何產生真正不同的模組。Vite 把後綴視為模組身分的一部分，所以 `./data.json` 與 `./data.json?raw` 是兩個節點、兩次轉換、兩次瀏覽器端求值。快取破壞時間戳是 Vite 唯一自行添加的查詢；其餘都是你在發出的訊號。

## Key Takeaway

Vite appends a timestamp query to module URLs because the browser's ES module registry never re-fetches a URL, and changing the URL is the only way to force re-evaluation for hot updates.

## Related Concepts
- Browser ES module registry
- Content hashing for HTTP cache

## Diagram
```mermaid
flowchart TD
    A[Edit source file] --> B[Vite detects change]
    B --> C[Append version query to module URL]
    C --> D[Browser sees new URL]
    D --> E[Cache miss fetch fresh transform]
    E --> F[Browser evaluates new module]
    F --> G[HMR runtime swaps boundary]
    G --> H[Update applied without reload]
```
