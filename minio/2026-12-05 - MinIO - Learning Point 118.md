---
title: "2026-12-05 - MinIO - Learning Point 118"
tags:
  - learning
  - minio
created: 2026-12-05
---

# Presigned URLs and the Browser: CORS, Exposed Headers, and the Upload That Never Reaches Your Server

## English

A presigned URL is a URL with a signature baked into its query string. Anyone holding it can perform exactly one operation — a PUT to one key, or a GET of one key — until it expires, without ever knowing the access key or secret. The obvious use is letting a browser download a private object, but the more interesting use is the reverse: letting a browser upload directly to MinIO, so multi-gigabyte files never pass through your application server at all. That pattern is where most of the operational pain lives, and it is almost entirely about the browser's rules rather than MinIO's.

The first wall is CORS. A page served from https://app.example.com making a PUT to https://minio.example.com is a cross-origin request, and the browser will send a preflight OPTIONS request before the real one. MinIO must be configured with a CORS allowlist that names your origin, permits the PUT method, and allows the headers the upload actually sends — Content-Type, and if you are using checksums, the x-amz-checksum-* family. If the allowlist is missing or too narrow, the browser blocks the request before it is ever sent, and the error in the console says something vague about CORS with no server-side log line at all, because the request never arrived.

The second wall is which response headers JavaScript is allowed to read. Even on a successful upload, the browser hides most response headers from your code unless the server explicitly lists them in Access-Control-Expose-Headers. This matters because the ETag header is how you confirm what was stored, and the x-amz-version-id header is how you learn which version you just created on a versioned bucket. If those are not exposed, your client sees a successful response with no useful identifiers, and you end up doing a HEAD afterwards just to find out what happened — doubling the request count for every upload.

The third wall is the signature itself. A presigned PUT URL is bound to a specific HTTP method and, depending on how it was generated, to specific headers. If your client sends a Content-Type different from the one that was signed, the signature check fails with a 403 that looks like a permissions problem but is not. The same applies to the host: the signature covers the Host header, so if a reverse proxy rewrites the host or terminates TLS under a different name than the one used to sign, the request is rejected. Generate presigned URLs against the exact hostname the browser will use.

There is also a security dimension worth stating plainly. A presigned URL is a bearer token: whoever has it has the access, so a URL that leaks into a browser history, a referrer header, a log aggregator, or a shared chat is a live credential until it expires. Keep expiry short for uploads, scope each URL to a single key rather than a prefix, and prefer generating them server-side per request rather than caching them. And remember that the URL grants only the operation signed into it — a presigned GET cannot be replayed as a PUT — so a leaked download link cannot be used to overwrite anything.

## 中文

presigned URL 是一個把簽章烘進查詢字串的 URL。任何持有它的人，在它過期之前，都能執行恰好一個操作——對某個 key 的 PUT，或對某個 key 的 GET——而完全不需要知道 access key 或 secret。最明顯的用途是讓瀏覽器下載私有物件，但更有趣的用法是反過來：讓瀏覽器直接上傳到 MinIO，這樣好幾 GB 的檔案根本不會經過你的應用伺服器。這個模式正是大部分維運痛苦所在，而痛苦幾乎完全來自瀏覽器的規則，而不是 MinIO。

第一道牆是 CORS。從 https://app.example.com 提供的頁面對 https://minio.example.com 發出 PUT，是跨來源請求，瀏覽器會在真正的請求之前先送出一個 preflight OPTIONS 請求。MinIO 必須設定 CORS 允許清單，指名你的來源、允許 PUT 方法，並且允許上傳實際送出的標頭——Content-Type，以及如果你使用 checksum，還有 x-amz-checksum-* 那一系列。如果允許清單缺失或太窄，瀏覽器會在請求送出之前就擋掉它，而主控臺上的錯誤只會含糊地提到 CORS，伺服器端則完全沒有日誌，因為請求根本沒到。

第二道牆是 JavaScript 被允許讀取哪些回應標頭。即使上傳成功，瀏覽器也會對你的程式碼隱藏大部分回應標頭，除非伺服器在 Access-Control-Expose-Headers 裡明確列出它們。這很重要，因為 ETag 標頭是你確認實際存了什麼的方式，而 x-amz-version-id 標頭是你得知自己在已啟用版本控制的 bucket 上剛建立了哪個版本的方式。如果這些沒有被暴露，你的客戶端會看到一個成功但沒有任何有用識別碼的回應，於是你事後還得做一次 HEAD 才知道發生了什麼——讓每次上傳的請求數加倍。

第三道牆是簽章本身。presigned PUT URL 繫結到特定的 HTTP 方法，而且視產生方式而定，也繫結到特定標頭。如果你的客戶端送出的 Content-Type 跟簽章時的不同，簽章檢查就會失敗，回傳一個看起來像許可權問題但其實不是的 403。同樣的道理適用於 host：簽章涵蓋 Host 標頭，所以如果反向代理改寫了 host，或用不同的名稱終結 TLS，請求就會被拒絕。請用瀏覽器實際會使用的那個確切主機名稱來產生 presigned URL。

還有一個安全面向值得直說。presigned URL 是 bearer token：誰持有它誰就有存取權，所以一個洩漏到瀏覽器歷史紀錄、referrer 標頭、日誌聚合器或共享聊天室的 URL，在過期之前就是一份活的憑證。上傳用的 URL 要把有效期設短，每個 URL 只涵蓋單一 key 而不是整個 prefix，並且盡量在伺服器端逐次請求產生，而不是快取起來。還要記得，URL 只授予簽進去的那個操作——presigned GET 不能被重放成 PUT——所以一個洩漏的下載連結無法用來覆寫任何東西。

## Key Takeaway

Direct browser-to-MinIO uploads work, but only if CORS, exposed headers, and the signed host all line up exactly.

## Related Concepts
- Presigned URLs in Practice
- The Reverse Proxy Trap

## Diagram
```mermaid
flowchart TD
    A[Browser Page] --> B[Request Presigned URL]
    B --> C[App Server Signs URL]
    C --> D[Browser PUT to MinIO]
    D --> E[CORS Preflight OPTIONS]
    E --> F[CORS Allowlist Check]
    F --> G[Upload Stored]
    G --> H[Exposed Headers Read]
```
