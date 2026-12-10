---
title: "2026-12-11 - Meilisearch - Learning Point 140"
tags:
  - learning
  - meilisearch
created: 2026-12-11
---

# The Default Search Pipeline: What Happens Between Your Query and Your Hits

## English

When you POST a query to /indexes/{uid}/search, Meilisearch does not simply scan documents. It runs a fixed pipeline: tokenisation, candidate retrieval, then ranking. First the query string is normalised and split into words using the same tokeniser that processed your documents at index time — this is why character normalisation and separators matter so much, because a query token must match a document token after the same treatment. Each word is then looked up in the inverted index, which maps a term to the list of documents containing it, and the engine builds a candidate set. Because prefix search is on by default, the last word of the query is also expanded to every term that starts with it, which is what makes search feel instantaneous while you type.

The candidate set is deliberately generous. Meilisearch retrieves documents matching any of the query words, then applies the ranking rules to order them. The default rules are words, typo, proximity, attributeRank, sort, wordPosition, and exactness, applied lexicographically — meaning the first rule that produces a difference decides the order, and later rules only break ties. 'Words' counts how many query terms a document matched, so a document containing all three words outranks one containing two, regardless of anything else. This is why a query for 'red running shoes' can still return a document about 'red shoes' — it simply ranks lower.

After ranking, the engine applies the query-time parameters you sent: filter narrows candidates before ranking, attributesToRetrieve controls which fields come back, and limit/offset slice the ordered list. Crucially, the engine does not fetch full documents during ranking — it ranks on internal document IDs and only materialises the stored fields for the final page of hits. That separation between 'which documents' and 'what data' is a big part of why a search over hundreds of thousands of documents still returns in single-digit milliseconds.

The response envelope then wraps the hits with metadata: estimatedTotalHits (an estimate, not an exact count, because counting exactly is expensive), processingTimeMs, query, and limit. If you need an exact count you must ask for it explicitly, and you should expect to pay for it. Understanding this pipeline turns debugging from guesswork into deduction: if a document is missing entirely, the problem is candidate retrieval (tokenisation, filter, or searchable attributes); if it is present but ranked badly, the problem is in the ranking rules or the document's field structure.

## 中文

當你向 /indexes/{uid}/search 發出 POST 請求時，Meilisearch 並不是簡單地掃描文件。它會執行一條固定的流程：分詞（tokenisation）、候選檢索（candidate retrieval），然後排序（ranking）。首先，查詢字串會被正規化，並用與建立索引時處理文件相同的分詞器拆成詞語——這正是字元正規化與分隔符如此重要的原因，因為查詢詞必須在經過相同處理後才能與文件詞匹配。接著每個詞會在倒排索引（inverted index）中查找，該索引把詞項映射到包含它的文件清單，引擎由此建立候選集。由於前綴搜尋預設開啟，查詢的最後一個詞還會展開為所有以它開頭的詞項，這就是邊打字邊搜尋感覺即時的原因。

候選集的範圍刻意寬鬆。Meilisearch 會取出匹配任何一個查詢詞的文件，然後套用排序規則來決定順序。預設規則是 words、typo、proximity、attributeRank、sort、wordPosition、exactness，以字典序（lexicographic）方式套用——意思是第一條產生差異的規則決定順序，後面的規則只用來打破平手。'Words' 計算文件匹配了多少個查詢詞，所以包含全部三個詞的文件會排在只含兩個詞的文件之前，其他因素一概不論。這就是為何搜尋「red running shoes」仍可能回傳關於「red shoes」的文件——它只是排名較低。

排序之後，引擎會套用你在請求中送出的查詢時參數：filter 在排序前縮小候選集，attributesToRetrieve 控制回傳哪些欄位，limit/offset 則切取已排序清單的一段。關鍵在於，引擎在排序期間並不會取出完整文件——它只根據內部文件 ID 排序，僅為最終那一頁結果才實體化儲存的欄位。這種「哪些文件」與「什麼資料」的分離，正是數十萬份文件仍能在個位數毫秒內回傳結果的重要原因。

回應封裝隨後把命中結果與中繼資料包在一起：estimatedTotalHits（是估計值而非精確計數，因為精確計數代價高昂）、processingTimeMs、query 和 limit。如果你需要精確數量，必須明確要求，並預期要為此付出代價。理解這條流程能把除錯從猜測變成推論：如果文件完全找不到，問題在候選檢索（分詞、過濾或可搜尋屬性）；如果文件存在但排名很差，問題就在排序規則或文件的欄位結構。

## Key Takeaway

Search is a fixed pipeline — tokenise, retrieve candidates, rank lexicographically, then fetch fields — and knowing which stage failed tells you exactly where to look.

## Related Concepts
- Inverted index
- Ranking rules

## Diagram
```mermaid
flowchart TD
    A[Query String] --> B[Tokenise and Normalise]
    B --> C[Inverted Index Lookup]
    C --> D[Prefix Expand Last Word]
    D --> E[Candidate Set]
    E --> F[Rank by Rules]
    F --> G[Apply Filter Limit Offset]
    G --> H[Fetch and Return Hits]
```
