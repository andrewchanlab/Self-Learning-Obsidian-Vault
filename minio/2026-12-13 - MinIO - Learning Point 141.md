---
title: "2026-12-13 - MinIO - Learning Point 141"
tags:
  - learning
  - minio
created: 2026-12-13
---

# The Bucket as a Unit of Retention: Object Lock Defaults, Version Stacks, and the Cost of Never Forgetting

## English

Object Lock is usually explained as a per-object switch, but MinIO lets you turn it on at the bucket level, and that changes the economics of the whole namespace. When a bucket is created with object locking enabled, versioning becomes mandatory and cannot be suspended — the deletion of a locked object produces a delete marker rather than destroying bytes, and the underlying version stays exactly where it was until its retention date passes or a legal hold is lifted. The bucket, not the object, is the thing that decides whether this machinery is even available: you cannot retroactively lock an existing bucket, so the decision is made at creation time and is effectively permanent.

A useful analogy is a warehouse with a one-way loading dock. Every box that enters gets a timestamped receipt that nobody can shred until the date printed on it. You can still put a new box on top (a new version), and you can mark the stack as "do not use" (a delete marker), but the old box is physically still there and still consuming shelf space. That is why a bucket with object locking and a short lifecycle expiration policy can quietly grow without bound: expiration creates delete markers, but noncurrent versions that are still under retention cannot be removed by lifecycle rules.

The retention defaults matter more than most teams expect. If a bucket is configured so that new objects inherit a default retention period, every PUT — including the ones from a misbehaving batch job that writes the same key ten thousand times — gets stamped with that clock. The governance mode allows a privileged user to shorten or remove retention, while compliance mode does not, even for the root account, until the date passes. This is the trap: a test bucket created with a default compliance retention of 30 days will hold every accidental upload for 30 days, and no amount of `mc rm` will change that.

Operationally, the bucket-level nature of this feature means you should decide your retention posture before you decide your naming scheme. A common pattern is to keep a separate locked bucket for regulatory artifacts and a normal bucket for working data, rather than trying to mix both in one namespace. Watch the reported object count and used capacity of locked buckets specifically — they will only ever trend upward within the retention window, and capacity planning that assumes lifecycle expiration will free space will be wrong.

Finally, remember that object lock interacts with replication. Replicated versions carry their retention metadata with them, so a target cluster can end up holding bytes it cannot delete on the source's schedule. If you replicate a locked bucket, plan the target's capacity with the same pessimism as the source's.

## 中文

對象鎖（Object Lock）通常被說成是逐個對象的開關，但 MinIO 允許你在 bucket 層面開啟它，這一點改變了整個命名空間的成本結構。當一個 bucket 以啟用對象鎖的方式建立時，版本控制就變成強制性的、且不能被暫停——刪除一個被鎖定的對象只會產生一個刪除標記（delete marker），而不是銷毀位元組，底層版本會原封不動地留在原處，直到保留期限屆滿或法律保留（legal hold）被解除。決定這套機制是否可用的，是 bucket 而不是對象：你無法對一個已存在的 bucket 事後補開鎖定，所以這個決定在建立時就做出，而且實際上不可逆。

一個有用的類比是只有單向裝卸口的倉庫。每個進來的箱子都會拿到一張蓋了時間戳的收據，在收據上印的日期之前沒有人能把它碎掉。你仍然可以在上面再放一個新箱子（新版本），也可以把整疊標記為「不要使用」（刪除標記），但舊箱子在物理上還在，還在佔用貨架空間。這就是為什麼一個開啟了對象鎖、又設了短期生命週期到期策略的 bucket 會悄悄地無限增長：到期只會產生刪除標記，而仍在保留期內的非當前版本無法被生命週期規則移除。

保留預設值比大多數團隊預期的更重要。如果一個 bucket 被設定為新對象繼承某個預設保留期，那麼每一次 PUT——包括某個行為異常的批次任務把同一個 key 寫了一萬次——都會被蓋上那個時鐘。治理模式（governance mode）允許特權使用者縮短或移除保留，而合規模式（compliance mode）則不允許，即使是 root 帳戶也不行，直到日期過去為止。這就是陷阱：一個以 30 天合規保留預設值建立的測試 bucket，會把每一次誤傳的檔案都扣留 30 天，再多的 `mc rm` 也改變不了。

在運維上，這個功能屬於 bucket 層面這件事，意味著你應該在決定命名方案之前先決定保留策略。一個常見的模式是把受監管的產物放在單獨的鎖定 bucket，把工作資料放在普通 bucket，而不是試圖在一個命名空間裡混用兩者。要特別留意鎖定 bucket 回報的對象數量和已用容量——在保留窗口之內它們只會向上走，而任何假設生命週期到期會釋放空間的容量規劃都會算錯。

最後，記住對象鎖與複製會互相作用。被複製的版本會連同其保留中繼資料一起過去，所以目標叢集可能持有一些它無法按來源端的時間表刪除的位元組。如果你複製一個鎖定的 bucket，請用和來源端一樣悲觀的態度去規劃目標端的容量。

## Key Takeaway

Object Lock is a bucket-creation-time decision that makes versioning permanent and turns lifecycle expiration into a space leak, so choose your locked buckets deliberately and size them pessimistically.

## Related Concepts
- Object Lock retention modes
- Bucket versioning

## Diagram
```mermaid
flowchart TD
    A[Bucket Created] --> B{Object Lock Enabled}
    B -->|No| C[No Lock No Versioning Required]
    B -->|Yes| D[Versioning Mandatory Permanent]
    D --> E[Put Object Gets Default Retention]
    E --> F[Delete Makes Delete Marker]
    F --> G[Old Version Retained]
    G --> H[Lifecycle Cannot Remove Locked Versions]
```
