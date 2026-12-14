---
title: "2026-12-12 - Redis - Learning Point 139"
tags:
  - learning
  - redis
created: 2026-12-12
---

# Replicas Are Not Backups: The Failure Modes Replication Cannot Cover

## English

A replica looks like a copy, and it is tempting to treat it as one. But replication in Redis is a continuous stream of write commands from primary to replica, not a periodic archive. That distinction matters because it means a replica faithfully reproduces every mistake the primary makes, usually within milliseconds. If an operator runs FLUSHALL on the primary, the replicas receive and apply it too. If a buggy deploy writes garbage over a million keys, the replicas write the same garbage. If an attacker obtains write access and deletes your data, the deletion propagates. Replication is a mechanism for availability and read scaling, not for recovery from logical errors.

The second failure mode is correlated loss. A replica protects you against the death of one machine. It does not protect you against the death of the rack, the availability zone, the network partition that isolates both nodes, or the shared storage that both nodes depend on. If your primary and replica live in the same data centre and that data centre loses power, you have two dead servers and zero copies. This is why serious deployments spread replicas across failure domains, and why the number of replicas is a weaker guarantee than the number of independent failure domains they occupy.

A third, easily overlooked risk is that a replica is a full-fledged Redis server with its own memory and its own configuration. It can be promoted, it can be reconfigured, it can be pointed at the wrong primary. A mis-typed REPLICAOF command can turn a replica into a follower of a test server, silently discarding its dataset when the new primary's data replaces it. A replica that has been promoted and then demoted can find itself resynchronising from scratch. Replicas are operational objects that need the same care as primaries, not passive mirrors.

There is also the subtle matter of what a replica actually contains at any instant. Because replication is asynchronous by default, a replica is always slightly behind. During a full resynchronisation, the replica loads a snapshot from the primary before it can serve anything, so for a window it holds stale or partial data. If you read from a replica for analytics or reporting, you are reading a moving target, and queries that need a consistent view must either read from the primary or accept that the view is approximate.

What actually protects you is a backup: a point-in-time copy taken off the server, stored somewhere the server cannot reach, and periodically tested by restoring it. Redis's own persistence files (RDB snapshots and AOF logs) can be the source of such a copy, but only if you copy them elsewhere and verify them. The test that matters is not 'do I have a replica' but 'if the primary and every replica vanished right now, how long until I am serving correct data again, and how much of the last hour would I lose'. Answer that question honestly and you will know whether you have a backup or merely a second copy of the same fate.

## 中文

副本看起來像一份複製，也很容易把它當成複製。但 Redis 的複製是從主節點到副本的連續寫入命令串流，不是定期封存的檔案。這個區別很重要，因為它意味著副本會忠實重現主節點犯下的每一個錯誤，通常只差幾毫秒。若操作人員在主節點執行 FLUSHALL，副本也會收到並套用。若有 bug 的部署把一百萬個鍵寫成垃圾，副本也寫入同樣的垃圾。若攻擊者取得寫入許可權並刪除你的資料，刪除也會傳播出去。複製是為了可用性與讀取擴充套件的機制，不是為了從邏輯錯誤中復原。

第二種失效模式是相關性損失。副本保護你免於單一機器死亡，卻保護不了機架、可用區、把兩個節點同時隔離的網路分割，或兩個節點都依賴的共享儲存。若主節點與副本位於同一資料中心，而該資料中心停電，你就得到兩臺死掉的伺服器與零份複製。這就是為何嚴謹的部署會把副本分散到不同失效域，也為何「副本數量」是比「它們佔據多少個獨立失效域」更弱的保證。

第三種風險很容易被忽略：副本是一臺完整的 Redis 伺服器，有自己的記憶體與自己的設定。它可以被提升、可以被重新設定、可以被指向錯誤的主節點。一個打錯字的 REPLICAOF 命令，就能讓副本變成某臺測試伺服器的跟隨者，當新主節點的資料覆蓋它時，它的資料集會被無聲丟棄。一個曾被提升又被降級的副本，可能發現自己要從頭重新同步。副本是需要與主節點同等照顧的維運物件，不是被動的鏡子。

還有一個微妙之處：副本在任何一瞬間實際持有什麼。因為複製預設是非同步的，副本永遠稍微落後。在完整重新同步期間，副本要先從主節點載入快照才能服務任何請求，所以有一段時間它持有的是過時或片段的資料。若你從副本讀取做分析或報表，你讀的是一個移動中的目標，需要一致檢視的查詢必須要麼讀主節點，要麼接受這個檢視只是近似。

真正保護你的是備份：一份在伺服器之外取得的時間點複製，存放在伺服器觸及不到的地方，並定期以還原方式測試。Redis 自己的持久化檔案（RDB 快照與 AOF 日誌）可以是這種複製的來源，但前提是你把它複製到別處並驗證過。真正該問的問題不是「我有沒有副本」，而是「若主節點與每一個副本此刻全部消失，我要多久才能再次提供正確資料，又會損失最近一小時中的多少」。誠實回答這個問題，你就會知道自己有的是備份，還是隻是同一命運的第二份複製。

## Key Takeaway

Replication copies your mistakes as fast as your data, so only an off-server, tested backup counts as a real recovery plan.

## Related Concepts
- Persistence: RDB and AOF
- Failure domains

## Diagram
```mermaid
flowchart TD
    A[Primary receives writes] --> B[Replication stream to replica]
    B --> C[Replica applies every command]
    C --> D[Logical error propagates FLUSHALL bad deploy attack]
    C --> E[Correlated loss same rack zone or storage]
    C --> F[Replica is full Redis server]
    F --> G[Misconfiguration wrong primary or promote demote]
    D --> H[Replica is not a backup]
    E --> H
    G --> H
```
