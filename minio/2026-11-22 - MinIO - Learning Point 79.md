---
title: "2026-11-22 - MinIO - Learning Point 79"
tags:
  - learning
  - minio
created: 2026-11-22
---

# The Bucket as a Policy Boundary: How a Request Is Allowed or Denied

## English

Every S3 request that reaches MinIO passes through an authorization decision, and beginners often assume there is one place where that decision is made. In reality there are several layers that must all agree, and understanding the order saves hours of debugging. The first gate is authentication: the request signature proves who the caller claims to be (an access key, a service account, or an anonymous request). The second gate is policy evaluation, which combines the caller's identity-based policies (attached to a user, group, or service account) with the bucket policy (a resource-based policy attached to the bucket itself). The third gate is any additional constraint such as a bucket being explicitly private, an object-lock retention, or a quota that blocks writes once full.

The interesting part is how identity policies and bucket policies combine. In S3 semantics, an explicit `Deny` in any applicable policy always wins — deny is sticky and cannot be overridden by an `Allow` elsewhere. If no policy produces an `Allow`, the request is denied by default. This is why a user with an apparently generous identity policy can still be blocked: a bucket policy with a `Deny` on that principal, or an explicit deny on a condition (for example, requiring TLS, or restricting to a VPC endpoint), silently overrides everything. Conversely, a bucket policy granting public read on a prefix makes those objects readable by anonymous callers regardless of what any user's identity policy says, because anonymous requests have no identity policy and the bucket policy alone says yes.

A concrete example: a team attaches a policy to a service account allowing `s3:GetObject` on `arn:aws:s3:::reports/*`. A bucket policy on `reports` adds a `Deny` for `s3:GetObject` unless `aws:SecureTransport` is true. The service account now works over HTTPS but fails over plain HTTP with `AccessDenied`, even though its identity policy is unchanged. Nothing about the user changed; the request context did. This is why debugging access problems requires reading the actual error and the request context (TLS, source IP, time, headers) rather than staring at the identity policy.

The practical lesson is to treat the bucket as a policy boundary, not just a namespace. Bucket policies are the right place for cross-account or anonymous access, for enforcing transport security, and for expressing invariants that must hold no matter which principal is calling. Identity policies are the right place for what a specific user or service is allowed to do. When an access decision surprises you, trace it in order: who is the principal, what does the identity policy say, what does the bucket policy say, is there any explicit deny, and what does the request context look like? That sequence will resolve almost every `AccessDenied` you will meet.

## 中文

每一個抵達 MinIO 的 S3 請求都會經過一次授權決策，而初學者常以為這個決策只在一個地方做出。實際上它有好幾層，必須全部一致，而理解它們的順序能省下好幾小時的除錯。第一道關卡是身分驗證：請求簽章證明呼叫者自稱是誰（一個 access key、一個服務帳戶，或一個匿名請求）。第二道關卡是策略評估，它把呼叫者基於身分的策略（綁在使用者、群組或服務帳戶上）與 bucket 策略（綁在 bucket 本身上的資源型策略）結合起來。第三道關卡是任何額外的限制，例如 bucket 被明確設為私有、物件鎖定的保留期，或是在寫滿後阻擋寫入的配額。

有趣的部分在於身分策略與 bucket 策略如何結合。在 S3 語意中，任何適用策略裡的明確 `Deny` 永遠勝出——拒絕是黏性的，不能被別處的 `Allow` 覆蓋。如果沒有任何策略產生 `Allow`，請求預設就被拒絕。這就是為什麼一個身分策略看似寬鬆的使用者仍可能被擋下：一個對該 principal 加上 `Deny` 的 bucket 策略，或對某個條件（例如要求 TLS，或限制只能從 VPC 端點存取）的明確拒絕，會默默地覆蓋一切。反過來說，一個對某個字首授予公開讀取的 bucket 策略，會讓那些物件對匿名呼叫者可讀，不論任何使用者的身分策略怎麼說，因為匿名請求沒有身分策略，單靠 bucket 策略就說了「可以」。

一個具體例子：某團隊在服務帳戶上繫結一個策略，允許對 `arn:aws:s3:::reports/*` 的 `s3:GetObject`。`reports` 上的 bucket 策略加了一條 `Deny`，除非 `aws:SecureTransport` 為真，否則拒絕 `s3:GetObject`。這個服務帳戶現在走 HTTPS 沒問題，但走純 HTTP 就會以 `AccessDenied` 失敗，即使它的身分策略完全沒變。使用者的任何東西都沒變，變的是請求的上下文。這就是為什麼除錯存取問題時，要讀實際的錯誤與請求上下文（TLS、來源 IP、時間、標頭），而不是盯著身分策略看。

實務上的教訓是把 bucket 當成策略邊界，而不只是名稱空間。bucket 策略是放跨帳戶或匿名存取、強制傳輸安全，以及表達「不論哪個 principal 呼叫都必須成立」的不變式的地方。身分策略則是放「某個特定使用者或服務被允許做什麼」的地方。當某個存取決策讓你意外時，按順序追查：principal 是誰、身分策略說了什麼、bucket 策略說了什麼、有沒有任何明確拒絕、請求上下文長什麼樣？這個順序幾乎能解決你遇到的所有 `AccessDenied`。

## Key Takeaway

Access is decided by layered policies where any explicit Deny wins and the default is deny, so trace principal, identity policy, bucket policy, and request context in that order when debugging.

## Related Concepts
- Explicit deny precedence
- Anonymous request evaluation

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Authentication gate]
    B --> C[Identity policy evaluation]
    C --> D[Bucket policy evaluation]
    D --> E{Explicit Deny anywhere}
    E -->|Yes| F[Denied]
    E -->|No| G{Any Allow}
    G -->|No| F
    G -->|Yes| H[Additional constraints]
    H -->|Pass| I[Allowed]
    H -->|Fail| F
```
