---
title: "2026-12-06 - MinIO - Learning Point 121"
tags:
  - learning
  - minio
created: 2026-12-06
---

# The Bucket as a Clock: Time, Expiry, and the Rules That Fire While You Sleep

## English

Object storage looks stateless from the outside: you PUT an object, you GET it back, nothing changes in between. But MinIO runs a background clock, and several features are driven entirely by it. Lifecycle rules are the clearest example. A rule like 'expire objects under logs/ after 30 days' is not a cron job you write; it is a declaration stored on the bucket, and MinIO's scanner walks the namespace periodically, evaluates each object's last-modified time against the rule, and schedules deletion. The important consequence is that expiry is not instantaneous. An object that is 30 days and 1 hour old may still exist, because the scanner has not reached it yet. If your application depends on 'gone at exactly T+30d', you need a second mechanism (a scheduled job that deletes explicitly) or you need to tolerate a window of extra retention.

The clock also drives versioning semantics. When versioning is on, an expiry rule can either create a delete marker (leaving the old version recoverable) or permanently delete a specific noncurrent version, depending on the rule type. This is why 'expire' and 'permanently delete' are distinct verbs in the lifecycle vocabulary: one hides, the other destroys. An operator who assumes 'expire' means 'reclaim disk' will be surprised to find the bytes still there, because a delete marker is a tiny new object, not a removal of the old one. Reclaiming space requires a noncurrent-version-expiration rule with an explicit day count.

The clock also shows up in object lock retention. When you set a retain-until date on an object, that date is stored as metadata and enforced at request time: a DELETE or overwrite during the retention window is rejected by the server, not by a background job. This is a different kind of time enforcement — it is synchronous and absolute, whereas lifecycle expiry is asynchronous and approximate. Mixing the two in your head is a common source of confusion. Retention is a lock; lifecycle is a janitor.

A fourth place the clock matters is multipart upload cleanup. When a client starts a multipart upload and then dies, the partial parts sit in the bucket consuming space. MinIO supports an abort-incomplete-multipart-upload lifecycle rule with a days-after-initiation threshold, and the scanner uses it to clean up orphans. Without such a rule, an application that crashes mid-upload leaves debris that never disappears on its own. This is one of the few lifecycle rules that is almost always worth setting, because the failure mode it prevents (slow, invisible disk growth) is exactly the kind that is discovered too late.

The practical lesson is to think of the bucket as having a heartbeat, not just a state. Every rule you attach to a bucket is a statement about how the future should differ from the present, and the scanner is the thing that reconciles the two. Design rules with the scanner's cadence in mind: they are eventual, not immediate. Test them against a small bucket with a short threshold (for example, expire after 1 day) so you see the actual latency before you rely on it for production retention policy.

## 中文

從外面看，對象存儲像是無狀態的：你 PUT 一個對象，再 GET 回來，中間什麼都沒變。但 MinIO 內部運行著一個時鐘，好幾個功能完全由它驅動。生命週期規則是最清楚的例子。像「logs/ 下的對象 30 天後過期」這樣的規則，不是你寫的 cron job，而是存在 bucket 上的宣告；MinIO 的掃描器會定期走訪命名空間，拿每個對象的最後修改時間對照規則，然後排定刪除。重要的後果是：過期不是即時的。一個 30 天又 1 小時大的對象可能還在，因為掃描器還沒走到它。如果你的應用依賴「剛好在 T+30 天時消失」，你需要第二個機制（一個明確刪除的排程任務），或者你得容忍一段額外保留的視窗。

這個時鐘也驅動版本控制語義。版本控制開啟時，過期規則可以選擇建立刪除標記（讓舊版本仍可復原），或永久刪除某個非當前版本，取決於規則類型。這就是為什麼在生命週期詞彙裡，「過期」和「永久刪除」是兩個不同的動詞：一個是藏起來，另一個是銷毀。以為「過期」等於「回收磁碟」的運維人員會驚訝地發現位元組還在，因為刪除標記是一個新的小對象，而不是移除舊對象。要真正回收空間，需要一條明確指定天數的非當前版本過期規則。

時鐘也出現在對象鎖的保留期上。當你在對象上設定保留截止日期，那個日期會存成元數據並在請求時強制執行：保留視窗內的 DELETE 或覆寫會被伺服器拒絕，而不是由背景任務拒絕。這是另一種時間強制——它是同步且絕對的，而生命週期過期是非同步且近似的。把兩者混在一起思考是常見的混淆來源。保留期是鎖；生命週期是清潔工。

時鐘重要的第四個地方是分段上傳清理。當客戶端開始一個分段上傳然後死掉，未完成的片段會留在 bucket 裡佔用空間。MinIO 支援 abort-incomplete-multipart-upload 生命週期規則，以「起始後幾天」為門檻，掃描器用它清理孤兒。沒有這條規則，一個在上傳中途崩潰的應用會留下永遠不會自己消失的殘骸。這是幾乎總值得設定的少數生命週期規則之一，因為它防止的失敗模式（緩慢、看不見的磁碟增長）正是那種太晚才被發現的類型。

實務教訓是：把 bucket 想成有心跳，而不只是有狀態。你附加到 bucket 上的每條規則，都是關於「未來應該如何不同於現在」的陳述，而掃描器就是把兩者調和起來的東西。設計規則時要把掃描器的節奏放在心上：它們是最終一致的，不是即時的。用一個小 bucket 和短門檻（例如 1 天後過期）測試，先看到實際延遲，再把它當成生產保留策略來依賴。

## Key Takeaway

Lifecycle rules are eventual, not instantaneous — the scanner decides when they fire — so design retention with the scanner's cadence in mind, and remember that 'expire' and 'permanently delete' are different verbs.

## Related Concepts
- Lifecycle Rules and Storage Classes
- The Object Lock Clock

## Diagram
```mermaid
flowchart TD
    A[Bucket Lifecycle Rule] --> B[MinIO Scanner Clock]
    B --> C[Walk Namespace]
    C --> D[Check Last Modified]
    D --> E[Rule Matched]
    E --> F[Schedule Deletion]
    E --> G[Create Delete Marker]
    E --> H[Expire Noncurrent Version]
    F --> I[Bytes Reclaimed]
    G --> J[Old Version Recoverable]
```
