---
title: "2026-11-23 - MinIO - Learning Point 82"
tags:
  - learning
  - minio
created: 2026-11-23
---

# The Reverse Proxy Trap: Host Headers, Path Prefixes, and Why SigV4 Breaks Behind a Load Balancer

## English

Almost every real MinIO deployment sits behind something: nginx, HAProxy, an AWS Application Load Balancer, a Kubernetes Ingress, or a cloud load balancer. The proxy terminates TLS, routes by hostname, and forwards plain HTTP to the MinIO process on its internal port. This is normal and supported, but it introduces three failure modes that look like MinIO bugs and are not.

The first is the Host header. SigV4, the signing scheme S3 clients use, includes the Host header in the string it signs. If a client signs a request for storage.example.com and the proxy rewrites the Host header to minio-internal:9000 before forwarding, MinIO recomputes the signature over a different Host value and rejects the request with SignatureDoesNotMatch. The fix is to configure the proxy to preserve the original Host header (in nginx, proxy_set_header Host $host; in most other proxies, an equivalent 'preserve host' option). If you cannot preserve it, you must at least make sure the client and the proxy agree on the same hostname, which usually means clients should address the proxy's public name, not the backend's internal name.

The second is the path prefix. S3 clients construct URLs as https://host/bucket/key. If you mount MinIO under a subpath like https://example.com/minio/, the client will sign a request for /bucket/key but the backend will receive /minio/bucket/key, and the signature — which covers the canonical URI — will not match. MinIO does not officially support arbitrary path prefixes for this reason. The clean solution is a dedicated hostname or subdomain (storage.example.com) rather than a path. If a path prefix is unavoidable, the proxy must strip it before forwarding, and clients must still be configured to sign for the stripped path, which is fiddly and easy to get wrong.

The third is timeouts and buffering. Object uploads can be large and slow; a proxy with a default 60-second read timeout will cut off a long PUT mid-stream, and the client sees a connection reset rather than a clean S3 error. Similarly, a proxy that buffers full request bodies before forwarding will consume memory proportional to object size and may reject large uploads entirely. For MinIO you generally want proxy buffering off for the upload path, generous timeouts (or none for streaming bodies), and a body size limit high enough for your largest object or multipart part.

A useful debugging habit: when a request fails with SignatureDoesNotMatch or a mysterious 400, capture the request as the backend sees it — the Host header, the path, and the query string — and compare it against what the client thinks it sent. Nine times out of ten the proxy has altered one of those three things. MinIO's own logs show the request line and headers it received, which is often enough to spot a rewritten Host or a doubled path segment immediately.

## 中文

幾乎所有真實的 MinIO 部署都放在某個東西後面：nginx、HAProxy、AWS Application Load Balancer、Kubernetes Ingress，或雲端負載平衡器。代理負責終止 TLS、按主機名路由，然後把純 HTTP 轉發到 MinIO 程序監聽的內部埠。這是正常且受支援的，但它會帶來三種失效模式，看起來像 MinIO 的 bug，其實不是。

第一是 Host header。S3 客戶端使用的簽名方案 SigV4 會把 Host header 納入它簽署的字串中。如果客戶端為 storage.example.com 簽了請求，而代理在轉發前把 Host header 改寫成 minio-internal:9000，MinIO 就會用不同的 Host 值重算簽名，並以 SignatureDoesNotMatch 拒絕請求。解法是設定代理保留原始 Host header（nginx 是 proxy_set_header Host $host;，其他代理大多有對應的「preserve host」選項）。如果無法保留，至少要確保客戶端與代理對同一個主機名達成一致，這通常意味著客戶端應該使用代理的公開名稱，而不是後端的內部名稱。

第二是路徑前綴。S3 客戶端把 URL 組成 https://host/bucket/key。如果你把 MinIO 掛在子路徑下，例如 https://example.com/minio/，客戶端會為 /bucket/key 簽名，但後端收到的是 /minio/bucket/key，而簽名涵蓋了標準化 URI，於是對不上。正因如此，MinIO 官方不支援任意路徑前綴。乾淨的解法是用專屬主機名或子網域（storage.example.com），而不是路徑。若路徑前綴無可避免，代理必須在轉發前剝掉它，而客戶端仍須設定為對剝掉後的路徑簽名，這很繁瑣且容易出錯。

第三是逾時與緩衝。物件上傳可能很大又很慢；一個預設 60 秒讀取逾時的代理，會在中途截斷長時間的 PUT，客戶端看到的會是連線被重置，而不是乾淨的 S3 錯誤。同樣地，若代理在轉發前緩衝完整請求 body，記憶體消耗會與物件大小成正比，甚至可能直接拒絕大上傳。對 MinIO 而言，上傳路徑一般要關掉代理緩衝、設定寬鬆的逾時（或對串流 body 不設逾時），並把 body 大小上限設得高於你最大的物件或分段上傳的單一 part。

一個有用的除錯習慣：當請求以 SignatureDoesNotMatch 或莫名其妙的 400 失敗時，把後端實際看到的請求抓下來——Host header、路徑、query string——再跟客戶端以為自己送出的內容比對。十次有九次，代理改動了這三者之一。MinIO 自己的日誌會顯示它收到的請求行與 headers，通常足以立刻看出被改寫的 Host 或多了一層的路徑。

## Key Takeaway

SigV4 signs the Host header and the canonical URI, so any proxy that rewrites either one will produce SignatureDoesNotMatch no matter how correct the credentials are.

## Related Concepts
- SigV4 canonical request
- TLS termination

## Diagram
```mermaid
flowchart TD
    A[Client signs request for public host] --> B[Proxy receives request]
    B --> C{Host header preserved}
    C -->|yes| D[MinIO recomputes signature]
    C -->|no| E[Host rewritten to internal]
    E --> F[SignatureDoesNotMatch]
    D --> G{Path prefix stripped}
    G -->|yes| H[Request accepted]
    G -->|no| F
```
