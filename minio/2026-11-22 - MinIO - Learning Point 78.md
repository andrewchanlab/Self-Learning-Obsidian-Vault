---
title: "2026-11-22 - MinIO - Learning Point 78"
tags:
  - learning
  - minio
created: 2026-11-22
---

# The Chunked Signature: How SigV4 Signs a Stream It Has Not Seen Yet

## English

SigV4 (Signature Version 4) is the signing scheme every S3 request carries, and the naive version of it has a chicken-and-egg problem: the signature covers a hash of the request body, but a large upload streams the body from disk or a socket, and you cannot hash gigabytes before you send the first byte without buffering the whole thing in memory. MinIO and AWS solve this with the streaming/chunked signing variant, often called `STREAMING-AWS4-HMAC-SHA256-PAYLOAD`. Instead of one hash for the whole body, the client breaks the body into fixed-size chunks (commonly 64 KiB of payload plus a signature header), and each chunk carries its own signature chained to the previous one via a running hash. The request-level signature commits to the chunk size, the seed signature, and the algorithm name; the server then verifies each chunk as it arrives and rejects the stream the moment a chunk fails to verify, rather than waiting until the end.

The security property this buys is subtle and worth internalising: a chunk signature covers the chunk's own payload hash plus the previous chunk's signature, so chunks cannot be reordered, dropped, duplicated, or spliced in from another request without breaking the chain. It is a hash chain, much like a tiny blockchain per request. This is why an attacker who can tamper with the network cannot simply flip bytes in transit; even without TLS, the integrity of the body is enforced by the signature itself (though TLS is still required for confidentiality and for hiding metadata).

The practical consequence for developers is that some S3 SDKs and HTTP libraries do not support streaming signatures properly, and you get confusing errors such as `XAmzContentSHA256Mismatch` or `SignatureDoesNotMatch` only on large uploads while small ones succeed. A common culprit is a proxy or middleware that decompresses, re-encodes, or reorders the request body, or a client that computes the payload hash over the wrong bytes (for example, after gzip). Another is sending `UNSIGNED-PAYLOAD` where the server policy requires a signed body — useful for presigned URLs but not always accepted for authenticated PUTs.

When debugging, the mental model to hold is: the signature is not a password check at the front door, it is a per-request, per-chunk assertion of identity and integrity. If a request fails signature verification, the question is not "is my key right?" but "did the exact bytes the client signed reach the server unmodified, in the same order, with the same headers?" That reframing turns a frustrating error into a concrete checklist: canonical headers, host header, date skew, chunk size, and body transformations in the middle.

## 中文

SigV4（Signature Version 4，簽章版本 4）是每個 S3 請求都攜帶的簽章方案，而它最樸素的版本有一個先有雞還是先有蛋的問題：簽章涵蓋了請求主體的雜湊值，但大檔案上傳是從磁碟或 socket 串流出去的，你不可能在送出第一個位元組之前就把幾 GB 全部雜湊完而不把整個東西緩衝在記憶體裡。MinIO 和 AWS 用串流／分塊簽章的變體來解決，通常叫 `STREAMING-AWS4-HMAC-SHA256-PAYLOAD`。它不是對整個主體算一個雜湊，而是把主體切成固定大小的塊（常見是 64 KiB 的 payload 加上一個簽章標頭），每一塊都帶著自己的簽章，並透過一個滾動雜湊連結到前一塊。請求層級的簽章則承諾了塊大小、種子簽章和演演算法名稱；伺服器於是一邊收一邊驗證每一塊，一旦某塊驗證失敗就立刻拒絕整個串流，而不是等到最後才發現。

這個做法換來的安全性質很微妙，值得好好內化：塊簽章涵蓋了該塊自身的 payload 雜湊再加上前一塊的簽章，所以塊不能被重排、丟棄、複製，或從別的交易裡拼接進來而不破壞這條鏈。它是一條雜湊鏈，很像每個請求內部的小型區塊鏈。這就是為什麼能篡改網路的中間人無法簡單地翻轉傳輸中的位元組；即使沒有 TLS，主體的完整性也由簽章本身強制執行（不過 TLS 仍然必要，為了機密性以及隱藏中介資料）。

對開發者而言的實際後果是：有些 S3 SDK 和 HTTP 函式庫並不正確支援串流簽章，你會得到令人困惑的錯誤，例如 `XAmzContentSHA256Mismatch` 或 `SignatureDoesNotMatch`，而且只在大檔案上傳時出現，小檔案卻成功。常見的元兇是代理或中介軟體對請求主體做了解壓、重新編碼或重排，或者使用者端對錯誤的位元組計算了 payload 雜湊（例如在 gzip 之後才算）。另一個是在伺服器策略要求簽署主體時卻送出 `UNSIGNED-PAYLOAD`——這對預簽名 URL 很有用，但對已驗證的 PUT 並不總是被接受。

除錯時要抱持的心智模型是：簽章不是門口的密碼檢查，而是每個請求、每個塊對身分與完整性的斷言。如果請求驗簽失敗，問題不是「我的金鑰對不對？」，而是「使用者端簽署的那些確切位元組，是否未經修改、以相同順序、帶著相同標頭抵達伺服器？」這個重新框定能把令人沮喪的錯誤變成一張具體的清單：規範化標頭、host 標頭、時間偏移、塊大小，以及中途對主體做的各種轉換。

## Key Takeaway

SigV4's chunked signing turns a whole-body hash into a per-chunk hash chain, so integrity is verified as bytes arrive and any tampering, reordering, or proxying that alters the exact signed bytes will break the request.

## Related Concepts
- Canonical request and signature chain
- UNSIGNED-PAYLOAD and presigned URLs

## Diagram
```mermaid
flowchart TD
    A[Client splits body into chunks] --> B[Compute seed signature]
    B --> C[Request signature covers chunk size and seed]
    C --> D[Send chunk with payload hash and signature]
    D --> E[Server verifies chunk chain]
    E --> F{Chunk valid}
    F -->|yes| G[Accept and continue stream]
    F -->|no| H[Reject stream immediately]
```
