---
title: "2026-12-12 - Meilisearch - Learning Point 143"
tags:
  - learning
  - meilisearch
created: 2026-12-12
---

# Searching Inside Nested JSON: Flattening, Dotted Paths, and Why Depth Matters

## English

Meilisearch accepts documents as JSON objects, and those objects can nest. A product document might look like {"id": 1, "name": "Camera", "specs": {"sensor": "full-frame", "mount": "EF"}}. The engine does not store that tree as a tree for search purposes. When it indexes, it flattens nested fields into dotted paths, so the value "full-frame" becomes addressable as specs.sensor. This is why you can put "specs.sensor" into searchableAttributes, filterableAttributes, or sortableAttributes and it behaves like any other field name. The dot is the separator between levels, and once you know that, the rest of the configuration surface becomes predictable rather than magical.

The flattening has consequences. Arrays of objects are flattened too: a document with {"tags": [{"name": "red"}, {"name": "sale"}]} exposes tags.name as a multi-valued field, and filters like tags.name = red will match. But the flattening is not a join. If two nested objects both contain a field called name, they collapse into the same dotted path, and the engine cannot tell which name belonged to which parent object. That is the classic trap: people model a document like an order with line items, put a price on each line item, and then try to filter for line_items.price < 10 AND line_items.sku = X, expecting the price and sku to come from the same line item. They will not. The filter sees two independent lists of values, so it matches if any price is under ten and any sku equals X, even if those came from different rows.

The practical rule is to keep the searchable shape shallow and to denormalise anything you need to filter on jointly. If line items must be filtered together, either promote the combination into a single flat string (for example a field like "line_items:sku=X,price=9") or split the line items into their own index and let your application join the results. Meilisearch is not a relational database, and nested documents are a convenience for storage and retrieval, not a substitute for normalisation.

Depth also affects cost. Every nested level adds keys to the flattened document, and every key becomes a candidate attribute for indexing, filtering, and sorting. A deeply nested document with dozens of leaf fields is heavier to index and produces a bigger LMDB footprint than a flat one with the same information. When you are shaping documents, ask which fields actually need to be searchable, filterable, or sortable, and flatten only those. The rest can stay nested and simply be returned to the client as part of the hit.

Finally, remember that dotted paths are strings, not object references. A field literally named "a.b" in a flat document is indistinguishable from a nested field b inside object a. If your source data can contain dots in key names, sanitise them before indexing, or you will get surprising collisions in your settings.

## 中文

Meilisearch 接受 JSON 物件作為文件，而這些物件可以嵌套。一份產品文件可能是 {"id": 1, "name": "相機", "specs": {"sensor": "全片幅", "mount": "EF"}}。就搜尋用途而言，引擎不會把這棵樹當作樹來儲存。建立索引時，它會把嵌套欄位攤平成以點分隔的路徑，所以「全片幅」這個值可以用 specs.sensor 來定址。這就是為何你可以把 "specs.sensor" 放進 searchableAttributes、filterableAttributes 或 sortableAttributes，而它的行為跟任何其他欄位名稱一模一樣。那個點就是層級之間的分隔符，一旦明白這點，其餘的設定面就變得可預測，而不是魔法。

攤平是有後果的。物件陣列也會被攤平：一份含有 {"tags": [{"name": "red"}, {"name": "sale"}]} 的文件會把 tags.name 暴露成一個多值欄位，而 tags.name = red 這類過濾條件會匹配。但攤平不是 join。如果兩個嵌套物件都含有一個叫 name 的欄位，它們會塌縮成同一條以點分隔的路徑，引擎無法分辨哪個 name 屬於哪個父物件。這就是經典的陷阱：人們把文件建模成訂單加明細行，在每個明細行上放一個價格，然後試圖過濾 line_items.price < 10 且 line_items.sku = X，期望價格和 sku 來自同一條明細行。它們不會。過濾器看到的是兩份獨立的數值清單，所以只要有任何一個價格低於十、且任何一個 sku 等於 X，它就會匹配，即使兩者來自不同的行。

實務上的原則是：保持可搜尋的形狀淺薄，並把任何需要聯合過濾的東西反正規化。如果明細行必須一起過濾，要麼把組合提升成單一扁平字串（例如一個像 "line_items:sku=X,price=9" 的欄位），要麼把明細行拆到自己的索引，讓應用程式去 join 結果。Meilisearch 不是關聯式資料庫，嵌套文件只是儲存與取回的便利，不是正規化的替代品。

深度也會影響成本。每個嵌套層級都會為攤平後的文件增加鍵，而每個鍵都會成為索引、過濾與排序的候選屬性。一份有數十個葉欄位的深層嵌套文件，索引起來比同樣資訊的扁平文件更重，LMDB 佔用也更大。塑造文件時，要問哪些欄位真正需要可搜尋、可過濾或可排序，只攤平那些。其餘的可以保持嵌套，單純作為命中結果的一部分回傳給客戶端。

最後，記住以點分隔的路徑是字串，不是物件參照。一份扁平文件中字面名為 "a.b" 的欄位，跟物件 a 裡面的嵌套欄位 b 無法區分。如果你的來源資料的鍵名可能含有點，索引前要先清理，否則你的設定會出現令人意外的碰撞。

## Key Takeaway

Meilisearch flattens nested JSON into dotted paths, which makes nested fields easy to configure but silently breaks any filter that assumes two nested values come from the same parent object.

## Related Concepts
- Denormalisation as a design choice
- Filterable attributes and filter syntax

## Diagram
```mermaid
flowchart TD
    A[Document JSON tree] --> B[Indexing flatten step]
    B --> C[Dotted path specs.sensor]
    B --> D[Dotted path tags.name]
    B --> E[Collapsed duplicate name paths]
    C --> F[Searchable filterable sortable]
    D --> G[Multivalued field filters]
    E --> H[Cross object trap]
    H --> I[Denormalise joint fields]
```
