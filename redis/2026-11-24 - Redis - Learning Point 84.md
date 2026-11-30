---
title: "2026-11-24 - Redis - Learning Point 84"
tags:
  - learning
  - redis
created: 2026-11-24
---

# The Fork-Based Snapshot: Copy-on-Write, Page Tables, and Why Memory Spikes

## English

When Redis takes an RDB snapshot while serving traffic, it does not pause to copy the whole dataset. It calls fork(2), which creates a child process that shares the parent's memory pages. The operating system marks those pages read-only in both processes' page tables; the moment either side writes to a page, the kernel traps the write, copies that single page, and gives the writer a private version. This is copy-on-write (COW), and it is why a snapshot appears to be 'free' at the moment it starts. The parent keeps mutating keys, and each mutation dirties a page that must be duplicated.

The practical consequence is that memory usage can balloon during a snapshot. If the parent rewrites most of its dataset while the child is still writing the file, the kernel may end up holding nearly two copies of the data. A server at 70% of physical RAM can hit the OOM killer purely because a background save overlapped with a heavy write burst. This is the real reason people say 'leave headroom' — the headroom is not for the dataset, it is for the fork's copy-on-write shadow.

Fork itself is not free either. The kernel must duplicate the parent's page tables, and the cost scales with the number of mapped pages, not with bytes of data. A process with many small allocations has more page-table entries than one with few large ones, so a highly fragmented instance forks more slowly. On a large instance the fork can block the event loop for milliseconds, which shows up as a latency spike in your monitoring exactly at snapshot time.

Redis mitigates this in a few ways. The child is a separate process, so the parent's event loop resumes immediately after fork returns. Linux's transparent huge pages (THP) can make COW dramatically worse, because a write to any 2 MB huge page forces a 2 MB copy instead of a 4 KB copy — which is why Redis documentation recommends disabling THP. You can also tune the kernel's overcommit behaviour so fork fails fast rather than triggering the OOM killer.

A useful mental model: a snapshot is a bet that the write rate during the save is low enough that the COW shadow stays small. If you take snapshots every hour on a write-heavy instance, you are repeatedly making that bet. Watching instantaneous_memory and the fork time in your metrics tells you whether you are winning it.

## 中文

當 Redis 一邊服務流量、一邊做 RDB 快照時，它不會停下來把整個資料集複製一份。它會呼叫 fork(2)，建立一個子程序，與父程序共享同一批記憶體分頁。作業系統在兩個程序的分頁表裡把這些分頁標記為唯讀；任何一方一旦寫入某個分頁，核心就會攔截這次寫入，只複製那一個分頁，並給寫入方一個私有版本。這就是寫時複製（copy-on-write，COW），也是為什麼快照在開始的那一刻看起來「免費」。父程序繼續改動鍵，而每一次改動都會弄髒一個分頁，該分頁就必須被複製。

實際後果是：快照期間記憶體用量可能暴漲。如果父程序在子程序還在寫檔案的同時改寫了大部分資料集，核心最終可能同時持有接近兩份資料。一臺已用掉七成實體記憶體的伺服器，可能純粹因為背景儲存與大量寫入重疊，就被 OOM killer 殺掉。這就是人們說「要留餘裕」的真正原因——那餘裕不是留給資料集，而是留給 fork 的寫時複製影子。

fork 本身也不便宜。核心必須複製父程序的分頁表，成本隨對映分頁的數量增長，而不是隨資料位元組數增長。一個有大量小塊配置的程序，分頁表條目比一個有少量大塊配置的程序多，所以碎片化嚴重的例項 fork 得更慢。在大例項上，fork 可能阻塞事件迴圈數毫秒，這會在你監控上顯示為正好發生在快照時刻的延遲尖峰。

Redis 有幾種緩解手段。子程序是獨立程序，所以 fork 一返回，父程序的事件迴圈就立刻恢復。Linux 的透明大頁（transparent huge pages，THP）會讓 COW 急劇惡化，因為寫入任何一個 2 MB 大頁會強制複製 2 MB 而不是 4 KB——這就是為什麼 Redis 檔案建議關閉 THP。你也可以調整核心的 overcommit 行為，讓 fork 快速失敗而不是觸發 OOM killer。

一個有用的心智模型：快照是一場賭注，賭的是儲存期間的寫入速率低到讓 COW 影子保持細小。如果你在寫入密集的例項上每小時做一次快照，你就是在反覆下這個注。觀察指標裡的 instantaneous_memory 與 fork 時間，就知道你有沒有贏。

## Key Takeaway

A background snapshot is cheap to start but its true cost is the copy-on-write shadow that grows with every write during the save, so plan memory headroom and disable transparent huge pages.

## Related Concepts
- Copy-on-write memory semantics
- Fork latency and the event loop

## Diagram
```mermaid
flowchart TD
    A[Redis parent serving traffic] --> B[Call fork]
    B --> C[Child shares parent pages]
    C --> D[Kernel marks pages read only]
    D --> E[Parent writes key]
    E --> F[Kernel traps write]
    F --> G[Copy single page for parent]
    G --> H[Memory grows toward two copies]
    C --> I[Child writes RDB file]
    I --> H
```
