---
title: "2026-11-19 - MinIO - Learning Point 70"
tags:
  - learning
  - minio
created: 2026-11-19
---

# The Gateway Pattern: Putting MinIO Behind Your Application Instead of Exposing It

## English

A common early mistake is to let browsers and mobile apps talk to MinIO directly, handing out credentials or presigned URLs and hoping the bucket policy is tight enough. A more robust pattern is to treat MinIO as a private backend and put a thin application service — a gateway — in front of it. Your clients authenticate to your own API, your gateway decides which object keys a given user is allowed to touch, and only the gateway holds S3 credentials. This turns authorization from a policy-language problem into ordinary application code, which most teams find easier to reason about and to test.

The gateway pattern also gives you a place to enforce rules that S3 policies express awkwardly. For example, you might want to reject uploads whose declared content type does not match the file extension, or cap the total bytes a single user can store per day, or rename objects into a per-tenant key prefix so that listing is naturally scoped. These are all trivial in application code and awkward or impossible in a bucket policy. The gateway becomes the single choke point where business rules live, and MinIO stays a dumb, fast, reliable byte store.

The trade-off is bandwidth and latency: every byte now flows through your service, which may double the network hops and make your gateway the bottleneck. There are two standard escapes. First, use redirects: the gateway authorizes the request, then redirects the client to a short-lived presigned URL so bytes move directly between client and MinIO. Use 302 or 303 for GET downloads, but 307 for uploads, because a 302 may cause the user agent to change the request method to GET, which would break a presigned PUT. Second, use the gateway only for control-plane operations (listing, metadata, authorization) and let data-plane transfers go direct. Both keep credentials off the client while avoiding a full proxy of large payloads.

A second trade-off is that the gateway must not become a single point of failure or a cache that lies. MinIO is strongly consistent — writes and deletes are immediately visible to subsequent reads and listings — so the staleness you must design for comes from your gateway's own cache TTL, not from eventual consistency in the store. If you cache object bytes, you inherit the invalidation problem. Keep the gateway stateless where possible, and let MinIO be the source of truth for what exists.

Finally, the gateway is where you would naturally add observability that MinIO cannot provide: per-tenant request counts, per-user byte quotas, audit records that include your application's notion of identity rather than just an access key. MinIO's own audit logs tell you which key made a request; only your gateway knows which human that key was acting for.

## 中文

一個好常見嘅早期錯誤，就係畀瀏覽器同手機 App 直接同 MinIO 溝通，派發憑證或者 presigned URL，然後寄望 bucket policy 夠嚴。更穩健嘅做法，係將 MinIO 當成私有後端，喺佢前面加一層薄薄嘅應用服務——即係 gateway。你嘅客戶端向你自己的 API 認證，由 gateway 決定某個用戶可以掂邊啲 object key，而只有 gateway 持有 S3 憑證。咁樣就將授權由「策略語言問題」變成普通應用程式碼問題，大多數團隊都覺得咁樣容易推理、容易測試。

Gateway 模式亦都提供一個地方，去執行啲用 S3 policy 表達得好彆扭嘅規則。例如你想拒絕宣告嘅 content type 同副檔名唔夾嘅上傳、或者限制單一用戶每日總共可以儲幾多 bytes、或者將對象改名放入每個租戶專屬嘅 key 前綴，令 listing 天然被限定範圍。呢啲喺應用程式碼裡面都係小事，但喺 bucket policy 裡面就彆扭或者根本做唔到。Gateway 就成為業務規則唯一嘅收窄點，而 MinIO 就繼續做一個簡單、快、可靠嘅位元組倉庫。

代價係頻寬同延遲：每個 byte 而家都要經過你嘅服務，可能令網絡跳數倍增，令 gateway 變成瓶頸。有兩個標準解法。第一，用重定向：gateway 授權請求之後，把客戶端導向一條短命嘅 presigned URL，令 bytes 直接在客戶端與 MinIO 之間流動。GET 下載可以用 302 或 303，但上傳要用 307，因為 302 可能令 user agent 把請求方法改成 GET，那樣 presigned PUT 就會壞掉。第二，只將 gateway 用喺控制面操作（listing、metadata、授權），數據面傳輸就直接去。兩種做法都可以令憑證唔會落到客戶端手上，同時避免將大負載完整代理一次。

第二個代價係：gateway 唔可以變成單點故障，亦都唔可以變成一個會講大話嘅快取。如果你快取 listing，要記住對象存儲喺 listing 方面有最終一致性嘅邊角情況，快取咗嘅 listing 可能顯示一個已經被刪除嘅對象。如果你快取對象內容，你就繼承咗失效問題。盡量令 gateway 保持無狀態，等 MinIO 做「究竟有咩存在」嘅唯一真相來源。

最後，gateway 亦都係你自然會加一些 MinIO 提供唔到嘅可觀測性嘅地方：每個租戶嘅請求計數、每個用戶嘅位元組配額、包含你應用程式身分概念而唔止係 access key 嘅審計記錄。MinIO 自己嘅審計日誌話你知邊條 key 發出請求；只有你嘅 gateway 才知道嗰條 key 當時代表邊個人。

## Key Takeaway

Fronting MinIO with your own gateway moves authorization into ordinary code and keeps credentials off clients, at the cost of bandwidth — which redirects or control-plane-only proxying can recover.

## Related Concepts
- Presigned URLs
- Bucket policies

## Diagram
```mermaid
flowchart TD
    A[Client] --> B[Gateway API]
    B --> C[Auth and Rules]
    C --> D[MinIO Private Store]
    C --> E[Presigned URL]
    E --> D
    D --> F[Bytes to Client]
    B --> G[Control Plane]
    G --> D
```
