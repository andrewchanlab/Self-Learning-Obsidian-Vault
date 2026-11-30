---
title: "2026-12-01 - Redis - Learning Point 94"
tags:
  - learning
  - redis
created: 2026-12-01
---

# Fork, Copy-on-Write, and the Memory Spike You Did Not Budget For

## English

A Redis primary with RDB persistence enabled, or a replica performing a full sync, does not stream its dataset from the existing process. It calls fork(), producing a child process that shares the parent's memory pages. On a modern Linux kernel these pages are marked copy-on-write (COW): both processes point at the same physical frames until one of them writes, at which point the kernel copies that page so each process has its own. This is elegant and cheap in the common case, but it means the child does not need a full copy of the dataset at fork time — it needs copies only of the pages that the parent modifies while the child is running. For a snapshot that takes two seconds on a mostly-idle instance, that is almost nothing. For a snapshot that takes sixty seconds on a write-heavy instance, it can be a very large fraction of the dataset.

The consequence is the famous memory spike: your instance is comfortably under maxmemory, a background save starts, and RSS (resident set size — the actual physical memory the process occupies) climbs well past the configured limit. Redis itself does not treat COW pages as part of its used_memory accounting, so maxmemory eviction will not save you. If the machine has no headroom, the kernel's OOM killer may choose the Redis process, or the fork itself may fail with an error like "Can't save in background: fork: Cannot allocate memory" — a message that surprises people because the dataset clearly fits. The fix is not a Redis setting; it is provisioning: keep enough free RAM to absorb the write rate multiplied by the snapshot duration, or use a replica for backups so the primary never forks.

A subtler point is that COW cost scales with writes, not with dataset size. A 50 GB dataset that receives almost no writes during a save costs almost nothing in extra pages; a 2 GB dataset receiving 200,000 writes per second during a slow save can balloon. This is why the same configuration behaves differently on a read-heavy cache and a write-heavy queue. It is also why transparent huge pages (THP) are usually disabled for Redis: if the kernel backs memory with 2 MB huge pages instead of 4 KB pages, a single write to a page forces a copy of the entire 2 MB block, multiplying COW overhead by a factor of hundreds. Redis documentation explicitly recommends disabling THP for this reason.

Replication full syncs have the same shape, and the timing matters. When a replica connects and needs a full resynchronization, the primary forks, writes an RDB to the replica's socket (or to disk first, depending on configuration), and the child exits. If you have multiple replicas reconnecting after a network blip, you can get several forks in sequence, each one potentially triggering COW pages that are not freed until the child exits. Diskless replication changes the mechanics but not the fundamental cost: the child still has to walk the dataset while the parent keeps writing.

The practical playbook: measure your fork cost before you need it (INFO persistence exposes latest_fork_usec, the time the last fork took), watch rss versus used_memory on the monitoring dashboard, and treat a background save as a load event rather than a free operation. If you must run snapshots on a busy primary, schedule them when write rate is lowest, keep maxmemory below the machine's physical limit by a margin you have actually measured, and consider AOF-only persistence or replica-side backups if COW spikes keep hurting you.

## 中文

一個啟用了 RDB 持久化的 Redis 主節點，或一個正在做全量同步的從節點，並不是由現有程序直接把資料集串流出去。它會呼叫 fork()，產生一個與父程序共享記憶體分頁的子程序。在現代 Linux 核心上，這些分頁被標記為寫時複製（copy-on-write，COW）：兩個程序指向同一批實體頁框，直到其中一方寫入，核心才複製該頁，令雙方各有一份。這在常見情況下優雅又便宜，但意思是子程序在 fork 當刻不需要整個資料集的副本——它只需要父程序在子程序執行期間所修改的那些分頁的副本。對一個幾乎閒置的例項做兩秒的快照，額外成本近乎零；對一個寫入密集的例項做六十秒的快照，那可能是資料集的一大部分。

後果就是著名的記憶體尖峰：你的例項明明穩穩低於 maxmemory，一個背景儲存開始，RSS（resident set size，即程序實際佔用的實體記憶體）就爬升到遠超設定上限。Redis 本身不把 COW 分頁計入 used_memory，所以 maxmemory 淘汰救不了你。如果機器沒有餘裕，核心的 OOM killer 可能挑中 Redis 程序，或者 fork 本身失敗，報出類似「Can't save in background: fork: Cannot allocate memory」的錯誤——這個訊息令人意外，因為資料集明明放得下。解法不是某個 Redis 設定，而是資源規劃：預留足夠的空閒 RAM 去吸收「寫入速率乘以快照時長」，或者用從節點做備份，讓主節點永遠不必 fork。

更微妙的一點是，COW 成本隨寫入量增長，而非隨資料集大小增長。一個 50 GB、儲存期間幾乎沒有寫入的資料集，額外分頁成本近乎零；一個 2 GB、在緩慢儲存期間每秒接收二十萬次寫入的資料集，卻可能膨脹得很厲害。這就是為何同一套設定在讀密集的快取和寫密集的佇列上表現不同。這也是為何 Redis 通常要關閉透明大頁（transparent huge pages，THP）：若核心以 2 MB 大頁而非 4 KB 頁來承載記憶體，對一頁寫入一次就會強制複製整個 2 MB 區塊，把 COW 開銷放大數百倍。Redis 檔案正是基於此理由明確建議關閉 THP。

複製的全量同步形狀相同，而且時機很重要。當一個從節點連上並需要全量重同步，主節點會 fork、把 RDB 寫到從節點的 socket（或先寫到磁碟，視設定而定），然後子程序退出。如果你有多個從節點在網路抖動後同時重連，你可能連續觸發好幾次 fork，每次都可能製造出在子程序退出前不會釋放的 COW 分頁。無磁碟複製改變了機制，但改變不了根本成本：子程序仍要在父程序持續寫入的同時走完整個資料集。

實戰手冊：在需要之前先量度 fork 成本（INFO persistence 會提供 latest_fork_usec，即上次 fork 所耗時間），在監控看板上同時看 RSS 與 used_memory，並把背景儲存當作一次負載事件而非免費操作。如果你必須在繁忙的主節點上做快照，安排在寫入速率最低時進行，讓 maxmemory 低於機器實體上限一個你實際量度過的餘量，並在 COW 尖峰持續傷到你時，考慮只用 AOF 持久化或在從節點做備份。

## Key Takeaway

Fork-based persistence shares pages copy-on-write, so extra memory scales with write rate times snapshot duration — budget headroom and disable huge pages instead of trusting maxmemory to protect you.

## Related Concepts
- Copy-on-write semantics
- Transparent huge pages

## Diagram
```mermaid
flowchart TD
    A[Redis primary starts save] --> B[fork creates child]
    B --> C[Parent and child share pages]
    C --> D[Pages marked copy on write]
    D --> E{Parent writes during save}
    E -->|yes| F[Kernel copies page]
    E -->|no| G[Pages stay shared]
    F --> H[RSS grows beyond maxmemory]
    G --> H
    H --> I[OOM killer or fork failure]
```
