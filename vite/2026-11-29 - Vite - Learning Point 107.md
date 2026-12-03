---
title: "2026-11-29 - Vite - Learning Point 107"
tags:
  - learning
  - vite
created: 2026-11-29
---

# Why Vite Ships a Client Runtime: The Small Script That Makes Dev Work

## English

When you open a Vite app in the browser, the first thing the server sends is your HTML, but almost immediately a tiny script starts running that you never wrote. That script is the client runtime: a small module Vite injects into the page during development. It is not part of your app's logic; it is the glue that lets the dev server talk back to the browser. Without it, Vite would be a dumb file server that could only answer requests, never push updates.

The runtime's main job is to open a WebSocket connection to the dev server and listen for messages. When you save a file, the server sends a message describing which module changed and what kind of update it is (a full reload, a CSS-only update, or a hot update that some module has agreed to accept). The runtime receives that message and decides what to do: re-fetch a module with a cache-busting query string, call the accept handler, or fall back to reloading the whole page. This is the mechanism behind Hot Module Replacement, and it lives entirely in the browser.

A second job is error handling. Vite wraps module execution so that if a module throws during import, the runtime can show a full-screen overlay with the error and a stack trace, instead of leaving you with a blank page and a console message. The overlay is dismissible and updates as you fix things. That is why a syntax error in dev often appears as a friendly red screen rather than a silent failure.

The runtime also patches a few browser behaviours so that dev and prod feel similar. For example, it can intercept dynamic imports that fail because a file was renamed, and it handles the `import.meta.hot` API: your code calls `import.meta.hot.accept(...)`, and in production `import.meta.hot` is simply `undefined`, so the branch never runs. The bundler strips those blocks out. This is a deliberate design: the hot API is a dev-only contract, and code that relies on it must guard against its absence.

A useful mental model is that the client runtime is a very small operating system for your page. It owns the socket, the error overlay, and the hot-update protocol. Everything else — your components, your state, your styles — is just modules it loads. When something odd happens in dev, like an update not applying or the overlay showing a stale error, the runtime is usually the layer to inspect, and the browser's Network tab (filtered to WebSocket) is where you see it working.

## 中文

當你在瀏覽器打開一個 Vite 應用，伺服器最先送出的是你的 HTML，但幾乎 immediately 之後，一段你從未寫過的細小腳本開始執行。那段腳本就是 client runtime（客戶端執行環境）：一個 Vite 在開發期間注入頁面的細小模組。它不是你的應用邏輯，而是讓 dev server 能與瀏覽器對話的膠水。沒有它，Vite 就只是一部只會回應請求、永遠不能推送更新的笨拙檔案伺服器。

這個 runtime 的主要工作，是向 dev server 開一條 WebSocket 連線並監聽訊息。當你儲存檔案，伺服器會送出一則訊息，描述哪個模組改變了、屬於哪種更新（整頁重新載入、只更新 CSS，或某個模組同意接受的熱更新）。runtime 收到訊息後決定怎樣做：用帶 cache-busting 查詢字串重新抓取模組、呼叫 accept handler，或者退回整頁重新載入。這就是 Hot Module Replacement 背後的機制，而它完全活在瀏覽器裡。

第二項工作是錯誤處理。Vite 會包住模組的執行，若模組在 import 期間拋出錯誤，runtime 可以顯示一個全螢幕 overlay，附上錯誤與 stack trace，而不是留給你一個空白頁和一句 console 訊息。這個 overlay 可以關閉，並會隨你修正而更新。這就是為何開發時的語法錯誤，通常會以親切的紅色畫面出現，而不是無聲失敗。

runtime 亦會修補一些瀏覽器行為，令開發與生產的感覺相近。例如它可以攔截因為檔案改名而失敗的 dynamic import；它也處理 `import.meta.hot` API：你的程式碼呼叫 `import.meta.hot.accept(...)`，而在生產環境中 `import.meta.hot` 就只是 `undefined`，所以那個分支永遠不會執行，打包器會把這些區塊剝走。這是刻意的設計：hot API 是只在開發時存在的契約，依賴它的程式碼必須防範它不存在。

一個有用的心智模型是：client runtime 就是你頁面裡一個非常細小的作業系統。它擁有 socket、錯誤 overlay 和熱更新協定。其他一切——你的元件、狀態、樣式——都只是它載入的模組。當開發時出現古怪情況，例如更新沒有套用、或 overlay 顯示過時的錯誤，runtime 通常就是該檢查的層，而瀏覽器的 Network 面板（篩選 WebSocket）就是你看見它運作的地方。

## Key Takeaway

The injected client runtime is a tiny dev-only operating system in your page that owns the WebSocket, the error overlay, and the hot-update protocol, and it disappears from your production build.

## Related Concepts
- Hot Module Replacement
- import.meta.hot contract

## Diagram
```mermaid
flowchart TD
    A[Browser loads HTML] --> B[Client runtime injected]
    B --> C[Open WebSocket to dev server]
    C --> D[User saves a file]
    D --> E[Server sends update message]
    E --> F[Runtime decides action]
    F --> G[Refetch module or hot accept]
    F --> H[Reload page or show overlay]
```
