---
title: "2026-11-25 - Meilisearch - Learning Point 94"
tags:
  - learning
  - meilisearch
created: 2026-11-25
---

# Exporting and Importing: Dumps as Portable State, Not Just Backups

## English

A dump in Meilisearch is a full export of an instance's state: every index, every document, and every setting, packaged into a single archive. It is tempting to think of it purely as a backup format, but its more interesting role is portability. Because a dump captures settings alongside data, it lets you move a tuned search configuration from a development machine to staging to production, or from one hosting provider to another, without replaying a hundred settings calls by hand. The archive carries a version marker, but the compatibility rule runs one way only: you can import a dump produced by an older Meilisearch into a newer one (that is exactly how official upgrades work), while importing a dump from a newer version into an older instance is unsupported and can lead to unexpected behaviour. It is not that the engine refuses every mismatched archive — it is that downgrade imports are simply not a supported path.

The mechanics of import are worth understanding. You start a fresh Meilisearch instance with a flag pointing at the dump file, and the engine rebuilds every index from scratch on startup. This is not a fast operation for large datasets — the engine is re-tokenising, re-indexing, and re-applying settings, essentially replaying the entire indexing pipeline. That is why dumps are a migration and disaster-recovery tool rather than a hot-reload mechanism. If you want a fast restart, that is what the on-disk database already gives you; a dump is for when the on-disk database is gone or needs to be reconstituted elsewhere.

Dumps differ from snapshots in a way that shapes when you use each. A snapshot is a point-in-time copy of the live database files, cheap to take and quick to restore, but tied to the same engine version and platform assumptions. A dump is a logical export: slower to produce and slower to restore, but portable across versions and machines, and closer to a blueprint that reproduces the same dataset than to a byte-for-byte copy of the live database files. The practical rule of thumb is snapshots for routine operational recovery, dumps for version upgrades and environment migrations.

One subtlety: because dumps are generated as asynchronous tasks, a dump taken while writes are in flight reflects the state at the moment the task runs, not the moment you requested it. If you need a consistent export, quiesce your writers first, or accept that the dump may include some but not all of a batch. Treat dump generation as a scheduled job with its own monitoring, and test restoring a dump periodically — an untested backup is a hypothesis, not a safety net.

## 中文

Meilisearch 的傾印（dump）是例項狀態的完整匯出：每個索引、每份檔案、每項設定，打包成單一壓縮檔。人們很容易只把它當成備份格式，但它更有趣的角色是可攜性。因為傾印把設定與資料一併捕捉，它讓你可以在不手動重放上百次設定呼叫的情況下，把調校好的搜尋配置從開發機搬到預備環境再到正式環境，或從一個託管商搬到另一個。這個壓縮檔帶有版本標記，但相容規則只有單一方向：你可以把舊版本 Meilisearch 產生的傾印匯入較新的版本（官方升級流程正是這樣做的）；反過來，把新版產生的傾印匯入舊版例項則不受支援，可能導致非預期行為。並非引擎會拒絕每一份版本不符的壓縮檔——而是「降級匯入」這條路徑本身不受支援。

匯入的機制值得理解。你以指向傾印檔的旗標啟動一個全新的 Meilisearch 例項，引擎會在啟動時從頭重建每個索引。對大型資料集而言這不是快速操作——引擎正在重新分詞、重新索引、重新套用設定，基本上是把整條索引管線重播一次。這就是為何傾印是遷移與災難復原工具，而不是熱過載機制。如果你要的是快速重啟，磁碟上的資料庫本身就已經提供；傾印是給磁碟資料庫已不存在、或需要在他處重建時用的。

傾印與快照（snapshot）的差異，決定了何時用哪個。快照是即時資料庫檔案的時間點副本，製作便宜、還原快速，但繫結同一個引擎版本與平臺假設。傾印則是邏輯匯出：產生較慢、還原也較慢，但可跨版本與跨機器攜帶，而且它比較像一份能重建出相同資料集的「藍圖」，而不是活體資料庫檔案逐位元組的副本。實務上的經驗法則是：例行營運復原用快照，版本升級與環境遷移用傾印。

一個微妙之處：由於傾印是以非同步任務產生，在有寫入進行中時取得的傾印，反映的是任務執行那一刻的狀態，而不是你請求那一刻的狀態。如果你需要一致的匯出，先讓寫入者靜止，或接受傾印可能只包含某批次的一部分。把傾印產生當作有自己監控的排程工作，並定期測試還原傾印——未經測試的備份只是假設，不是安全網。

## Key Takeaway

Dumps are portable logical exports suited to migrations and version upgrades, while snapshots are fast physical copies for routine recovery — and an untested restore is not a backup.

## Related Concepts
- The Dump and Snapshot Distinction for Backup and Migration
- Running Meilisearch in Production: Persistence, Snapshots, and Upgrades

## Diagram
```mermaid
flowchart TD
    A[Meilisearch Instance] --> B[Dump Archive]
    B --> C[Indexes]
    B --> D[Documents]
    B --> E[Settings]
    B --> F[Version Marker]
    B --> G[Fresh Instance]
    G --> H[Rebuild Indexes]
    F --> H2[Older Dump Imports Into Newer Only]
    H --> I[Portable State]
```
