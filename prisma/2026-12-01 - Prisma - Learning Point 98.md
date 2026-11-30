---
title: "2026-12-01 - Prisma - Learning Point 98"
tags:
  - learning
  - prisma
created: 2026-12-01
---

# Query Result Caching: What Prisma Leaves to You

## English

Prisma Client does not cache query results. Every `findMany`, `findUnique`, or `count` you call goes to the database (subject to whatever caching your infrastructure adds in front of it). This is a deliberate design choice: an ORM that silently served stale rows would make correctness reasoning nearly impossible, and invalidation is a genuinely hard problem. Understanding this boundary matters because developers coming from frameworks with built-in result caching sometimes assume Prisma is doing more than it is, and then wonder why their database is under load.

The layers where caching actually happens are worth naming. At the connection level, the database itself caches pages in memory (the buffer pool in PostgreSQL or MySQL), so a repeated query is often cheap even though it still travels over the wire. At the application level, you can wrap Prisma calls in your own cache: an in-process map with a time-to-live, a Redis layer keyed by query arguments, or a request-scoped memo so the same lookup within one HTTP request only hits the database once. At the infrastructure level, tools like Prisma Accelerate sit in front of the client and cache responses by query, with explicit invalidation through tags. Each layer trades freshness for speed differently.

The hard part is invalidation. If you cache `user.findMany({ where: { role: 'admin' } })` for sixty seconds, any write that changes a user's role must invalidate that key or the cache serves a lie. Approaches that work in practice include: caching only immutable or slowly-changing data (reference tables, configuration), using short TTLs where staleness is tolerable, and keying cache entries on a hash of the full query arguments including `select`, `include`, `where`, `orderBy`, and pagination. Forgetting any of those in the key produces cache collisions where two different queries return the same wrong answer.

A subtler trap is caching inside a transaction. If you memoise a read inside a `$transaction` callback, a later write in the same transaction may change what that read should have returned, but your memo returns the old value. Keep transaction-scoped logic uncached, or scope the cache strictly to the transaction's lifetime and accept the risk consciously. Similarly, per-request caches must be discarded at request end; a global map shared across requests is a memory leak and a data-leak risk in multi-tenant systems.

Finally, measure before caching. It is tempting to add a cache layer when a page is slow, but the actual bottleneck is often an N+1 pattern, a missing index, or over-fetching through `include`. A cache hides those problems while adding a new class of bug. Profile the query first, then cache the specific query that genuinely cannot be made fast enough.

## 中文

Prisma Client 不會快取查詢結果。你呼叫的每個 `findMany`、`findUnique` 或 `count` 都會送到資料庫（除非你的基礎設施在前方加了快取）。這是刻意的設計選擇：一個會悄悄回傳過期資料列的 ORM 會讓正確性推理幾乎不可能，而快取失效本身就是極難的問題。理解這條界線很重要，因為從內建結果快取的框架過來的人，有時會誤以為 Prisma 做得比實際多，然後納悶為何資料庫負載這麼高。

值得點名快取實際發生的層級。在連線層，資料庫本身會在記憶體中快取頁面（PostgreSQL 或 MySQL 的 buffer pool），所以重複查詢通常很便宜，即使它仍然走過網路。在應用層，你可以把 Prisma 呼叫包在自己的快取裡：帶有存活時間的行程內 map、以查詢參數為鍵的 Redis 層，或請求範圍的 memo，讓同一個 HTTP 請求內的重複查詢只打一次資料庫。在基礎設施層，像 Prisma Accelerate 這類工具位於 client 前方，依查詢快取回應，並透過標籤明確失效。每一層用不同的方式在新鮮度與速度之間取捨。

難的部分是失效。如果你把 `user.findMany({ where: { role: 'admin' } })` 快取六十秒，任何改變某使用者角色的寫入都必須讓該鍵失效，否則快取就在說謊。實務上可行的做法包括：只快取不可變或很少變動的資料（參考表、設定）、在可容忍過期的場景使用短 TTL，以及把快取鍵建立在完整查詢參數的雜湊上，包含 `select`、`include`、`where`、`orderBy` 與分頁。鍵裡漏掉任何一項，就會產生快取碰撞，讓兩個不同的查詢回傳同一個錯誤答案。

更微妙的陷阱是在交易內快取。如果你在 `$transaction` 回呼內 memo 一次讀取，同一交易稍後的寫入可能改變那次讀取本應回傳的內容，但你的 memo 回傳舊值。讓交易範圍的邏輯保持不快取，或嚴格把快取限制在交易生命週期內並有意識地接受風險。同樣地，請求範圍的快取必須在請求結束時丟棄；跨請求共享的全域 map 既是記憶體洩漏，也是多租戶系統中的資料外洩風險。

最後，先量測再快取。頁面變慢時很想加一層快取，但真正的瓶頸往往是 N+1 模式、缺少索引，或透過 `include` 過度抓取。快取會掩蓋這些問題，同時新增一類 bug。先剖析查詢，再快取那個確實無法變得更快的特定查詢。

## Key Takeaway

Prisma deliberately does not cache results, so caching is your job — and the real skill is choosing the layer and getting invalidation right.

## Related Concepts
- Prisma Accelerate
- N+1 problem and relation loading strategies

## Diagram
```mermaid
flowchart TD
    A[Prisma Client Call] --> B[Database Query]
    B --> C[Buffer Pool Cache]
    C --> D[Rows Returned]
    D --> E[Application Cache Layer]
    E --> F[Redis Or In Process Map]
    F --> G[Stale Risk]
    G --> H[Invalidation By Tags Or TTL]
```
