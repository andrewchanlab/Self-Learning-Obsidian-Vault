---
title: "2026-11-21 - Vite - Learning Point 80"
tags:
  - learning
  - vite
created: 2026-11-21
---

# The Module Graph as an Invalidation Map: How a Single Save Becomes a Precise Update

## English

When you save a file in a Vite project, the dev server does not rebuild your whole app. Instead it consults a data structure called the module graph — a map of every module the server has seen, plus the edges between them: which module imported which. Each node records the file path, its transformed source, the modules it imports (its dependencies) and, crucially, the modules that import it (its importers). That second direction is what makes surgical updates possible, because to know who is affected by a change you must walk backwards, not forwards.

Imagine a triangle: main.js imports App.vue, App.vue imports Button.vue. If you edit Button.vue, Vite looks up its importers and finds App.vue. But App.vue may not be able to accept a hot update by itself — a plain JavaScript module with no HMR handling code cannot patch itself in place. So Vite keeps walking up the importer chain until it finds a module that has registered an accept handler, or until it hits the HTML entry, at which point it gives up and triggers a full page reload. This is why editing a deeply nested component sometimes gives you a fast hot swap and sometimes a jarring refresh: it depends on whether every link in the chain can accept the update.

The graph is also the answer to a subtle question: how does Vite know a file changed at all? A file watcher reports raw filesystem events, but those events are noisy — one save from an editor can produce several events, and files inside node_modules change too. Vite filters events through the graph: if the changed path is not a known module, it is mostly ignored (with exceptions like config files, which force a server restart). If it is known, the graph tells Vite exactly which URLs to invalidate and which browser-side modules to notify over the WebSocket channel.

The graph is built lazily. Vite does not crawl your entire project at startup; it only learns about modules as the browser requests them. So a file you have never imported is not in the graph yet, and editing it does nothing. This is a real source of confusion: people edit a component, see no update, and only later realise nothing imports it. Deleting a file is handled differently again — the graph entry is removed and importers are invalidated so the next request produces a proper error rather than a stale module.

A useful mental model: the module graph is a cache with dependencies, and invalidation is a graph traversal problem. Every optimisation Vite makes — instant startup, precise HMR, fast rebuilds — is downstream of maintaining this structure correctly. When something feels wrong, asking 'what does the graph think imports this file?' is usually more productive than asking 'why is Vite broken?'

## 中文

當你在 Vite 專案裡儲存一個檔案，開發伺服器並不會重建整個應用程式。它會查閱一個叫模組圖（module graph）的資料結構——那是一張地圖，記錄伺服器見過的每一個模組，以及模組之間的邊：哪個模組匯入了哪個模組。每個節點會記住檔案路徑、轉換後的原始碼、它匯入的模組（依賴），以及最關鍵的——匯入它的模組（匯入者）。正是第二個方向令精準更新成為可能，因為要知道一個改動影響誰，你必須往回走，而不是往前走。

想像一個三角形：main.js 匯入 App.vue，App.vue 匯入 Button.vue。如果你編輯 Button.vue，Vite 會查出它的匯入者是 App.vue。但 App.vue 本身未必能接受熱更新——一個沒有 HMR 處理碼的普通 JavaScript 模組無法原地自我修補。所以 Vite 會沿著匯入者鏈一直往上走，直到找到一個註冊了 accept 處理器的模組，或者走到 HTML 入口為止；到了入口就放棄，改為觸發整頁重新載入。這就是為何編輯一個深層巢狀的元件，有時是順暢的熱替換，有時卻是突兀的整頁重新整理：關鍵在於鏈上每一環能否接受這次更新。

這張圖也回答了一個微妙的問題：Vite 怎麼知道檔案變了？檔案監察器會報告原始的檔案系統事件，但這些事件很嘈雜——編輯器儲存一次可能產生幾個事件，而 node_modules 裡的檔案也會變動。Vite 用模組圖過濾事件：如果變動的路徑不是已知模組，大多會被忽略（設定檔等例外，會強制重啟伺服器）。如果它是已知模組，圖就會告訴 Vite 究竟要作廢哪些 URL、要透過 WebSocket 通道通知瀏覽器端的哪些模組。

這張圖是懶建立的。Vite 啟動時不會爬遍整個專案，它只在瀏覽器請求時才認識模組。所以一個你從未匯入過的檔案根本不在圖裡，編輯它毫無反應。這是常見的困惑來源：有人改了元件卻看不到更新，後來才發現根本沒有東西匯入它。刪除檔案又是另一種處理——圖中的條目會被移除，匯入者會被作廢，令下一次請求產生正確的錯誤，而不是回傳過期的模組。

一個好用的心智模型：模組圖就是一個帶依賴關係的快取，而作廢（invalidation）是一個圖遍歷問題。Vite 的每一個最佳化——即時啟動、精準 HMR、快速重建——都是正確維護這個結構的下游結果。當你覺得哪裡不對勁，問「圖認為誰匯入了這個檔案？」通常比問「Vite 為何壞了？」更有用。

## Key Takeaway

Vite's module graph records both dependencies and importers, and that reverse edge is what turns a file save into a precise, minimal update.

## Related Concepts
- Hot Module Replacement accept handlers
- File watcher event filtering

## Diagram
```mermaid
flowchart TD
    A[Save Button.vue] --> B[File Watcher Event]
    B --> C[Module Graph Lookup]
    C --> D{Known Module}
    D -->|no| E[Ignore Or Restart]
    D -->|yes| F[Walk Importers Upward]
    F --> G{Accept Handler Found}
    G -->|yes| H[Hot Update Sent]
    G -->|no| I[Full Page Reload]
```
