---
title: "2026-11-27 - Redis - Learning Point 96"
tags:
  - learning
  - redis
created: 2026-11-27
---

# The Redis Object Cache and the Cost of a Lookup

## English

Every Redis key lives in a hash table called the main dictionary, and every lookup pays for a hash computation, a bucket probe, and a pointer chase before you get to the actual value. Understanding this chain explains why a GET on a tiny string and a GET on a 10 MB string both cost one round trip but wildly different server time. The hash table stores pointers to robj structures — the internal object wrapper that records the type, encoding, reference count, and (for strings) a precomputed length. So when you call GET, Redis hashes the key name with a seeded hash function (SipHash by default, chosen to resist hash-flooding attacks), finds the bucket, walks any collision chain, and then reads the object.

String objects have their own subtlety. Small strings can be shared: Redis preallocates shared objects for integers 0 through 9999, so INCR-heavy counters pointing at those values point at the same memory. Larger strings get allocated per object with an sdshdr header that stores the length and free space, so STRLEN is O(1) rather than a scan. This is also why APPEND and SETRANGE are cheap: there is spare capacity in the header to grow into before a realloc is needed.

The hash table itself grows by rehashing. When the load factor crosses a threshold (roughly one entry per bucket, or five during a fork), Redis allocates a second table and incrementally migrates buckets — a handful per operation — so that no single command stalls the server. During this rehash window, every lookup checks both tables. This is why memory and CPU can both look elevated for a while after a big import, and why a bulk load followed by a spike in latency is normal rather than a bug.

The practical lesson is that key names are not free. A 200-byte key name costs 200 bytes per key plus the object header plus the pointer in the bucket, and it also costs hash time. In a dataset with 50 million keys, shortening a key name from 60 characters to 20 characters can save a gigabyte of RAM before you touch the values. This is why production naming conventions tend to be terse prefixes like `u:1234:sess` rather than `user:1234:session:data`.

Finally, the dictionary is per-database, and Redis ships with 16 databases by default. Each SELECT switches which dictionary you are reading from, but all of them live in the same process and the same memory budget. Understanding that a lookup is a hash-table probe and not a file seek is the mental model that makes the rest of Redis's performance claims legible.

## 中文

每一個 Redis 鍵都住在一個叫主字典（main dictionary）的雜湊表裡，每一次查詢都要付出雜湊計算、桶探測、指標追逐這幾步，才會拿到真正的值。理解這條鏈路，就明白為何對一個極小的字串做 GET 和對一個 10 MB 的字串做 GET，網路往返都只有一次，但伺服器端的耗時可以差天共地。雜湊表裡存的是指向 robj 結構的指標——那是內部的物件包裝，記錄了型別、編碼、引用計數，字串還會預先算好長度。所以當你呼叫 GET，Redis 會用帶種子的雜湊函式（預設是 SipHash，選它是為了抵抗雜湊洪水攻擊）把鍵名雜湊，找到對應的桶，走過碰撞鏈，然後才讀到物件。

字串物件本身也有細節。細小的字串可以共享：Redis 會為 0 到 9999 的整數預先建立共享物件，所以大量指向這些值的計數器其實指向同一塊記憶體。較大的字串則每個物件各自配置，前面帶一個 sdshdr 標頭記錄長度與剩餘空間，所以 STRLEN 是 O(1) 而不是要掃描。這也是 APPEND 與 SETRANGE 便宜的原因：標頭裡有預留空間，未必要立刻重新配置。

雜湊表本身靠 rehash 長大。當負載因子超過門檻（大約每桶一個條目，或在 fork 期間放寬到五個），Redis 會配置第二張表，然後逐步遷移桶——每次操作搬一點點——確保沒有單一命令會卡住伺服器。在這段 rehash 視窗內，每次查詢都要查兩張表。這就是為何大量匯入資料之後，記憶體和 CPU 都會看起來偏高，也解釋了為何「先灌資料、再看到延遲尖峰」是正常現象而非程式錯誤。

實務上的教訓是：鍵名不是免費的。一個 200 位元組的鍵名，每個鍵就多花 200 位元組，再加上物件標頭和桶裡的指標，還要多花雜湊時間。在五千萬個鍵的資料集裡，把鍵名由 60 字元縮短到 20 字元，在還未計值本身之前就可以省下一 GB 記憶體。這正是生產環境的命名慣例傾向用精簡字首，例如 `u:1234:sess` 而不是 `user:1234:session:data`。

最後，字典是每個資料庫各自一份，而 Redis 預設有 16 個資料庫。每次 SELECT 只是切換你在讀哪一本字典，但它們全部住在同一個程序、同一個記憶體預算之內。把「查詢就是一次雜湊表探測，而不是一次檔案搜尋」這個心智模型建立起來，Redis 其餘關於效能的說法就都變得可理解了。

## Key Takeaway

A Redis lookup is a hash-table probe over pointers, so key naming and object encoding directly shape memory and CPU cost.

## Related Concepts
- Hash table rehashing
- Redis object encoding

## Diagram
```mermaid
flowchart TD
    A[Client sends GET key] --> B[Hash key with SipHash]
    B --> C[Probe bucket in main dictionary]
    C --> D[Walk collision chain]
    D --> E[Follow pointer to robj]
    E --> F[Read type and encoding]
    F --> G[Return string value]
    C --> H[Check second table during rehash]
```
