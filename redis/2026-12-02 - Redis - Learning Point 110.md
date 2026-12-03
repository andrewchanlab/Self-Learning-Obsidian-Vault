---
title: "2026-12-02 - Redis - Learning Point 110"
tags:
  - learning
  - redis
created: 2026-12-02
---

# Searching Without SCAN: The RediSearch Module and Secondary Indexes

## English

Core Redis is a key-value store with rich value types, but it has no concept of a secondary index. If you want to find all users whose city is "Osaka" and whose age is over thirty, plain Redis gives you no way to ask that question except to walk the whole keyspace with SCAN and filter client-side, which is O(n) and hopeless at scale. The RediSearch module, bundled in Redis Stack and available as a loadable module for open-source Redis, fills exactly this gap by maintaining inverted indexes alongside your hashes and JSON documents.

The mental model is a search engine embedded in the same process as your data. You declare an index over a set of keys matching a prefix, for example FT.CREATE idx ON HASH PREFIX 1 user: SCHEMA city TAG age NUMERIC. From that moment, every HSET against a key starting with user: is intercepted and the index is updated incrementally, in the same single-threaded event loop that applies the write. There is no separate indexing job, no eventual consistency window, and no dual-write problem where the index and the data disagree. The cost is paid at write time: each indexed field adds a small amount of work and memory per write.

Queries are expressed in a small search syntax. FT.SEARCH idx "@city:{Osaka} @age:[30 +inf]" returns matching documents, and you can sort, paginate with LIMIT, project specific fields with RETURN, and ask for total counts. Because the index is inverted, the query cost scales with the number of matching documents rather than the total dataset size, which is the whole point. Fields can be TEXT for tokenised full-text search with stemming and fuzzy matching, TAG for exact-match categorical values, NUMERIC for range filters, GEO for radius queries, and VECTOR for approximate nearest-neighbour search over embeddings.

The trade-offs are real. RediSearch indexes live in RAM, so a large text index can rival or exceed the size of the underlying data; TEXT indexes with stemming are the most expensive per byte. Index definitions are not part of the core RDB format in the same way, so you need to think about how indexes are recreated on restart or failover, typically by declaring them at startup or using persistence features the module provides. And because the module is not part of the core server, its version is tied to the Redis Stack release, not to your Redis version, which matters when you plan upgrades.

When should you reach for it? If your access pattern is "look up by key" you do not need it. If your access pattern is "find me the set of things matching these predicates, sorted and paginated," and you have been maintaining your own sorted sets and tag sets by hand to fake an index, RediSearch lets you delete all of that bookkeeping. It is not a replacement for a general-purpose search cluster when you need relevance tuning across billions of documents, but for millions of records that must be queried in single-digit milliseconds next to your cache, it is a genuinely different capability rather than a faster version of the same one.

## 中文

核心 Redis 係一個鍵值儲存，值嘅型別豐富，但佢完全冇二級索引嘅概念。如果你想搵出所有城市係「大阪」而且年齡超過三十歲嘅使用者，純 Redis 除咗用 SCAN 行遍整個 keyspace 再喺客戶端過濾之外，根本冇方法問呢條問題；而呢個做法係 O(n)，喺大規模之下冇得救。RediSearch 模組——喺 Redis Stack 中隨附，亦可以作為可載入模組用喺開源 Redis——正好填補呢個空缺，佢會喺你嘅 hash 同 JSON 檔案旁邊維護倒排索引。

心智模型係：一個搜尋引擎嵌入喺同你資料同一個程序入面。你對一批符合某個字首嘅 key 宣告一個索引，例如 FT.CREATE idx ON HASH PREFIX 1 user: SCHEMA city TAG age NUMERIC。由嗰一刻開始，每一個針對以 user: 開頭嘅 key 嘅 HSET 都會被攔截，索引會增量更新，而且係喺應用寫入嘅同一個單執行緒事件迴圈入面做。冇獨立嘅索引工作，冇最終一致性視窗，亦冇索引同資料唔一致嘅雙寫問題。代價喺寫入時支付：每個被索引嘅欄位，都會為每次寫入增加少量工作同記憶體。

查詢用一套細小嘅搜尋語法表達。FT.SEARCH idx "@city:{Osaka} @age:[30 +inf]" 會返回符合嘅檔案，你可以排序、用 LIMIT 分頁、用 RETURN 投射指定欄位，亦可以要求總數。因為索引係倒排嘅，查詢成本隨符合嘅檔案數量而增長，而唔係隨整個資料集大小增長，呢個正正就係重點。欄位可以係 TEXT，用嚟做有詞幹化同模糊匹配嘅分詞全文搜尋；TAG，用嚟做精確匹配嘅分類值；NUMERIC，用嚟做範圍過濾；GEO，用嚟做半徑查詢；以及 VECTOR，用嚟對嵌入向量做近似最近鄰搜尋。

取捨係真實存在嘅。RediSearch 索引住喺 RAM 度，所以一個大型文字索引可以同底層資料一樣大，甚至更大；有詞幹化嘅 TEXT 索引每位元組成本最高。索引定義唔似核心 RDB 格式咁樣係其中一部分，所以你要考慮重啟或者 failover 之後索引點樣重建，通常係喺啟動時宣告，或者用模組提供嘅持久化功能。而且因為模組唔屬於核心伺服器，佢嘅版本係繫結 Redis Stack 嘅發行版本，而唔係你嘅 Redis 版本，呢點喺你規劃升級時好重要。

幾時應該用佢？如果你嘅存取模式係「按 key 查詢」，你唔需要佢。如果你嘅存取模式係「搵出符合呢啲條件、已排序、已分頁嘅一批嘢」，而你又一直手工維護自己嘅 sorted set 同 tag set 去模擬索引，RediSearch 可以俾你刪走所有呢啲簿記工作。當你需要喺幾十億份檔案上做相關性調校嗰陣，佢唔係通用搜尋叢集嘅替代品；但對於幾百萬筆、必須喺你嘅快取旁邊以單位數毫秒查詢嘅記錄嚟講，佢係一種真正唔同嘅能力，而唔係同一種能力嘅加速版。

## Key Takeaway

RediSearch adds an in-process inverted index so that predicate queries cost the size of the result rather than the size of the dataset, paying for it in write-time work and RAM rather than client-side SCAN loops.

## Related Concepts
- SCAN and Cursor Iteration
- Data Modeling as the Real Performance Lever

## Diagram
```mermaid
flowchart TD
    A[Client HSET user key] --> B[Redis event loop]
    B --> C[Store hash data]
    B --> D[RediSearch intercepts write]
    D --> E[Update inverted index]
    F[Client FT SEARCH query] --> G[RediSearch query engine]
    E --> G
    G --> H[Return matching docs]
```
