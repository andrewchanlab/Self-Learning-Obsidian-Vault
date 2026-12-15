---
title: "2026-12-14 - Redis - Learning Point 145"
tags:
  - learning
  - redis
created: 2026-12-14
---

# The Cost of a Key: Overhead Beyond Your Value

## English

When you store a small value in Redis, the bytes you count are not the bytes Redis uses. Every key is a robj (Redis object) with a type, an encoding, a reference count, and a pointer, and every key also lives inside a hash table entry that carries its own pointer and metadata. On 64-bit builds, a single small string value can easily consume 50 to 100 bytes of overhead before your payload is counted. Multiply that by millions of keys and the gap between "my data is 200 MB" and RSS (resident set size) of 500 MB becomes obvious.

A second layer is the allocator. Redis uses jemalloc by default, which rounds allocations into size classes. A 40-byte value might be rounded up to a 48-byte or 64-byte slot, and the allocator's own bookkeeping adds a few bytes per allocation. This is why OBJECT ENCODING and MEMORY USAGE commands exist: they let you see what Redis actually charges for a key, including the value and the key name, rather than guessing.

A third layer is encoding thresholds. Small hashes, lists, sets, and sorted sets are stored in compact encodings (listpack or intset) that pack many elements into one allocation. When a collection crosses a configured threshold, such as hash-max-listpack-entries or set-max-intset-entries, Redis converts it to a full hash table or skiplist, and memory can jump sharply. One extra field can silently double a hash's footprint, which is why monitoring OBJECT ENCODING on hot keys is worth the effort.

A fourth layer is fragmentation. When keys are deleted, jemalloc may not return pages to the operating system immediately, so used_memory (what Redis thinks it owns) and used_memory_rss (what the OS has given the process) can diverge. The ratio between them, visible in INFO memory as mem_fragmentation_ratio, tells you whether you are paying for memory you cannot use. An active defragmentation feature exists in modern Redis, but it costs CPU and should be enabled deliberately.

The practical takeaway is to budget memory per key, not per value. A rough rule of thumb for small string keys is that the true cost is several times the payload. For large collections, measure with MEMORY USAGE (per key) and MEMORY STATS (per server) rather than extrapolating. There is no MEMORY SAMPLES command; the MEMORY container's subcommands are USAGE, DOCTOR, STATS, PURGE, MALLOC-STATS and HELP. And when you design keys, prefer fewer keys holding more fields (hashes) over many tiny keys when the access pattern allows, because the per-key overhead is often the dominant cost at scale.

## 中文

當你在 Redis 儲存一個小值時，你計算的位元組並不是 Redis 實際使用的位元組。每個鍵都是一個 robj（Redis 物件），帶有 type、encoding、引用計數與指標；每個鍵也存在於一個 hash table 條目中，該條目本身也攜帶指標與中介資料。在 64 位元版本上，一個小字串值在計算你的酬載之前，很容易就消耗 50 到 100 位元組的額外開銷。乘以數百萬個鍵，「我的資料只有 200 MB」與 RSS（resident set size，常駐記憶體大小）500 MB 之間的差距就顯而易見。

第二層是配置器。Redis 預設使用 jemalloc，它會把配置四捨五入到大小類別。一個 40 位元組的值可能被進位到 48 或 64 位元組的槽位，而配置器自身的記帳又會為每次配置增加幾個位元組。這就是 OBJECT ENCODING 與 MEMORY USAGE 指令存在的原因：它們讓你看到 Redis 對某個鍵實際收取多少記憶體（包括值與鍵名），而不是憑猜測。

第三層是編碼閾值。小的 hash、list、set 與 sorted set 會以緊湊編碼（listpack 或 intset）儲存，把許多元素打包進單一配置。當集合超過設定的閾值，例如 hash-max-listpack-entries 或 set-max-intset-entries，Redis 就會將它轉換為完整的 hash table 或 skiplist，記憶體可能突然暴增。多加一個欄位就可能讓 hash 的足跡悄悄翻倍，這就是為何值得對熱門鍵監控 OBJECT ENCODING。

第四層是記憶體碎裂。當鍵被刪除時，jemalloc 未必會立刻把頁面還給作業系統，因此 used_memory（Redis 認為自己擁有的）與 used_memory_rss（作業系統實際給該程序的）可能出現落差。兩者的比率可在 INFO memory 的 mem_fragmentation_ratio 看到，它告訴你是否在為用不到的記憶體付費。現代 Redis 有主動碎片整理功能，但會消耗 CPU，應刻意啟用。

實務上的結論是：要按鍵、而不是按值來編列記憶體預算。對小型字串鍵，粗略經驗法則是真實成本是酬載的數倍。對大型集合，應以 MEMORY USAGE（逐個鍵）與 MEMORY STATS（整台伺服器）實測，而不是外推。MEMORY 容器並無 SAMPLES 這個子指令，它的子指令是 USAGE、DOCTOR、STATS、PURGE、MALLOC-STATS 與 HELP。設計鍵時，若存取模式允許，寧可少數鍵承載多個欄位（hash），也不要許多極小的鍵，因為在規模化時，每個鍵的額外開銷往往才是主導成本。

## Key Takeaway

Redis charges memory per key, not per value, so overhead from object headers, allocator rounding, encodings, and fragmentation can multiply your apparent dataset size several times over.

## Related Concepts
- jemalloc size classes
- OBJECT ENCODING and listpack thresholds

## Diagram
```mermaid
flowchart TD
    A[Small Value Stored] --> B[Redis Object Overhead]
    B --> C[Hash Table Entry Overhead]
    C --> D[jemalloc Size Class Rounding]
    D --> E[Allocator Bookkeeping]
    E --> F[Encoding Threshold Conversion]
    F --> G[Fragmentation Used vs RSS]
    G --> H[Gap Between Data and Memory]
```
