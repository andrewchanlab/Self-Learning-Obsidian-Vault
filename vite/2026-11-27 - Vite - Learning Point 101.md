---
title: "2026-11-27 - Vite - Learning Point 101"
tags:
  - learning
  - vite
created: 2026-11-27
---

# The Dev Server's In-Memory Transform Cache: Why Editing One File Doesn't Recompile Everything

## English

When you save a file, Vite does not re-run every plugin over every module. It keeps a cache of transform results keyed by module URL, and only invalidates entries whose source file, or whose importing chain, actually changed. Understanding this cache explains two things that confuse beginners: why the first page load after `vite` starts is slower than the second, and why a stale-looking result sometimes survives until you restart the server.

The cache is populated lazily. A module is only transformed when some browser request asks for it, and the result (the transformed code plus a source map and the list of imports it discovered) is stored. On a subsequent request for the same URL, Vite can return the cached result without touching disk or running the plugin pipeline. That is why navigating back to a page you already visited feels instant even on a cold server.

Invalidation is where the module graph earns its keep. When the file watcher reports that `src/utils.ts` changed, Vite looks up that file in the module graph, marks it and its importers as needing re-transform, and sends HMR updates for the affected boundary. Files not downstream of the change keep their cache entries. This is a targeted invalidation, not a full flush; a project with thousands of modules can still update in milliseconds because only a handful of entries are dropped.

The cache has a lifetime tied to the server process, not to your filesystem. Restarting the dev server throws it away. This is why some categories of weirdness — a config change that should alter output, a plugin added mid-session, an environment variable that changed in your shell — only take effect after a restart. The cache is correct for source edits but does not watch everything that could influence a transform.

A practical corollary: if you are debugging a transform and the output does not match the source you are staring at, check whether the file you edited is actually the file that was resolved. A symlink, an alias, or a case-insensitive filesystem can mean the watcher is tracking a different path than the one your editor writes to, leaving the cache entry valid when it should not be.

## 中文

當你儲存一個檔案，Vite 並不會對每個模組重跑所有 plugin。它維護一份以模組 URL 為鍵的 transform 結果快取，只會讓那些來源檔案或匯入鏈真正改變的專案失效。理解這個快取，可以解釋兩件令初學者困惑的事：為何 `vite` 啟動後第一次載入頁面比第二次慢，以及為何有時看似過時的結果會一直存活，直到你重啟伺服器。

快取是懶惰填充的。只有當瀏覽器發出請求要求某個模組時，該模組才會被 transform，結果（轉換後的程式碼、source map，以及它發現的 import 清單）會被儲存。之後對同一 URL 的請求，Vite 可以直接回傳快取結果，不必碰磁碟、也不必跑 plugin 管線。這就是為何即使伺服器是冷的，回到你已訪問過的頁面仍然感覺即時。

失效（invalidation）正是模組圖發揮作用的地方。當檔案監看器回報 `src/utils.ts` 改變，Vite 會在模組圖中查出該檔案，把它以及它的 importer 標記為需要重新 transform，並對受影響的 HMR 邊界傳送更新。不在該變更下游的檔案保留快取專案。這是針對性的失效，而非全部清空；一個有數千個模組的專案仍能在毫秒內更新，因為只有少數專案被丟棄。

快取的生命週期繫結在伺服器行程上，而不是你的檔案系統。重啟 dev server 就會丟掉它。這就是為何某些類別的怪異現象——一個理應改變輸出的 config 修改、一個中途加入的 plugin、一個在你 shell 中改變的環境變數——只有在重啟後才生效。快取對原始碼編輯是正確的，但它並不監看所有可能影響 transform 的東西。

一個實用的推論：如果你在除錯一個 transform，而輸出與你盯著看的原始碼不符，先檢查你編輯的檔案是否真的是被解析到的那個檔案。符號連結（symlink）、alias，或大小寫不敏感的檔案系統，都可能意味著監看器追蹤的路徑與你編輯器寫入的路徑不同，讓快取專案在本該失效時仍然有效。

## Key Takeaway

Vite's transform cache is lazy, per-module, and invalidated through the module graph, so only changed files and their importers get recompiled — but it does not watch everything that can affect output, which is why some changes need a restart.

## Related Concepts
- The Transform Result Cache
- The Module Graph as an Invalidation Map

## Diagram
```mermaid
flowchart TD
    A[Browser Requests Module] --> B{Cache Entry Exists}
    B -->|No| C[Run Plugin Pipeline]
    C --> D[Store Transform Result]
    D --> E[Return Code]
    B -->|Yes| E
    F[File Watcher Reports Change] --> G[Lookup In Module Graph]
    G --> H[Invalidate Changed And Importers]
    H --> B
```
