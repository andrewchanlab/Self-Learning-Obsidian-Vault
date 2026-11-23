---
title: "2026-11-21 - MinIO - Learning Point 76"
tags:
  - learning
  - minio
created: 2026-11-21
---

# The Access Key Is Not a Password: How SigV4 Signs Every Request

## English

Every request to MinIO's S3 API is authenticated by AWS Signature Version 4 (SigV4), a scheme that proves the caller holds a secret key without ever sending it. The client holds two values: an access key (like a username, safe to log) and a secret key (never transmitted). To sign a request, the client builds a canonical string containing the HTTP method, the URI path, the sorted query parameters, and a set of signed headers including `host` and `x-amz-date`. It hashes this canonical request with SHA-256, then computes an HMAC chain: first over the date, then the region and service, then the string-to-sign, and finally derives a signing key from the secret key. The result is a signature sent in the `Authorization` header alongside the access key ID. The server recomputes the same chain using its stored copy of the secret key and compares.

The brilliant part is what this buys you. Because the `host` header and the full path are part of the signed string, an attacker who intercepts a signature cannot replay it against a different bucket or a different hostname. Because `x-amz-date` is signed and the server rejects requests whose timestamp drifts more than a small window (typically 15 minutes), a captured signature expires quickly. And because the signature is derived from the secret key via HMAC, not the secret key itself, leaking a signed request does not leak the credential. This is why you can safely paste a presigned URL into a chat message (within its expiry) — the URL contains the access key ID and signature but never the secret.

There is one subtle trap: the payload hash. In the standard scheme, the client also includes a SHA-256 hash of the request body in `x-amz-content-sha256`. For large uploads this would mean reading the whole body twice, so S3 supports `UNSIGNED-PAYLOAD` and `STREAMING-AWS4-HMAC-SHA256-PAYLOAD`, where the body is sent in chunks, each chunk signed with a chained signature. If you ever debug a `SignatureDoesNotMatch` error, the usual culprits are: a proxy rewriting the `host` header, a client library not URL-encoding the path the way the server expects, or a clock skew on the client machine.

Rotation matters. Access keys are long-lived credentials; if leaked, they are valid until revoked. MinIO supports service accounts and temporary credentials (via STS), which issue short-lived access key/secret pairs with an embedded session token. The session token is also signed into the request, so temporary credentials work with the same SigV4 machinery. Best practice is to use temporary credentials wherever possible, restrict service accounts with inline policies, and rotate root credentials rarely but deliberately.

Finally, understand that SigV4 is about identity, not authorization. A correctly signed request from a valid key can still be denied by a bucket policy or IAM policy — the server first authenticates (who are you?) then authorizes (are you allowed?). Both checks happen on every request, and both are logged in the audit trail. That separation is why you can grant an anonymous user read access to a public bucket: there is no signature at all, and the policy simply allows the anonymous principal.

## 中文

每一個送到 MinIO S3 API 的請求都由 AWS Signature Version 4（SigV4）驗證，這套機制能證明呼叫者持有金鑰，卻從不傳送金鑰本身。客戶端持有兩個值：access key（像使用者名稱，可安全記錄）與 secret key（永不傳輸）。要簽署請求，客戶端會組出一個標準字串，內含 HTTP 方法、URI 路徑、排序後的查詢引數，以及一組已簽署標頭，包括 `host` 與 `x-amz-date`。它用 SHA-256 雜湊這個標準請求，再計算 HMAC 鏈：先對日期，再對 region 與 service，再對 string-to-sign，最後從 secret key 推匯出簽署金鑰。結果是一組簽章，連同 access key ID 放在 `Authorization` 標頭送出。伺服器用自己儲存的 secret key 重算同一條鏈並比對。

巧妙之處在於這帶來什麼保障。因為 `host` 標頭與完整路徑都納入簽署字串，攔截到簽章的攻擊者無法把它重放到不同的 bucket 或不同的主機名稱。因為 `x-amz-date` 有簽署，且伺服器會拒絕時間偏差超過一小段視窗（通常 15 分鐘）的請求，擷取到的簽章很快就失效。也因為簽章是從 secret key 經 HMAC 推導而來，而非 secret key 本身，洩漏一個已簽署請求並不會洩漏憑證。這就是為何你可以安全地把 presigned URL 貼進聊天訊息（在有效期內）——URL 含有 access key ID 與簽章，卻永遠不含 secret。

有一個微妙的陷阱：payload 雜湊。在標準方案中，客戶端還會在 `x-amz-content-sha256` 放入請求主體的 SHA-256 雜湊。對大型上傳而言，這意味著要把整個主體讀兩次，所以 S3 支援 `UNSIGNED-PAYLOAD` 與 `STREAMING-AWS4-HMAC-SHA256-PAYLOAD`，主體分塊送出，每塊以鏈式簽章簽署。若你曾除錯 `SignatureDoesNotMatch` 錯誤，常見元兇是：代理伺服器改寫了 `host` 標頭、客戶端程式庫沒有按伺服器預期對路徑做 URL 編碼，或客戶端機器時鐘偏移。

輪替很重要。access key 是長效憑證；一旦洩漏，在撤銷前都有效。MinIO 支援服務帳戶與臨時憑證（透過 STS），可簽發短效的 access key/secret 配對，並內嵌 session token。session token 也會被簽入請求，所以臨時憑證沿用同一套 SigV4 機制。最佳實務是盡量使用臨時憑證、以內聯策略限制服務帳戶，並審慎但定期輪替 root 憑證。

最後要理解，SigV4 關乎身分，而非授權。一個來自有效金鑰、簽署正確的請求，仍可能被 bucket 策略或 IAM 策略拒絕——伺服器先驗證身分（你是誰？），再授權（你被允許嗎？）。兩項檢查在每個請求都會發生，也都會記入稽核軌跡。這種分離正是你能授予匿名使用者讀取公開 bucket 的原因：根本沒有簽章，而策略直接允許匿名主體。

## Key Takeaway

SigV4 proves possession of a secret key by signing the method, path, host, and timestamp — so a leaked signature expires quickly and cannot be replayed elsewhere, but the secret key itself must still be protected and rotated.

## Related Concepts
- Presigned URLs: Temporary, Signed Access Without Sharing Credentials
- Identity and Access Management: Users, Groups, Policies, and Service Accounts

## Diagram
```mermaid
flowchart TD
    A[Client has access key and secret key] --> B[Build canonical request method path query headers]
    B --> C[Hash canonical request with SHA256]
    C --> D[Derive signing key from secret key via HMAC chain]
    D --> E[Compute signature send in Authorization header]
    E --> F[Server recomputes chain with stored secret]
    F --> G[Compare signatures and check date window]
    G --> H[Request accepted or rejected]
```
