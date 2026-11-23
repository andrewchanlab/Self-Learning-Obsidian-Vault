---
title: "2026-11-23 - Meilisearch - Learning Point 87"
tags:
  - learning
  - meilisearch
created: 2026-11-23
---

# The Distinct Attribute: Deduplicating Results Without Losing Documents

## English

A catalogue often holds many documents that are near-duplicates: the same product in three colours, the same article syndicated from five sources, the same hotel listed by ten booking sites. Left alone, a search for 'red running shoe' might return fifteen variants of one shoe and bury everything else. Meilisearch solves this with the distinctAttribute setting: you nominate one field, and the engine returns at most one hit per distinct value of that field, keeping the best-ranked representative.

Under the hood this is a de-duplication pass applied after ranking. Documents are still indexed individually and still compete on all the ranking rules; the engine simply walks the ranked list and drops any hit whose distinct attribute value has already been seen. That means the surviving document is the highest-ranked member of its group, not an arbitrary one, and the total number of hits reported reflects the de-duplicated count. The other variants are not deleted, they are just suppressed for that query.

Choosing the field is the design decision. For a product catalogue, a stable identifier like a canonical product ID works well; for articles, a story or cluster ID; for hotels, the hotel's own ID rather than the listing ID. If you pick something too granular, like the document's own primary key, distinct does nothing because every value is unique. If you pick something too coarse, like category, you will collapse your entire result set to one hit per category, which is rarely what you want.

A subtlety: distinct interacts with pagination. Because the engine filters after ranking, the reported estimatedTotalHits is the de-duplicated total, and paging through results behaves consistently. But if you also use facets, facet counts are computed over the matching documents, so you may see facet counts that exceed the number of distinct hits you can actually page through. Understanding that gap prevents confusing dashboards.

Distinct is not the same as filtering. Filtering removes documents from consideration entirely; distinct keeps them indexed and searchable but hides duplicates from a single result list. If a user searches specifically for the blue variant, the blue document can still surface as the representative of its group if it ranks highest for that query. That is the behaviour you want: one clean result per real-world entity, chosen by relevance rather than by an arbitrary tie-break.

## 中文

一個商品目錄往往有好多近乎重複嘅檔案：同一款產品三個顏色、同一篇文章由五個來源轉載、同一間酒店喺十個訂房網站上架。如果唔處理，搜尋「紅色跑鞋」可能返返嚟十五個同一款鞋嘅變體，將其他嘢全部淹沒。Meilisearch 用 distinctAttribute 設定解決呢個問題：你指定一個欄位，引擎就對該欄位每個唔同值最多隻返一個命中結果，並且保留排名最高嘅代表。

底層嚟講，呢個係喺排名之後套用嘅一個去重步驟。檔案仍然逐份被索引，仍然喺所有排名規則上面競爭；引擎只係行一次已排序清單，丟棄任何 distinct 欄位值已經見過嘅命中結果。即係話，存活嘅檔案係佢所屬組別入面排名最高嘅成員，唔係隨便揀一個，而回報嘅命中總數亦反映去重後嘅數量。其餘變體冇被刪除，只係喺嗰個查詢入面被抑制。

揀邊個欄位係設計決定。對商品目錄嚟講，一個穩定嘅識別碼例如正規產品 ID 效果好好；對文章嚟講，用故事或者叢集 ID；對酒店嚟講，用酒店本身嘅 ID 而唔係上架編號。如果你揀得太細，例如檔案自己嘅主鍵，distinct 就完全冇作用，因為每個值都獨一無二。如果你揀得太粗，例如類別，你就會將成個結果集壓到每個類別一個命中，好少係你想要嘅。

有個微妙位：distinct 同分頁會互動。因為引擎係喺排名之後過濾，回報嘅 estimatedTotalHits 係去重後嘅總數，而逐頁翻結果嘅行為係一致嘅。但如果你同時用 facets，facet 計數係喺匹配檔案上面計，所以你可能會見到 facet 計數大過你實際可以翻到嘅去重命中數。明白呢個差距，就唔會被儀錶板搞到一頭霧水。

Distinct 唔等同於過濾。過濾係將檔案完全排除喺考慮之外；distinct 就保留佢哋喺索引入面、仍然可搜尋，只係喺單一結果清單入面隱藏重複。如果使用者特登搜尋藍色變體，藍色嗰份檔案只要喺嗰個查詢排最高，仍然可以作為佢組別嘅代表浮面。呢個正正係你想要嘅行為：每個真實世界實體一個乾淨結果，由相關度而唔係任意 tie-break 揀出嚟。

## Key Takeaway

Distinct attribute collapses near-duplicate documents to their best-ranked representative at query time, without deleting or filtering anything.

## Related Concepts
- Ranking rules as a lexicographic sort
- Faceted search and aggregation

## Diagram
```mermaid
flowchart TD
    A[Query] --> B[Ranked Hits]
    B --> C[Walk Ranked List]
    C --> D{Distinct Value Seen}
    D -->|No| E[Keep Hit]
    D -->|Yes| F[Drop Hit]
    E --> G[Add Value To Seen]
    G --> C
    F --> C
    E --> H[DeDuplicated Results]
```
