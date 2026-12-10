---
title: "2026-12-10 - Redis - Learning Point 132"
tags:
  - learning
  - redis
created: 2026-12-10
---

# Client-Side Sharding Before Cluster: Splitting Keys Across Independent Redis Servers

## English

Long before Redis Cluster existed, applications that needed more memory or throughput than one server could provide did the sharding themselves. The idea is simple: take the key, run it through a hash function, and use the result to pick which Redis instance to talk to. A library or a thin wrapper in your own code holds a list of connections, computes something like a CRC32 or a consistent-hash ring position, and routes the command to the right socket. From Redis's point of view nothing unusual is happening — each server just sees ordinary commands for the keys it owns, and knows nothing about the others. This is sometimes called 'client-side sharding' or 'application-level partitioning', and it is still a legitimate architecture when you want full control and do not want the operational weight of a cluster.

The hard part is not the hashing, it is everything that assumes keys can talk to each other. Commands like MGET, SUNION, ZINTERSTORE, or a Lua script that touches several keys only work if every key lands on the same server. With naive hashing, `user:1:name` and `user:1:email` will usually land on different shards, so you cannot fetch them in one MGET. The common fix is a 'hash tag': you deliberately embed a stable fragment in the key name, such as `{user:1}:name` and `{user:1}:email`, and the sharding function hashes only the part inside the braces. Redis Cluster uses exactly this convention, so designing keys with hash tags from day one keeps your options open even if you start with client-side sharding.

Resharding is where client-side schemes earn their reputation. If you use plain modulo hashing — `hash(key) % numberOfServers` — then adding or removing a server remaps almost every key, and your cache hit rate collapses overnight as the whole dataset appears to move. Consistent hashing softens this: servers are placed on a ring, each key goes to the next server clockwise, and adding a node only steals the keys in one arc. Even so, you still have to migrate the actual data, and during migration some reads will miss. A common trick is to run two hashing schemes side by side and read from the old location on a miss while writing to the new one, then retire the old scheme once the new one is warm.

Operationally, client-side sharding pushes a lot of responsibility onto you. There is no automatic failover: if one shard dies, the client library must know to stop sending it traffic, and you must decide whether that means errors for a subset of keys or a degraded mode. There is no cross-shard transaction, no global SCAN, and no single place to ask 'how many keys do I have in total?' — you have to ask every server and add up the answers. Monitoring multiplies: N servers means N sets of INFO output, N memory ceilings, N backup jobs. The upside is that each server is a plain standalone Redis you fully understand, and you can size, upgrade, and replace them independently.

A practical rule of thumb: reach for client-side sharding when your access pattern is naturally partitionable by a tenant ID, user ID, or region, and when you can live without multi-key commands across partitions. Reach for Redis Cluster when you need the server to handle slot ownership, failover, and resharding for you, and you are willing to accept its constraints (hash tags, no cross-slot multi-key operations, a minimum of three primaries). Either way, the design decision that matters most is made in the key names, not in the topology.

## 中文

在 Redis Cluster 出現之前很久，需要比單一伺服器更多記憶體或吞吐量的應用程式，都是自己動手做分片（sharding）。概念很簡單：拿鍵值跑一次雜湊函數，用結果決定要跟哪一個 Redis 實例溝通。一個函式庫或你自己寫的薄封裝會持有一份連線清單，計算 CRC32 或一致性雜湊環上的位置，然後把命令送到正確的 socket。從 Redis 的角度來看，一切都很平常——每部伺服器只看到針對它負責的鍵的普通命令，對其他伺服器一無所知。這有時叫做「客戶端分片」或「應用層分區」，當你想要完全掌控、又不想承擔整個叢集的維運重量時，它仍然是合理的架構。

困難的地方不在雜湊本身，而在於所有「假設鍵與鍵之間可以互相對話」的東西。像 MGET、SUNION、ZINTERSTORE，或是一段碰觸多個鍵的 Lua 腳本，只有在所有鍵都落在同一部伺服器時才成立。用天真雜湊的話，`user:1:name` 和 `user:1:email` 通常會落在不同分片，你就無法用一次 MGET 把它們一起抓回來。常見的解法是「雜湊標籤」（hash tag）：刻意在鍵名裡嵌入一段穩定的片段，例如 `{user:1}:name` 和 `{user:1}:email`，而分片函數只雜湊大括號裡的那一段。Redis Cluster 用的正是這個慣例，所以從第一天就用雜湊標籤設計鍵名，即使你先從客戶端分片起步，也保留了日後轉換的空間。

重新分片（resharding）正是客戶端方案名聲不佳的地方。如果你用單純的取餘數雜湊——`hash(key) % 伺服器數量`——那麼增加或移除一部伺服器幾乎會重映射每一個鍵，你的快取命中率會在一夜之間崩掉，因為整個資料集看起來都搬家了。一致性雜湊能緩和這一點：伺服器被放在一個環上，每個鍵順時針走到下一部伺服器，新增節點只會偷走某一段弧裡的鍵。即使如此，你還是得遷移真正的資料，而遷移期間有些讀取會落空。常見的技巧是同時跑兩套雜湊方案，未命中時去舊位置讀、同時寫到新位置，等新方案暖起來再讓舊方案退役。

在維運上，客戶端分片把很多責任推回你身上。它沒有自動容錯移轉：某個分片掛了，客戶端函式庫必須知道要停止送流量給它，而你得決定這代表某部分鍵會出錯，還是進入降級模式。它沒有跨分片交易、沒有全域 SCAN，也沒有單一地方可以問「我總共有多少鍵？」——你得問每一部伺服器再把答案加起來。監控也跟著倍增：N 部伺服器就是 N 份 INFO 輸出、N 個記憶體上限、N 個備份工作。好處是每一部伺服器都是一個你完全理解的普通 standalone Redis，你可以獨立地調整大小、升級、替換它們。

一個實用的經驗法則：當你的存取模式天然可以按租戶 ID、使用者 ID 或地區切分，而且你能接受跨分區沒有多鍵命令時，就用客戶端分片。當你需要伺服器幫你處理槽位歸屬、容錯移轉與重新分片，而且願意接受它的限制（雜湊標籤、沒有跨槽的多鍵操作、至少三個主節點），就用 Redis Cluster。無論哪一種，最重要的設計決定都寫在鍵名裡，而不是在拓撲裡。

## Key Takeaway

Client-side sharding gives you full control and per-server independence, but multi-key operations only work if you design hash tags into your key names from the start.

## Related Concepts
- Consistent hashing
- Hash tags

## Diagram
```mermaid
flowchart TD
    A[Application] --> B[Hash Function]
    B --> C{Key Hash Result}
    C --> D[Redis Server One]
    C --> E[Redis Server Two]
    C --> F[Redis Server Three]
    D --> G[Hash Tag Same Shard]
    E --> G
    F --> G
```
