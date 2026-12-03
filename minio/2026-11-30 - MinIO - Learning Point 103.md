---
title: "2026-11-30 - MinIO - Learning Point 103"
tags:
  - learning
  - minio
created: 2026-11-30
---

# The Bucket as a Unit of Policy Evaluation: Request Context and the Order of Checks

## English

When a request hits MinIO, the server does not ask one question ("is this allowed?") — it walks a decision tree whose branches depend on who is asking, what resource they name, and which policy documents apply. The first thing to understand is that a request carries a context: an access key (or anonymous), the action being attempted (s3:GetObject, s3:PutObject, s3:ListBucket, s3:DeleteObject, and so on), the target bucket and key, and sometimes conditions like source IP or whether the request arrived over TLS. Policy evaluation is the act of matching that context against a set of statements, each of which has an Effect (Allow or Deny), an Action list, a Resource list, and optional Conditions.

The order of evaluation is the part people get wrong. MinIO, like S3, uses an explicit-deny-wins model. If any applicable policy contains a Deny statement that matches the request, the request is denied, no matter how many Allow statements also match. Only if no Deny matches does an Allow need to be found; if none is found, the default is deny. This is why a common debugging pattern — "I attached an admin policy and it still fails" — usually means some other policy, maybe an inline one on a service account, contains an explicit Deny. The deny is not overridden by a broader allow; it is checked first and it wins.

Where do policies come from? There are several sources, and they are combined: identity-based policies attached to a user or group, inline policies attached to a service account, bucket policies attached to the bucket itself, and ACLs in the legacy S3 sense (which MinIO supports for compatibility but which are best avoided). Bucket policies are special because they are evaluated in the context of the bucket, which means they can grant access to principals that have no identity policy at all — including anonymous users. That is how a public-read bucket works: the bucket policy contains a statement with Principal "*" and Action s3:GetObject on the bucket's objects. The identity of the caller is anonymous, but the bucket policy says yes, so the request proceeds. This is also why a bucket policy that says Allow to everyone for PutObject is a genuine security incident waiting to happen, not a theoretical one.

Resource matching has its own subtleties. A policy Resource of arn:aws:s3:::mybucket/* matches objects inside the bucket; arn:aws:s3:::mybucket matches the bucket itself. ListBucket is an operation on the bucket, not on objects, so a policy that only grants GetObject will not let you list. This trips people up constantly: they grant read access, then wonder why their tool cannot enumerate the prefix. The fix is to add s3:ListBucket on the bucket ARN, usually with a condition that restricts the prefix. Similarly, multipart uploads require s3:PutObject plus s3:AbortMultipartUpload and s3:ListMultipartUploadParts if you want the client to be able to clean up after itself.

A practical way to reason about all this is to write down, for any failing request, four things: the principal (access key or anonymous), the action, the resource ARN, and any conditions. Then walk the policies that could apply, looking first for any Deny. If you cannot find the deny, check whether the allow you expect is on the right resource type (bucket vs object) and the right action. Most access bugs are not deep — they are a missing ListBucket, a wildcard that does not match because of a trailing slash, or an explicit deny hiding in an inline policy nobody remembered attaching.

## 中文

當一個請求抵達 MinIO，伺服器不是隻問一個問題（「這樣允許嗎？」）— 它走過一棵決策樹，樹的分支取決於誰在問、指名了什麼資源，以及哪些策略檔案適用。首先要理解的是，請求帶著一個情境（context）：一個 access key（或匿名）、嘗試的動作（s3:GetObject、s3:PutObject、s3:ListBucket、s3:DeleteObject 等等）、目標 bucket 與 key，有時還有像來源 IP 或請求是否經 TLS 抵達這類條件。策略評估就是把這個情境拿去和一組語句比對，每條語句都有 Effect（Allow 或 Deny）、Action 清單、Resource 清單，以及可選的 Conditions。

評估順序是人們最常搞錯的部分。MinIO 和 S3 一樣，採用「顯式拒絕優先」模型。如果任何適用的策略含有符合該請求的 Deny 語句，請求就被拒絕，不管同時有多少 Allow 語句符合。只有在沒有任何 Deny 符合時，才需要找到一個 Allow；如果找不到，預設就是拒絕。這就是為什麼一個常見的除錯模式 — 「我掛了管理員策略還是失敗」— 通常意味著另一條策略，也許是服務帳戶上的行內策略，含有顯式 Deny。這個拒絕不會被更寬鬆的允許覆蓋；它先被檢查，而且它勝出。

策略從哪裡來？有好幾個來源，而且它們會被合併：繫結到使用者或群組的身分型策略、繫結到服務帳戶的行內策略、繫結到 bucket 本身的 bucket 策略，以及傳統 S3 意義下的 ACL（MinIO 為了相容性而支援，但最好避免）。bucket 策略特別之處在於它們是在 bucket 的情境下被評估的，這意味著它們可以授權給完全沒有身分策略的主體 — 包括匿名使用者。這就是公開可讀 bucket 的運作方式：bucket 策略含有一條語句，Principal 為「*」，Action 為 bucket 物件上的 s3:GetObject。呼叫者的身分是匿名的，但 bucket 策略說可以，所以請求繼續。這也是為什麼一條對所有人 Allow PutObject 的 bucket 策略是貨真價實的安全事件，而不是理論上的風險。

資源比對有它自己的微妙之處。策略的 Resource 寫成 arn:aws:s3:::mybucket/* 會比對 bucket 內的物件；arn:aws:s3:::mybucket 則比對 bucket 本身。ListBucket 是對 bucket 的操作，不是對物件的操作，所以只授與 GetObject 的策略不會讓你能列表。這經常絆倒人：他們授與讀取許可權，然後納悶為什麼他們的工具無法列舉字首。修正方法是在 bucket ARN 上加上 s3:ListBucket，通常搭配一個限制字首的條件。同樣地，分段上傳需要 s3:PutObject 加上 s3:AbortMultipartUpload，以及若你想讓客戶端能自行清理，還要 s3:ListMultipartUploadParts。

一個實用的推理方式是：對任何失敗的請求，寫下四件事：主體（access key 或匿名）、動作、資源 ARN，以及任何條件。然後走過可能適用的策略，先找任何 Deny。如果你找不到那個拒絕，檢查你預期的允許是否在正確的資源型別上（bucket 對物件）以及正確的動作上。大多數存取錯誤並不深奧 — 它們是少了 ListBucket、因為結尾斜線而對不上的萬用字元，或是一個藏在沒人記得掛上的行內策略裡的顯式拒絕。

## Key Takeaway

Policy evaluation is explicit-deny-wins over a combined set of identity, bucket, and inline policies — so when access fails, look for a hidden Deny first, then check whether your allow is on the right resource type and action.

## Related Concepts
- Bucket Policies vs. IAM Policies: Where an Access Decision Is Actually Made
- The Bucket as a Policy Boundary: How a Request Is Allowed or Denied

## Diagram
```mermaid
flowchart TD
    A[Request Context] --> B{Any Deny Matches}
    B -->|Yes| C[Deny Request]
    B -->|No| D{Any Allow Matches}
    D -->|Yes| E[Allow Request]
    D -->|No| F[Default Deny]
    A --> G[Identity Policy]
    A --> H[Bucket Policy]
    G --> B
    H --> B
```
