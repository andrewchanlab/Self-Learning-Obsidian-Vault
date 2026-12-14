---
title: "2026-12-13 - Redis - Learning Point 143"
tags:
  - learning
  - redis
created: 2026-12-13
---

# Replication Topology as a Read Strategy: Chained Replicas, Fan-Out, and the Freshness Budget

## English

A single primary with one replica is the simplest topology, but real deployments often grow into a tree: the primary feeds a few replicas, and those replicas in turn feed other replicas. This is called chained replication or a replication fan-out. The motivation is usually bandwidth and CPU on the primary. Each replica connection costs the primary a client output buffer and a copy of the replication stream, so adding replicas directly to the primary scales poorly. Chaining lets one intermediate node absorb the fan-out, at the cost of an extra hop of latency and a longer failure chain.

The freshness question is the one that bites. A replica applies the primary's command stream asynchronously, so it is always at least slightly behind. The gap is usually sub-millisecond on a healthy local network but can stretch under write bursts, network hiccups, or a replica doing a slow background save. If your application reads from a replica immediately after writing to the primary, you may read stale data — the classic read-your-writes problem. Chaining makes this worse because the write must traverse two hops before it is visible at the leaf.

A practical way to reason about this is a freshness budget: decide, per read path, how stale a value is allowed to be and what happens if it is staler. Session lookups usually need near-fresh data and are better served from the primary. A product listing page might tolerate a second of staleness and can safely read from a replica. Analytics counters read for a dashboard can tolerate more. Writing down the budget forces you to notice which reads actually care, instead of routing everything to replicas because it is cheaper.

Chained replicas also change your failure model. If an intermediate node dies, every leaf behind it loses its source, even though the primary is healthy. Failover tooling that promotes a replica to primary has to understand the tree, or it may promote a leaf that is missing writes the intermediate had not yet relayed. For this reason, chained topologies are often paired with explicit monitoring of replication offsets at every level, so you can see which node is the laggard.

The design lesson is that replication is not just a durability feature; it is a read-scaling topology with a latency and consistency shape. Draw the tree, label each edge with its expected lag, and decide which reads are allowed to cross which edges. That single diagram prevents a whole class of "why did the user see their old avatar" bugs.

## 中文

單一主節點加一個複本是最簡單的拓撲，但真實部署常長成一棵樹：主節點餵養幾個複本，而那些複本再餵養其他複本。這叫鏈式複製或複製扇出。動機通常是主節點的頻寬與 CPU。每個複本連線都要主節點付出一個客戶端輸出緩衝區與一份複製串流的代價，所以直接把複本掛在主節點上，擴展性很差。鏈式讓一個中間節點吸收扇出，代價是多一躍的延遲與更長的失敗鏈。

真正會咬人的是「新鮮度」問題。複本非同步地套用主節點的命令串流，所以它永遠至少落後一點點。在健康的區域網路上，差距通常是次毫秒級，但在寫入爆量、網路顛簸、或複本正在做緩慢的背景存檔時，可能拉長。若你的應用程式在寫入主節點後立刻從複本讀取，你可能讀到過時資料——這就是典型的「讀到自己寫入」問題。鏈式會讓它更糟，因為寫入必須走兩躍才在葉節點可見。

一個實用的推理方式是「新鮮度預算」：針對每條讀取路徑，決定值最多能多舊、以及若更舊會發生什麼。工作階段查詢通常需要近乎最新的資料，最好由主節點服務。商品列表頁或許能容忍一秒的過時，可以安全地從複本讀。給儀表板看的分析計數器能容忍更多。把預算寫下來，會迫使你注意哪些讀取真的在乎新鮮度，而不是因為便宜就把所有讀取都丟給複本。

鏈式複本也改變你的失敗模型。若中間節點掛了，它後面的每個葉節點都失去來源，即使主節點仍健康。把複本提升為主節點的容錯工具必須理解這棵樹，否則可能提升一個缺少中間節點尚未轉送之寫入的葉節點。因此，鏈式拓撲通常搭配對每一層複製位移量的明確監控，讓你能看出哪個節點是落後者。

設計上的教訓是：複製不只是耐久性功能，它是一種具備延遲與一致性形狀的讀取擴展拓撲。畫出這棵樹，為每條邊標上預期延遲，並決定哪些讀取可以跨越哪些邊。這一張圖就能防住一整類「為什麼使用者看到舊頭像」的 bug。

## Key Takeaway

Replication topology is a read-scaling design decision, and every read path should have an explicit freshness budget that says which replica hop it may cross.

## Related Concepts
- Replication lag and read-your-writes
- Replica read scaling

## Diagram
```mermaid
flowchart TD
    P[Primary] --> R1[Replica One]
    P --> R2[Replica Two]
    R1 --> L1[Leaf One]
    R1 --> L2[Leaf Two]
    R2 --> L3[Leaf Three]
    P --> W[Write Path]
    L1 --> RD[Read Path]
    W --> FB[Freshness Budget]
```
