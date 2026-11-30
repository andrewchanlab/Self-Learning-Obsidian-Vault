---
title: "2026-11-24 - Meilisearch - Learning Point 90"
tags:
  - learning
  - meilisearch
created: 2026-11-24
---

# Index UID Rules and Why Naming Is an Operational Decision

## English

An index UID in Meilisearch is not a free-form label you can change at will. It must consist of alphanumeric characters, hyphens, and underscores, and it is the identifier used in every route: /indexes/{uid}/search, /indexes/{uid}/documents, and so on. Because the UID is baked into every URL, SDK call, and saved dashboard bookmark, renaming an index means creating a new one and migrating data, not editing a field. Treating the UID as a throwaway name is a common source of painful migrations later.

The most useful naming convention encodes the environment and the data version, for example products_v2 or products_staging. This pairs naturally with the swap operation, which atomically exchanges the contents of two indexes. The standard blue-green pattern is to build products_v2 alongside the live products_v1, verify it with real queries, then swap the two UIDs so that the name products always points at the freshest build. Clients never need to know a swap happened; they keep querying the same UID. Without a versioned naming scheme, this pattern is awkward because you have no spare name to build into.

There is a subtlety worth knowing: the swap exchanges the indexes themselves, meaning the UID-to-index mapping flips while the underlying data moves with its index. After a swap, the UID that used to hold the old build now serves the new one. This is why you should not cache internal index identifiers or assume a UID's contents are stable across deployments; only the public-facing UID contract is stable, and only because you designed it that way. Any bookkeeping that references index internals by UID should be refreshed after a swap.

Multi-tenancy amplifies the stakes. If you shard by tenant using one index per tenant, the UID becomes part of your tenant isolation story, and a typo in a UID can mean a tenant reading another tenant's data or a 404 in production. Prefixing with a tenant identifier and validating UIDs at the application boundary is cheap insurance. If instead you use a single index with a tenant filter, the UID naming matters less, but you still want environment separation so a staging deployment cannot accidentally write to the production UID.

A practical checklist: pick a naming scheme before the first document is loaded, never reuse a UID for semantically different data, keep a versioned spare name for blue-green builds, and audit any code that constructs UIDs from user input. The engine will happily accept almost any alphanumeric UID you give it, which is exactly why the discipline has to come from your side.

## 中文

Meilisearch 中的索引 UID 不是可以隨意更改的自由標籤。它必須由英數字、連字號與底線組成，而且是每一條路由所使用的識別碼：/indexes/{uid}/search、/indexes/{uid}/documents 等等。由於 UID 被寫進每個 URL、SDK 呼叫與儲存的儀表板書籤中，重新命名索引意味著建立新索引並遷移資料，而不是編輯某個欄位。把 UID 當成用完即丟的名稱，是日後遷移痛苦的常見來源。

最實用的命名慣例會把環境與資料版本編碼進去，例如 products_v2 或 products_staging。這與交換（swap）操作自然搭配，該操作會原子性地互換兩個索引的內容。標準的藍綠模式是先建立 products_v2 與線上的 products_v1 並存，用真實查詢驗證後，再交換兩個 UID，使 products 這個名稱永遠指向最新的建置。用戶端完全不需要知道發生過交換，它們持續查詢同一個 UID。若沒有版本化的命名方案，這個模式會很彆扭，因為你沒有備用名稱可以建置。

有一個值得知道的細節：交換是互換索引本身，也就是 UID 與索引的對應關係翻轉，而底層資料跟著它的索引移動。交換之後，原本持有舊建置的 UID 現在提供新的建置。這就是為什麼你不該快取內部的索引識別碼，也不該假設某個 UID 的內容在部署之間保持穩定；只有對外的 UID 契約是穩定的，而且只因為你如此設計。任何以 UID 引用索引內部狀態的簿記，在交換後都應重新整理。

多租戶會放大這件事的風險。若你以每租戶一個索引的方式分片，UID 就成為租戶隔離故事的一部分，一個 UID 打錯字就可能讓某租戶讀到另一租戶的資料，或在生產環境得到 404。以租戶識別碼作為前綴，並在應用邊界驗證 UID，是便宜的保險。若你改用單一索引搭配租戶過濾，UID 命名的重要性較低，但你仍會想要環境隔離，以免測試環境的部署不小心寫入生產 UID。

一份實用的檢查清單：在載入第一份文件前就選定命名方案；絕不把同一個 UID 重複用於語意不同的資料；保留一個版本化的備用名稱供藍綠建置；稽核任何從使用者輸入建構 UID 的程式碼。引擎幾乎會接受你給的任何英數 UID，這正是紀律必須來自你這一側的原因。

## Key Takeaway

Index UIDs are permanent public identifiers baked into every route, so choose a versioned, environment-aware scheme early and use a spare name to enable atomic blue-green swaps.

## Related Concepts
- Index UID Naming, Swaps, and Blue-Green Reindexing
- Multi-Tenancy and Index Design: One Index, Many Indexes, or Filtered Views

## Diagram
```mermaid
flowchart TD
    A[Plan UID Naming] --> B[Build products_v2]
    B --> C[Verify With Real Queries]
    C --> D[Swap products_v1 and products_v2]
    D --> E[UID products Serves New Build]
    E --> F[Clients Query Same UID]
    F --> G[Refresh Internal Bookkeeping]
    G --> H[Repeat Next Deployment]
```
