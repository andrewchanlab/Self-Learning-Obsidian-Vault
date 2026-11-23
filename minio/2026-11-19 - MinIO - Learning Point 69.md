---
title: "2026-11-19 - MinIO - Learning Point 69"
tags:
  - learning
  - minio
created: 2026-11-19
---

# Scrubbing vs. Healing: The Two Different Maintenance Jobs Inside MinIO

## English

People often use the words 'scrubbing' and 'healing' interchangeably, but in MinIO they describe two different jobs with different triggers and different costs. Healing is reactive and targeted: when a drive is replaced, a node returns from downtime, or the scanner notices a missing shard, MinIO rebuilds the missing pieces by reading surviving shards and re-encoding them onto a healthy drive. MinIO, however, does not implement a separate scheduled 'scrub' job: integrity work is done by the object scanner and by healing on read — the scanner checks object integrity and heals objects it finds damaged, and MinIO verifies each object's data shards on every GET or HEAD, healing from parity when needed. By default the scanner does not check for bit rot, because that check is expensive and the risk across multiple drives is low; you turn it on deliberately when you need it. One repairs what is known to be broken; the other looks for breakage that nobody has noticed yet.

The important consequence is that these two jobs compete for the same disks. Healing is I/O-heavy because it must read many shards to reconstruct one, and scrubbing is I/O-heavy because it must read everything. If you run both at full speed during business hours, your foreground PUT and GET latency will suffer, because object storage is ultimately bound by disk throughput and queue depth, not by CPU. This is why MinIO exposes knobs such as a scanner speed setting and why operators often schedule heavier maintenance for quiet windows.

A useful analogy is a library. Healing is what happens when a librarian notices a volume is missing from the shelf and orders a replacement copy from another branch. Scrubbing is a periodic audit where someone opens every book and checks that no pages have been torn out. The audit is what catches damage that no borrower has reported yet, but you would not want the auditor reading every book aloud while the library is full of patrons.

Another subtlety: healing needs redundancy to work. If an erasure set has lost more shards than its parity can tolerate, healing cannot reconstruct anything — the data is simply gone, and the job will fail. There is no separate scrub pass to inventory damage: use `mc admin object info` to summarise the shards of a specific object (including missing or damaged shards), and watch the healing metrics under `/cluster/erasure-set` for healing status. In practice you want scrubbing to run regularly enough that you always heal from a position of full redundancy, never from a position where you are one drive failure away from data loss.

Operationally, treat these as background services with a budget. Watch the healing queue depth and scanner progress through the admin tooling rather than assuming they are idle, and remember that a cluster that is constantly healing is a cluster with a hardware problem worth investigating — repeated healing is a symptom, not a maintenance routine.

## 中文

很多人把「scrubbing」同「healing」當成同義詞輪流使用，但在 MinIO 裡面，它們代表兩份唔同嘅工作，有唔同嘅觸發條件同唔同嘅成本。Healing 係被動而且有針對性嘅：當有硬碟被換走、有節點停機後返嚟、或者掃描器發現某個 shard 唔見咗，MinIO 就會讀取仍然存在嘅 shard，重新編碼，再寫返落健康嘅硬碟上面，重建缺失嘅部分。不過 MinIO 其實冇另一個按時間表巡查嘅 'scrub' 工作：完整性檢查係由 object scanner 同讀取時嘅 healing 負責——scanner 會檢查物件完整性並修復佢發現受損嘅物件，而 MinIO 每次 GET 或 HEAD 都會驗證物件嘅 data shard，需要時用 parity 修復。預設情況下 scanner 唔會檢查 bit rot，因為呢項檢查成本高、而多隻硬碟同時發生 bit rot 嘅風險低；需要時可以刻意開啟。一個係修補已知壞咗嘅嘢，另一個係去搵啲未有人察覺嘅損壞。

最重要嘅後果係：呢兩份工作會爭用同一批硬碟。Healing 係 I/O 密集型，因為要重建一個 shard 就要讀好多個 shard；scrubbing 亦都係 I/O 密集型，因為佢要讀曬所有嘢。如果你在辦公時間用全速跑曬兩樣，前臺嘅 PUT 同 GET 延遲就會受影響，因為物件儲存最終係受硬碟吞吐量同佇列深度限制，唔係受 CPU 限制。所以 MinIO 有提供掃描器速度之類嘅調節引數，而運維人員通常會將較重嘅維護工作安排喺清閒時段。

有個好嘅比喻：想像一間圖書館。Healing 就好似圖書館員發現書架上少咗一本書，於是向另一個分館訂返一本補上。Scrubbing 就好似定期審計，有人逐本書揭開，檢查有冇邊頁被撕走。審計正正係用嚟發現啲未有讀者報告過嘅損壞，但你唔會想喺圖書館坐滿讀者嘅時候，叫審計員逐本書讀出聲。

另一個微妙之處：healing 需要有冗餘先做得到。如果一個 erasure set 失去嘅 shard 多過 parity 可以承受嘅數量，healing 就乜都重建唔到——資料已經真係冇咗，個 job 會失敗。並冇另一輪 scrub 可以點算損壞範圍：用 `mc admin object info` 睇某個物件嘅 shard 摘要（包括缺失或受損嘅 shard），再睇 `/cluster/erasure-set` 底下嘅 healing 指標追蹤修復狀態。實務上，你想 scrubbing 跑得夠密，令你永遠都係喺完整冗餘嘅狀態下做 healing，而唔係喺距離資料損失只差一次硬碟故障嘅狀態下做。

運維上，要當呢兩樣係有預算嘅背景服務。透過管理工具監察 healing 佇列深度同掃描進度，唔好假設佢哋閒置；同時要記住，一個不斷 healing 嘅叢集，就係一個有硬體問題值得調查嘅叢集——反覆 healing 係症狀，唔係例行維護。

## Key Takeaway

Healing repairs known damage on demand, while scrubbing hunts for unnoticed damage on a schedule — and both compete with live traffic for disk I/O, so they need a budget.

## Related Concepts
- Bitrot detection
- Erasure coding parity

## Diagram
```mermaid
flowchart TD
    A[Missing or Corrupt Shard] --> B{Detected How}
    B -->|Scanner| C[Healing Job Reactive]
    B -->|Scanner| D[Scanner Integrity Check]
    C --> E[Read Surviving Shards Reencode]
    D --> F[Recompute Checksums Compare]
    E --> G[Repair Broken Data]
    F --> H[Find Silent Bitrot]
    E --> I[Compete For Disk IO]
    F --> I
```
