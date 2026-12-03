---
title: "2026-12-03 - Vite - Learning Point 118"
tags:
  - learning
  - vite
created: 2026-12-03
---

# HMR Failure Modes: Full Reloads, Stale State, and the Cost of a Wrong Boundary

## English

When hot updates misbehave, the symptom is rarely "the WebSocket is broken." It is almost always one of a small set of failure modes, and learning to recognise them turns a vague frustration into a five-second diagnosis. The first is the silent full reload: you save a file, the page flashes, and you lose your scroll position and form input. That means Vite walked the module graph from the changed file and found no accept boundary before the entry point, so it gave up and reloaded. The fix is to add an accept handler somewhere sensible — often in the component file itself, or in a small "HMR shim" module that imports the stateful thing and accepts on its behalf.

The second is stale state. Suppose a module holds a module-level variable, like a counter or a WebSocket connection. You accept the update, the module re-executes, and the variable resets — or worse, the old connection is never closed and now you have two. This is what `dispose` and `data` exist for: dispose closes the old connection, and data carries the counter forward. Modules with module-level side effects are exactly the ones that need the most care, and exactly the ones people most often accept casually.

The third is the phantom duplicate. You add an event listener in module scope, accept the update, and now clicking a button fires the handler twice. The cause is that the old listener was never removed because there was no dispose. The fourth is the boundary that is too high. If you accept at the app root, every change re-executes the entire app — technically a hot update, but effectively a full reload with extra steps, and you lose all component state anyway. Accepting too low is also a problem: a leaf module that accepts but whose parent holds derived state will leave the parent out of sync.

There is also a category that is not really HMR's fault: changes Vite cannot apply incrementally at all. Editing the HTML entry, changing a config file, or modifying something that affects the whole graph (like a path alias) legitimately triggers a full reload, because the assumption the server was built on has changed. Similarly, a plugin that does not implement `handleHotUpdate` properly may send updates for files that did not actually change, or miss ones that did.

A useful habit is to watch the terminal while you edit. Vite logs `hmr update` with the affected paths when it sends a hot update, and `page reload` when it falls back. Reading that line tells you immediately which of the failure modes you are in, and whether the problem is your accept boundary or something upstream of it.

## 中文

當熱更新出問題時，症狀很少是「WebSocket 壞了」。幾乎總是以下幾種失效模式之一，學會辨認它們，就能把模糊的挫折變成五秒鐘的診斷。第一種是無聲的整頁重新載入：你存檔、頁面閃一下、捲動位置和表單輸入全沒了。這表示 Vite 從被改動的檔案沿著模組圖往上走，在抵達入口之前都沒找到接受邊界，於是放棄並重新載入。解法是在合理的位置加上接受處理器——通常是元件檔案本身，或是一個小小的「HMR 墊片」模組，由它匯入有狀態的東西並代為接受。

第二種是狀態過期。假設某個模組持有模組層級的變數，例如計數器或 WebSocket 連線。你接受了更新、模組重新執行，變數被重置——更糟的是，舊連線從未關閉，現在你有兩條。這正是 `dispose` 和 `data` 存在的理由：dispose 關閉舊連線，data 把計數器帶過去。帶有模組層級副作用的模組，正是最需要小心處理、也最常被人隨手接受的那一類。

第三種是幽靈重複。你在模組作用域加了一個事件監聽器，接受更新後，按鈕點一下卻觸發兩次處理器。原因是舊監聽器從未被移除，因為沒有 dispose。第四種是邊界設得太高。若你在應用根節點接受，每次變更都會重新執行整個應用——技術上是熱更新，實際上卻是多繞幾步的整頁重新載入，而且你照樣失去所有元件狀態。邊界設得太低也有問題：葉節點模組接受了更新，但它的父層持有衍生狀態，父層就會與子層不同步。

另外還有一類其實不算 HMR 的錯：有些變更 Vite 根本無法增量套用。編輯 HTML 入口、修改設定檔，或改動會影響整張圖的東西（例如路徑別名），都會合理地觸發整頁重新載入，因為伺服器當初建立的假設已經改變。同樣地，沒有正確實作 `handleHotUpdate` 的外掛，可能會為其實沒變的檔案送出更新，或漏掉真正變更的檔案。

一個有用的習慣是編輯時盯著終端機。Vite 送出熱更新時會記錄 `hmr update` 及受影響的路徑，退回整頁時則記錄 `page reload`。讀那一行，你立刻就知道自己落在哪一種失效模式，以及問題出在你的接受邊界，還是更上游的地方。

## Key Takeaway

Most HMR problems are one of four recognisable patterns — silent full reload, stale state, duplicated side effects, or a boundary set at the wrong level — and the terminal log tells you which.

## Related Concepts
- The Module Graph as an Invalidation Map
- The Dev Server's File Watcher

## Diagram
```mermaid
flowchart TD
    A[Save File] --> B[Vite Walks Module Graph]
    B --> C{Accept Boundary Found}
    C -->|No| D[Silent Full Reload]
    C -->|Yes| E{Dispose And Data Handled}
    E -->|No| F[Stale State Or Duplicate]
    E -->|Yes| G{Boundary Level Right}
    G -->|No| H[Too High Or Too Low]
    G -->|Yes| I[Clean Hot Update]
```
