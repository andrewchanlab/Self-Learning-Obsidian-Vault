---
title: "2026-12-06 - Meilisearch - Learning Point 125"
tags:
  - learning
  - meilisearch
created: 2026-12-06
---

# The _geo Field and the Shape of a Location Document

## English

Geo search in Meilisearch is not a separate index or a special query mode; it is an ordinary field named `_geo` whose value is an object with `lat` and `lng` keys, and the engine treats it specially only because of that reserved name. A document might look like `{"id": 1, "name": "Cafe", "_geo": {"lat": 48.8566, "lng": 2.3522}}`. The leading underscore is a convention Meilisearch uses for reserved fields, so you should avoid naming your own fields with that prefix. Because `_geo` is just a field, it travels with the document through the same indexing pipeline as everything else — it is stored, and its coordinates are extracted into a structure the engine can use for distance computation. If you omit `_geo`, the document is simply not geo-searchable; it still matches text queries normally.

To use `_geo` in a filter or sort, you must first declare it. In the index settings, you add `_geo` to `filterableAttributes` (so you can write `_geoRadius(lat, lng, meters)` or `_geoBoundingBox(...)` in a filter expression) and, if you want distance-based ranking, to `sortableAttributes` as well. This is the same settings-then-write discipline that applies to every other filterable field: changing `filterableAttributes` is a settings update that can trigger reindexing, so plan it before you have a million documents. A common mistake is adding geo documents and then wondering why `_geoRadius` returns an error — the field is present in the data but not declared filterable.

The `_geoRadius(lat, lng, distance_in_meters)` filter is the workhorse: it keeps only documents whose coordinates fall within the circle. `_geoBoundingBox` uses a rectangle defined by two corners, which is cheaper for map viewports because a viewport is rectangular, not circular. Both are filter expressions, meaning they compose with other filters using `AND`/`OR` and with the usual query string. You can also sort by `_geoPoint(lat, lng)` to order results by distance from a reference point, and the response can include a `_geoDistance` field telling you how far each hit is. That distance is computed at query time from stored coordinates, not precomputed per query.

One subtlety: geo distance is a great-circle distance on a sphere approximation, so it is accurate enough for "within 5 km" but not a substitute for a routing engine. Another: because `_geo` is a single object, a document represents one point. If a store has multiple branches, you either create one document per branch or store branch coordinates in a separate index — Meilisearch will not fan out a single document into many locations. And because geo filters run as part of candidate retrieval, a tight radius is actually a performance win: fewer candidates reach the ranking stage.

Think of `_geo` as a passport stamp on a document. The document is still a document; the stamp just lets the engine answer a different kind of question about it. The practical checklist is short: name the field exactly `_geo`, declare it filterable (and sortable for distance ranking), keep one point per document, and remember that changing these declarations is a settings operation with the same reindex cost as any other filterable attribute change.

## 中文

Meilisearch 的地理搜尋並不是另一個獨立索引或特殊查詢模式；它就是一個名為 `_geo` 的普通欄位，其值是一個帶有 `lat` 與 `lng` 鍵的物件，引擎只因為這個保留名稱才特別對待它。一份檔案可能長這樣：`{"id": 1, "name": "Cafe", "_geo": {"lat": 48.8566, "lng": 2.3522}}`。開頭的下劃線是 Meilisearch 用來標示保留欄位的慣例，所以你自己命名的欄位應避免用這個字首。正因為 `_geo` 只是個欄位，它會跟其他東西一樣走過同一條索引管線——它被儲存，而其座標會被抽取到一個引擎能用來計算距離的結構中。如果你省略 `_geo`，該檔案就只是無法做地理搜尋；它仍然能正常匹配文字查詢。

若要在過濾或排序中使用 `_geo`，你必須先宣告它。在索引設定中，你把 `_geo` 加入 `filterableAttributes`（這樣你才能在過濾表示式中寫 `_geoRadius(lat, lng, meters)` 或 `_geoBoundingBox(...)`），而如果你想要以距離排序，還要加入 `sortableAttributes`。這與其他所有可過濾欄位一樣，遵循「先設定、後寫入」的紀律：變更 `filterableAttributes` 是一次設定更新，可能觸發重新索引，所以要在你有一百萬份檔案之前就規劃好。常見的錯誤是：加入地理檔案後，卻納悶為何 `_geoRadius` 回傳錯誤——欄位資料明明存在，卻沒有宣告為可過濾。

`_geoRadius(lat, lng, distance_in_meters)` 過濾器是主力：它只保留座標落在該圓形範圍內的檔案。`_geoBoundingBox` 則用兩個角定義的矩形，對地圖視窗來說更便宜，因為視窗是矩形而非圓形。兩者都是過濾表示式，意思是它們能與其他過濾條件用 `AND`／`OR` 組合，也能與一般查詢字串並用。你也可以用 `_geoPoint(lat, lng)` 排序，讓結果依與參考點的距離排列，而回應可包含 `_geoDistance` 欄位告訴你每個命中項有多遠。那個距離是在查詢時從已儲存的座標計算出來的，不是每次查詢預先算好的。

有個微妙之處：地理距離是球面近似上的大圓距離，對「五公里內」夠準確，但不能取代路徑規劃引擎。另一點：因為 `_geo` 是單一物件，一份檔案代表一個點。若一家店有多個分店，你要嘛每個分店一份檔案，要嘛把分店座標存在另一個索引——Meilisearch 不會把單一檔案展開成多個地點。而且因為地理過濾是在候選檢索階段執行，半徑收得越緊其實是效能上的優勢：越少候選進入排名階段。

把 `_geo` 想成檔案上的入境章。檔案還是檔案；印章只是讓引擎能回答關於它的另一種問題。實務檢查清單很短：欄位名稱就用 `_geo`、把它宣告為可過濾（若要距離排序則還要可排序）、每份檔案一個點，並記住變更這些宣告是和任何可過濾屬性變更一樣的設定操作，有同樣的重新索引成本。

## Key Takeaway

Geo search is just a reserved `_geo` field that must be declared filterable (and sortable for distance) before radius, bounding-box, or distance-ranking queries will work.

## Related Concepts
- Filterable attributes and reindex cost
- Geo ranking and distance sort

## Diagram
```mermaid
flowchart TD
    A[Document with _geo field] --> B[Same indexing pipeline]
    B --> C[Coordinates extracted]
    C --> D[Geo structure stored]
    E[Index settings] --> F[Declare _geo filterable]
    F --> G[Declare _geo sortable]
    G --> H[Geo filter and sort works]
    D --> H
```
