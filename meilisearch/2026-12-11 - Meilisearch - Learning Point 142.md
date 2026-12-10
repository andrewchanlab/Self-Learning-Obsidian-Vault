---
title: "2026-12-11 - Meilisearch - Learning Point 142"
tags:
  - learning
  - meilisearch
created: 2026-12-11
---

# Designing the Document for Both Search and Display: The Retrieval Trade-off

## English

A Meilisearch document serves two masters: it is indexed for matching and stored for display. These two roles pull in opposite directions, and understanding the tension is the key to a fast, relevant index. Everything in searchableAttributes is tokenised and written into the inverted index — every word of every field costs disk and indexing time, and it also becomes a candidate for matching, which can dilute relevance. Everything not in searchableAttributes is still stored and returned in hits, but costs only storage and response size. The art is deciding which fields belong in which bucket.

Consider a product catalogue. The title should be searchable and probably ranked highest, so it goes first in searchableAttributes. A long marketing description may be searchable but ranked last, or excluded entirely if it adds noise — a description mentioning 'leather' will match a query for 'leather' even when the product is a cotton shirt. Meanwhile, fields like price, stock count, image URL, and internal SKU should never be searchable; they exist to be filtered, sorted, or displayed. Putting a numeric SKU in searchableAttributes is a classic mistake: it bloats the index and lets users match on meaningless digits.

Denormalisation is the price of speed. Because Meilisearch cannot join, every document must carry everything the UI needs to render a result card: the display title, the thumbnail, the price, the category label. If your source of truth is a relational database, you flatten the join at write time and accept that a change to a category name means re-writing every affected document. This is a deliberate trade: search reads become single-document lookups with no joins, which is why they are fast, while writes become heavier and require a sync strategy.

Nesting and field count also matter. Deeply nested objects are supported, but each nested field becomes an attribute you must reason about for searchability, filtering, and retrieval. A document with two hundred fields is not just large; it multiplies the settings you must keep coherent. Prefer flat, purpose-built documents over mirroring your entire database row. A useful discipline is to design the document as 'exactly what a search result card needs, plus exactly what the query needs to match and filter on' — nothing more. Anything else can be fetched from your primary store by ID after the search returns, if the UI truly needs it.

## 中文

一份 Meilisearch 文件要服務兩個主人：它被索引以供匹配，也被儲存以供顯示。這兩個角色往相反方向拉扯，而理解這股張力正是打造快速且相關索引的關鍵。searchableAttributes 中的一切蔜會被分詞並寫入倒排索引——每個欄位的每個詞都耗費磁碟與索引時間，它也成為匹配的候選，可能稀釋相關性。不在 searchableAttributes 中的一切仍會被儲存並在命中結果中回傳，但只耗費儲存空間與回應大小。藝術在於決定哪些欄位屬於哪個桶。

以商品目錄為例。標題應該可搜尋且大概排名最高，所以放在 searchableAttributes 首位。冗長的行銷描述可以可搜尋但排名最後，或完全排除以免增加噪音——一段提到「皮革」的描述，即使商品是棉質襯衫，也會匹配「皮革」查詢。同時，價格、庫存數量、圖片 URL 和內部 SKU 等欄位絕不該可搜尋；它們的存在是為了過濾、排序或顯示。把數值 SKU 放進 searchableAttributes 是經典錯誤：它讓索引膨脹，並讓使用者匹配到無意義的數字。

反正規化（denormalisation）是速度的代價。因為 Meilisearch 無法 join，每份文件必須攜帶 UI 渲染結果卡片所需的一切：顯示標題、縮圖、價格、分類標籤。如果你的真實來源是關聯式資料庫，你在寫入時把 join 攤平，並接受分類名稱的變更意味著重寫所有受影響的文件。這是刻意的取捨：搜尋讀取變成單文件查找、沒有 join，這就是它快的原因；而寫入變得更重，並需要同步策略。

嵌套與欄位數量也有影響。深度嵌套物件受支援，但每個嵌套欄位都成為你必須為可搜尋性、過濾與檢索而考量的屬性。一份有兩百個欄位的文件不只是大；它會讓你必須保持一致的設定成倍增加。寧可扁平、目的明確的文件，也不要鏡射整列資料庫資料。一個有用的紀律是：把文件設計成「正好是搜尋結果卡片所需，加上正好是查詢匹配與過濾所需」——不多不少。其他東西若 UI 真的需要，可以在搜尋回傳後用 ID 從主要儲存取得。

## Key Takeaway

Every field is either indexed for matching or stored for display — design documents to do exactly one job per field, and denormalise deliberately.

## Related Concepts
- Searchable attributes
- Denormalisation

## Diagram
```mermaid
flowchart TD
    A[Source Database] --> B[Flatten Join At Write Time]
    B --> C[Meilisearch Document]
    C --> D[searchableAttributes]
    C --> E[Stored Only Fields]
    D --> F[Tokenised Inverted Index]
    F --> G[Matching And Relevance]
    E --> H[Filter Sort Display]
    F --> I[Reads Fast Writes Heavy]
    E --> I
```
