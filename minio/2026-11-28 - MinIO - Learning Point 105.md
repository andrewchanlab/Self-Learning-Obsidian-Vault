---
title: "2026-11-28 - MinIO - Learning Point 105"
tags:
  - learning
  - minio
created: 2026-11-28
---

# The Object Store as a Cache Origin: CDN Integration and Cache Keys

## English

Object storage and content delivery networks (CDNs) are natural partners: the object store holds the durable bytes, and the CDN holds a copy near the user. The contract between them is the HTTP cache key, which is usually derived from the request URL plus a small set of headers. Because MinIO serves objects over HTTP with standard semantics, a CDN in front of it can cache GET responses as long as the URL is stable. This is why immutable, content-addressed keys (for example, a path containing a SHA-256 hash of the file) work so well: the URL changes whenever the content changes, so the CDN never serves a stale copy.

If you instead overwrite the same key with new bytes, the CDN has no way to know the content changed unless you tell it. You can send a Cache-Control header on the PUT (MinIO stores response headers as object metadata and replays them), set a short TTL, or purge the CDN cache explicitly. A common pattern is to serve versioned or hashed keys from the CDN and keep a tiny, uncached pointer object (like latest.json) that clients fetch first to learn the current key. That pointer can be served with a no-store directive so it is always fresh.

Range requests matter here too. MinIO supports HTTP Range headers, and most CDNs will cache partial responses or at least pass them through. For video streaming or large downloads, this lets a player seek without downloading the whole object. But some CDNs split cached objects into internal chunks, and a range that crosses a chunk boundary may trigger a second origin fetch. Watching origin egress in your CDN metrics tells you whether your cache hit ratio is what you think it is.

A subtle trap is query strings. If your application appends a cache-busting parameter like ?v=123 to every request, the CDN treats each URL as a distinct object and your hit ratio collapses. Conversely, presigned URLs contain signature query parameters that change on every request, so they are effectively uncacheable by a shared CDN unless you strip the query or use a signed-cookie scheme. The rule of thumb: cache public, stable, immutable URLs; never cache presigned or authenticated requests at a shared edge.

Finally, consider what a CDN does not solve. It reduces latency and origin load for reads, but it does nothing for writes, and it cannot help with cache invalidation of objects that change in place. If your workload is mostly uploads or frequently rewritten small objects, a CDN adds cost and complexity without much benefit. Measure before you deploy: origin request rate, cache hit ratio, and bytes served from the edge are the three numbers that tell you whether the CDN is earning its keep.

## 中文

對象存儲與內容分發網絡（CDN）是天作之合：對象存儲保存持久化的字節，CDN 則在離用戶更近的地方保存副本。它們之間的契約就是 HTTP 緩存鍵（cache key），通常由請求 URL 加上少量標頭推導而來。由於 MinIO 以標準 HTTP 語義提供對象，只要 URL 穩定，放在它前面的 CDN 就能緩存 GET 響應。這就是為什麼不可變、內容尋址的鍵（例如路徑中包含文件 SHA-256 哈希）如此好用：內容一變，URL 就變，CDN 永遠不會提供過期副本。

如果你改為用新字節覆蓋同一個鍵，CDN 無法知道內容已改變，除非你告訴它。你可以在 PUT 時發送 Cache-Control 標頭（MinIO 會把響應標頭作為對象元數據存儲並在讀取時重放），設定較短的 TTL，或顯式清除 CDN 緩存。一種常見模式是讓 CDN 提供帶版本號或哈希的鍵，同時保留一個極小的、不被緩存的指針對象（例如 latest.json），客戶端先取它來得知當前鍵。該指針可以帶 no-store 指令，確保永遠是新鮮的。

Range 請求在這裡也很重要。MinIO 支援 HTTP Range 標頭，大多數 CDN 會緩存部分響應，或至少透傳。對於視頻流或大文件下載，這讓播放器無需下載整個對象即可跳轉。但有些 CDN 會把緩存對象切成內部塊，跨越塊邊界的 range 可能觸發第二次回源。觀察 CDN 指標中的回源流量，能告訴你緩存命中率是否如你所想。

一個微妙的陷阱是查詢字符串。如果你的應用在每個請求後附加 ?v=123 這類防緩存參數，CDN 會把每個 URL 視為不同對象，命中率瞬間崩塌。反過來，預簽名 URL 含有每次請求都變化的簽名查詢參數，因此除非你剝離查詢或使用簽名 Cookie 方案，否則共享 CDN 實際上無法緩存它們。經驗法則：緩存公開、穩定、不可變的 URL；永遠不要在共享邊緣緩存預簽名或已認證的請求。

最後，想想 CDN 解決不了什麼。它降低讀取延遲和回源負載，但對寫入毫無幫助，也無法解決就地修改對象的緩存失效問題。如果你的工作負載主要是上傳或頻繁重寫的小對象，CDN 只會增加成本和複雜度而收益甚微。部署前先測量：回源請求率、緩存命中率、邊緣提供的字節數，這三個數字能告訴你 CDN 是否值得。

## Key Takeaway

Cache immutable, content-addressed URLs at the edge, never presigned ones, and measure hit ratio before trusting the CDN.

## Related Concepts
- Content-Addressable Thinking: Why ETags, Checksums, and Hashes Matter More Than Filenames
- Reading MinIO's Response Headers: The Diagnostic Surface You Already Have

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[CDN Cache Key]
    B --> C{Cache Hit}
    C -->|yes| D[Serve Cached Copy]
    C -->|no| E[Fetch From MinIO]
    E --> F[MinIO Object Store]
    F --> G[Cache Control Header]
    G --> B
    D --> H[Immutable Hashed Key]
    H --> B
```
