---
title: "2026-12-03 - Vite - Learning Point 116"
tags:
  - learning
  - vite
created: 2026-12-03
---

# The WebSocket Protocol Behind HMR: Messages, Payloads, and Update Types

## English

The dev server's WebSocket channel is often described as the wire over which hot updates travel, but the interesting part is what actually crosses it. Vite opens a WebSocket connection from the injected client script back to the server, and then exchanges small JSON messages with a `type` field that tells the client what kind of event just happened. The common types include `connected` (the handshake acknowledgement), `update` (one or more modules changed and here are their new URLs), `full-reload` (the change could not be handled incrementally, so reload the page), `prune` (a module was removed from the graph), and `error` (a transform or plugin failed). Each `update` message carries an `updates` array where every entry has a `type` of either `js-update` or `css-update`, plus a `path` and an `acceptedPath`.

The clever part is that the server does not decide alone what to send. When a file changes, Vite walks the module graph upward from the changed module looking for "HMR boundaries" — modules that called `import.meta.hot.accept()`. If it finds one, it sends a `js-update` scoped to that boundary. If it finds none before reaching the entry, it falls back to `full-reload`. So the same edit can produce wildly different network traffic depending on whether anyone accepted it.

CSS is handled separately and more cheaply. When a stylesheet changes, Vite sends a `css-update` message, and the client swaps the `<link>` element's href with a cache-busting query parameter rather than re-executing JavaScript. This is why CSS edits feel instant even in a large app — no module re-execution, no component remount, just a fresh stylesheet fetch.

There is also a heartbeat. The client and server exchange periodic ping/pong messages so that a stale connection (say, after a laptop sleeps) is detected and the page can be told to reload rather than silently miss updates. If you have ever seen a browser tab reconnect and refresh itself after waking up, that is the heartbeat doing its job.

Understanding these message types matters when things go wrong. A plugin that throws during transform produces an `error` message that Vite renders as an overlay in the browser. A file deleted outside your editor produces a `prune`. And a change that keeps triggering `full-reload` when you expected a hot swap is a strong hint that no module in the chain called `accept` — the fix is usually to add an accept handler at the right boundary, not to blame the WebSocket.

## 中文

開發伺服器的 WebSocket 通道，常被形容為熱更新傳遞的「電線」，但真正有趣的是線路上到底跑了什麼。Vite 由注入的客戶端腳本主動向伺服器建立 WebSocket 連線，之後雙方交換帶有 `type` 欄位的小型 JSON 訊息，用來告訴客戶端剛剛發生了哪一種事件。常見的類型包括 `connected`（握手確認）、`update`（一個或多個模組有變動，並附上新網址）、`full-reload`（變更無法以增量方式處理，請重新載入頁面）、`prune`（某個模組已從圖中移除）以及 `error`（轉換或外掛失敗）。每個 `update` 訊息都帶有一個 `updates` 陣列，陣列中每一項的 `type` 會是 `js-update` 或 `css-update`，另外還有 `path` 和 `acceptedPath`。

巧妙之處在於：伺服器並不是單方面決定要送什麼。當檔案變更時，Vite 會從被改動的模組開始，沿著模組圖往上走，尋找「HMR 邊界」——也就是呼叫過 `import.meta.hot.accept()` 的模組。一旦找到，就送出只針對該邊界的 `js-update`；若一路走到入口都找不到，就退回到 `full-reload`。因此，同一行程式碼改動可能產生截然不同的網路流量，關鍵在於有沒有人「接受」這次更新。

CSS 的處理方式不同，而且成本更低。樣式表變更時，Vite 送出 `css-update` 訊息，客戶端只是把 `<link>` 元素的 href 換成帶有快取破除參數的新網址，並不會重新執行 JavaScript。這就是為什麼在大型應用中改 CSS 仍然感覺即時——沒有模組重新執行、沒有元件重新掛載，只有一次新的樣式表抓取。

此外還有心跳機制。客戶端與伺服器會定期交換 ping/pong 訊息，用來偵測已經失效的連線（例如筆記型電腦休眠之後），一旦發現就連絡頁面重新載入，而不是默默漏掉更新。如果你曾看過瀏覽器分頁在喚醒後自行重連並重新整理，那就是心跳在運作。

理解這些訊息類型，在出問題時特別有用。外掛在轉換階段拋出錯誤時，Vite 會送出 `error` 訊息，並在瀏覽器上以覆蓋層呈現。在編輯器之外刪除檔案會產生 `prune`。而當你期待熱替換、卻不斷觸發 `full-reload` 時，這強烈暗示整條鏈上沒有任何模組呼叫過 `accept`——解法通常是在正確的邊界加上接受處理器，而不是怪罪 WebSocket。

## Key Takeaway

The HMR WebSocket carries a small vocabulary of typed messages, and which one you get depends on whether any module in the graph accepted the change.

## Related Concepts
- HMR Boundaries and Accept Handlers
- The Dev Server's WebSocket Channel

## Diagram
```mermaid
flowchart TD
    A[File changed] --> B[Walk module graph upward]
    B --> C{HMR boundary found}
    C -->|yes| D[Send js update message]
    C -->|no| E[Send full reload message]
    A --> F{CSS file}
    F -->|yes| G[Send css update message]
    D --> H[Client applies update]
    E --> H
    G --> H
```
