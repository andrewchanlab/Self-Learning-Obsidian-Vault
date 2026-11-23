---
title: "2026-11-23 - Redis - Learning Point 81"
tags:
  - learning
  - redis
created: 2026-11-23
---

# Data Types and the Type Command: What a Key Really Holds

## English

Every Redis key is bound to exactly one logical type — string, list, set, sorted set, hash, stream, or one of the specialized types like HyperLogLog and geospatial indexes — and the TYPE command returns that label as a plain string. This sounds trivial until you realize the label is the contract that decides which commands will work. Calling LPUSH on a key holding a string does not silently reinterpret the bytes; it returns a WRONGTYPE error, and that error is your first and cheapest debugging signal when a shared keyspace starts misbehaving. The type is stored in the key's metadata, not inferred from the value at call time, which is why a key with an empty list still reports list even though it holds no elements.

The subtle part is that the logical type and the physical encoding are two different layers. A hash with only a few small fields is stored as a compact listpack; grow it past a threshold and Redis converts it to a hashtable, changing both memory use and the cost of individual operations. OBJECT ENCODING reveals the physical layer, while TYPE reveals the logical one. Confusing the two leads to bad conclusions: people see a hash and assume O(1) field access, but a small listpack hash is actually a linear scan over a few dozen entries — fast in absolute terms, but not the same shape of cost.

Type also governs what happens on expiry and eviction. When a key is evicted, the whole value goes with it, no matter how many elements it contains. A single hash holding a million fields is one eviction candidate, so evicting it frees a huge amount of memory at once and can spike latency as the allocator reclaims it. Splitting that hash into many smaller keys changes the granularity of eviction, which is a design decision disguised as a data-modeling decision.

A practical habit: when you inherit a Redis instance you did not build, run a SCAN over the keyspace in small batches, call TYPE on a sample, and group by prefix. You will quickly see whether sessions are strings or hashes, whether queues are lists or streams, and whether anyone is quietly storing JSON blobs as strings and parsing them client-side. That last pattern is legitimate but worth knowing about, because it moves all query logic out of Redis and into your application.

Finally, remember that types are not convertible in place. There is no command that turns a string into a list; you must read, delete, and rewrite. Migrations that change a key's type need a careful two-phase approach, usually writing to a new key name and switching readers over, because a WRONGTYPE error in production is a hard failure, not a warning.

## 中文

每一個 Redis 鍵都只會繫結一種邏輯型別——string、list、set、sorted set、hash、stream，或者 HyperLogLog、地理空間索引等專門型別——而 TYPE 指令會以純字串形式回傳該標籤。這聽起來很瑣碎，但這個標籤其實就是決定哪些指令可用的契約。對一個存放字串的鍵呼叫 LPUSH，Redis 不會悄悄重新詮釋那些位元組，而是回傳 WRONGTYPE 錯誤；當共享的鍵空間開始出問題時，這個錯誤就是你最早、也最便宜的除錯訊號。型別儲存在鍵的中繼資料裡，而不是在呼叫時從值推斷出來，所以一個空 list 的鍵仍然回報 list，即使它一個元素也沒有。

微妙之處在於，邏輯型別與實體編碼是兩個不同的層次。一個只有少量小欄位的 hash 會以緊湊的 listpack 儲存；一旦超過門檻，Redis 就把它轉成 hashtable，同時改變記憶體用量與單一操作的代價。OBJECT ENCODING 揭露實體層，TYPE 揭露邏輯層。把兩者混為一談會得出錯誤結論：有人看到 hash 就假設欄位存取是 O(1)，但小型 listpack hash 其實是對幾十個專案做線性掃描——絕對速度上很快，但成本形狀並不相同。

型別也決定過期與淘汰時會發生什麼。鍵被淘汰時，整個值會一併消失，不論裡面有多少元素。一個裝著一百萬個欄位的 hash 只是一個淘汰候選，所以淘汰它會一次釋放大量記憶體，並可能在配置器回收時造成延遲尖峰。把那個 hash 拆成許多較小的鍵，會改變淘汰的粒度——這是一個偽裝成資料建模決策的設計決策。

一個實用習慣：當你接手一個不是自己建立的 Redis 例項，用小批次 SCAN 掃過鍵空間，對樣本呼叫 TYPE，再依字首分組。你很快就能看出 session 是字串還是 hash、佇列是 list 還是 stream，以及有沒有人悄悄把 JSON blob 存成字串再在客戶端解析。最後這個模式本身合理，但值得知道，因為它把所有查詢邏輯搬出 Redis、搬進你的應用程式。

最後要記住，型別不能在原地轉換。沒有任何指令能把字串變成 list；你必須讀取、刪除、重寫。改變鍵型別的遷移需要謹慎的兩階段做法，通常是寫到新的鍵名再切換讀取者，因為在生產環境中 WRONGTYPE 錯誤是硬性失敗，不是警告。

## Key Takeaway

A key's type is a stored contract, not an inference, so TYPE tells you which commands are legal and OBJECT ENCODING tells you what it costs.

## Related Concepts
- OBJECT ENCODING and the Hidden Conversions That Change Memory and Speed
- Data Modeling as the Real Performance Lever: Choosing Between Hash, ZSet, and Stream

## Diagram
```mermaid
flowchart TD
    A[Client sends command] --> B[Redis looks up key metadata]
    B --> C[TYPE returns logical label]
    C --> D{Command matches type}
    D -->|Yes| E[Execute operation]
    D -->|No| F[WRONGTYPE error]
    E --> G[OBJECT ENCODING shows physical layer]
    G --> H[Encoding may convert on growth]
    H --> I[Eviction removes whole value]
```
