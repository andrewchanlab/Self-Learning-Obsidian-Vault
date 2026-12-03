---
title: "2026-11-27 - MinIO - Learning Point 96"
tags:
  - learning
  - minio
created: 2026-11-27
---

# Object Lifecycle in the Background: The Scanner, the Healer, and the Queue That Never Sleeps

## English

MinIO does a lot of work when nobody is asking it to. Beyond serving GET and PUT requests, the server runs long-lived background routines: a scanner that walks the namespace looking for inconsistencies and bitrot, a healer that repairs damaged or missing shards, and a background replication queue that catches up on bucket replication when the target was unreachable. Understanding these loops explains a lot of otherwise mysterious behaviour: why a freshly healed object suddenly becomes readable, why disk I/O spikes at 3 a.m. with no user traffic, and why a bucket that was offline for an hour eventually converges to the source.

The scanner is the most important one to understand. It periodically walks each erasure set, reads metadata for every object, and verifies checksums against the shards on disk. If a shard's checksum does not match what the metadata expects, the object is marked for healing. The scanner does not rewrite data itself; it produces a work queue that the healer consumes. That separation matters because scanning is cheap (mostly metadata reads plus periodic checksum verification) while healing is expensive (reconstructing shards from parity and writing them back). If you watch `mc admin scanner status` you can see the queue depth, the current scan rate, and how many objects are waiting for repair.

The healer is the consumer side. When an object is queued, the healer reads the surviving shards, reconstructs the missing ones using erasure coding, and writes them back to the drives that should hold them. Healing is per-object, not per-drive, so a drive that was replaced and is now empty will slowly fill back up as the scanner notices each missing shard. This is why drive replacement in MinIO does not require a bulk rebuild: you swap the drive, mount it, and the scanner-plus-healer loop will repopulate it in the background. The catch is that healing competes with foreground traffic for disk I/O and CPU, so on a busy cluster it can take hours or days to reach steady state.

Replication has a similar background character. When you configure bucket replication, MinIO does not block the original PUT waiting for the target. Instead it records the intent to replicate in an internal queue and a background worker pushes objects to the remote. If the remote is down, the queue grows. When it comes back, the worker drains it. This is why replication lag is a real metric: `mc replicate status` shows pending bytes and objects, and a large backlog is your signal that the target is behind. It is also why replication is eventually consistent, not synchronous — the source's answer to the client is "stored here", not "stored on both sides".

The practical lesson is to treat MinIO as a system with two clocks. The foreground clock is request latency: milliseconds. The background clock is convergence: minutes to hours. Most operational surprises come from confusing the two — assuming a healed object is instantly available everywhere, or that a replicated object is already on the remote when the PUT returns. If you plan around both clocks, the cluster behaves predictably.

## 中文

MinIO 在無人發問的時候，其實做了大量工作。除了回應 GET 與 PUT 請求之外，伺服器還長時間執行幾條背景程式：掃描器（scanner）會走遍名稱空間，找出不一致與位元腐壞（bitrot）；修復器（healer）會修補損壞或缺失的分片（shard）；還有一條背景複製佇列，在目標無法連線時慢慢追上桶複製（bucket replication）的進度。理解這些迴圈，可以解釋很多本來看似神秘的現象：為何一個剛修復的物件突然就能讀取、為何凌晨三點沒有使用者流量磁碟 I/O 卻飆高、為何一個離線一小時的桶最終會與來源收斂一致。

掃描器是最值得先理解的一個。它會週期性地走過每一個糾刪集（erasure set），讀取每個物件的中繼資料，並對照磁碟上的分片驗證校驗和（checksum）。如果某個分片的校驗和與中繼資料預期的不符，該物件就會被標記為待修復。掃描器本身不重寫資料，它只產生一條工作佇列，交由修復器消費。這種分工很重要，因為掃描相對便宜（主要是中繼資料讀取，加上週期性的校驗和驗證），而修復則昂貴得多（要從同位分片重建缺失分片並寫回）。若你檢視 `mc admin scanner status`，可以看到佇列深度、目前掃描速率，以及有多少物件正在等待修復。

修復器是消費端。當一個物件被排入佇列，修復器會讀取仍然存活的分片，用糾刪碼重建缺失的分片，再寫回原本應該存放它們的磁碟。修復是以物件為單位，而不是以磁碟為單位，所以當你換上一顆空磁碟，它會隨著掃描器逐一發現每個缺失分片而慢慢填滿。這就是為何在 MinIO 中更換磁碟不需要一次大量重建：換碟、掛載，然後掃描加修復的迴圈會在背景把資料補回。代價是修復會與前臺流量爭奪磁碟 I/O 與 CPU，所以在繁忙的叢集上，可能要幾小時甚至幾天才回到穩定狀態。

複製同樣有背景性格。當你設定桶複製，MinIO 不會讓原本的 PUT 阻塞等待目標確認。它改為在內部佇列記錄「要複製」的意圖，再由背景工作者推送物件到遠端。若遠端掛掉，佇列就會增長；遠端回來後，工作者會把它排空。這正是為何複製延遲（replication lag）是一個真實的指標：`mc replicate status` 會顯示待處理的位元組與物件數量，堆積太多就是你落後的訊號。這也是為何複製是「最終一致」而非同步——來源對客戶端的回答是「已存在這裡」，而不是「兩邊都存好了」。

實務上的教訓，是把 MinIO 當成有兩個時鐘的系統。前臺時鐘是請求延遲：毫秒級。背景時鐘是收斂：分鐘到小時級。大部分營運上的意外，都來自把這兩個時鐘混淆——以為修復好的物件會即時在所有地方可用，或以為 PUT 一返回複製物件就已到達遠端。如果你同時為兩個時鐘規劃，叢集的行為就會變得可預期。

## Key Takeaway

MinIO has a foreground request clock and a background convergence clock; most operational surprises come from confusing the two.

## Related Concepts
- Erasure coding
- Bucket replication

## Diagram
```mermaid
flowchart TD
    A[Scanner walks erasure set] --> B[Reads object metadata]
    B --> C[Verifies checksums against shards]
    C --> D{Checksum mismatch}
    D -->|Yes| E[Queue object for healing]
    D -->|No| F[Object marked healthy]
    E --> G[Healer reads surviving shards]
    G --> H[Reconstructs and writes missing shards]
```
