---
title: "2026-12-06 - Redis - Learning Point 122"
tags:
  - learning
  - redis
created: 2026-12-06
---

# OBJECT ENCODING in Practice: How One Command Can Silently Double Your Memory

## English

Behind every Redis key sits an internal encoding, and the encoding can change while your application is running, often with a large jump in memory. A small hash, for example, is stored as a compact listpack (formerly ziplist) that packs field-value pairs contiguously with minimal per-entry overhead; once the hash exceeds a configured threshold (by default 512 fields or 64-byte values, tunable via hash-max-listpack-entries and hash-max-listpack-value), Redis converts it to a hashtable encoding, where each entry carries a pointer, a length, and allocator overhead. The same story applies to sorted sets (listpack vs skiplist plus hashtable), sets (intset vs listpack vs hashtable), and strings (int vs embstr vs raw). OBJECT ENCODING key tells you which one you currently have, and it is one of the most useful debugging commands you can run. The trap is that the conversion is one-way in practice: once a hash becomes a hashtable, shrinking it back below the threshold does not automatically revert the encoding, so a temporary spike in fields can permanently cost you memory. You can also force a conversion accidentally by passing a long value into an otherwise tiny structure. The practical fix is to inspect OBJECT ENCODING on representative keys, keep values short where you can, and if you need to reclaim memory after a spike, rewrite the key (for example, dump and restore it, or copy it into a fresh key) to rebuild it in the compact encoding. Treat encoding as part of your data model, not an implementation detail.

## 中文

每個 Redis 鍵背後都有一個內部編碼，而編碼可以在應用運行時改變，往往伴隨著內存的大幅跳升。例如一個小哈希會以緊湊的 listpack（舊稱 ziplist）存儲，把字段-值對連續打包，每項開銷極小；一旦哈希超過配置的閾值（默認 512 個字段或 64 字節的值，可通過 hash-max-listpack-entries 和 hash-max-listpack-value 調整），Redis 就會把它轉為 hashtable 編碼，每個條目都要帶指針、長度和分配器開銷。有序集合（listpack 對比 skiplist 加 hashtable）、集合（intset、listpack 或 hashtable）和字符串（int、embstr 或 raw）也是同樣的故事。OBJECT ENCODING key 告訴你當前是哪一種，是你可運行的最有用的調試命令之一。陷阱在於轉換在實踐中是單向的：哈希一旦變成 hashtable，即使縮小回閾值以下也不會自動還原編碼，所以一次暫時的字段激增可能永久性地讓你多花內存。你也可能因為向本應很小的結構傳入一個長值而意外觸發轉換。實用的修法是：對代表性鍵檢查 OBJECT ENCODING，盡量保持值簡短，如果需要在激增後回收內存，就重寫該鍵（例如 dump 再 restore，或複製到一個新鍵）以緊湊編碼重建它。把編碼當作數據模型的一部分，而不是實現細節。

## Key Takeaway

OBJECT ENCODING reveals which internal representation a key uses, and the conversion from compact to full encoding is effectively one-way, so it is a memory decision you must design for.

## Related Concepts
- listpack vs hashtable encoding
- OBJECT ENCODING thresholds

## Diagram
```mermaid
flowchart TD
    A[Redis Key] --> B[Compact Encoding]
    B -->|grows| C[Threshold Exceeded]
    C --> D[Converted Encoding]
    D --> E[Higher Memory]
    E -->|shrinks| F[No Revert]
    F --> G[Inspect Object Encoding]
    G -->|rewrite key| B
```
