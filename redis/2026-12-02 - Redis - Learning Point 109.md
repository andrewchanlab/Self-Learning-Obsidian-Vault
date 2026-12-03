---
title: "2026-12-02 - Redis - Learning Point 109"
tags:
  - learning
  - redis
created: 2026-12-02
---

# Replica Read Scaling: What You Gain, What You Lose, and How to Route Around It

## English

The obvious way to scale reads in Redis is to point read traffic at replicas. A primary accepts writes and streams them to replicas, and replicas serve reads from their own copy. This works, but it changes the correctness model of your application in ways that are easy to overlook until a user complains that their profile update vanished.

The core issue is replication lag. Replication is asynchronous by default: the primary acknowledges a write as soon as it is applied locally and queued for the replication backlog, without waiting for any replica to confirm. A replica therefore trails the primary by some amount of time, which is usually sub-millisecond on a healthy LAN but can stretch to seconds during a burst of writes, a network hiccup, or a replica that is busy with a fork for an RDB snapshot. During that window, a read sent to the replica returns the old value. This is the classic read-your-writes violation: a client writes a value, immediately reads it back through a replica, and sees the previous state.

There are several practical mitigations. The simplest is to route reads for a given key to the primary for a short window after that client writes it, sometimes called read-after-write stickiness. A more general version uses a logical clock or a version number stored alongside the data: the client remembers the version it wrote, and if a replica returns an older version, the client retries or falls back to the primary. Redis also offers the WAIT command, which blocks until a specified number of replicas have acknowledged the write, or until a timeout elapses. WAIT does not make replication synchronous, but it lets a writer insist that at least one replica has the data before it tells the user the operation succeeded, which bounds the staleness window.

Beyond correctness, replicas introduce operational subtleties. A replica serves reads with the same single-threaded event loop as a primary, so pointing ten times the read traffic at one replica just moves the bottleneck. Replicas also perform full resynchronisation by forking and shipping an RDB file when their link to the primary is broken for too long; during that fork and transfer, the replica may be slow to serve reads and its memory usage spikes due to copy-on-write. If your read traffic is bursty, you need enough replicas that no single one absorbs the whole spike, and you need monitoring on replication offset lag so you can detect a replica that has fallen behind before users notice.

Finally, remember that replicas are not backups and not a failover mechanism by themselves. They are read capacity and warm spares. If you delete a key by mistake on the primary, that deletion replicates. If you need point-in-time recovery, you need RDB or AOF archives, not a replica. And if you need strong read consistency, the honest answer is often to read from the primary and scale writes vertically or by sharding, rather than to pretend asynchronous replicas give you linearisable reads.

## 中文

擴充套件 Redis 讀取流量最直觀嘅方法，就係將讀請求指向 replica。Primary 接受寫入並串流到 replica，replica 就由自己嘅副本提供讀取。呢個做法行得通，但佢會改變應用程式嘅正確性模型，而呢啲改變好容易俾人忽略，直到有使用者投訴佢啱啱更新嘅個人資料唔見咗。

核心問題係複製延遲（replication lag）。複製預設係非同步嘅：primary 一喺本地應用咗寫入、並將佢排入 replication backlog，就會即刻確認，唔會等任何 replica 確認。所以 replica 總會落後 primary 一段時間，喺健康嘅區內網路上通常係亞毫秒級，但喺寫入高峰、網路抖動，或者 replica 正忙於 fork 做 RDB 快照嗰陣，可以拉長到幾秒。喺嗰個視窗之內，送去 replica 嘅讀取會返回舊值。呢個就係典型嘅 read-your-writes 違反：客戶端寫入一個值，即刻經 replica 讀返，卻見到之前嘅狀態。

有幾個實用嘅緩解方法。最簡單嘅係：某客戶端寫入某個 key 之後嘅短時間視窗內，將該 key 嘅讀取路由去 primary，有時叫做 read-after-write stickiness。更通用嘅版本係喺資料旁邊存一個邏輯時鐘或者版本號：客戶端記住自己寫入嘅版本，如果 replica 返回較舊嘅版本，客戶端就重試或者退回 primary。Redis 亦提供 WAIT 命令，佢會阻塞直到指定數量嘅 replica 確認咗該寫入，或者直到超時為止。WAIT 唔會令複製變成同步，但佢可以俾寫入方堅持至少有一個 replica 收到資料之後，先至話俾使用者知操作成功，從而為過時視窗設定上限。

除咗正確性，replica 亦帶來運維上嘅微妙之處。Replica 同 primary 一樣，用同一個單執行緒事件迴圈去服務讀取，所以將十倍讀取流量指去一個 replica，只係將瓶頸搬咗位。Replica 喺同 primary 嘅連線中斷得太耐之後，亦會 fork 並傳送 RDB 檔案做完整重新同步；喺 fork 同傳輸期間，replica 服務讀取可能變慢，而 copy-on-write 會令佢嘅記憶體用量飆升。如果你嘅讀取流量係突發性嘅，你要有足夠嘅 replica，令冇任何一個要獨力承受整個高峰，同時你要監控 replication offset 嘅落後程度，喺使用者察覺之前就發現邊個 replica 落後咗。

最後要記住：replica 唔係備份，亦唔係本身嘅 failover 機制。佢哋係讀取容量同熱備份。如果你喺 primary 上誤刪一個 key，嗰個刪除會複製開去。如果你需要時間點回復，你需要 RDB 或 AOF 歸檔，而唔係 replica。而如果你需要強讀取一致性，誠實嘅答案往往係由 primary 讀取，然後垂直擴充套件寫入或者用分片，而唔係假裝非同步 replica 可以俾你線性一致嘅讀取。

## Key Takeaway

Replica reads buy capacity but cost you read-your-writes consistency; bound the staleness with WAIT, version checks, or short primary-stickiness windows, and never treat a replica as a backup.

## Related Concepts
- Replication Lag
- WAIT Command

## Diagram
```mermaid
flowchart TD
    A[Client Write] --> B[Primary Applies Write]
    B --> C[Primary Queues Backlog]
    B --> D[Primary Acknowledges]
    C --> E[Replica Applies Lag]
    E --> F[Replica Serves Read]
    F --> G{Stale Value}
    G --> H[Route To Primary]
    G --> I[Retry Or Wait]
```
