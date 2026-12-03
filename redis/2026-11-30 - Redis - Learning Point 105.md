---
title: "2026-11-30 - Redis - Learning Point 105"
tags:
  - learning
  - redis
created: 2026-11-30
---

# Memory Preallocation and the jemalloc Size-Class System

## English

When you store a value in Redis, you rarely get exactly the number of bytes you asked for. Redis delegates raw allocation to a memory allocator — by default jemalloc, a library originally written for FreeBSD — which carves memory into fixed size classes such as 8, 16, 32, 48, 64, 80, 96, 112, 128 bytes and so on up through larger buckets. Ask for 100 bytes and you may be handed a 112-byte slab slot. That slack is called internal fragmentation: memory that is allocated to your key but unused by your data. It is one reason a dataset that looks like 100 MB in your application's accounting can show up as 130 MB or more in INFO memory.

The size classes are not arbitrary. jemalloc keeps them dense at small sizes, where most Redis objects live, so the relative waste stays small — a 5-byte string might occupy 8 or 16 bytes, which sounds terrible in percentage terms but is trivial in absolute terms. The problem compounds with many small keys: each key carries an object header, an SDS (simple dynamic string) header, a pointer in the main dictionary, and possibly an entry in an expires dictionary. So a key holding the single character "1" can easily cost 60 to 100 bytes of real RAM. This is why storing millions of tiny keys is dramatically more expensive than packing the same data into a few hashes.

jemalloc also organises memory into arenas and per-thread caches (tcache). When a thread frees an object, the memory often goes back to that thread's cache rather than to the operating system, which is fast but means RSS (resident set size, the physical memory the OS has given the process) does not shrink immediately after you delete keys. This is normal and not a leak. It is also why MEMORY PURGE exists — it asks jemalloc to release free pages back to the OS, though on most Linux systems it is rarely needed because the allocator returns memory in bulk when whole runs of pages become free.

A practical consequence: the allocator you build Redis against changes your memory profile. Building with the libc allocator (glibc malloc) instead of jemalloc typically increases fragmentation, especially under workloads that allocate and free many different sizes. You can inspect the current situation with INFO memory, which reports used_memory (what Redis thinks it allocated), used_memory_rss (what the OS actually gave the process), and mem_fragmentation_ratio, the ratio between them. A ratio slightly above 1 is normal; far above 1 suggests fragmentation, and below 1 suggests the OS has swapped part of the process out, which is catastrophic for latency.

Finally, active defragmentation exists as a mitigation. When enabled with activedefrag yes, Redis periodically moves objects to new addresses so that scattered free space can be consolidated, at the cost of some CPU. It is not free and not always necessary, but it is the tool of last resort when fragmentation ratio climbs and you cannot restart. Understanding the allocator turns mysterious memory numbers into an explainable budget.

## 中文

當你把一個值存入 Redis，你很少會拿到剛好你要求的那麼多位元組。Redis 把原始記憶體分配交給記憶體配置器（allocator）——預設是 jemalloc，一個原本為 FreeBSD 寫的函式庫——它把記憶體切成固定的大小等級（size class），例如 8、16、32、48、64、80、96、112、128 位元組，再往上到更大的桶。你要求 100 位元組，可能拿到 112 位元組的格子。這段多出來的空間叫內部碎片（internal fragmentation）：已分配給你的鍵、但你的資料沒用到的記憶體。這就是為何應用程式帳面上看似 100 MB 的資料集，在 INFO memory 裡可能顯示 130 MB 甚至更多。

這些大小等級並非隨意設計。jemalloc 在小型尺寸上排得很密，因為大多數 Redis 物件都落在那裡，所以相對浪費不大——一個 5 位元組的字串可能佔 8 或 16 位元組，用百分比看很嚇人，但絕對值微不足道。問題會在大量小鍵時累積：每個鍵都帶著物件標頭、SDS（simple dynamic string，簡單動態字串）標頭、主字典裡的一個指標，可能還有過期字典裡的一筆。所以一個只存單一字元「1」的鍵，實際可能吃掉 60 到 100 位元組的 RAM。這就是為何存幾百萬個極小的鍵，比把同樣資料塞進幾個 hash 貴得多。

jemalloc 也把記憶體組織成 arena 與每個執行緒的快取（tcache）。執行緒釋放物件時，記憶體往往回到該執行緒的快取，而不是還給作業系統——這很快，但也意味著你刪除鍵之後，RSS（resident set size，作業系統實際給程式的實體記憶體）不會立刻縮小。這是正常現象，不是洩漏。這也是 MEMORY PURGE 存在的原因——它請 jemalloc 把空閒頁還給作業系統；不過在大多數 Linux 系統上很少需要，因為當整段頁面都空出來時，配置器會批次歸還。

一個實際後果是：你用哪個配置器編譯 Redis，會改變記憶體樣貌。改用 libc 配置器（glibc malloc）而非 jemalloc，通常會增加碎片，尤其在大量不同大小分配與釋放的工作負載下。你可以用 INFO memory 觀察現況，它會回報 used_memory（Redis 認為自己分配了多少）、used_memory_rss（作業系統實際給了多少），以及 mem_fragmentation_ratio（兩者之比）。比值略高於 1 屬正常；遠高於 1 暗示碎片化；低於 1 則暗示作業系統已把部分程式換出到 swap，對延遲是災難。

最後，主動碎片整理是緩解手段。用 activedefrag yes 開啟後，Redis 會週期性地把物件搬到新位址，讓散落的空閒空間能合併，代價是消耗一些 CPU。它不是免費、也非總有必要，但當碎片率攀升又無法重啟時，它是最後手段。理解配置器，能把神秘的記憶體數字變成可解釋的預算。

## Key Takeaway

Redis memory numbers make sense once you know the allocator rounds every allocation up to a size class and keeps freed memory in per-thread caches.

## Related Concepts
- Memory Fragmentation and the Allocator
- The Redis Object Header

## Diagram
```mermaid
flowchart TD
    A[Redis key value store] --> B[jemalloc allocator]
    B --> C[Size classes 8 16 32 48 64 80 96 112 128]
    C --> D[Request 100 bytes gets 112 byte slot]
    D --> E[Internal fragmentation slack]
    E --> F[INFO memory shows more than data size]
    B --> G[Arenas and per thread caches]
    G --> H[RSS does not shrink after delete]
    H --> I[MEMORY PURGE releases free pages]
```
