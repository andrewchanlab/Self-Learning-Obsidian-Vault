---
title: "2026-12-07 - MinIO - Learning Point 124"
tags:
  - learning
  - minio
created: 2026-12-07
---

# Serving Static Assets From MinIO: Cache Headers, CORS, and the Edge You Do Not Control

## English

An S3-compatible store can serve a website's static files — JavaScript bundles, images, fonts, downloadable PDFs — by making a bucket publicly readable or by fronting it with presigned URLs. The mechanics are simple: an HTTP GET on the object URL returns the bytes with a Content-Type header derived from the key's extension or from metadata set at upload time. But the interesting part is everything around those bytes: what the browser is allowed to cache, whether cross-origin fetches are permitted, and how a CDN in front of the bucket behaves.

Caching is controlled by response headers that you set as object metadata at PUT time. Cache-Control tells browsers and intermediaries how long a response stays fresh; ETag is returned by MinIO and reflects the object's content, which makes conditional requests (If-None-Match) cheap. The classic pattern is content-addressed filenames — app.3f9a1c.js — paired with a long max-age and immutable, so the browser never revalidates, and a short max-age on the small HTML entry point that references them. Since object stores cannot rename, a redeploy writes a new key rather than overwriting the old one, which fits this pattern naturally.

Cross-origin access is the part that surprises people. Browsers enforce the same-origin policy, so a page on https://app.example.com fetching https://storage.example.com/asset.js needs CORS headers on the response, and a preflight OPTIONS request first if the request is non-simple. MinIO lets you configure a CORS configuration per bucket, but the details matter: the preflight must be answered correctly for the actual request to be sent, and any custom headers your client sends must be listed in Access-Control-Allow-Headers. A common bug is a bucket that works fine via curl (no CORS enforcement) but fails in the browser with an opaque error.

A CDN in front changes the calculus. If you point a CDN at the bucket, the CDN's cache key is typically the URL path, so the same content-addressed filenames that make browser caching easy also make edge caching easy. But the origin still sees requests on cache misses, and the CDN's behaviour on error responses — does it cache a 403? for how long? — can turn a transient permission misconfiguration into a long outage. It is worth understanding whether your CDN honours the origin's Cache-Control or overrides it, and whether it forwards the Authorization header (it usually should not, for public assets).

Finally, there is the question of whether this is the right tool at all. Object storage is excellent at cheaply storing and serving immutable, large, or numerous files with high durability. It is not a web server: it does not do URL rewriting, it does not do server-side includes, it does not negotiate content types beyond what you set, and it does not give you per-request application logic. For a single-page app's static bundle it is a fine origin. For anything that needs dynamic routing, put a real web server or edge function in front and let the object store be the thing behind it.

## 中文

一個 S3 相容的儲存可以拿來當網站靜態檔案的來源——JavaScript bundle、圖片、字型、可下載的 PDF——做法是把 bucket 設成公開可讀，或用 presigned URL 包在前面。機制本身很簡單：對物件 URL 發一個 HTTP GET，就會回傳位元組，Content-Type 標頭則來自 key 的副檔名，或來自上傳時設定的 metadata。但真正有趣的是位元組周邊的一切：瀏覽器被允許快取多久、跨來源抓取是否被允許，以及放在 bucket 前面的 CDN 會怎麼行為。

快取是由你在 PUT 時設成物件 metadata 的回應標頭所控制。Cache-Control 告訴瀏覽器與中間層一個回應能新鮮多久；ETag 由 MinIO 回傳、反映物件內容，讓條件式請求（If-None-Match）變得很便宜。經典做法是內容定址的檔名——app.3f9a1c.js——搭配很長的 max-age 與 immutable，讓瀏覽器永遠不必重新驗證；而引用它們的那個小小 HTML 入口檔則用很短的 max-age。由於物件儲存不能重新命名，重新部署是寫入一個新 key 而不是覆蓋舊的，這正好與這個模式天然契合。

跨來源存取是最容易讓人意外的地方。瀏覽器會強制同源政策，所以 https://app.example.com 的頁面去抓 https://storage.example.com/asset.js 時，回應上必須有 CORS 標頭；如果請求不是簡單請求，還要先有一次 preflight OPTIONS。MinIO 允許你為每個 bucket 設定 CORS 設定，但細節很重要：preflight 必須被正確回答，真正的請求才會送出；而你客戶端送出的任何自訂標頭，都必須列在 Access-Control-Allow-Headers 裡。常見的 bug 是：用 curl 測（不受 CORS 限制）一切正常，但在瀏覽器裡卻以一個不透明的錯誤失敗。

前面放一個 CDN 會改變整個盤算。如果你把 CDN 指向 bucket，CDN 的快取鍵通常就是 URL 路徑，所以那些讓瀏覽器快取變簡單的內容定址檔名，也讓邊緣快取變簡單。但來源端在快取未命中時仍會收到請求，而 CDN 對錯誤回應的行為——它會快取一個 403 嗎？快取多久？——可以把一次短暫的權限設定錯誤變成一次長時間的故障。值得搞清楚你的 CDN 是尊重來源端的 Cache-Control 還是覆寫它，以及它是否轉發 Authorization 標頭（對公開資源通常不該轉發）。

最後還有一個問題：這到底是不是對的工具。物件儲存在便宜地儲存並提供不可變、大型或數量龐大的檔案方面非常出色，耐用性也高。它不是網頁伺服器：它不做 URL 重寫、不做 server-side include、除了你設定的之外不做內容型別協商，也不給你逐請求的應用邏輯。對單頁應用的靜態 bundle 來說，它是很好的來源。對任何需要動態路由的東西，請在前面放一個真正的網頁伺服器或邊緣函式，讓物件儲存當它後面的那一層。

## Key Takeaway

Serving static files from MinIO works, but the real engineering is in cache headers, CORS preflight, and understanding that an object store is an origin, not a web server.

## Related Concepts
- Presigned URLs and the browser
- CDN integration and cache keys

## Diagram
```mermaid
flowchart TD
    A[Browser Page] --> B{Cross Origin}
    B -->|yes| C[Preflight OPTIONS]
    C --> D[CORS Config Bucket]
    D --> E[Actual GET]
    B -->|no| E
    E --> F[MinIO Object]
    F --> G[Cache Headers ETag]
    G --> H[CDN Edge]
    H --> A
```
