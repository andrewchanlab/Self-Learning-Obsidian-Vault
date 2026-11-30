---
title: "2026-12-01 - MinIO - Learning Point 95"
tags:
  - learning
  - minio
created: 2026-12-01
---

# MinIO Behind an Application: The Gateway Pattern, Credential Isolation, and Why Clients Should Never See Your Admin Keys

## English

The most common production mistake with MinIO is exposing it directly to the internet or to end users, with the application handing out credentials or presigned URLs to anyone who asks. The gateway pattern is the alternative: your application is the only client that talks to MinIO, and end users talk to your application. The application holds a service account with a narrow policy — read/write on one bucket prefix, nothing else — and proxies uploads and downloads. This gives you a place to enforce business rules (who may upload, size limits, content-type checks, virus scanning) that S3 policies alone cannot express.

The trade-off is bandwidth and CPU. Proxying every byte through your app means your app's network and memory become the bottleneck, and for large objects that is expensive. The standard compromise is to use the gateway for control-plane decisions (authenticate the user, check quota, mint a presigned URL scoped to a single object and a short expiry) and let the client upload directly to MinIO with that URL. This keeps bytes off your servers while keeping policy in your code. The key discipline is that the presigned URL must be narrow: one object key, one method, minutes of validity, and never reusable across users.

Credential isolation is the other half. MinIO's root credentials can do anything — create users, change policies, delete buckets — and should be used only for initial bootstrap and emergencies, ideally stored in a secrets manager and rotated. Day-to-day, the application should run as a service account derived from a user with a least-privilege policy. If the application is compromised, the blast radius is one bucket prefix rather than the whole cluster. This is the same principle as database access: your web app does not connect as the database superuser.

There is a subtle trap with presigned URLs: they are bearer tokens. Anyone holding the URL can use it until it expires, regardless of who they are. So a URL leaked through a browser history, a referrer header, or a log file is a real exposure. Mitigations are short expiry (minutes, not hours), binding the URL to a specific object and method, serving it over TLS, and avoiding logging full URLs. If you need per-user revocation, presigned URLs cannot give it to you — that requires proxying or a token exchange in front.

Finally, the gateway pattern makes observability sane. Your application logs which user requested what, and MinIO logs the request from your application. Correlating the two with a request ID lets you answer 'who downloaded this object' — a question that is very hard to answer if clients hit MinIO directly. The cost is one more hop; the benefit is that you can actually explain what happened.

## 中文

在生產環境使用 MinIO 最常見的錯誤，就是把它直接暴露到網際網路或直接給終端使用者，並由應用程式把憑證或 presigned URL 發給任何索取的人。Gateway 模式是另一條路：你的應用程式是唯一與 MinIO 對話的客戶端，終端使用者只與你的應用程式對話。應用程式持有一個權限很窄的 service account——只能讀寫某個 bucket 的某個前綴，其他什麼都不能——並代理上傳與下載。這給了你一個地方去執行 S3 policy 本身表達不了的公司規則（誰可以上傳、大小上限、content-type 檢查、病毒掃描）。

取捨是頻寬與 CPU。把每個 byte 都經由應用程式代理，意味著應用程式的網路與記憶體會成為瓶頸，對大物件而言代價高昂。標準的折衷是：用 gateway 做控制平面的決策（驗證使用者、檢查配額、簽發一個只限單一物件、短時效的 presigned URL），然後讓客戶端用那個 URL 直接上傳到 MinIO。這樣 bytes 不經過你的伺服器，而政策仍留在你的程式碼裡。關鍵紀律是 presigned URL 必須狹窄：一個 object key、一種方法、幾分鐘有效期，而且絕不可跨使用者重複使用。

憑證隔離是另一半。MinIO 的 root 憑證什麼都能做——建立使用者、變更 policy、刪除 bucket——應該只用於初始 bootstrap 與緊急情況，最好存放在 secrets manager 並定期輪換。日常執行時，應用程式應該以一個由 least-privilege policy 使用者衍生出來的 service account 身分運行。若應用程式被入侵，爆炸半徑就是一個 bucket 前綴，而不是整個叢集。這與資料庫存取是同一個原則：你的 web app 不會用資料庫的超級使用者身分連線。

Presigned URL 有一個微妙的陷阱：它們是 bearer token（持有者權杖）。任何持有該 URL 的人都能在到期前使用它，不管他是誰。所以一個經由瀏覽器歷史、referrer header 或日誌檔洩漏的 URL，就是真實的暴露。緩解方式包括短時效（幾分鐘，不是幾小時）、把 URL 綁定到特定物件與方法、以 TLS 提供，以及避免記錄完整 URL。如果你需要以使用者為單位撤銷，presigned URL 給不了你——那需要代理，或在前方加一層 token 交換。

最後，gateway 模式讓可觀測性變得合理。你的應用程式記錄哪個使用者要求了什麼，MinIO 記錄來自你應用程式的請求。用 request ID 把兩邊關聯起來，你就能回答「誰下載了這個物件」——如果客戶端直接打 MinIO，這個問題非常難回答。代價是多一跳；好處是你真的能解釋發生了什麼事。

## Key Takeaway

Keep MinIO behind your application with least-privilege service accounts, and use narrow, short-lived presigned URLs to keep bytes off your servers without handing out credentials.

## Related Concepts
- Least-privilege service accounts
- Bearer-token leakage of presigned URLs

## Diagram
```mermaid
flowchart TD
    User[End User] -->|request| App[Application Gateway]
    App -->|authenticate and check policy| Policy[Business Rules]
    Policy -->|mint narrow URL| Presign[Presigned URL]
    Presign -->|scoped upload download| MinIO[MinIO Bucket Prefix]
    App -->|service account| SvcAcct[Narrow Service Account]
    SvcAcct -->|read write prefix only| MinIO
    Root[Root Admin Keys] -->|bootstrap only| MinIO
    Secrets[Secrets Manager] -->|holds and rotates| Root
```
