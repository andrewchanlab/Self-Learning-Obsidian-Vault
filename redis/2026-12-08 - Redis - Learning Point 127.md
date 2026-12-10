---
title: "2026-12-08 - Redis - Learning Point 127"
tags:
  - learning
  - redis
created: 2026-12-08
---

# Redis Persistence Is Not a Backup: Snapshots, Replication, and the Failure They Do Not Cover

## English

People often conflate three different things: persistence (surviving a restart), replication (surviving a node loss), and backup (surviving a mistake). Redis offers the first two and deliberately does not offer the third. Understanding why matters because the gaps are exactly where data disappears.

Persistence means writing to disk so that after a restart the data is still there. RDB snapshots take a point-in-time copy of the whole dataset at intervals; AOF (append-only file) logs every write command as it happens. Both are real, and both have a window. With RDB, everything written since the last snapshot is lost on a crash — if you snapshot every five minutes, you can lose up to five minutes of writes. With AOF and the default fsync policy (every second), you can lose about a second of writes. Neither is a backup, because both live on the same disk and are overwritten continuously: if you accidentally run FLUSHALL or a buggy migration deletes the wrong keys, the deletion is faithfully recorded and the next snapshot or AOF rewrite permanently encodes the loss.

Replication means a copy of your data lives on a replica. This protects against the primary node dying, but it propagates mistakes just as fast as it propagates good writes. A DELETE on the primary becomes a DELETE on every replica within milliseconds. Replication is availability, not safety.

A backup is a separate copy of your data, taken on a schedule, stored somewhere the primary cannot touch — object storage, another region, a different account — and, crucially, tested by restoring it. A backup you have never restored is a hypothesis, not a backup. The classic Redis approach is to copy an RDB file to durable external storage periodically, and to run a restore drill so that you know the file is loadable and complete.

The practical takeaway is to ask, for each failure mode, which mechanism saves you. Process crash? Persistence. Node loss? Replication plus failover. Disk corruption? A backup on different media. Accidental deletion? Only a backup, and only one taken before the mistake. Designing for all four means using all three mechanisms, not treating any one of them as a substitute for the others.

## 中文

人們常常把三件不同的事混為一談：持久化（撐過重啟）、複製（撐過節點損失）、備份（撐過人為錯誤）。Redis 提供前兩者，並刻意不提供第三者。理解其原因很重要，因為這些缺口正是資料消失的地方。

持久化是指寫入磁碟，讓重啟後資料還在。RDB 快照每隔一段時間對整個資料集做時間點副本；AOF（append-only file，僅附加檔案）則逐條記錄每個寫入命令。兩者都真實存在，也都有窗口。用 RDB 時，上次快照之後的所有寫入在崩潰時都會消失——每五分鐘快照一次，最多可能丟五分鐘的寫入。用 AOF 加預設 fsync 策略（每秒一次），大約會丟一秒的寫入。兩者都不是備份，因為它們都活在同一顆磁碟上、且被持續覆寫：若你不小心執行 FLUSHALL，或一個有 bug 的遷移刪錯了鍵，這個刪除會被忠實記錄，下一次快照或 AOF 重寫就會把損失永久編碼進去。

複製是指資料的副本存在副本節點上。這能防主節點死亡，但錯誤的傳播速度和正確寫入一樣快。主節點上的一個 DELETE，幾毫秒內就變成每個副本上的 DELETE。複製是可用性，不是安全性。

備份是資料的獨立副本，按排程產生，存放在主節點碰不到的地方——物件儲存、另一個區域、另一個帳號——而且關鍵是要用還原測試過。沒還原過的備份只是假設，不是備份。Redis 的經典做法是定期把 RDB 檔複製到持久的外部儲存，並做還原演練，確保該檔案可載入且完整。

實務上的結論是：對每一種故障模式，問清楚哪個機制能救你。行程崩潰？持久化。節點損失？複製加故障轉移。磁碟損壞？存在不同媒體上的備份。誤刪？只有備份，而且必須是錯誤發生前的那一份。要為這四種情況都做設計，就得三種機制都用上，而不是把任何一種當成另一種的替代品。

## Key Takeaway

Persistence survives restarts, replication survives node loss, but only a tested off-box backup survives a mistake — and Redis gives you the first two, not the third.

## Related Concepts
- RDB and AOF durability windows
- Restore drills for backups

## Diagram
```mermaid
flowchart TD
    A[Write Command] --> B[Primary Memory]
    B --> C[RDB Snapshot on Same Disk]
    B --> D[AOF Log on Same Disk]
    B --> E[Replica Node]
    E --> F[Replica Applies Same Writes]
    G[Mistake FLUSHALL or Bad Delete] --> B
    G --> E
    C --> H[Loss Encoded Permanently]
    D --> H
    B --> I[External Backup Copy Tested by Restore]
```
