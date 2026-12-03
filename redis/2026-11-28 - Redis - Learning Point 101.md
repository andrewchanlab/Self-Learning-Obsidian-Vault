---
title: "2026-11-28 - Redis - Learning Point 101"
tags:
  - learning
  - redis
created: 2026-11-28
---

# The Database Number Is a Namespace, Not a Sandbox

## English

A fresh Redis connection starts on database 0, and you can switch with SELECT to any of the default 16 databases. This looks like a cheap way to separate environments — one database for the cache, one for sessions, one for a job queue — and many tutorials present it that way. In practice, numbered databases are a legacy feature with sharp edges, and understanding what they are not is more useful than learning the command.

First, the databases share everything that matters. They share the same memory budget and the same maxmemory limit; the eviction policy runs across the whole server, so a flood of keys in database 3 can evict your precious data in database 0. They share the same CPU and the same single-threaded event loop, so a slow KEYS or a huge DEL in one database stalls all of them. They share the same persistence files — an RDB snapshot or an AOF log contains every database, so restoring one restores all. And they share the same replication stream. A database number is a label on a key, not a firewall.

Second, the isolation is weaker than it looks. Pub/Sub channels are global across databases: a message published on database 0 is delivered to subscribers on database 5, because channels are not namespaced by database. Keyspace notifications similarly report the database number in the event but are delivered on a single global channel. And FLUSHDB clears only the current database while FLUSHALL clears every one — a distinction that has ended more than one production incident. The command exists; the safety does not.

Third, Redis Cluster does not support multiple databases at all. A cluster node serves only database 0, and SELECT with any other number returns an error. Since clustering is the standard way to scale beyond one machine, any architecture that leans on database numbers is quietly betting against ever needing to scale horizontally. Migrating later means rewriting every SELECT in your code and separating keys that were previously distinguished only by database number.

So what is the right tool? Use key prefixes — `cache:user:42` versus `session:abc` — which work identically in standalone, Sentinel, and Cluster deployments, are visible in every key listing, and survive a move to a different topology. Use separate Redis instances or separate logical clusters when you need real isolation of memory, CPU, and failure domains. Treat the numbered database as what it is: a convenience for local experimentation and a historical artefact, not a partitioning strategy.

## 中文

新的 Redis 連線預設在資料庫 0，你可以用 SELECT 切換到預設 16 個資料庫中的任何一個。這看起來像分隔環境的便宜方法——一個資料庫做快取、一個做 session、一個做任務佇列——許多教學也這樣介紹。實務上，編號資料庫是一項帶尖角的遺留功能，理解它「不是」什麼，比學會那條指令更有用。

第一，所有要緊的東西都是共用的。它們共用同一個記憶體預算與同一個 maxmemory 上限；淘汰策略在整個伺服器上運行，所以資料庫 3 的大量鍵可以把資料庫 0 裡你珍貴的資料淘汰掉。它們共用同一個 CPU 與同一個單執行緒事件迴圈，所以某個資料庫裡慢吞吞的 KEYS 或巨大的 DEL 會拖垮全部。它們共用同一批持久化檔案——RDB 快照或 AOF 日誌包含每一個資料庫，還原一個就還原全部。它們也共用同一條複製流。資料庫編號是鍵上的一個標籤，不是防火牆。

第二，隔離比表面看來更弱。Pub/Sub 頻道跨資料庫是全域的：在資料庫 0 發佈的訊息會送達資料庫 5 的訂閱者，因為頻道不以資料庫作命名空間。鍵空間通知同樣在事件中報告資料庫編號，但透過單一全域頻道送達。而 FLUSHDB 只清空當前資料庫，FLUSHALL 則清空每一個——這個區別結束過不止一次生產事故。指令存在；安全性不存在。

第三，Redis Cluster 完全不支援多個資料庫。叢集節點只提供資料庫 0，SELECT 任何其他編號都會回傳錯誤。既然叢集是超出單機擴展的標準做法，任何倚賴資料庫編號的架構，都是在悄悄賭自己永遠不需要水平擴展。日後遷移意味著改寫程式碼裡每一個 SELECT，並把先前只靠資料庫編號區分的鍵分開。

那正確的工具是什麼？用鍵前綴——`cache:user:42` 對比 `session:abc`——它們在單機、Sentinel 與 Cluster 部署中行為一致，在每次鍵列表中都看得見，而且換拓撲也活得下來。當你需要記憶體、CPU 與故障域的真正隔離時，用獨立的 Redis 實例或獨立的邏輯叢集。把編號資料庫當成它本來的樣子：本地實驗的便利與歷史遺物，而不是分區策略。

## Key Takeaway

Numbered databases share memory, CPU, persistence, replication and Pub/Sub, are unsupported in Cluster, and should be replaced by key prefixes or separate instances.

## Related Concepts
- Redis Cluster hash slots
- Key naming and namespacing

## Diagram
```mermaid
flowchart TD
    A[Redis Server] --> B[Database 0]
    A --> C[Database 1 to 15]
    B --> D[Shared Memory and Maxmemory]
    C --> D
    D --> E[Shared Eviction Across All]
    B --> F[Shared Persistence and Replication]
    C --> F
    B --> G[Global PubSub and Notifications]
    C --> G
    A --> H[Cluster Supports Only Database 0]
```
