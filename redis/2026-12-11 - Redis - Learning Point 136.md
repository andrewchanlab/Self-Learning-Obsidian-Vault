---
title: "2026-12-11 - Redis - Learning Point 136"
tags:
  - learning
  - redis
created: 2026-12-11
---

# The Memory Allocator as a Design Partner: Why Redis Counts Bytes You Did Not Ask For

## English

Redis does not call malloc and free for every key. It uses a general-purpose allocator — jemalloc by default on Linux, with libc malloc available as an alternative at build time — and that choice shapes what your data actually costs. jemalloc organises memory into size classes: a request for 48 bytes might be served from a 64-byte bin, and the difference is invisible to you but very real to the operating system. This is why a dataset whose logical size you compute by hand can occupy noticeably more resident memory, and why the same data can cost different amounts across Redis versions or builds.

Each key in Redis is not just the bytes of the string. It is an robj — the object header — which records a type, an encoding, and a reference count, plus a pointer to the actual data. A short string value may be stored as an embstr (a single allocation combining header and string) up to a version-dependent length limit, and as a raw string (two allocations) beyond it. A small hash or sorted set may be stored as a compact listpack until it crosses a configured threshold, at which point it is converted to a hash table or skiplist and its memory footprint jumps. These encoding decisions are not trivia; they are the difference between a hundred megabytes and three hundred.

Expiry adds another layer. Every key with a TTL also has an entry in the expires dictionary, which costs a dictionary entry, a pointer, and the 8-byte timestamp itself. If you set TTLs on millions of small keys, that bookkeeping can be a substantial fraction of the total. Similarly, the keyspace dictionary itself must maintain load factor; as it grows, it rehashes incrementally, and during a rehash two tables exist at once, temporarily raising memory use.

Fragmentation is the other half of the story. When you delete keys, the allocator often keeps the freed pages mapped to the process rather than returning them to the kernel, because returning memory is expensive and the space will likely be needed again. As a result, used_memory (what Redis thinks it is holding) and used_memory_rss (what the OS has actually given the process) can diverge significantly. The ratio between them, reported in INFO memory as mem_fragmentation_ratio, is a health signal: well above 1 suggests fragmentation, and below 1 suggests the OS has swapped pages out, which is catastrophic for a latency-sensitive store.

ACTIVE DEFRAG, when enabled, asks the allocator to move live allocations into contiguous regions so freed pages can be released. It costs CPU and should be used deliberately. The practical lesson is to treat memory as a physical resource with allocator-level overhead, not an abstract count of bytes: measure with MEMORY USAGE on representative keys, watch the fragmentation ratio, and remember that every key pays for its header, its dictionary slot, and its allocator rounding before it stores a single byte of your data.

## 中文

Redis 不會為每一個鍵呼叫 malloc 與 free。它使用一個通用配置器——在 Linux 上預設是 jemalloc，編譯時亦可選用 libc malloc——而這個選擇塑造了你的資料實際要花多少記憶體。jemalloc 把記憶體組織成大小級別（size class）：一個 48 bytes 的請求可能由 64 bytes 的 bin 提供，差額你看不見，但對作業系統來說非常真實。這就是為何你手算出來的邏輯大小，與實際的 resident memory 可以明顯不同，也是為何同樣的資料在不同 Redis 版本或編譯版本上，成本可以不一樣。

Redis 中的每個鍵並不只是字串的位元組。它是一個 robj——物件標頭——記錄了型別、編碼方式、參考計數，以及一個指向實際資料的指標。一個短字串值可能會以 embstr 儲存（把標頭與字串合併成單一配置），直到某個版本相關的長度上限；超過之後就變成 raw string（兩次配置）。一個小型 hash 或 sorted set 可能會以緊湊的 listpack 儲存，直到超過某個配置門檻，屆時就會轉換成雜湊表或 skiplist，記憶體佔用隨即跳升。這些編碼決策不是冷知識；它們就是一百 MB 與三百 MB 之間的差別。

到期機制再加一層。每個有 TTL 的鍵，在 expires 字典中亦有一筆記錄，成本是一個字典條目、一個指標，以及 8 bytes 的時間戳本身。如果你在數百萬個小鍵上設定 TTL，這些簿記開支可以是總量的一個可觀比例。同樣地，keyspace 字典本身必須維持 load factor；隨著它增長，它會漸進式 rehash，而 rehash 期間會同時存在兩張表，暫時推高記憶體使用。

碎片化是故事的另一半。當你刪除鍵時，配置器往往會保留已釋放的頁面並繼續映射到行程，而不是歸還給核心，因為歸還記憶體代價高，而這些空間很可能很快又會用到。結果是，used_memory（Redis 認為自己持有的量）與 used_memory_rss（作業系統實際給予行程的量）可以相差很遠。兩者的比例在 INFO memory 中以 mem_fragmentation_ratio 報告，是一個健康訊號：遠高於 1 表示碎片化，低於 1 則表示作業系統已把頁面換出（swap），對延遲敏感的儲存來說是災難。

啟用 ACTIVE DEFRAG 時，它會要求配置器把存活的配置搬移到連續區域，好讓已釋放的頁面可以歸還。它會消耗 CPU，應該有意識地使用。實用的教訓是：把記憶體視為一種有配置器層級開銷的實體資源，而不是抽象位元組數——用 MEMORY USAGE 量度具代表性的鍵、留意碎片比例，並記住每個鍵在儲存你資料的第一個位元組之前，已經要為標頭、字典槽位與配置器進位付費。

## Key Takeaway

Redis memory cost is allocator-shaped: every key pays for its object header, dictionary slot, expiry entry, and size-class rounding before it stores any of your bytes.

## Related Concepts
- jemalloc size classes and fragmentation ratio
- OBJECT ENCODING and listpack-to-hashtable conversion

## Diagram
```mermaid
flowchart TD
    A[Redis key write] --> B[allocator request]
    B --> C[jemalloc size class]
    C --> D[bin may be larger]
    D --> E[resident memory grows]
    A --> F[object header and encoding]
    F --> G[expires dictionary entry]
    G --> H[fragmentation and rehash]
```
