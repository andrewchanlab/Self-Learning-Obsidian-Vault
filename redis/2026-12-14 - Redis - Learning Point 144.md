---
title: "2026-12-14 - Redis - Learning Point 144"
tags:
  - learning
  - redis
created: 2026-12-14
---

# Redis Cluster Failover and the Majority Rule

## English

Redis Cluster does not have a single coordinator; instead, nodes reach decisions through gossip and a quorum. Every primary is monitored by the other primaries, and each node periodically sends PING messages over the cluster bus (a separate binary protocol on the client port plus 10000 by default). When a node stops replying within node-timeout, it is marked PFAIL (possibly failing) locally. Only when a majority of primaries also report PFAIL does the mark become FAIL, which is a cluster-wide opinion rather than a local guess.

Once a primary is marked FAIL, its replicas wait a short random delay and then request votes from the other primaries. A replica needs a majority of the primaries that hold hash slots to vote for it before it can promote itself. This is why the minimum of three primaries matters: with two primaries, a single failure leaves one voter, and no majority exists. With three, two surviving primaries can still elect a new leader.

A subtlety is that a partition can create a minority side that keeps serving writes for a while. Redis Cluster uses a concept called cluster-node-timeout and a failover authorization rule: a node will only accept writes if it can reach a majority of primaries. If a primary loses contact with the majority, it stops accepting writes after the timeout, which limits the damage of a split brain. This is not the same as a consensus protocol like Raft; it is a lighter-weight, best-effort mechanism with documented edge cases.

The practical lesson is that failover time is not instantaneous and is bounded by node-timeout plus election time. If your application has a tight latency budget, you should tune cluster-node-timeout carefully: too short and transient network blips cause unnecessary failovers; too long and your outage window stretches. Also, replicas must have their data reasonably fresh or the promotion loses writes; that is why cluster replicas use the same replication stream as standalone Redis and why the replication backlog size matters during a failover.

Finally, remember that failover is not backup. A promoted replica inherits whatever the old primary had acknowledged, which may not include writes still in flight. Design your application so that a brief window of lost writes is either tolerable or detectable, for example with idempotency keys or a reconciliation job.

## 中文

Redis Cluster 並沒有一個中央協調者；節點是透過 gossip 協定與 quorum（法定人數）來達成決定。每個 primary 都由其他 primary 監控，每個節點會定期透過 cluster bus（一條獨立於客戶端埠、預設在客戶端埠加 10000 的二進位協定）發送 PING。當某節點在 node-timeout 內沒有回應，本機會將它標記為 PFAIL（possibly failing，可能故障）。只有當大多數 primary 也回報 PFAIL 時，這個標記才會升級為 FAIL，這是整個叢集的共識判斷，而不是本地猜測。

一旦某個 primary 被標記為 FAIL，它的 replica 會等待一小段隨機延遲，然後向其他 primary 請求投票。一個 replica 需要取得持有 hash slot 的 primary 中的多數票，才能自我晉升。這就是為何最少需要三個 primary：只有兩個 primary 時，一個故障就只剩一個投票者，無法形成多數；有三個時，兩個存活的 primary 仍可選出新領袖。

一個微妙的細節是：網路分割可能產生一個少數派，在一段時間內仍繼續服務寫入。Redis Cluster 使用 cluster-node-timeout 與 failover 授權規則：節點只有在能接觸到多數 primary 時才接受寫入。若某 primary 與多數派失去聯繫，它在 timeout 之後就會停止接受寫入，從而限制 split brain（腦裂）的傷害。這與 Raft 這類共識協定不同；它是較輕量、盡力而為的機制，有明確記錄的邊界情況。

實務上的教訓是：failover 時間並非即時，而是受限於 node-timeout 加上選舉時間。若應用有嚴格的延遲預算，就應仔細調整 cluster-node-timeout：太短會讓短暫的網路抖動引發不必要的 failover；太長則停機窗口被拉長。此外，replica 的資料必須足夠新鮮，否則晉升會遺失寫入；這正是 cluster replica 使用與獨立 Redis 相同複製串流的原因，也是複製 backlog 大小在 failover 期間很重要的原因。

最後，請記住 failover 不是備份。被晉升的 replica 繼承的是舊 primary 已確認的資料，可能不包含仍在傳輸中的寫入。設計應用時，應讓短暫的寫入遺失要麼可容忍、要麼可偵測，例如使用 idempotency key 或對帳工作。

## Key Takeaway

Cluster failover is a majority vote among slot-holding primaries, so three primaries is the minimum for a working election, and the outage window is bounded by node-timeout plus election time rather than being instant.

## Related Concepts
- Cluster bus gossip protocol
- Split brain and minority partitions

## Diagram
```mermaid
flowchart TD
    A[Node stops replying] --> B[PFAIL local mark]
    B --> C{Most primaries report PFAIL}
    C -->|yes| D[FAIL cluster wide]
    C -->|no| B
    D --> E[Replica waits random delay]
    E --> F[Replica requests votes]
    F --> G{Majority of slot primaries vote}
    G -->|yes| H[Replica promotes to primary]
    G -->|no| E
```
