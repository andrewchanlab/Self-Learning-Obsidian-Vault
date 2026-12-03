---
title: "2026-12-02 - MinIO - Learning Point 109"
tags:
  - learning
  - minio
created: 2026-12-02
---

# The Bucket as a Trust Boundary: Why One Cluster Should Not Mean One Blast Radius

## English

A MinIO cluster is a shared physical resource, but the bucket is where you draw the lines that matter operationally. Think of a bucket as a room in a shared building: the building has one power supply, one fire alarm system, and one set of walls, but each room can have its own lock, its own tenant, and its own rules about what gets thrown out. When you put two unrelated workloads in the same bucket — say, a customer's photo library and your internal build artifacts — you have accidentally welded them together. A lifecycle rule that expires old objects after 30 days will happily delete both. A quota that fills up will block both. A misconfigured public-read policy exposes both. The bucket is the smallest unit at which most of these controls operate, so it is also the smallest unit at which a mistake can spread.

The most under-appreciated consequence is policy scope. Bucket policies are attached to a bucket and evaluated against requests to that bucket; IAM policies are attached to identities and follow the user. If you mix tenants inside one bucket, you must write path-prefix conditions (`s3:prefix`, resource ARNs with wildcards) to separate them, and every one of those conditions is a chance to get a wildcard wrong. A single `arn:aws:s3:::shared/*` with a missing prefix constraint is the classic way to leak another tenant's data. Separate buckets per tenant turn that class of bug into a deployment mistake rather than a silent data breach, because the ARN itself is different.

Quotas and capacity behave the same way. A bucket quota caps the total bytes stored in that bucket; if two teams share it, one team's runaway log upload can starve the other with no warning and no way to attribute the blame. Metrics are also per-bucket, which means a shared bucket gives you one aggregate number and no story about who caused the spike. When something goes wrong at 3 a.m., the difference between "the logs bucket is full" and "the shared bucket is full, and we do not know which of six services did it" is the difference between a five-minute fix and an hour of archaeology.

There is a cost to splitting, of course. Every bucket is a namespace you have to name, a policy you have to write, a lifecycle configuration you have to maintain, and a metric series you have to watch. Splitting too finely produces bucket sprawl: hundreds of buckets with near-identical policies, drifting over time, and nobody quite sure which ones are still used. The pragmatic rule is to split along lines where the answers to four questions differ: who is allowed to read it, when should it be deleted, how much space may it consume, and who is responsible when it breaks. If two workloads give the same answer to all four, they can share a bucket. If any answer differs, they should not.

A useful pattern is to treat buckets as contracts between teams rather than as folders. The owning team defines the bucket, its policy, its lifecycle, and its quota; consuming teams get credentials scoped to specific prefixes within it. That way the boundary is explicit, the blast radius is known, and the operational knobs — retention, quota, visibility — live with the people who understand the data. The bucket is not just a container; it is the place where you decide how much of the system a single mistake is allowed to touch.

## 中文

一個 MinIO 叢集係共享嘅實體資源，但 bucket 才係你劃出真正有營運意義界線嘅地方。可以將 bucket 想像成大廈裡面嘅一個房間：成棟大廈得一個電力供應、一套火警系統、一組牆，但每個房間可以有自己嘅鎖、自己嘅租戶、自己嘅丟棄規則。當你將兩個唔相關嘅工作負載放喺同一個 bucket——例如客戶嘅相片庫同你內部嘅 build artifact——你就等於不小心將佢哋焊埋一齊。一條「30 日後過期」嘅 lifecycle 規則會好開心咁兩樣都刪。一個填滿嘅 quota 會兩樣都塞住。一個設錯咗嘅 public-read 政策會兩樣都曝露。Bucket 係大部分呢啲控制措施生效嘅最細單位，所以亦都係一個錯誤可以擴散嘅最細單位。

最被低估嘅後果係政策範圍。Bucket policy 係綁喺 bucket 上，並對該 bucket 嘅請求進行評估；IAM policy 就綁喺身分上，跟住個使用者走。如果你喺同一個 bucket 裡面混合租戶，你就要寫 path-prefix 條件（`s3:prefix`、帶萬用字元嘅 resource ARN）去分隔佢哋，而每一個條件都係一個寫錯萬用字元嘅機會。一個 `arn:aws:s3:::shared/*` 漏咗 prefix 限制，就係洩漏另一個租戶資料嘅經典方法。每個租戶一個獨立 bucket，會將呢類 bug 由無聲嘅資料洩漏降級為部署錯誤，因為 ARN 本身就唔同。

Quota 同容量都係同一道理。Bucket quota 限制嗰個 bucket 總共儲存幾多 bytes；如果兩個團隊共用，其中一隊失控嘅 log 上傳可以無預警咁餓死另一隊，而且無法歸咎。Metrics 亦都係按 bucket 計，即係共用 bucket 只會俾你一個總數，講唔出係邊個造成尖峰。凌晨三點出事嗰陣，「log bucket 滿咗」同「共用 bucket 滿咗，而我哋唔知六個服務邊個做嘅」之間嘅差別，就係五分鐘搞掂同一小時考古嘅差別。

當然，拆分係有代價嘅。每個 bucket 都係一個你要命名嘅 namespace、一份你要寫嘅 policy、一份你要維護嘅 lifecycle 設定、一條你要睇嘅 metric 序列。拆得太細會產生 bucket 蔓延：幾百個 policy 幾乎一樣嘅 bucket，隨時間漂移，冇人肯定邊個仲用緊。務實嘅法則係沿住四條問題答案唔同嘅界線去拆：邊個有權讀、幾時應該刪、可以食幾多空間、壞咗邊個負責。如果兩個工作負載對四條問題答案一樣，佢哋可以共用一個 bucket。如果任何一條答案唔同，就唔應該。

一個有用嘅模式係將 bucket 當成團隊之間嘅合約，而唔係資料夾。擁有團隊定義 bucket、佢嘅 policy、佢嘅 lifecycle 同 quota；使用團隊就攞到限定喺特定 prefix 嘅憑證。咁樣界線就明確，爆炸半徑就已知，而營運旋鈕——保留期、quota、可見度——就留喺瞭解資料嘅人手上。Bucket 唔單止係一個容器；佢係你決定一個錯誤可以觸及幾多系統嘅地方。

## Key Takeaway

The bucket is the smallest unit at which policy, quota, lifecycle, and metrics all apply, so it is also the smallest unit at which one mistake can spread.

## Related Concepts
- Bucket Policy
- Blast Radius

## Diagram
```mermaid
flowchart TD
    A[MinIO Cluster Shared Resource] --> B[Bucket Trust Boundary]
    B --> C[Lifecycle Rule]
    B --> D[Quota Limit]
    B --> E[Bucket Policy]
    B --> F[Per Bucket Metrics]
    C --> G[Shared Bucket Welds Workloads]
    D --> G
    E --> G
    F --> G
    G --> H[One Mistake Spreads]
```
