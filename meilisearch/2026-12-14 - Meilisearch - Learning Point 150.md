---
title: "2026-12-14 - Meilisearch - Learning Point 150"
tags:
  - learning
  - meilisearch
created: 2026-12-14
---

# The Searcher's Blind Spot: Why Your Query Returns Nothing You Can See

## English

When a search returns zero hits, the instinct is to blame the query, but the engine is usually telling you the truth about a mismatch somewhere upstream. The most common invisible culprit is the searchableAttributes allowlist: if a field is not in that list, its contents are simply not indexed for matching, so a document can contain the word you typed and still never appear. The second is the primary key and document identity: if a document failed to index because its ID was missing or duplicated, it is not in the index at all, and no query will find it. The third is tokenisation and normalisation, where punctuation, separators, or unusual scripts split or merge words in ways you did not anticipate. A disciplined diagnostic order saves hours: first confirm the document exists by fetching it directly through the document endpoint, then confirm the field is searchable, then confirm the query matches a token rather than a substring, and only then start tuning relevance. It also helps to test with a single word from the document rather than the full phrase, because phrase matching is stricter than token matching. Treating 'no results' as a data question before a relevance question is the habit that separates a calm debugging session from an afternoon of guessing.

## 中文

當搜尋回傳零筆結果，直覺會怪查詢寫錯，但引擎通常只是誠實地告訴你：上游某處對不上。最常見的隱形元兇是 searchableAttributes 白名單：如果某個欄位不在清單裡，它的內容根本不會被索引來做匹配，所以一份檔案即使含有你打的字，也永遠不會出現。第二個是主鍵與檔案身分：如果某份檔案因為 ID 缺失或重複而索引失敗，它根本不在索引裡，任何查詢都找不到它。第三個是分詞與正規化，標點、分隔符或不尋常的文字系統會以你沒預期的方式把詞切開或合併。有紀律的診斷順序能省下好幾小時：先透過 document endpoint 直接抓取，確認檔案存在；再確認欄位是可搜尋的；再確認查詢匹配的是詞元而不是子字串；最後才開始調 relevance。用檔案裡的單一個詞而不是整句來測試也有幫助，因為片語匹配比詞元匹配嚴格得多。把「沒有結果」先當成資料問題、再當成 relevance 問題，就是冷靜除錯和瞎猜一整個下午之間的分水嶺。

## Key Takeaway

Debug empty results as a data problem first: confirm the document exists, the field is searchable, and the query matches a token before touching relevance.

## Related Concepts
- searchableAttributes allowlist
- document endpoint lookup

## Diagram
```mermaid
flowchart TD
    A[Zero hits returned] --> B[Fetch document by ID]
    B --> C[Document exists]
    C --> D[Field in searchableAttributes]
    D --> E[Query matches token]
    E --> F[Test single word]
    F --> G[Tune relevance]
    C --> H[Check primary key and duplicates]
```
