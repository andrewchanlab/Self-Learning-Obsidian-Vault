---
title: "2026-11-25 - MinIO - Learning Point 88"
tags:
  - learning
  - minio
created: 2026-11-25
---

# The Bucket as a Failure Domain: What a Bucket-Wide Mistake Actually Costs

## English

Most discussions of durability focus on drives and erasure sets, but the unit that operations people actually lose sleep over is the bucket. A bucket is the scope for policy, versioning, object lock, lifecycle, notification, replication and quota, which means a single misconfiguration at bucket level can affect every object inside it simultaneously, no matter how many drives or nodes are healthy. Erasure coding protects against hardware failure; it does nothing against a lifecycle rule that expires everything after one day, a policy edit that opens the bucket to the world, or an accidental delete of the bucket itself. Understanding this asymmetry is the difference between feeling safe and being safe.

Consider the most common real incident: someone tests a lifecycle expiration rule on what they believe is a scratch bucket, but the alias in their mc client points at production. The rule is accepted, and nothing happens for a day or a week. Then objects start disappearing in bulk, and in a versioned bucket lifecycle expiration removes the expired version outright rather than leaving a delete marker, so the data is gone unless some other copy survives; delete markers are what an explicit DeleteObject on the current version leaves behind, not what expiration does. The lesson is that lifecycle rules are the most dangerous object in the bucket configuration, precisely because they are deferred: the mistake is invisible at the moment you make it.

Bucket policies are the second high-leverage surface. A policy is a JSON document evaluated as a whole: an explicit Deny always wins over any Allow, and a single Allow statement with a wildcard principal and a wildcard action is what makes objects publicly readable — but only if the account and bucket PublicAccessBlock settings do not block public access. The failure mode is not gradual degradation; it is instantaneous exposure. The mitigation is procedural rather than technical: keep policies in version control, apply them from a reviewed file rather than by hand, and use a read-only credential to verify the resulting access from outside the cluster before declaring the change done.

Versioning and object lock interact with all of this in ways that are easy to get backwards. Turning versioning on is a one-way switch in the sense that suspending it does not delete existing versions, but it does change what subsequent deletes mean. Turning object lock on requires versioning to be enabled first, and once a retention period is set the rules depend on the lock mode: in Compliance mode the retention is irrevocable and even an administrator with full credentials cannot shorten it, while in Governance mode a principal holding the bypass permission (s3:BypassGovernanceRetention) can shorten it. Either way, a mistaken retention of ten years on a test bucket is a genuinely expensive error. The bucket, not the object, is where these switches live, so a decision made once applies to every write that follows.

The constructive habit is to treat each bucket as a small, named system with an owner, a written purpose, and a checklist of the seven or so switches that define its behaviour. Before a bucket is used for anything real, record whether versioning is on, whether object lock is on, what the lifecycle rules are, what the policy grants, whether replication is configured, and what the quota is. When something goes wrong, that record is what lets you reason about blast radius in seconds rather than hours. It also makes bucket creation a deliberate act rather than a side effect of a script that happened to run.

## 中文

大多數關於耐用性的討論都集中在磁碟和糾刪集上，但運維人員真正為之失眠的單位是 bucket。bucket 是策略、版本控制、對象鎖、生命週期、通知、複製和配額的作用域，這意味著 bucket 層級的一次設定錯誤可以同時影響裡面每一個對象，無論有多少磁碟或節點是健康的。糾刪碼防的是硬體故障；它對一條「一天後全部過期」的生命週期規則、一次把 bucket 開放給全世界的策略修改、或一次誤刪整個 bucket 本身，完全無能為力。理解這種不對稱，就是「感覺安全」和「真正安全」之間的差別。

想想最常見的真實事故：有人在自以為是臨時 bucket 的地方測試一條生命週期過期規則，但他 mc 客戶端裡的 alias 指向的是生產環境。規則被接受，一天或一週內什麼都沒發生。然後對象開始大量消失，而且在已開啟版本控制嘅 bucket 裡，生命週期過期會直接移除嗰個版本本身，而唔係留下一個刪除標記，所以資料就冇咗——除非仲有其他副本；刪除標記係對當前版本明確執行 DeleteObject 才會留下嘅，唔係生命週期過期嘅產物。教訓是：生命週期規則是 bucket 設定裡最危險的東西，正因為它是延遲生效的——錯誤在你犯下的那一刻是看不見的。

bucket 策略是第二個高槓桿的表面。策略係一份整體評估嘅 JSON 文件：明確嘅 Deny 永遠壓過任何 Allow，而一條帶萬用字元 principal 同萬用字元 action 嘅 Allow 語句，就係令物件可以被公開讀取嘅原因——但前提係帳戶層同 bucket 層嘅 PublicAccessBlock 設定冇擋住公開存取。失敗模式不是逐漸劣化，而是瞬間暴露。緩解手段是流程性的而非技術性的：把策略放進版本控制，從經過審閱的文件套用而不是手動敲，並用一個唯讀憑證從叢集外部驗證最終的存取結果，然後才宣告變更完成。

版本控制和對象鎖與上述一切的互動方式很容易搞反。開啟版本控制在某種意義上是單向開關——暫停它不會刪除既有的版本，但會改變之後的刪除意味著什麼。開啟對象鎖要求先啟用版本控制，而一旦設定咗保留期，規則取決於鎖嘅模式：喺 Compliance 模式下保留期不可逆，即使擁有完整憑證嘅管理員都無法縮短它；喺 Governance 模式下，持有 bypass 權限（s3:BypassGovernanceRetention）嘅身分則可以縮短它。無論邊一種，喺測試 bucket 上誤設十年保留都係一個真正昂貴嘅錯誤。這些開關住在 bucket 上而不是對象上，所以一次做出的決定會套用到之後的每一次寫入。

建設性的習慣是把每個 bucket 當作一個有名字的小系統，有負責人、有書面用途、有一份定義其行為的七個左右開關的清單。在一個 bucket 被用於任何真實用途之前，記錄版本控制是否開啟、對象鎖是否開啟、生命週期規則是什麼、策略授予了什麼、是否設定了複製、配額是多少。出問題時，這份記錄讓你能在幾秒而不是幾小時內推理出影響範圍。它也讓建立 bucket 成為一個刻意的動作，而不是某個碰巧跑起來的腳本的副作用。

## Key Takeaway

Erasure coding protects drives, but the bucket is the real failure domain, so every bucket needs an explicit, written record of its versioning, lock, lifecycle, policy, replication and quota settings.

## Related Concepts
- Bucket-level configuration switches
- Blast radius and incident scoping

## Diagram
```mermaid
flowchart TD
    A[Bucket Config] --> B[Lifecycle Rule]
    A --> C[Bucket Policy]
    A --> D[Versioning]
    A --> E[Replication]
    B --> F[Deferred Bulk Delete]
    C --> G[Instant Exposure]
    D --> H[Explicit Deletes Recoverable]
    F --> I[All Objects Affected]
```
