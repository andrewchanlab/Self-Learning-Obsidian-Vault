---
title: "2026-12-10 - Redis - Learning Point 133"
tags:
  - learning
  - redis
created: 2026-12-10
---

# Read-Only Replicas: Routing Reads Away From the Primary and the Freshness You Trade for It

## English

A single Redis primary can serve an enormous number of operations per second, but there are still reasons to add replicas and send reads to them: you want to spread CPU and network load across machines, you want reads to keep working during a failover, or you have analytics jobs that scan a lot and you do not want them competing with your latency-sensitive writes. The mechanism is straightforward — a replica connects to the primary, performs an initial full synchronization, then applies the primary's command stream continuously. Once it is caught up, it can answer read commands. Clients that know about the replicas can open connections to them and issue GET, HGETALL, ZRANGE, and similar commands there.

The catch is that replication is asynchronous by default. When the primary acknowledges a write, it has only written to its own memory (and possibly to its own persistence files); it has not waited for the replica to receive it. That means a client can write `SET balance 100`, get an OK, immediately read from a replica, and see the old value. This is the classic 'read-your-writes' problem, and it is not a bug — it is the price of low write latency. Any application that does 'write then immediately read back to confirm' or 'increment a counter then display it' will be visibly inconsistent if it reads from a replica without care.

There are several ways to live with this. The simplest is to route reads that matter — anything the same user just wrote — to the primary, and only send genuinely tolerant reads (feeds, product listings, leaderboards that update slowly) to replicas. A stronger approach uses the WAIT command: after a write, the client asks the primary to block until at least N replicas have acknowledged that write (or a timeout expires). WAIT does not make the write durable on disk, but it does let you confirm that the data has left the primary before you read it back elsewhere. Another pattern is to embed a version or timestamp in the value and have the client reject reads that are older than what it last wrote.

Replicas also have operational quirks worth knowing. A replica is read-only by default, so accidental writes fail loudly rather than silently diverging — good. But a replica can fall behind under load, and if the backlog of unapplied commands grows, its memory can balloon. If a replica disconnects for long enough that the primary's replication backlog no longer covers the gap, the replica must do a full resynchronization, which means the primary forks to produce an RDB snapshot and ships the whole dataset over the network. That fork can spike memory usage on the primary due to copy-on-write, so adding replicas is not free even for the primary.

Finally, remember what a replica is not. It is not a backup: if someone runs FLUSHALL on the primary, that command replicates and the replica faithfully deletes everything too. It is not a consistency guarantee: two replicas may be at different points in the stream, so reads from different replicas can disagree. And it is not a load balancer: if all your read traffic goes to one replica, you have just moved the bottleneck. Treat replicas as a scaling and availability tool with a known freshness window, measure that window (the replication offset difference is a good proxy), and route reads with the freshness each use case actually needs.

## 中文

單一 Redis 主節點每秒能服務極大量的操作，但仍有理由加入副本（replica）並把讀取導向它們：你想把 CPU 與網路負載分散到多臺機器、你想在容錯移轉期間讀取仍能運作，或者你有大量掃描的分析工作，不想讓它跟延遲敏感的寫入搶資源。機制很直接——副本連上主節點，做一次初始完整同步，然後持續套用主節點的命令流。一旦追上，它就能回應讀取命令。知道副本存在的客戶端可以對它們開連線，在那裡發出 GET、HGETALL、ZRANGE 之類的命令。

問題在於，複寫預設是非同步的。當主節點確認一筆寫入時，它只寫進自己的記憶體（也許還寫進自己的持久化檔案）；它並沒有等副本收到。這意味著客戶端可以寫 `SET balance 100`、拿到 OK、立刻從副本讀，然後看到舊值。這就是經典的「讀取自己剛剛的寫入」（read-your-writes）問題，它不是 bug——它是低寫入延遲的代價。任何做「寫入後立刻讀回確認」或「遞增計數器後立刻顯示」的應用程式，如果毫不在意地從副本讀，就會明顯地不一致。

有幾種方式與此共存。最簡單的是把重要的讀取——也就是同一個使用者剛寫過的東西——導回主節點，只把真正能容忍延遲的讀取（動態訊息、商品列表、更新緩慢的排行榜）送到副本。更強的做法是用 WAIT 命令：寫入之後，客戶端請主節點阻塞，直到至少 N 個副本確認收到那筆寫入（或逾時）。WAIT 不會讓寫入在磁碟上持久化，但它能讓你確認資料已經離開主節點，再去別處讀回。另一種模式是在值裡嵌入版本號或時間戳，讓客戶端拒絕比它上次寫入還舊的讀取結果。

副本也有一些值得知道的維運特性。副本預設是唯讀的，所以意外的寫入會大聲失敗，而不是默默分歧——這是好事。但副本在負載下可能落後，如果待套用的命令積壓成長，它的記憶體可能膨脹。如果副本斷線太久，久到主節點的複寫積壓緩衝區（replication backlog）已不再涵蓋那個缺口，副本就必須做完整重新同步，這代表主節點要 fork 產生 RDB 快照，並把整個資料集透過網路送出去。那個 fork 可能因為寫時複製（copy-on-write）而讓主節點的記憶體飆升，所以即使對主節點而言，增加副本也不是免費的。

最後，記住副本不是什麼。它不是備份：如果有人對主節點執行 FLUSHALL，那個命令會複寫出去，副本會忠實地把所有東西也刪掉。它不是一致性保證：兩個副本可能位在命令流的不同位置，所以從不同副本讀到的結果可能不一致。它也不是負載平衡器：如果你所有讀取流量都送給同一個副本，你只是把瓶頸搬了個位置。把副本當成一個有已知新鮮度視窗的擴充套件與可用性工具，量測那個視窗（複寫偏移量差異是很好的代理指標），並依照每個用途真正需要的新鮮度來路由讀取。

## Key Takeaway

Replicas scale reads and survive failover, but asynchronous replication means a read from a replica can be stale — route by the freshness each use case actually needs.

## Related Concepts
- Asynchronous replication
- WAIT command

## Diagram
```mermaid
flowchart TD
    A[Client Write] --> B[Primary Memory]
    B --> C[Primary Acknowledges]
    B --> D[Async Replication]
    D --> E[Replica Applies Stream]
    E --> F[Replica Serves Reads]
    C --> G[Client Reads Replica]
    G --> H[Stale Data Possible]
    F --> H
```
