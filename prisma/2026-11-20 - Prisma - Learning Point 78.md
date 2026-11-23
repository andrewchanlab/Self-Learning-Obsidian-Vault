---
title: "2026-11-20 - Prisma - Learning Point 78"
tags:
  - learning
  - prisma
created: 2026-11-20
---

# Cursor-Based Pagination: Why Prisma Gives You `cursor` and When to Prefer It

## English

Most people first meet pagination through `skip` and `take`, which translate to SQL's OFFSET and LIMIT. That works, but it has a well-known weakness: OFFSET makes the database walk past and discard every row before the starting point, so page 500 is much slower than page 1. Worse, if rows are inserted or deleted while a user is paging, items can be skipped or duplicated between pages because the offset no longer points at the same logical place. Prisma offers a second mechanism, `cursor`, which implements keyset pagination: instead of saying "skip 200 rows", you say "start after the row with this unique identifier". The database can then seek directly to that position using an index, which stays fast regardless of how deep you are.

The shape of a cursor query is distinctive. You pass `cursor: { id: someId }` to identify the starting row, plus `take` for the page size and usually `skip: 1` to exclude the cursor row itself from the results. The `orderBy` must be deterministic and must be consistent with the unique field you cursor on, otherwise the notion of "after this row" is meaningless. In practice you order by a unique column (often the primary key), or by a combination that is guaranteed unique. The client then takes the last row's identifier from each page and sends it back as the cursor for the next request. This is why cursor pagination pairs naturally with infinite-scroll interfaces: the client always knows exactly where it stopped.

Cursor pagination has real trade-offs you should be honest about. You cannot jump to an arbitrary page number, because you have no way to compute "page 37" without walking the sequence. That is fine for feeds and infinite scroll, but wrong for a UI that shows numbered pages. You also need a stable, unique sort key; if you order by a non-unique column like a timestamp, ties can cause rows to be skipped or repeated, so you generally add a tiebreaker such as the id. And because the cursor is an opaque position rather than a count, you cannot easily show "page 3 of 20" without a separate count query, which itself can be expensive on large tables.

The deeper lesson is that pagination strategy is a data-modelling decision, not just an API detail. If your product needs stable, deep, concurrent-safe paging, design your queries around a unique, indexed ordering key from the start and expose a cursor rather than an offset. If your product needs random-access numbered pages over a small, stable dataset, offset pagination is simpler and perfectly adequate. Prisma supports both, and the interesting engineering work is choosing which one matches the access pattern rather than defaulting to whichever appears first in the documentation. The ORM gives you the tools; the shape of your data and the behaviour your users expect decide which tool is right.

## 中文

大多數人第一次接觸分頁是透過 `skip` 與 `take`，它們會轉譯成 SQL 的 OFFSET 與 LIMIT。這行得通，但有一個眾所周知的弱點：OFFSET 會讓資料庫走過並丟棄起點之前的每一列，所以第 500 頁比第 1 頁慢得多。更糟的是，如果使用者在翻頁時有資料列被插入或刪除，專案可能會在頁與頁之間被跳過或重複，因為偏移量已不再指向同一個邏輯位置。Prisma 提供第二種機制 `cursor`，它實作的是鍵集分頁（keyset pagination）：與其說「跳過 200 列」，不如說「從這個唯一識別碼的資料列之後開始」。資料庫於是能利用索引直接跳到該位置，無論你翻得多深都保持快速。

遊標查詢的形狀很獨特。你傳入 `cursor: { id: someId }` 來識別起始列，加上 `take` 指定頁面大小，通常還有 `skip: 1` 來把遊標那一列本身排除在結果之外。`orderBy` 必須是確定性的，而且必須與你用作遊標的唯一欄位一致，否則「在這列之後」的概念就沒有意義。實務上你會按唯一欄位排序（通常是主鍵），或按一組保證唯一的組合排序。接著使用者端從每一頁取最後一列的識別碼，作為下一個請求的遊標傳回。這就是為何遊標分頁與無限捲動介面天然契合：使用者端永遠清楚自己停在哪裡。

遊標分頁有實實在在的取捨，你應該誠實面對。你無法跳到任意頁碼，因為不沿序列走一遍就無法計算「第 37 頁」。對動態訊息與無限捲動這沒問題，但對顯示編號頁面的介面就不合適。你也需要一個穩定、唯一的排序鍵；若按時間戳這類非唯一欄位排序，平手情況會導致資料列被跳過或重複，所以通常會加上 id 之類的決勝鍵。而且因為遊標是不透明的「位置」而非計數，沒有另外的計數查詢就難以顯示「第 3 頁，共 20 頁」，而計數查詢在大表上本身就可能很昂貴。

更深的教訓是：分頁策略是資料建模的決定，不只是 API 細節。如果你的產品需要穩定、深入、並發安全的分頁，就從一開始圍繞一個唯一且有索引的排序鍵設計查詢，並對外提供遊標而非偏移量。如果你的產品需要在小型穩定資料集上隨機存取編號頁面，偏移分頁更簡單且完全夠用。Prisma 兩者都支援，有趣的工程工作是在於選擇哪一種符合存取模式，而非預設採用檔案中最先出現的那一種。ORM 給你工具；你的資料形狀與使用者期待的行為，決定哪個工具才對。

## Key Takeaway

Prisma's cursor pagination is keyset pagination, which stays fast and stable at any depth but trades away random access to numbered pages.

## Related Concepts
- Keyset pagination
- SQL OFFSET performance

## Diagram
```mermaid
flowchart TD
    A[Client sends request] --> B[Provide cursor id]
    B --> C[Set take page size]
    C --> D[Set skip one]
    D --> E[OrderBy unique field]
    E --> F[Database seeks index]
    F --> G[Return page rows]
    G --> H[Client uses last id as next cursor]
```
