---
title: "2026-12-10 - MinIO - Learning Point 133"
tags:
  - learning
  - minio
created: 2026-12-10
---

# The Bucket as a Unit of Failure: When One Bucket Takes the Cluster Down With It

## English

A bucket feels like a folder, but operationally it is a blast radius. Most of the ways a bucket can hurt you are bucket-scoped: a runaway lifecycle rule that deletes too much, a replication target that falls behind and starts queuing, a notification rule that fires a webhook at every PUT and overwhelms the consumer, or a client that lists the same prefix in a tight loop and saturates the metadata path. None of these are cluster-wide bugs, but each can degrade the cluster for everyone sharing it. The reason is that MinIO's resources (network, CPU, disk I/O, the metadata layer) are shared across buckets even though the namespace is partitioned per bucket. A noisy bucket is a noisy neighbour.

The first defence is to treat each bucket as a unit with its own quota, its own metrics, and its own alerting. Quotas cap the total bytes a bucket can hold, which prevents one team's backup job from filling the drives and starving everyone else. Per-bucket metrics let you see which bucket is generating the request rate, the egress, and the error rate, so that a spike is attributable rather than mysterious. Without per-bucket visibility, an incident becomes a hunt through the whole cluster, and the first question ('which bucket?') has no answer.

The second defence is to separate workloads that have different failure modes into different buckets, even when they share a cluster. A bucket that holds customer-facing assets behind a CDN has different latency expectations from a bucket that holds nightly database dumps. A bucket that receives a firehose of small events has different request-rate characteristics from a bucket that stores a few very large video files. Mixing them means tuning for the average, which is wrong for both. Separation also lets you apply different lifecycle rules, different replication targets, and different policies without one workload's settings leaking into another's.

The third defence is to think about what a bucket-wide mistake actually costs. Deleting a bucket requires it to be empty (or a force flag, depending on the client and version), so the dangerous operation is usually not 'delete bucket' but 'delete every object under this prefix' or 'turn on versioning and then expire noncurrent versions'. Both are recoverable if versioning is on and object lock is configured, and both are catastrophic if not. The bucket is the natural place to decide which of those safety nets applies, because versioning and object lock are bucket-level settings, not per-object ones. A bucket that holds anything you cannot re-create should have versioning on before the first PUT, not after the first mistake.

Finally, remember that a bucket is also a unit of trust. Sharing one bucket between two applications means sharing one policy namespace, one set of tags, one lifecycle configuration, and one notification target list. A misconfigured policy in one application can expose the other's objects, because the policy is evaluated against the bucket, not against the application. When two teams genuinely need different trust boundaries, they need different buckets, and often different clusters. The cost of a second bucket is trivial; the cost of a shared bucket that becomes a shared incident is not.

## 中文

bucket 感覺像資料夾，但在運維上它是一個爆炸半徑（blast radius）。bucket 能傷到你的方式大多是 bucket 範圍內的：一條失控的生命週期規則刪掉太多東西、一個落後並開始排隊的複製目標、一條對每次 PUT 都觸發 webhook 並壓垮消費端的通知規則，或是一個在緊密迴圈裡反覆列舉同一字首、把後設資料路徑塞爆的客戶端。這些都不是叢集級的 bug，但每一個都能讓共用叢集的其他人一起變慢。原因是 MinIO 的資源（網路、CPU、磁碟 I/O、後設資料層）是跨 bucket 共用的，即使名稱空間是按 bucket 切分的。吵鬧的 bucket 就是吵鬧的鄰居。

第一道防線是把每個 bucket 當成一個單位，給它自己的配額、自己的指標、自己的告警。配額會限制 bucket 能容納的總位元組數，防止某一隊的備份工作把磁碟塞滿、讓其他人餓死。每個 bucket 的指標讓你看得出是哪個 bucket 在產生請求速率、出口流量與錯誤率，讓尖峰可以被歸因，而不是一團謎。沒有 per-bucket 的可見性，事故就變成在整個叢集裡大海撈針，而第一個問題（「是哪個 bucket？」）根本沒有答案。

第二道防線是把失敗模式不同的工作負載分到不同的 bucket，即使它們共用同一個叢集。一個放著 CDN 後面客戶端靜態資源的 bucket，跟一個放著每晚資料庫傾印的 bucket，延遲期望完全不同。一個接收大量小型事件消防水管（firehose）的 bucket，跟一個存著少數超大影片檔的 bucket，請求速率特性也完全不同。混在一起就等於在為平均值調校，對兩邊都是錯的。分開也讓你可以套用不同的生命週期規則、不同的複製目標、不同的政策，而不會讓某個工作負載的設定滲到另一個身上。

第三道防線是去想 bucket 範圍的錯誤實際要付多少代價。刪除 bucket 需要它是空的（或視客戶端與版本而定要用強制旗標），所以危險的操作通常不是「刪除 bucket」，而是「刪掉這個字首底下的所有物件」或「開啟版本控制然後讓非當前版本到期」。這兩者在版本控制開著、物件鎖定設好時都可回復，沒有的話就都是災難。bucket 是決定哪一層安全網適用的天然位置，因為版本控制與物件鎖定都是 bucket 層級的設定，不是每個物件各自設定。任何你無法重新創造的東西，都應該在第一次 PUT 之前就開好版本控制，而不是在第一次出錯之後才開。

最後，記得 bucket 也是信任的單位。兩個應用共用一個 bucket，就等於共用一套政策名稱空間、一套標籤、一份生命週期設定、一份通知目標清單。某個應用設定錯誤的政策，可能暴露另一個應用的物件，因為政策是對著 bucket 評估的，不是對著應用評估的。當兩個團隊真的需要不同的信任邊界時，他們就需要不同的 bucket，而且往往需要不同的叢集。多一個 bucket 的成本微不足道；一個共用 bucket 變成共用事故的成本則不然。

## Key Takeaway

A bucket is not just a namespace but a blast radius, so per-bucket quotas, metrics, versioning, and trust boundaries are how you keep one workload's mistakes from becoming everyone's outage.

## Related Concepts
- The Bucket as a Trust Boundary
- Quota Enforcement and Bucket Limits

## Diagram
```mermaid
flowchart TD
    A[Bucket Misuse] --> B[Runaway Lifecycle]
    A --> C[Replication Backlog]
    A --> D[Notification Storm]
    A --> E[List Loop]
    B --> F[Shared Resources]
    C --> F
    D --> F
    E --> F
    F --> G[Cluster Degradation]
    G --> H[Noisy Neighbour]
```
