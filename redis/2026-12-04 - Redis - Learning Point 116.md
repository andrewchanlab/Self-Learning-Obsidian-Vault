---
title: "2026-12-04 - Redis - Learning Point 116"
tags:
  - learning
  - redis
created: 2026-12-04
---

# Keyspace Design at Scale: Why the Colon Separator and Cardinality Matter

## English

Every Redis key is a binary-safe string, and you can name it anything. But the name you choose has real consequences for memory, for how you can query, and for how the keyspace behaves under pressure. The near-universal convention is colon-separated namespaces, such as user:1001:profile or order:2024:05:17:8842. The colons are purely a human convention — Redis does not interpret them — but they give you a readable hierarchy, make SCAN patterns like user:* meaningful, and let you reason about which keys belong together.

The deeper issue is cardinality: how many distinct keys exist, and how many fields each key holds. A design that creates one key per user per day per event type can explode into billions of keys, each carrying the per-key object header overhead — the metadata Redis stores before the value itself. A design that packs the same data into a hash per user with one field per day keeps the key count small and lets you expire or delete the whole structure at once, but it makes per-field expiry harder and concentrates hot data on a single key.

Key names also cost memory directly. Every byte of the key is stored, so a 60-byte key repeated across ten million keys is roughly 600 MB of key names alone. Short but still readable prefixes, and avoiding redundant segments, can save real memory at scale. The empty key is legal but almost always a bug, and keys that hold nothing — empty hashes, empty sets — still occupy space until Redis removes them.

Cardinality also interacts with eviction and cluster sharding. Eviction samples keys and picks victims; a huge number of tiny keys means more samples to find a good victim, and more overhead per byte of useful data. In Redis Cluster, keys are mapped to hash slots by a hash of the full key name, so a naming scheme that concentrates related keys under one prefix does not automatically co-locate them — you need hash tags like {user:1001}:profile to force related keys into the same slot.

Finally, key design should reflect access patterns. If you frequently need all of a user's sessions, a set or hash per user is natural; if you need to expire individual items independently, separate keys with individual TTLs are simpler. The colon convention is not decoration — it is a contract between your application and your future self about how to find, scan, and clean up data. Design it deliberately, and document it, before the keyspace has ten million entries and renaming becomes a migration project.

## 中文

每個 Redis 鍵都是一個二進位安全的字串，你可以隨便命名。但你選的名字對記憶體、對你能怎麼查詢、對鍵空間在高壓下的行為都有真實後果。幾乎通用的慣例是用冒號分隔的命名空間，例如 user:1001:profile 或 order:2024:05:17:8842。冒號純粹是人類的慣例——Redis 不會解讀它們——但它們給你一個可讀的階層、讓 user:* 這類 SCAN 模式有意義，也讓你思考哪些鍵是屬於同一組的。

更深的問題是基數（cardinality）：存在多少個不同的鍵，以及每個鍵裝多少個欄位。一個「每個使用者、每天、每種事件型別各一個鍵」的設計，可能爆炸成幾十億個鍵，每個鍵都背負著每個鍵的物件標頭開銷——也就是 Redis 在值本身之前儲存的中繼資料。把同樣的資料塞進「每個使用者一個雜湊、每天一個欄位」的設計，鍵的數量就小得多，而且可以一次過期或刪除整個結構，但這讓逐欄位過期變難，也把熱資料集中在單一個鍵上。

鍵名本身也直接花記憶體。鍵的每一個位元組都會被儲存，所以一個 60 位元組的鍵重複一千萬次，光鍵名就大約 600 MB。短但仍然可讀的前綴、避免多餘的區段，在大規模下能省下真實的記憶體。空鍵是合法的，但幾乎總是 bug；而什麼都不裝的鍵——空的雜湊、空的集合——在被 Redis 移除之前仍然佔空間。

基數也跟淘汰和叢集分片互動。淘汰會抽樣鍵來挑受害者；大量的小鍵意味著要抽更多樣才能找到好的受害者，而且每單位有用資料的額外開銷更高。在 Redis Cluster 裡，鍵是依完整鍵名的雜湊對應到雜湊槽，所以一個把相關鍵集中在同一前綴下的命名方案，不會自動把它們放在一起——你需要像 {user:1001}:profile 這樣的雜湊標籤，才能強迫相關的鍵進到同一個槽。

最後，鍵的設計應該反映存取模式。如果你經常需要某個使用者的所有 session，每個使用者一個集合或雜湊就很自然；如果你需要獨立地讓個別項目過期，各自帶 TTL 的獨立鍵比較簡單。冒號慣例不是裝飾——它是你的應用程式和未來的你之間的一份契約，關於如何尋找、掃描和清理資料。在鍵空間只有一千萬筆、改名變成一個遷移專案之前，刻意設計它，並把它寫成文件。

## Key Takeaway

Key names cost memory byte-for-byte and shape how you scan, expire, and shard, so treat the colon-separated convention as a deliberate design contract.

## Related Concepts
- Hash slot mapping in Redis Cluster
- Memory overhead per key

## Diagram
```mermaid
flowchart TD
    A[Key Name String] --> B[Colon Separated Namespace]
    A --> C[Key Bytes Stored In Memory]
    B --> D[Readable Hierarchy]
    B --> E[SCAN Pattern Queries]
    C --> F[Memory Cost Per Key]
    A --> G[Cardinality Of Keyspace]
    G --> H[Eviction And Sharding Pressure]
```
