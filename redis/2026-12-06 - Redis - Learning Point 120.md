---
title: "2026-12-06 - Redis - Learning Point 120"
tags:
  - learning
  - redis
created: 2026-12-06
---

# Keyspace Structure: Why Flat Namespaces and Hash Tags Shape Your Cluster

## English

Redis has no concept of nested tables or schemas: every key is a flat string in one big namespace, and the colon separator in names like user:1001:profile is purely a naming convention that Redis itself never parses. This flatness is liberating (any key can hold any type) but it means two things you must design for: first, there is no structural grouping, so operations that scan or count by prefix must use SCAN with a MATCH pattern rather than a hierarchical lookup; second, in Redis Cluster, the key's hash slot is computed from the entire key string, so user:1001:profile and user:1001:orders will usually land on different nodes, breaking any multi-key command or transaction that touches both. Hash tags are the escape hatch: if a key contains a substring wrapped in curly braces, only that substring is hashed. So {user:1001}:profile and {user:1001}:orders are guaranteed to live in the same slot and can be used inside MULTI/EXEC, Lua scripts, or multi-key commands like SINTERSTORE without a CROSSSLOT error. The trade-off is that all keys sharing a tag are pinned to one node, so a very hot tag creates a hot slot. A practical rule: use hash tags only for keys that genuinely must be manipulated together, and keep the tag small and high-cardinality so the shard stays balanced. Also remember that the slot count is fixed at 16384, so no matter how many keys you have, your distribution granularity is bounded by that number.

## 中文

Redis 沒有嵌套表或 schema 的概念：每個鍵都是同一個大命名空間裡的一條扁平字符串，而像 user:1001:profile 這種用冒號分隔的名字純粹是命名約定，Redis 本身從不解析它。這種扁平化帶來自由（任何鍵都能存任何類型），但也意味著兩件事你必須設計應對：第一，沒有結構化分組，所以要按前綴掃描或計數時，只能用帶 MATCH 模式的 SCAN，而不是層級查找；第二，在 Redis Cluster 中，鍵的哈希槽是根據整條鍵字符串計算的，所以 user:1001:profile 和 user:1001:orders 通常會落在不同節點上，任何同時觸及兩者的多鍵命令或事務都會失敗。哈希標籤（hash tag）是逃生門：如果鍵中包含一段用大括號包住的子串，只有那段子串會被哈希。所以 {user:1001}:profile 和 {user:1001}:orders 保證落在同一個槽，可以安全地放進 MULTI/EXEC、Lua 腳本，或 SINTERSTORE 這類多鍵命令，而不會報 CROSSSLOT 錯誤。代價是所有共享同一標籤的鍵都被釘在同一個節點上，所以一個很熱的標籤就會造成熱槽。實用規則：只對真正需要一起操作的鍵使用哈希標籤，並讓標籤保持小而高基數，使分片保持均衡。另外要記住槽的總數固定為 16384，所以無論你有多少鍵，分佈粒度都受這個數字限制。

## Key Takeaway

In Redis the key string is the entire address, and hash tags are the only way to force related keys onto the same cluster slot.

## Related Concepts
- Redis Cluster hash slots
- Multi-key command constraints

## Diagram
```mermaid
flowchart TD
    A[Key string] --> B[Whole key hashed]
    B --> C[16384 slots]
    C --> D[Different nodes]
    D --> E[CROSSSLOT error]
    A --> F[Hash tag braces]
    F --> G[Only tag hashed]
    G --> H[Same slot]
    H --> I[Multi key works]
```
