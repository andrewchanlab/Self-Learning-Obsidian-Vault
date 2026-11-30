---
title: "2026-11-24 - MinIO - Learning Point 85"
tags:
  - learning
  - minio
created: 2026-11-24
---

# Bucket Policies vs. Object ACLs: The Decision Tree Behind Every Request

## English

When an S3 request arrives at MinIO, the server has to answer one question: allow or deny? The answer comes from combining several independent sources of policy, and understanding the order in which they are evaluated is the difference between a bucket that works and one that mysteriously returns 403. The main actors are: the identity's IAM policy (attached to a user, group, or service account), the bucket policy (a JSON document attached to the bucket itself), and object ACLs (a legacy per-object grant list). MinIO's model leans heavily on IAM and bucket policies; ACLs exist for compatibility but are deliberately limited compared to AWS. There is also the question of anonymous access — a request with no signature at all — which can only be allowed by an explicit bucket policy granting `*` as principal.

The evaluation logic is roughly: explicit deny wins over everything; then an explicit allow from any applicable source permits the action; then the default is deny. This is why a bucket policy granting `s3:GetObject` to `*` makes objects public even if the IAM user has no permissions — the bucket policy is a separate grant channel. Conversely, adding an explicit `Deny` on a bucket policy can lock out even the bucket owner, which is a classic way to accidentally brick a bucket. The practical rule of thumb: use IAM policies for "what can this identity do across the cluster", and use bucket policies for "who outside my identity system can touch this specific bucket". Mixing the two without a clear mental model is how teams end up with policies that contradict each other.

A concrete scenario: you have an application service account that should only read from `reports/`. You attach an IAM policy to that service account allowing `s3:GetObject` on `arn:aws:s3:::reports/*`. Separately, the bucket `reports` has a bucket policy that allows a partner's IAM user to `PutObject` into `reports/incoming/`. These do not conflict — they are two independent doors into the same room. The service account cannot write because its IAM policy does not allow it; the partner cannot read because the bucket policy only grants `PutObject` on a narrower prefix. Each door is narrow on purpose. If instead you had granted `s3:*` on the bucket to the partner, the partner could delete everything the service account reads.

There are details worth knowing. Bucket policies reference resources as `arn:aws:s3:::bucket-name` for bucket-level actions and `arn:aws:s3:::bucket-name/prefix/*` for object-level actions — the `/*` is not optional for object actions, and forgetting it is a very common bug. Conditions like `aws:SourceIp`, `aws:SecureTransport`, and `s3:prefix` let you narrow grants further; `aws:SecureTransport: false` denies plain HTTP, which is a cheap way to enforce TLS. Policy variables like `${aws:username}` let one policy serve many users. And because MinIO evaluates policies on every request, a malformed policy is not just a security issue — it can cause a hot loop of 403s that looks like a performance problem in your logs.

Finally, remember that the *effective* permission for any request is the union of all allows minus all denies, filtered through the identity that signed the request. When debugging a 403, do not stare at one policy — enumerate every source that could apply (IAM user policy, group policies, service account inline policy, bucket policy, and any anonymous grant) and check whether any of them contains an explicit deny. The most common cause of "it worked yesterday" is a bucket policy change made by someone else, not a credential problem.

## 中文

當一個 S3 請求抵達 MinIO，伺服器必須回答一個問題：允許還是不允許？答案來自合併幾個獨立的策略來源，而理解它們的評估順序，就是「bucket 正常運作」與「bucket 莫名其妙回 403」之間的差別。主要角色有：身分本身的 IAM 策略（綁在使用者、群組或服務帳戶上）、bucket 策略（一份掛在 bucket 本身的 JSON 檔案），以及 object ACL（舊式的逐 object 授權清單）。MinIO 的模型大幅偏向 IAM 和 bucket 策略；ACL 為了相容性而存在，但相比 AWS 刻意受限。還有一個問題是匿名存取——完全沒有簽章的請求——只有明確授予 `*` 為 principal 的 bucket 策略才能放行。

評估邏輯大致是：明確的拒絕勝過一切；接著任何適用來源的明確允許就放行；然後預設是拒絕。這就是為什麼一條授予 `*` 的 `s3:GetObject` 的 bucket 策略會讓 object 變成公開，即使該 IAM 使用者毫無許可權——bucket 策略是另一條獨立的授權通道。反過來說，在 bucket 策略上加一條明確的 `Deny`，可以連 bucket 擁有者都鎖在外面，這是把 bucket 弄壞的經典方式。實務上的經驗法則：用 IAM 策略處理「這個身分在整個叢集能做什麼」，用 bucket 策略處理「我身分系統以外的人能碰這個特定 bucket 的什麼」。沒有清楚心智模型就混用兩者，團隊最後就會得到互相矛盾的策略。

具體情境：你有一個應用程式服務帳戶，只應該讀 `reports/`。你在該服務帳戶上綁一條 IAM 策略，允許對 `arn:aws:s3:::reports/*` 做 `s3:GetObject`。另外，`reports` 這個 bucket 有一條 bucket 策略，允許某個合作夥伴的 IAM 使用者 `PutObject` 進 `reports/incoming/`。這兩者不衝突——它們是通往同一個房間的兩扇獨立門。服務帳戶不能寫，因為它的 IAM 策略不允許；合作夥伴不能讀，因為 bucket 策略只在更窄的字首上授予 `PutObject`。每扇門都刻意開得很窄。如果你反而在 bucket 上給合作夥伴 `s3:*`，那合作夥伴就能刪掉服務帳戶要讀的一切。

有些細節值得知道。Bucket 策略把資源寫成 `arn:aws:s3:::bucket-name`（bucket 層級動作）和 `arn:aws:s3:::bucket-name/prefix/*`（object 層級動作）——object 動作的 `/*` 不是可選的，忘記它是非常常見的 bug。像 `aws:SourceIp`、`aws:SecureTransport`、`s3:prefix` 這些條件可以把授權收得更窄；`aws:SecureTransport: false` 會拒絕純 HTTP，是強制 TLS 的便宜做法。像 `${aws:username}` 這種策略變數能讓一條策略服務許多使用者。而且因為 MinIO 對每個請求都評估策略，一條格式錯誤的策略不只是安全問題——它可能造成 403 的熱迴圈，在你日誌裡看起來像效能問題。

最後，記住任何請求的「有效」許可權，是所有允許的聯集減去所有拒絕，再透過簽署該請求的身分過濾。除錯 403 時，不要只盯著一條策略——列舉所有可能適用的來源（IAM 使用者策略、群組策略、服務帳戶行內策略、bucket 策略，以及任何匿名授權），並檢查其中有沒有明確的拒絕。最常見的「昨天還好好的」原因，是別人改了 bucket 策略，而不是憑證問題。

## Key Takeaway

Every request is allowed by the union of applicable grants minus any explicit deny, so debug 403s by enumerating all policy sources, not by staring at one document.

## Related Concepts
- Identity and access management
- Anonymous access and public buckets

## Diagram
```mermaid
flowchart TD
    A[Request Arrives] --> B{Explicit Deny}
    B -->|yes| C[Deny Access]
    B -->|no| D{Explicit Allow}
    D -->|IAM Policy| E[Allow Access]
    D -->|Bucket Policy| E
    D -->|Object ACL| E
    D -->|none| F[Default Deny]
    E --> G[Action Permitted]
    F --> H[403 Forbidden]
```
