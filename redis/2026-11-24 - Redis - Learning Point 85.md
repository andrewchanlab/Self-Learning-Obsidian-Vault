---
title: "2026-11-24 - Redis - Learning Point 85"
tags:
  - learning
  - redis
created: 2026-11-24
---

# Sharded Pub/Sub: Scoping Broadcasts to a Slot Instead of the Whole Cluster

## English

Classic Redis Pub/Sub has an awkward property in a cluster: a message published on one node is broadcast to every other node in the cluster, so subscribers connected anywhere receive it. That works, but it means the cluster's internal bus carries every message in the system, and the cost grows with the number of nodes. In Redis 7.0 a new command family — SSUBSCRIBE, SUNSUBSCRIBE, and SPUBLISH — was added to scope a channel to a single hash slot instead of the whole cluster.

The key idea is that a sharded channel is owned by exactly one slot, and therefore by exactly one primary in the cluster. When a client calls SPUBLISH on a sharded channel, the message only travels to the node that owns that slot, and from there only to the clients that subscribed to it on that node. If a subscriber connects to a different node, the cluster redirects the subscription to the slot owner, or the client library follows the redirection. The result is that traffic for different sharded channels is spread across the cluster instead of duplicated everywhere.

The trade-off is that you must think about key placement. If you want all messages for a given user to land on the same node, you can build the channel name from a hash tag — the substring inside curly braces, like `notifications:{user:42}` — so that the slot is derived from the tag rather than the whole string. This is the same trick used to keep related keys on the same node in Redis Cluster, and it is the reason sharded Pub/Sub fits naturally into a design that already thinks in terms of slots.

There is a subtlety about ordering and delivery. Sharded Pub/Sub still gives you at-most-once delivery: if a subscriber is disconnected when a message is published, the message is gone. It is a broadcast mechanism, not a queue. If you need durability, at-least-once, or replay, you want Streams with consumer groups, not Pub/Sub of either flavour. Sharded Pub/Sub is for the case where you want low-latency fan-out and you can tolerate loss.

A practical pattern: use sharded Pub/Sub for cache invalidation or presence updates where the channel name encodes the shard, and use Streams for anything that resembles a work queue. Mixing them up is one of the most common design mistakes, because both look like 'send a message to interested parties' until you ask what happens when a consumer is briefly offline.

## 中文

傳統的 Redis Pub/Sub 在叢集裡有一個尷尬的特性：在某個節點上釋出的訊息會被廣播到叢集中所有其他節點，所以無論訂閱者連到哪裡都會收到。這行得通，但這意味著叢集的內部匯流排要承載系統裡的每一則訊息，成本隨節點數量增長。Redis 7.0 加入了一組新命令——SSUBSCRIBE、SUNSUBSCRIBE 與 SPUBLISH——把頻道限定到單一雜湊槽，而不是整個叢集。

核心概念是：分片頻道由恰好一個槽擁有，因此由叢集中恰好一個主節點擁有。當客戶端對分片頻道呼叫 SPUBLISH，訊息只會送到擁有該槽的節點，再從那裡只送給在該節點上訂閱的客戶端。如果訂閱者連到別的節點，叢集會把訂閱重定向到槽的擁有者，或者客戶端程式庫會跟隨重定向。結果是不同分片頻道的流量分散到整個叢集，而不是到處重複。

代價是你必須思考鍵的擺放。如果你想讓某個使用者的所有訊息都落在同一個節點，可以用雜湊標籤（hash tag）來組出頻道名稱——也就是大括號內的子字串，例如 `notifications:{user:42}`——這樣槽是由標籤推匯出來，而不是由整個字串。這和 Redis Cluster 裡讓相關鍵落在同一節點用的是同一個技巧，也是為什麼分片 Pub/Sub 能自然融入一個已經以槽為思考單位的設計。

關於順序與傳遞，有一個微妙之處。分片 Pub/Sub 仍然是最多一次（at-most-once）傳遞：如果釋出時訂閱者斷線，訊息就消失了。它是廣播機制，不是佇列。如果你需要永續性、至少一次（at-least-once）或重播，你要的是帶消費者群組的 Streams，而不是任何一種 Pub/Sub。分片 Pub/Sub 適用於你想要低延遲扇出、且能容忍遺失的情況。

一個實用模式：用分片 Pub/Sub 做快取失效或線上狀態更新，讓頻道名稱編碼分片；而任何像工作佇列的東西就用 Streams。把兩者搞混是最常見的設計錯誤之一，因為兩者看起來都像「把訊息送給有興趣的各方」，直到你問：當某個消費者短暫離線時會怎樣。

## Key Takeaway

Sharded Pub/Sub (SSUBSCRIBE/SPUBLISH, Redis 7.0+) confines a channel to one hash slot so messages stop being broadcast cluster-wide, but it is still at-most-once and no substitute for Streams when durability matters.

## Related Concepts
- Hash tags and slot assignment
- At-most-once versus at-least-once delivery

## Diagram
```mermaid
flowchart TD
    A[Client SPUBLISH] --> B[Hash Slot]
    B --> C[Slot Owner Primary]
    C --> D[Local Subscribers]
    E[Client SSUBSCRIBE] --> F[Redirect to Owner]
    F --> C
    G[Hash Tag Channel] --> B
    H[Other Slots] --> I[Other Primaries]
```
