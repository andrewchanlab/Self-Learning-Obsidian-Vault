---
title: "2026-11-21 - Redis - Learning Point 76"
tags:
  - learning
  - redis
created: 2026-11-21
---

# Active-Active and Multi-Primary: What Redis Does and Does Not Promise

## English

Most Redis deployments have one primary per shard, with replicas that follow it. That model gives you fast local reads and a clear writable endpoint, but it also means a network partition between data centers forces a choice: keep the primary writable and risk divergence, or fail over and risk losing the last few writes that never reached a replica. Redis Sentinel and Redis Cluster handle this by promoting a replica, which is a controlled loss — some acknowledged writes may vanish because replication is asynchronous. That is the default contract, and it is worth internalizing before you design anything that assumes a write survives a failover.

A different family of products (Redis Enterprise's Active-Active databases, and various community CRDT-based approaches) offers multi-primary replication: every site accepts writes, and conflicts are resolved by a deterministic merge rule rather than by an election. The merge rules are typically CRDTs (conflict-free replicated data types) — for example, a counter becomes a pair of per-site counters that are summed, and a set becomes an observed-remove set where a remove wins over a concurrent add. The crucial point is that the merge is defined by the data type, not by wall-clock time. Redis's plain INCR is not a CRDT; on a multi-primary setup, two sites doing INCR on the same key would diverge unless the product wraps it in a CRDT counter.

This has consequences for what you can build. If your workload is 'append an event to a stream' or 'increment a counter', CRDT-style multi-primary works well because those operations have commutative merges. If your workload is 'read a value, decide, write a new value' — the classic read-modify-write — multi-primary is dangerous because two sites can both read the old value and both write a new one, and the merge rule will pick one arbitrarily. Redis's single-primary model sidesteps this by giving you one writer, which is why WATCH/MULTI and Lua scripts are safe there but not in a multi-primary world.

Even single-primary Redis does not give you linearizability across a failover. Asynchronous replication means a client can receive +OK for a write, the primary can crash, and a promoted replica can be missing that write. The WAIT command lets a client ask the primary to block until N replicas acknowledge, which narrows the window but does not eliminate it — WAIT can time out, and the replicas it waited for can still be lost in a subsequent failure. This is why 'Redis as a source of truth' deserves scrutiny: it is a source of truth, but a source of truth with a specific, documented durability boundary.

A practical framing: treat Redis writes as durable-with-caveats. For caches and derived data, the caveats do not matter. For counters and queues that drive money or state machines, either use WAIT with a sensible replica count, or persist the authoritative record in a system with stronger guarantees and use Redis as a fast projection. Multi-primary products push the boundary further, but they do so by changing the data model to CRDTs — you cannot get both arbitrary read-modify-write semantics and partition-tolerant multi-primary writes from the same key, no matter what the marketing says.

## 中文

大多數 Redis 部署在每個分片上有一個主節點（primary），以及跟隨它的複本（replica）。這個模型給你快速的本地讀取和明確的可寫端點，但它也意味著資料中心之間的網路分裂會強迫你做選擇：讓主節點保持可寫並承擔分歧風險，或容錯轉移並承擔遺失最後幾筆從未到達複本的寫入。Redis Sentinel 和 Redis Cluster 透過提升一個複本處理這件事，這是一種受控的損失——由於複寫是非同步的，某些已被確認的寫入可能會消失。這是預設合約，在你設計任何假設「寫入能在容錯轉移後存活」的東西之前，值得先內化。

另一類產品（Redis Enterprise 的 Active-Active 資料庫，以及各種基於 CRDT 的社群方案）提供多主複寫：每個站點都接受寫入，衝突由確定性的合併規則解決，而不是由選舉解決。合併規則通常是 CRDT（無衝突複寫資料型別）——例如，計數器變成每站點計數器的配對再相加，集合變成「觀察移除集合」（observed-remove set），移除勝過並行的新增。關鍵點是：合併由資料型別定義，而不是由牆上時鐘定義。Redis 樸素的 INCR 不是 CRDT；在多主設定中，兩個站點對同一個鍵做 INCR 會分歧，除非產品把它包成 CRDT 計數器。

這對你能建構什麼有後果。如果你的工作負載是「把事件附加到串流」或「遞增計數器」，CRDT 風格的多主運作良好，因為這些操作有可交換的合併。如果你的工作負載是「讀一個值、做決定、寫一個新值」——經典的讀取-修改-寫入——多主很危險，因為兩個站點可能都讀到舊值、都寫入新值，合併規則會任意挑一個。Redis 的單主模型透過給你單一寫入者來迴避這點，這就是為什麼 WATCH/MULTI 和 Lua 指令碼在那裡安全，但在多主世界不安全。

即使是單主 Redis，也不提供跨容錯轉移的線性一致性。非同步複寫意味著客戶端可能收到寫入的 +OK、主節點可能崩潰、而被提升的複本可能缺少那筆寫入。WAIT 指令讓客戶端要求主節點阻塞直到 N 個複本確認，這縮小了視窗但沒有消除它——WAIT 可能逾時，而它等待的複本在後續故障中仍可能遺失。這就是為什麼「Redis 作為真實來源」值得審視：它是真實來源，但是有特定、有檔案記載的永續性邊界的真實來源。

一個實用的框架：把 Redis 寫入視為「有附帶條件的持久」。對快取和衍生資料，這些條件無關緊要。對驅動金錢或狀態機的計數器和佇列，要嘛使用帶合理複本數的 WAIT，要嘛把權威記錄持久化在提供更強保證的系統中，並把 Redis 當作快速投影。多主產品把邊界推得更遠，但代價是把資料模型改成 CRDT——無論行銷怎麼說，你無法從同一個鍵同時得到任意的讀取-修改-寫入語意和分割槽容忍的多主寫入。

## Key Takeaway

Single-primary Redis trades availability during partitions for simple write semantics; multi-primary exists but only for data types whose merges are commutative, so pick your model before your topology.

## Related Concepts
- CRDT merge semantics
- Asynchronous replication durability window

## Diagram
```mermaid
flowchart TD
    A[Client Write] --> B{Deployment Model}
    B -->|Single Primary| C[Primary Accepts Write]
    C --> D[Async Replication to Replica]
    D --> E[Partition Forces Choice]
    E --> F[Promote Replica or Risk Divergence]
    F --> G[Possible Loss of Acknowledged Writes]
    B -->|Multi Primary| H[Every Site Accepts Writes]
    H --> I[CRDT Merge Rule Resolves Conflicts]
    I --> J[Commutative Ops Safe Read Modify Write Risky]
```
