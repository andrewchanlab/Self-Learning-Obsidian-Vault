---
title: "2026-12-11 - Vite - Learning Point 142"
tags:
  - learning
  - vite
created: 2026-12-11
---

# Why Vite's Dev Server Never Finishes Compiling

## English

In a classic bundler like Webpack or Rollup, 'the build' is a discrete event: it starts, walks the whole graph, emits files, and stops. Vite's dev server inverts this. There is no build step in development at all — instead, a compiler sits behind an HTTP server, waiting for requests, and compiles only what is asked for at the moment it is asked. The dev server is a compiler that never finishes, because it never starts in the traditional sense.

This design has a consequence that is easy to miss: the dev server's output is not a snapshot, it is a stream. When the browser requests /src/App.vue, Vite reads the file from disk (or from its transform cache), runs it through the plugin pipeline, and returns the transformed JavaScript. It does not know or care whether the browser will request /src/components/Header.vue next — that decision belongs to the browser, which is executing the imports. Vite is reactive, not predictive.

Because of this, the dev server has no concept of 'the app' as a finished artefact. It has a module graph that grows as requests arrive, an in-memory transform cache keyed by file plus version, and a file watcher that invalidates entries when files change on disk. When you save a file, the watcher fires, Vite marks the module and its importers as dirty in the module graph, and it decides which HMR boundaries need updating. But nothing is recompiled until the browser asks — the invalidation is lazy, and the recompile happens on the next request.

This is why the first page load feels slower than subsequent navigation, and why deleting the dep cache or clearing the transform cache can fix weird bugs. It is also why Vite's memory footprint grows over a long session: every module ever requested stays in the transform cache, every file ever seen stays in the module graph, and the watcher holds references to everything under your root. A restart is not a workaround for a bug — it is the natural reset of a system that never has a natural stopping point.

The practical implication is a shift in how you debug. When something looks wrong, ask: which request produced this output? What did Vite see on disk when that request arrived? Was the transform cache stale? In a bundler, you debug by examining the emitted bundle. In Vite's dev server, you debug by examining the request-response pair, and by remembering that the answer depends on the state of the cache and the watcher at that exact moment.

## 中文

在 Webpack 或 Rollup 這類傳統打包器裡，「建置」是一個離散事件：開始、走完整個圖、輸出檔案、結束。Vite 的 dev server 把這件事反轉過來。開發時根本沒有建置步驟——取而代之的是一個編譯器藏在 HTTP 伺服器後面，等待請求，只在被要求的那一刻編譯被要求的部分。dev server 是一臺永遠不會完成的編譯器，因為它從未以傳統意義「開始」過。

這個設計有一個容易忽略的後果：dev server 的輸出不是快照，而是串流。當瀏覽器請求 /src/App.vue，Vite 從磁碟（或從它的轉換快取）讀取檔案、送進外掛管線、回傳轉換後的 JavaScript。它不知道也不在乎瀏覽器接下來會不會請求 /src/components/Header.vue——那個決定屬於正在執行 import 的瀏覽器。Vite 是被動反應的，不是預測的。

因此，dev server 沒有「應用程式」作為完成品的概念。它有一個隨請求抵達而增長的模組圖、一個以檔案加版本為鍵的記憶體轉換快取，以及一個在磁碟檔案變動時使條目失效的檔案監看器。當你存檔，監看器觸發，Vite 在模組圖裡把該模組與它的 importer 標記為髒，並決定哪些 HMR 邊界需要更新。但在瀏覽器開口要求之前，什麼都不會重新編譯——失效是惰性的，重編譯發生在下一次請求。

這就是為什麼首次載入頁面比之後的導覽感覺慢，也是為什麼清掉依賴快取或轉換快取能修好奇怪的 bug。這也是為什麼 Vite 的記憶體佔用在長時間工作階段中會增長：每個曾被請求的模組都留在轉換快取裡，每個曾看過的檔案都留在模組圖裡，監看器也對 root 底下的一切持有參照。重啟不是 bug 的權宜之計——它是對一個沒有自然終點的系統所做的自然重置。

實務上的影響是除錯方式的轉變。當某處看起來不對，先問：是哪個請求產生了這份輸出？那個請求抵達時 Vite 在磁碟上看到什麼？轉換快取是不是過期了？在打包器裡，你靠檢視輸出的 bundle 除錯；在 Vite 的 dev server 裡，你靠檢視請求-回應這一對，並記得答案取決於那一刻快取與監看器的狀態。

## Key Takeaway

The dev server is a reactive compiler with no finish line, so debugging means examining individual request-response pairs and the cache state behind them.

## Related Concepts
- The Transform Result Cache
- The Dev Server's Memory Footprint

## Diagram
```mermaid
flowchart TD
    A[Browser Request] --> B[HTTP Server]
    B --> C[Transform Cache]
    C --> D[Plugin Pipeline]
    D --> E[Returned JS Module]
    E --> F[Module Graph Grows]
    F --> A
    G[File Watcher] --> H[Invalidate Dirty Modules]
    H --> C
    A --> G
```
