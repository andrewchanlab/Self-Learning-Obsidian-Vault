---
title: "2026-11-30 - Redis - Learning Point 106"
tags:
  - learning
  - redis
created: 2026-11-30
---

# The Replication Backlog: A Ring Buffer That Decides Who Needs a Full Resync

## English

When a replica disconnects briefly — a network blip, a rolling restart, a container rescheduled — it would be wasteful to throw away everything and copy the whole dataset again. Redis solves this with the replication backlog: a fixed-size circular buffer that the primary fills with every write command it propagates. The size is controlled by repl-backlog-size (default 1 MB in most versions), and the buffer is allocated lazily the first time a replica connects. Each byte written into the backlog corresponds to a position in the replication stream, measured by the master replication offset.

When a replica reconnects, it tells the primary the offset it last processed (via PSYNC with that offset). If the primary still has that offset inside the backlog, it can send only the missing commands — a partial resynchronisation. If the offset has already been overwritten by newer data, the primary has no way to reconstruct the gap, so it forces a full resynchronisation: the primary forks, writes an RDB snapshot to disk or to the socket, and the replica loads it before catching up. Full resyncs are expensive — a fork, a memory spike from copy-on-write, disk I/O, and a burst of network traffic — so the backlog size is a direct trade-off between memory and the frequency of expensive resyncs.

Sizing it correctly requires knowing your write throughput. If your primary accepts 2 MB per second of write commands and you want to tolerate 30 seconds of disconnection, you need roughly 60 MB of backlog. The default of 1 MB is fine for small, quiet instances but far too small for busy ones; replicas will constantly fall out of the backlog and trigger full resyncs. You can watch this with INFO replication, which reports backlog_active, backlog_size, backlog_first_byte_offset, and — on the replica side — sync_full and sync_partial_ok counters. A rising sync_full count is the signal that your backlog is undersized.

There is a subtlety: the backlog is not a log that grows forever. It is a ring, so writing new data overwrites the oldest. A replica that has been offline longer than the time it takes to fill the ring cannot be saved. This is why the buffer must be sized for the longest disconnection you realistically want to survive, not the average one. It is also why a brand-new replica that has never synced always needs a full resync — it has no offset to ask for.

Finally, the backlog interacts with replicas of replicas (chained replication). A replica can serve its own downstream replicas and maintain its own backlog, so the topology can be a tree rather than a star. This reduces load on the primary but means a failure in the middle of the tree can force resyncs on branches that would otherwise have been fine. Understanding the backlog turns "why did my replica do a full sync again?" into an arithmetic question rather than a mystery.

## 中文

當一個副本短暫斷線——網路抖動、滾動重啟、容器被重新排程——若把一切丟掉、重新複製整個資料集，實在浪費。Redis 用複製積壓緩衝區（replication backlog）解決：一個固定大小的環形緩衝區，主節點把每一條傳播出去的寫入指令填進去。大小由 repl-backlog-size 控制（多數版本預設 1 MB），且第一次有副本連上時才惰性分配。積壓區裡寫入的每個位元組，對應複製串流中的一個位置，以主節點的複製偏移量（master replication offset）計量。

副本重連時，會告訴主節點它最後處理到的偏移量（透過 PSYNC 附上該偏移量）。若主節點的積壓區裡還保留著那個偏移量，它只需補送缺失的指令——這叫部分重同步（partial resynchronisation）。若該偏移量已被較新的資料覆蓋，主節點無法重建缺口，就強制進行完整重同步：主節點 fork、把 RDB 快照寫到磁碟或直接寫到 socket，副本載入後再追上進度。完整重同步代價高昂——fork、copy-on-write 造成的記憶體尖峰、磁碟 I/O、網路流量暴增——所以積壓區大小就是「記憶體」與「昂貴重同步頻率」之間的直接取捨。

要正確設定大小，必須知道你的寫入吞吐量。若主節點每秒接受 2 MB 的寫入指令，而你想容忍 30 秒斷線，大約需要 60 MB 的積壓區。預設的 1 MB 對小型、安靜的例項夠用，對忙碌的例項則遠遠不足；副本會不斷掉出積壓區、觸發完整重同步。你可以用 INFO replication 觀察，它會回報 backlog_active、backlog_size、backlog_first_byte_offset，而副本端則有 sync_full 與 sync_partial_ok 計數器。sync_full 持續上升，就是積壓區太小的訊號。

有個微妙之處：積壓區不是會永遠增長的日誌，它是環形，寫入新資料會覆蓋最舊的。若副本離線的時間超過填滿整個環所需的時間，就救不回來。這就是為何緩衝區要按你現實中想撐過的最長斷線時間來設定，而不是按平均時間。這也是為何從未同步過的全新副本，永遠需要完整重同步——它沒有偏移量可要求。

最後，積壓區與「副本的副本」（鏈式複製）相互作用。一個副本可以服務它自己的下游客戶副本，並維護自己的積壓區，所以拓撲可以是樹狀而非星狀。這減輕主節點負載，但意味著樹中間一環出問題，可能迫使本可無事的枝幹也重同步。理解積壓區，能把「我的副本為何又做完整同步？」從謎團變成一道算術題。

## Key Takeaway

The replication backlog is a fixed-size ring buffer, and its size determines how long a replica can be offline before it is forced into an expensive full resynchronisation.

## Related Concepts
- Replication Mechanics: How a Replica Catches Up
- Reading Replication Offsets

## Diagram
```mermaid
flowchart TD
    A[Primary writes commands] --> B[Append to backlog ring buffer]
    B --> C[Track master replication offset]
    C --> D[Replica disconnects then reconnects]
    D --> E[Replica sends PSYNC with last offset]
    E --> F{Offset still in backlog}
    F -->|Yes| G[Partial resync send missing commands]
    F -->|No| H[Full resync fork and RDB snapshot]
```
