---
title: "2026-11-29 - Redis - Learning Point 103"
tags:
  - learning
  - redis
created: 2026-11-29
---

# The Cost of a Miss: Cache Penetration, Null Caching, and Bloom Filters

## English

A cache is usually described by its hit rate, but the interesting failures live on the miss path. The ordinary miss is benign: the key is absent, you query the database, you populate the cache, done. The dangerous miss is the one that repeats forever — a request for an identifier that does not exist anywhere. Because there is nothing to cache, every such request goes straight through to the database, and Redis happily answers `nil` each time without ever absorbing the load. This is called cache penetration, and it is the mechanism behind a surprisingly large share of database outages: an attacker, a buggy crawler, or simply a client retrying a deleted record can generate unlimited traffic for keys that Redis can never help with.

The first defence is null caching: when the database confirms that an ID does not exist, store a sentinel value under that key with a short TTL, for example a hash field or the string `__NULL__` with sixty seconds of life. Now the second request for the same missing ID is a hit on the sentinel and never touches the database. The TTL is essential — without it, a record created later would be invisible behind a permanently negative cache entry. The trade-off is memory: an attacker cycling through random IDs can fill your cache with sentinels, so pair null caching with a rate limit or a short TTL rather than a long one.

The second defence is a probabilistic pre-filter. A Bloom filter is a compact bit array with several hash functions: you add every existing ID to it, and it can answer "definitely not present" or "possibly present". Because it never produces false negatives, you can reject requests for IDs it has never seen without consulting Redis or the database at all; the price is a tunable false-positive rate, which merely means some non-existent IDs slip through to the normal path. Redis exposes Bloom filters through the RedisBloom module (`BF.ADD`, `BF.EXISTS`, `BF.RESERVE`), and the filter costs roughly ten bits per element at a one-percent error rate — far cheaper than storing a sentinel for every possible ID. The catch is that deletions are not supported without counting variants, so Bloom filters suit append-mostly ID spaces.

A third, simpler layer is input validation. If your IDs are numeric and your application only issues IDs in a known range, rejecting obviously bogus values (negative numbers, strings, absurdly large integers) before they reach Redis removes a large fraction of penetration traffic for free. This is not a complete defence, but it is the cheapest one and it belongs first in the chain.

Put together, the pattern is layered: validate the shape of the input, consult a Bloom filter to reject impossible IDs, read Redis, and on a database miss write a short-lived sentinel. Each layer is cheap and each covers what the previous one cannot. The lesson generalises beyond Redis: a cache protects you from repeated work, not from requests that have no work to reuse — and those requests are exactly what an adversary will send.

## 中文

人們談論快取通常只看命中率，但真正有趣的故障都發生在未命中的路徑上。普通的未命中是良性的：鍵不存在，你查資料庫，回填快取，完事。危險的未命中是那種會永遠重複的 —— 對一個到處都不存在的識別碼的請求。因為根本沒有東西可以快取，每一個這類請求都直接穿透到資料庫，而 Redis 每次都愉快地回 `nil`，從不吸收任何負載。這叫做快取穿透，而它正是相當大比例資料庫故障背後的機制：攻擊者、有 bug 的爬蟲，或者單純重試一筆已刪除記錄的客戶端，都能為 Redis 永遠幫不上忙的鍵產生無限流量。

第一道防線是空值快取：當資料庫確認某個 ID 不存在時，就在該鍵下存一個哨兵值並設定短 TTL，例如一個 hash 欄位，或字串 `__NULL__` 存活六十秒。現在同一個不存在 ID 的第二個請求就命中了哨兵，永遠不會碰到資料庫。TTL 至關重要 —— 沒有它，之後才建立的記錄會被一個永久性的否定快取條目擋住而不可見。代價是記憶體：攻擊者輪流使用隨機 ID 可以把你的快取塞滿哨兵，所以空值快取要配搭速率限制，或用短 TTL 而非長 TTL。

第二道防線是機率式前置過濾器。布隆過濾器（Bloom filter）是一個緊湊的位元陣列加數個雜湊函數：你把所有存在的 ID 加進去，它能回答「肯定不存在」或「可能存在」。因為它永遠不會產生偽陰性，你可以完全不查 Redis 或資料庫，就直接拒絕它從未見過的 ID；代價是一個可調的偽陽性率，意思只是部分不存在的 ID 會溜進正常路徑。Redis 透過 RedisBloom 模組提供布隆過濾器（`BF.ADD`、`BF.EXISTS`、`BF.RESERVE`），在百分之一的錯誤率下，每個元素大約只花十個位元 —— 遠比為每個可能的 ID 存一個哨兵便宜。問題在於它不支援刪除（除非用計數變體），所以布隆過濾器適合以新增為主的 ID 空間。

第三道、也是更簡單的一層，是輸入驗證。如果你的 ID 是數字、而應用只會發出已知範圍內的 ID，那麼在它們到達 Redis 之前就拒絕明顯荒謬的值（負數、字串、大得離譜的整數），就能免費移除一大截穿透流量。這不是完整的防禦，但它是成本最低的一道，應該排在鏈條最前面。

合起來看，這個模式是分層的：驗證輸入的形狀、查布隆過濾器拒絕不可能的 ID、讀 Redis、在資料庫未命中時寫入短命的哨兵。每一層都便宜，每一層都補上上一層的缺口。這個教訓可以推廣到 Redis 之外：快取保護你免於重複的工作，而不是免於那些根本沒有工作可重複的請求 —— 而那些請求，恰恰是對手會送來的。

## Key Takeaway

Cache penetration is the miss path that never stops missing; defend it with input validation, a Bloom filter for impossible IDs, and short-lived null sentinels.

## Related Concepts
- Bloom filters and probabilistic membership
- Cache stampede and hot keys

## Diagram
```mermaid
flowchart TD
    A[Request for ID] --> B[Bloom filter check]
    B -->|definitely absent| C[Reject early]
    B -->|possibly present| D[Redis lookup]
    D -->|hit| E[Return cached value]
    D -->|miss| F[Query database]
    F -->|found| G[Populate cache]
    F -->|not found| H[Null cache sentinel short TTL]
    G --> E
    H --> E
```
