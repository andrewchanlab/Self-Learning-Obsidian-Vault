---
title: "2026-12-10 - Vite - Learning Point 137"
tags:
  - learning
  - vite
created: 2026-12-10
---

# The Dev Server's Response Headers: Why Caching, ETags, and 304s Matter in Development

## English

Most people think of HTTP caching as a production concern, but Vite's dev server makes deliberate choices about the headers it sends back with every transformed module. When you request a module, Vite replies with a 200 and a body, but it also sets headers like `Cache-Control` and computes an ETag (a fingerprint of the response body). On the next request for the same URL, the browser sends `If-None-Match` with that ETag, and if the file has not changed, Vite answers with 304 Not Modified and no body at all. This is why reloading a page you have not edited feels instant: the browser revalidates each module cheaply instead of re-downloading megabytes of transformed JavaScript.

The important subtlety is that Vite does not hand out long-lived cache lifetimes for your source modules, because in development you edit files constantly and stale caches would be catastrophic. Instead it leans on revalidation: every request is a cheap round trip that usually ends in a 304. For dependency pre-bundles in node_modules/.vite, the story is different. Those files are content-hashed and effectively immutable, so Vite can tell the browser to cache them aggressively with `Cache-Control: max-age=31536000,immutable`. That is the whole reason pre-bundling exists as a separate layer: it splits your churning source from your stable dependencies so only one of them needs revalidation.

A concrete example: open DevTools, go to the Network tab, disable the cache, and reload. You will see a long list of 200s. Now reload again with the cache enabled: most entries turn into 304s with tiny transfer sizes. If you edit one file, only that file's request returns 200 with a fresh body; everything else stays 304. That pattern is the visible signature of the module graph doing its job.

This also explains a common frustration. If you hard-refresh and the page still shows old code, the culprit is rarely Vite's caching logic and usually the browser's disk cache holding a stale response, or a service worker intercepting requests. Clearing the browser cache (or using the DevTools 'Disable cache' checkbox) is the correct fix, not deleting node_modules/.vite, which addresses a different layer.

Finally, note that these headers are a development convenience, not a deployment strategy. In production you are serving static files from a CDN or web server, and the caching rules there are yours to configure based on the content-hashed filenames Vite emits. Understanding the dev server's revalidation model helps you reason about why the two environments behave so differently when you press reload.

## 中文

大部分人以為 HTTP 快取只是生產環境的事，但 Vite 的開發伺服器對每個轉換後的模組都會刻意選擇回應標頭。當你請求一個模組，Vite 會回 200 加內容，同時設定 `Cache-Control` 之類的標頭，並計算 ETag（回應內容的指紋）。下次請求同一個 URL 時，瀏覽器會帶上 `If-None-Match`，如果檔案沒變，Vite 就回 304 Not Modified，連內容都不送。這就是為何重新載入一個你沒改過的頁面感覺瞬間完成：瀏覽器只是便宜地重新驗證每個模組，而不是重新下載幾 MB 的轉換後 JavaScript。

關鍵的細節是：Vite 不會給你的原始碼模組發長效快取，因為開發時你不停改檔，過期快取會是災難。它靠的是重新驗證：每個請求都是一次便宜的來回，通常以 304 收場。但對 node_modules/.vite 裡的依賴預打包就不同了。那些檔案以內容雜湊命名，實際上不可變，所以 Vite 可以叫瀏覽器用 `Cache-Control: max-age=31536000,immutable` 大力快取。這正是預打包作為獨立層存在的理由：把你的原始碼與穩定的依賴分開，只有其中一邊需要重新驗證。

具體例子：打開 DevTools 的 Network 面板，停用快取，重新載入，你會看到一長串 200。再開著快取重新載入一次，大部分項目會變成傳輸量極小的 304。如果你改了一個檔案，只有那個檔案的請求回 200 帶新內容，其餘仍是 304。這個模式就是模組圖在運作的可見痕跡。

這也解釋了一個常見的挫折：如果你強制重新整理，頁面還是舊程式碼，元兇通常不是 Vite 的快取邏輯，而是瀏覽器的磁碟快取握著過期回應，或有 service worker 攔截請求。正確的解法是清瀏覽器快取（或用 DevTools 的「Disable cache」勾選框），而不是刪掉 node_modules/.vite——那處理的是另一層問題。

最後要注意，這些標頭是開發便利，不是部署策略。生產環境你是從 CDN 或網頁伺服器提供靜態檔，那裡的快取規則由你根據 Vite 輸出的內容雜湊檔名自行設定。理解開發伺服器的重新驗證模型，能幫你理解為何兩個環境在你按重新整理時行為差這麼多。

## Key Takeaway

Vite's dev server uses ETags and revalidation (304s) for your source but immutable long-lived caching for pre-bundled dependencies, which is why only edited files ever re-download.

## Related Concepts
- HTTP caching and ETags
- Dependency pre-bundling

## Diagram
```mermaid
flowchart TD
    A[Browser Requests Module URL] --> B[Vite Dev Server]
    B --> C[Compute ETag From Body]
    C --> D[Send 200 With Cache Control and ETag]
    D --> E[Browser Stores ETag]
    E --> F[Next Request Sends If None Match]
    F --> G{File Changed}
    G -->|No| H[Send 304 No Body]
    G -->|Yes| D
```
