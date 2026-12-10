---
title: "2026-12-10 - Vite - Learning Point 139"
tags:
  - learning
  - vite
created: 2026-12-10
---

# The Dev Server's Memory Footprint: Why Long Sessions Grow and When to Restart

## English

A Vite dev server that has been running for six hours is not the same process as one that just started. The reason is that Vite keeps a lot of state in memory to make subsequent requests fast: the module graph, the transform result cache, the dependency pre-bundle metadata, and the file watcher's snapshot of your project. None of this is a bug; it is the design. But it does mean that memory grows over a long session, and occasionally a restart is the honest fix.

The module graph is the biggest contributor. Every file Vite has ever transformed gets an entry, along with its imports, its importers, and its transform result. If you have been editing a large component tree for hours, that graph holds every version of every file you touched. Vite does prune entries when files are deleted, but it does not aggressively garbage-collect transform results that are no longer reachable, because in the common case keeping them is a win: the next time you navigate back to a page, the transform is already there.

The transform result cache is the second big layer. When you save a file, Vite recomputes its transform and stores the result keyed by the file's URL plus a timestamp. Old entries are not immediately thrown away. In a long session with many saves, this cache can accumulate. Similarly, the file watcher (typically Chokidar) maintains its own in-memory view of the directory tree, which can grow if you generate many temporary files or run codegen repeatedly.

In practice, the symptoms of a bloated dev server are subtle: the first request after a long idle period feels slower than it should, HMR updates seem to take longer to propagate, or the process's memory usage climbs into hundreds of megabytes. None of these are catastrophic, and none of them mean your code is wrong. They are the natural cost of a tool that trades memory for speed.

The pragmatic rule is simple: restart the dev server when you notice it feeling sluggish, when you have switched branches dramatically, or when you have deleted large parts of the project. A restart costs you a few seconds of cold-start time, but it gives you a clean graph, a clean cache, and a clean watcher. That is often a better trade than trying to debug phantom slowness that is really just accumulated state.

## 中文

一個跑了六小時的 Vite 開發伺服器，跟剛啟動的不是同一個行程。原因是 Vite 為了讓後續請求變快，在記憶體裡保留大量狀態：模組圖、轉換結果快取、依賴預打包的中繼資料，以及檔案監看器對你專案的快照。這些都不是 bug，而是設計。但它也意味著記憶體會隨長時間工作階段增長，偶爾重啟才是誠實的解法。

模組圖是最大貢獻者。Vite 轉換過的每個檔案都有一筆記錄，連同它的匯入、被誰匯入、以及轉換結果。如果你在大元件樹上編輯了好幾小時，那張圖就握著你碰過的每個檔案的每個版本。Vite 在檔案被刪除時會修剪記錄，但它不會積極回收已不可達的轉換結果，因為在常見情況下留著是賺的：下次你導航回某個頁面，轉換結果已經在那裡了。

轉換結果快取是第二層大宗。你存檔時，Vite 重算轉換並以檔案 URL 加時間戳為鍵儲存結果。舊專案不會立刻丟掉。在一個存檔很多次的長工作階段裡，這個快取會累積。同樣地，檔案監看器（通常是 Chokidar）維護自己對目錄樹的記憶體檢視，如果你產生很多暫存檔或反覆跑程式碼產生器，它也會膨脹。

實務上，臃腫的開發伺服器症狀很細微：長時間閒置後的第一個請求感覺比應有的慢、HMR 更新傳播似乎變久、或行程記憶體爬到幾百 MB。這些都不致命，也都不代表你的程式碼有錯。它們就是一個用記憶體換速度的工具的自然成本。

務實的規則很簡單：當你覺得它變鈍、當你大幅切換分支、或當你刪掉專案一大塊時，就重啟開發伺服器。重啟要付幾秒冷啟動的代價，但換來乾淨的圖、乾淨的快取、乾淨的監看器。這通常比去追查其實只是累積狀態的幽靈遲緩更划算。

## Key Takeaway

Vite's dev server trades memory for speed, so long sessions accumulate module graph and cache state; a periodic restart is the honest fix for phantom sluggishness.

## Related Concepts
- Module graph
- Transform result cache

## Diagram
```mermaid
flowchart TD
    A[Long Dev Session] --> B[Module Graph Grows]
    A --> C[Transform Cache Grows]
    A --> D[Watcher Snapshot Grows]
    B --> E[Memory Rises]
    C --> E
    D --> E
    E --> F[Slower First Request]
    E --> G[Slower HMR Updates]
    E --> H[Restart Fixes]
```
