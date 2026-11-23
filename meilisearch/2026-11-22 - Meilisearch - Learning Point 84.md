---
title: "2026-11-22 - Meilisearch - Learning Point 84"
tags:
  - learning
  - meilisearch
created: 2026-11-22
---

# Shaping Documents for Search: Denormalisation as a Design Choice

## English

Meilisearch is a document store optimised for retrieval, not a relational database. It has no joins, no foreign keys, and no way to fetch related rows at query time. This is not a limitation to work around; it is a design constraint that should shape how you model your data before it ever reaches the index. The core move is denormalisation: instead of storing a product with a `category_id`, you store the product with the category name, the brand name, and any facet labels baked into the document. Every field you might filter, sort, or display in a result card should already be present on the document.

Consider an e-commerce catalogue. A normalised schema might have `products`, `brands`, and `categories` tables. In Meilisearch you would flatten this into a single document per product: `{id, name, description, brand: "Acme", category: "Kitchen", price, in_stock, tags: ["stainless", "dishwasher-safe"]}`. The `brand` and `category` fields become filterable attributes, so a query like `filter=category = "Kitchen" AND price < 50` works without any join. The cost is duplication: if a brand is renamed, you must re-index every product that carries it. That is usually acceptable because writes are asynchronous and batched, but it is a real operational cost you should budget for.

Arrays are your friend for faceting. Storing `tags` as an array lets Meilisearch build a facet distribution over each tag, and filtering on `tags = "stainless"` matches documents where the array contains that value. Nested objects are also supported and can be filtered with dot notation, but deep nesting complicates both your schema and your filter expressions. A good rule of thumb is to keep documents shallow: one level of nesting at most, and prefer arrays of scalars over arrays of objects when you only need to filter on one attribute of the object.

Field naming matters more than you might expect. Meilisearch's `searchableAttributes` order is a relevance signal, so the fields you list first should be the ones a user would type into a search box: title, then subtitle, then body. Fields you never want searched, such as internal IDs or timestamps, should be omitted from `searchableAttributes` entirely so they do not pollute matching. Similarly, every field you want to filter or sort on must be explicitly declared in `filterableAttributes` or `sortableAttributes`; undeclared fields are invisible to those features, which is a common source of "why does my filter return nothing" confusion.

Finally, think about document size. Meilisearch stores documents in LMDB and keeps indexes in memory, so fat documents with large blobs of HTML or base64 images waste both disk and RAM. Store a URL or a reference to the blob in your primary database, not the blob itself. A useful discipline is to design each document as exactly what a search result card needs: the fields you display, the fields you filter on, and the fields you search. Anything else belongs in your source of truth, fetched after the search returns.

## 中文

Meilisearch 是為檢索而優化的文件儲存，不是關聯式資料庫。它沒有 join、沒有外鍵，也無法在查詢時抓取關聯列。這不是要繞過的缺陷，而是應該在資料進入索引之前就塑造你建模方式的設計約束。核心動作是反正規化（denormalisation）：不要只存帶 `category_id` 的產品，而是把類別名稱、品牌名稱、任何分面標籤都烘焙進文件。你可能會過濾、排序或在結果卡顯示的每個欄位，都應該已經存在於文件上。

以電子商務目錄為例。正規化結構可能有 `products`、`brands`、`categories` 三張表。在 Meilisearch 中，你會把每個產品攤平成單一文件：`{id, name, description, brand: "Acme", category: "Kitchen", price, in_stock, tags: ["stainless", "dishwasher-safe"]}`。`brand` 與 `category` 欄位成為可過濾屬性，所以 `filter=category = "Kitchen" AND price < 50` 這樣的查詢無需任何 join 即可運作。代價是重複：若品牌改名，你必須重新索引所有帶有該品牌的文件。這通常可接受，因為寫入是非同步且批次化的，但這確是實實在在的營運成本，應納入預算。

陣列是分面的好幫手。把 `tags` 存成陣列，讓 Meilisearch 能為每個標籤建立分面分佈，而 `tags = "stainless"` 的過濾會匹配陣列中含該值的文件。巢狀物件也受支援，並可用點號表示法過濾，但深層巢狀會同時複雜化結構與過濾表達式。經驗法則是保持文件淺層：最多一層巢狀，且當你只需過濾物件的某個屬性時，寧可存純量陣列而非物件陣列。

欄位命名比你想像中重要。Meilisearch 的 `searchableAttributes` 順序是相關性訊號，所以你列在最前的欄位應是使用者會輸入搜尋框的內容：標題、副標題、正文。你永遠不想被搜尋的欄位，例如內部 ID 或時間戳，應完全從 `searchableAttributes` 中省略，以免汙染匹配。同樣地，每個你想過濾或排序的欄位都必須明確宣告於 `filterableAttributes` 或 `sortableAttributes`；未宣告的欄位對這些功能不可見，這正是「為何我的過濾回傳空」困惑的常見來源。

最後，想想文件大小。Meilisearch 把文件存在 LMDB，並把索引留在記憶體，所以夾帶大塊 HTML 或 base64 圖片的肥文件會同時浪費磁碟與 RAM。把 blob 的 URL 或參照存在主要資料庫，而非 blob 本身。一個有用的紀律是：把每份文件設計成正好是搜尋結果卡所需——你會顯示的欄位、你會過濾的欄位、你會搜尋的欄位。其餘的都屬於你的真實來源，等搜尋回傳後再抓取。

## Key Takeaway

Because Meilisearch cannot join, your document shape is your schema — denormalise eagerly, declare filterable and sortable fields explicitly, and keep documents lean.

## Related Concepts
- Choosing a Primary Key and Shaping Documents for Good Relevance
- Documents, Fields, and the Shape of a Record: What Meilisearch Actually Stores

## Diagram
```mermaid
flowchart TD
    A[Normalised Tables] --> B[Products]
    A --> C[Brands]
    A --> D[Categories]
    B --> E[Flatten and Denormalise]
    C --> E
    D --> E
    E --> F[Single Product Document]
    F --> G[Filter Sort Facet Search]
```
