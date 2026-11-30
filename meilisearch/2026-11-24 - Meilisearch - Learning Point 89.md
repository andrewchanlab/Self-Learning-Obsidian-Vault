---
title: "2026-11-24 - Meilisearch - Learning Point 89"
tags:
  - learning
  - meilisearch
created: 2026-11-24
---

# The Searchable Attributes Allowlist and How It Silently Excludes Fields

## English

Every field in a Meilisearch document is stored, but only the fields listed in the searchableAttributes setting are actually indexed for text search. The default is a wildcard that treats every field as searchable, which feels convenient until you add a large HTML body field or an internal notes column and discover that queries are matching against content users should never see. The allowlist is the single most consequential setting for both relevance and security, because a field that is not searchable cannot leak through a text match. Think of it as the difference between a library catalogue and the shelves: everything is on the shelves, but only the catalogue cards are searchable.

Order inside the allowlist matters, and this is the part most people miss. Meilisearch evaluates searchable attributes in the order you declare them, so a match in the first attribute outranks a match in the third when the ranking rules reach the attribute-position criterion. Declaring title before description before body is not cosmetic; it is a ranking decision expressed as configuration. If you leave the default wildcard, the engine derives an order from the document's field order, which is fragile and changes the moment someone reshuffles a JSON object.

Changing searchableAttributes is not free. Because the set of indexed terms changes, Meilisearch must rebuild the index for that attribute list, which means a reindex of every document. On a large index this is a real operation measured in minutes or hours, not milliseconds. Contrast this with settings like ranking rules or synonyms, which can be changed on a live index without reindexing. The practical rule is to decide your searchable fields early, keep non-searchable payloads (blobs, base64 images, long markdown) out of the allowlist from day one, and treat any later change as a planned maintenance event rather than a casual tweak.

A useful pattern is to denormalise aggressively for display but search narrowly. Keep a rich rendered HTML field for your front end to show, and a separate plain-text or title field that is the only searchable attribute. This keeps the inverted index small, keeps relevance predictable, and prevents a user typing a common word from matching a thousand documents because it appeared once in a footer. You can verify the effect quickly by searching for a phrase you know exists only in an excluded field and confirming zero hits.

Finally, remember that searchable attributes and displayed attributes are independent controls. Excluding a field from search does not hide it from results, and hiding it from results does not stop it from being searchable. Getting both right is what separates a search box that behaves from one that quietly surprises you in production.

## 中文

Meilisearch 文件中的每個欄位都會被儲存，但只有列在 searchableAttributes 設定中的欄位才會真正被建立索引以供文字搜尋。預設值是萬用字元，把所有欄位都當成可搜尋，這在初期很方便，直到你加入一個很大的 HTML 內文欄位或內部備註欄，才發現查詢會命中使用者根本不該看到的內容。這份允許清單是同時影響相關性與安全性最關鍵的設定，因為不可搜尋的欄位無法透過文字比對外洩。可以把它想成圖書館目錄與書架的差別：所有東西都在書架上，但只有目錄卡可以被檢索。

允許清單內的順序很重要，而這正是多數人忽略的部分。Meilisearch 會依照你宣告的順序評估可搜尋欄位，因此當排名規則走到屬性位置準則時，第一個屬性中的命中會勝過第三個屬性中的命中。把 title 宣告在 description 之前、再之前於 body，並不是裝飾，而是以設定表達的排名決策。若你保留預設的萬用字元，引擎會依文件的欄位順序推導出順序，這很脆弱，只要有人重排 JSON 物件就會改變。

變更 searchableAttributes 並非免費。由於被索引的詞彙集合改變，Meilisearch 必須為該屬性清單重建索引，也就是重新索引每一份文件。在大型索引上，這是以分鐘或小時計的實際操作，而不是毫秒級的事。對比之下，像排名規則或同義詞這類設定可以在線上索引直接變更而不需重建索引。實務原則是：及早決定可搜尋欄位，從第一天起就把非搜尋用的酬載（二進位資料、base64 圖片、長篇 markdown）排除在允許清單之外，並把日後的任何變更視為計畫性的維護事件，而非隨手的微調。

一個實用的模式是：為了顯示而大幅反正規化，但只做狹窄的搜尋。保留一個豐富的渲染後 HTML 欄位供前端顯示，另外保留一個純文字或標題欄位，作為唯一可搜尋的屬性。這能讓倒排索引保持精簡、讓相關性可預測，並避免使用者輸入一個常見詞就因為它出現在頁尾一次而命中上千份文件。你可以快速驗證效果：搜尋一個你確知只存在於被排除欄位中的詞句，並確認結果為零。

最後，記得可搜尋欄位與可顯示欄位是彼此獨立的控制項。把欄位排除在搜尋之外，並不會讓它從結果中消失；把它從結果中隱藏，也不會讓它停止被搜尋。兩者都設定正確，才是搜尋框行為可預期、而非在生產環境中悄悄給你驚喜的關鍵。

## Key Takeaway

searchableAttributes is both a relevance dial and a security boundary, and changing it forces a reindex, so decide it early and keep bulky display-only fields out of it.

## Related Concepts
- Searchable Attributes Order Is a Relevance Signal
- Index Settings Versus Document Writes: What Is Cheap and What Is Expensive

## Diagram
```mermaid
flowchart TD
    A[Document Fields Stored] --> B{searchableAttributes Setting}
    B -->|Default Wildcard| C[All Fields Indexed]
    B -->|Custom Allowlist| D[Listed Fields Indexed]
    D --> E[Order Sets Ranking]
    C --> F[Risk Exposed Content]
    E --> G[Reindex Required]
    F --> G
    G --> H[Searchable Terms Rebuilt]
```
