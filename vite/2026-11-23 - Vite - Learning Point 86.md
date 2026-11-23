---
title: "2026-11-23 - Vite - Learning Point 86"
tags:
  - learning
  - vite
created: 2026-11-23
---

# The Module Graph's Memory: Why Vite Remembers Files You Deleted

## English

Vite's dev server keeps a live module graph in memory — a map from each file path to a record of its source code, its resolved imports, and which modules import it. When you save a file, Vite does not re-read the whole project. It looks up that node in the graph, walks its importers (the reverse edges), and sends HMR updates only along that small subgraph. This is why a save in a 5,000-file project still feels instant: the cost scales with the size of the affected neighbourhood, not the size of the repo.

The interesting part is what happens when a file disappears. Deleting a module does not automatically remove its node from the graph. Vite's watcher fires an unlink event, and the server marks the file as gone and invalidates any importer that still references it. But if the importer is not currently loaded in the browser, that stale edge can linger until the module is requested again. In practice this shows up as an error like 'Failed to resolve import ./OldThing' pointing at a file you are sure you edited — because the graph still holds an old import specifier that a plugin or a cached transform produced.

Renaming a file is the classic trap. On case-insensitive filesystems (macOS by default, Windows), renaming Button.tsx to button.tsx may not fire a clean unlink-then-add pair; the watcher can report a change to the same path instead. Vite then serves the old module under the old specifier while your editor's import now points elsewhere, and you get two copies of a component with separate state. The fix is usually to restart the dev server so the graph is rebuilt from disk.

A related mechanism is the transform cache. Vite stores the result of each plugin's transform per module, keyed by the module id plus a version. When a file changes, only that module's cache entry is dropped and its transforms re-run. This is why a slow plugin (say, a heavy CSS preprocessor) only hurts on the files you actually touch. But it also means a plugin whose output depends on something outside the file — an environment variable, a sibling file, a timestamp — can serve stale results, because Vite has no way to know the input changed.

So the module graph is best understood as a cache with edges, not as a mirror of your folder. It is authoritative for what the browser has loaded, and it is incrementally patched rather than rebuilt. When behaviour and disk disagree, the reliable move is to stop the server, delete node_modules/.vite if dependency pre-bundling is implicated, and start again — you are not 'fixing' anything, you are forcing the graph to be re-derived from the filesystem.

## 中文

Vite 的開發伺服器在記憶體中維護一份活的模組圖（module graph）——一張由每個檔案路徑對應到其原始碼、已解析的 import、以及哪些模組 import 它的紀錄所組成的地圖。當你儲存一個檔案，Vite 不會重新讀取整個專案。它會在圖中查出該節點，沿著它的 importer（反向邊）走，只沿著那個小子圖發送 HMR 更新。這就是為何在一個五千檔案的專案裡存檔仍然瞬間完成：成本隨受影響鄰域的規模增長，而不是隨倉庫規模增長。

有趣的部分是檔案消失時會發生什麼。刪除一個模組不會自動把它的節點從圖中移除。Vite 的 watcher 會觸發 unlink 事件，伺服器把該檔案標記為已消失，並使任何仍引用它的 importer 失效。但如果那個 importer 目前沒有載入到瀏覽器中，這條過時的邊可以一直殘留，直到該模組再次被請求。實務上這表現為類似「Failed to resolve import ./OldThing」的錯誤，指向一個你明明編輯過的檔案——因為圖中仍持有某個外掛或某個快取轉換所產生的舊 import 描述子。

重新命名檔案是經典陷阱。在大小寫不敏感的檔案系統上（macOS 預設、Windows），把 Button.tsx 改名為 button.tsx 可能不會觸發乾淨的 unlink-then-add 組合；watcher 可能回報同一路徑的變更。Vite 於是繼續以舊描述子提供舊模組，而你編輯器的 import 已指向別處，結果是同一個元件出現兩份副本、各自持有獨立狀態。解法通常是重啟開發伺服器，讓圖從磁碟重建。

相關機制是轉換快取（transform cache）。Vite 按模組 id 加版本號為鍵，儲存每個外掛對每個模組的 transform 結果。檔案變更時，只有該模組的快取條目被丟棄、其 transform 重新執行。這就是為何一個慢外掛（例如很重的 CSS 預處理器）只在你真正觸碰的檔案上造成痛楚。但這也意味著，若某外掛的輸出依賴檔案以外的東西——環境變數、兄弟檔案、時間戳——它可能供應過時的結果，因為 Vite 無從得知輸入已改變。

所以模組圖最好理解為一張帶邊的快取，而不是你資料夾的鏡像。它對「瀏覽器已載入了什麼」具權威性，而且是被增量修補而非重建。當行為與磁碟不一致時，可靠的動作是停止伺服器，若牽涉依賴預打包就刪掉 node_modules/.vite，然後重新啟動——你不是在「修復」任何東西，你是在強迫圖從檔案系統重新推導。

## Key Takeaway

The module graph is an incrementally patched cache with edges, so deleted or renamed files can leave stale nodes behind — restart the server when disk and behaviour disagree.

## Related Concepts
- Module invalidation
- File watcher events

## Diagram
```mermaid
flowchart TD
    A[File Save] --> B[Lookup Node In Graph]
    B --> C[Walk Importer Edges]
    C --> D[Send HMR Update Subgraph]
    E[File Delete] --> F[Watcher Unlink Event]
    F --> G[Mark File Gone]
    G --> H[Invalidate Stale Importers]
    H --> B
```
