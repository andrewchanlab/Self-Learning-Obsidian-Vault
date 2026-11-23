---
title: "2026-11-20 - Redis - Learning Point 74"
tags:
  - learning
  - redis
created: 2026-11-20
---

# Reading the Keyspace: What DBSIZE, INFO Keyspace, and Sampling Actually Tell You

## English

It is tempting to assume that the number of keys in a Redis database is a precise, cheap fact. It is precise in the sense that DBSIZE returns an integer without scanning, because the keyspace is a hash table and the server tracks its size. But that number is the count in one logical database on one node. In a cluster, each primary holds a slice of the keyspace, so the cluster-wide total is the sum across primaries, and a client asking one node for DBSIZE gets only that node's share. In a replicated setup, the primary and its replicas should agree on key count for keys that have been fully propagated, but a replica that is still catching up or that is configured to serve stale reads may report a different number.

The INFO command's keyspace section gives a richer picture: for each database it reports the number of keys and the number of keys with an expire set, plus average TTL statistics in newer versions. The ratio of expiring to non-expiring keys is a useful health signal. If you believe everything in a cache database has a TTL and the ratio is far below one, something is writing keys without expiration — a common cause of unbounded growth. Conversely, a database where almost every key is volatile means eviction under memory pressure will have plenty of candidates, which is generally what you want for a cache.

Sampling is where intuition often fails. Commands like RANDOMKEY and the sampling behavior of eviction and expiration do not enumerate the whole keyspace; they draw from the hash table's buckets. That is fine when the table is evenly filled, but Redis uses incremental rehashing: when the hash table grows or shrinks, it maintains two tables and migrates buckets gradually. During that window, sampling can be biased toward whichever table holds more entries, and the effective sample is not uniform over all keys. This is a deliberate engineering trade-off — the alternative, stopping the world to rehash, would be far worse — but it means statistical commands should be read as estimates, not censuses.

The same caution applies to memory estimation. MEMORY USAGE key gives an estimate for a single key, useful for spotting outliers, but summing it over a million keys is expensive and will disagree with INFO memory. The server's own accounting includes overheads the per-key estimate does not, and the allocator rounds allocations up to size classes, so many small keys cost more than their nominal payload. When you need a real number, compare used_memory in INFO memory before and after loading a representative sample, then extrapolate.

A practical habit: build a small dashboard from INFO keyspace, INFO memory, and DBSIZE per node, and look at trends rather than absolute values. A key count that climbs steadily without a matching climb in hit rate usually means a leak of non-expiring keys. A key count that drops sharply can mean an eviction storm or a mass expiration. Neither is visible from a single number — only from the shape of the curve over time.

## 中文

人很容易假設 Redis 資料庫裡的鍵數量是一個精確又便宜的事實。它精確，是因為 DBSIZE 不需掃描就返回一個整數，鍵空間是一張 hash table，伺服器追蹤它的大小。但那個數字是單一節點上單一邏輯資料庫的計數。在叢集中，每個 primary 持有一部分鍵空間，所以全叢集總數是各 primary 之和，而向某個節點查 DBSIZE 只得到該節點那一份。在複製架構中，primary 與其複本對於已完整傳播的鍵應該有一致的鍵數量，但仍在追趕、或被設定為可讀取舊資料的複本，可能回報不同的數字。

INFO 命令的 keyspace 區段給出更豐富的圖像：對每個資料庫，它回報鍵的數量與設有 expire 的鍵數量，較新版本還有平均 TTL 統計。帶過期與不帶過期的鍵之比例是有用的健康訊號。如果你認為一個快取資料庫裡所有東西都有 TTL，而比例遠低於一，那就是有東西在寫入沒有過期的鍵——這是無限增長的常見原因。反過來說，一個幾乎每個鍵都是 volatile 的資料庫，意味著在記憶體壓力下淘汰會有大量候選，這對快取而言通常是好事。

抽樣才是直覺經常出錯的地方。RANDOMKEY 之類的命令，以及淘汰與過期的抽樣行為，並不會枚舉整個鍵空間；它們從 hash table 的桶中抽取。當表填充均勻時這沒問題，但 Redis 使用增量式 rehash：當 hash table 擴張或收縮時，它維持兩張表並逐步遷移桶。在那個窗口期間，抽樣可能偏向持有較多條目的那張表，而有效樣本並非對所有鍵均勻。這是刻意的工程取捨——另一個選擇是停止全世界來 rehash，那會糟糕得多——但它意味著統計類命令應被讀成估計，而非普查。

同樣的謹慎適用於記憶體估算。MEMORY USAGE key 對單一鍵給出估計，用來找出異常值是好的，但對一百萬個鍵求和既昂貴又會與 INFO memory 不一致。伺服器自己的記帳包含每鍵估計沒有的額外開銷，而配置器會把配置向上取整到大小類別，所以許多小鍵的成本高於其名義載荷。當你需要真實數字，比較載入代表性樣本前後的 INFO memory 中 used_memory，再外推。

一個實用習慣：用 INFO keyspace、INFO memory 與每個節點的 DBSIZE 建一個小儀表板，看趨勢而非絕對值。鍵數量穩定攀升而命中率沒有相應上升，通常意味著沒有過期的鍵在洩漏。鍵數量急劇下降可能意味著淘汰風暴或大規模過期。兩者都無法從單一數字看出——只能從曲線隨時間的形狀看出。

## Key Takeaway

Key counts and memory figures are per-node and per-database, and sampling-based commands are estimates skewed by incremental rehashing, so read them as trends rather than exact truths.

## Related Concepts
- Incremental rehashing
- INFO memory accounting

## Diagram
```mermaid
flowchart TD
    A[DBSIZE call] --> B[Server reads tracked hash table size]
    B --> C[Returns integer count no scan]
    C --> D[One logical database on one node]
    D --> E[Cluster sums across primaries]
    D --> F[Replica may lag behind primary]
    A --> G[INFO keyspace section]
    G --> H[Keys expiring ratio and TTL stats]
    H --> I[Sampling draws from buckets]
    I --> J[Incremental rehash biases sample]
```
