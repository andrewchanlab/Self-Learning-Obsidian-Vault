---
title: "2026-12-04 - Meilisearch - Learning Point 119"
tags:
  - learning
  - meilisearch
created: 2026-12-04
---

# The Synonyms Object in Depth: One-Way Mappings, Multi-Word Phrases, and the Cost of Over-Aliasing

## English

Synonyms in Meilisearch are declared as an object whose keys are the trigger terms and whose values are arrays of terms that should be treated as equivalent at query time. The critical subtlety is that a synonym mapping is directional: if you write {"nyc": ["new york", "new york city"]}, a query for "nyc" will match documents containing "new york" as a synonym, but "new york" is not synonym-expanded back into "nyc". To get a mutual association, where the terms are treated as the same word in both directions, you must declare both directions explicitly, either as two separate keys or by including each term in every relevant value array. This surprises people who assume synonyms are symmetric, and it is the single most common reason a synonym setting appears to work in one direction but not the other. Note that the reverse direction is not always a hard exclusion: documents containing only "nyc" may still surface for a "new york" query through other mechanisms such as typo tolerance, but they will be ranked lower than true synonym matches because the exactness ranking rule favours exact words.

Multi-word phrases are allowed on both sides. A key can be a phrase like "san francisco" and a value can be a phrase like "sf" or "frisco". Meilisearch tokenises these phrases and treats the whole group as one synonym unit, so the phrase is matched as a sequence rather than as independent words. This is what lets you map abbreviations, brand aliases, and regional spellings without polluting the normal token stream. However, phrases on the value side are matched against the *searchable* text, so if your documents store "SF" as a standalone token, a multi-word key will not necessarily find it — the tokenisation of the document and the tokenisation of the synonym must agree.

Synonyms interact with typo tolerance in a way that is easy to get wrong. Typo tolerance does not apply to synonym lookup: synonym expansion is a literal table match on the query term, so a misspelled trigger word will not reach the synonym entry at all. If users frequently misspell the alias (for example typing "friscoo" when the key is "frisco"), you need to add the misspelled form as its own key, or rely on the typo engine matching the *value* term directly against the document. There is no wildcard or regex in the synonyms object; it is a literal lookup table, and that literalness is both its strength (predictable) and its weakness (brittle against messy input).

The performance cost of synonyms is real but bounded. Every synonym key that matches a query term expands the candidate set that the retrieval phase must consider, which means more postings lists to intersect and more documents to rank. A synonym that maps one common word to twenty alternatives can multiply the work of a query by an order of magnitude, and because ranking still runs on the expanded set, latency grows with the size of the expansion, not just with the number of hits returned. The practical rule is to keep value arrays short (a handful of genuinely equivalent terms) and to avoid making very common stop-word-like terms into synonym keys.

Operationally, synonyms are a settings-level object, so changing them does not require reindexing documents — the engine re-reads the synonym table at query time. That makes synonyms one of the cheapest relevance levers you have, and one of the most tempting to over-use. The disciplined approach is to treat the synonym list as a curated artefact: derive candidates from real query logs (queries that return zero results, or queries where users immediately rephrase), add them in small batches, and measure the effect on both recall and latency before adding more. A synonym list that grows without measurement becomes a relevance liability rather than an asset.

## 中文

Meilisearch 的同義詞（synonyms）係以一個物件宣告：key 係觸發詞，value 係一組應該在查詢時被視為等價嘅詞。最關鍵嘅微妙之處係：同義詞映射係有方向嘅。如果你寫 {"nyc": ["new york", "new york city"]}，查「nyc」會以同義詞方式搵到含有「new york」嘅文件，但「new york」唔會被同義詞擴展返去「nyc」。要達到 mutual association（兩個方向都被當成同一個詞），你必須明確宣告兩個方向，可以係兩個獨立嘅 key，或者將每個詞都放入所有相關嘅 value 陣列。好多人以為同義詞係對稱嘅，呢個就係同義詞設定「一邊得一邊唔得」最常見嘅原因。不過反方向唔一定係完全排除：只含「nyc」嘅文件仍然可能透過錯字容忍等其他機制喺查「new york」時出現，但因為 exactness 排序規則偏好完全匹配嘅詞，佢哋嘅排名會低過真正嘅同義詞匹配。

多詞短語喺兩邊都容許。一個 key 可以係「san francisco」呢類短語，value 亦可以係「sf」或「frisco」呢類短語。Meilisearch 會將呢啲短語分詞，並將整組視為一個同義詞單位，所以短語係以序列方式匹配，而唔係當成獨立詞彙。呢個正正係你可以映射縮寫、品牌別名同地區拼法，而唔會汙染正常 token 流嘅原因。不過，value 邊嘅短語係對住「可搜尋」文字匹配嘅，所以如果你嘅文件將「SF」存成獨立 token，多詞 key 就未必搵到 —— 文件嘅分詞同同義詞嘅分詞必須一致。

同義詞同錯字容忍（typo tolerance）嘅互動好容易搞錯。錯字容忍唔會套用落同義詞查詢：同義詞擴展係對查詢詞做字面表匹配，所以串錯咗嘅觸發詞根本命中唔到同義詞條目。如果用戶經常串錯別名（例如打「friscoo」，而 key 係「frisco」），你要將串錯嘅形式加做獨立 key，或者倚靠錯字引擎直接對住文件匹配 value 詞。同義詞物件冇 wildcard 亦冇 regex；佢係一張字面查找表，而呢種字面性既係佢嘅優點（可預測），亦係佢嘅缺點（對凌亂輸入好脆弱）。

同義詞嘅效能成本真實但有限。每一個命中查詢詞嘅同義詞 key 都會擴大檢索階段要考慮嘅候選集，即係要交集更多 postings list、要為更多文件排名。一個將常見詞映射到二十個替代詞嘅同義詞，可以令一個查詢嘅工作量增加一個數量級；而且因為排名仍然喺擴展後嘅集合上執行，延遲會隨擴展規模增長，唔單止隨回傳結果數增長。實用原則係：value 陣列要保持短（幾個真正等價嘅詞），並避免將非常常見、近似停用詞嘅詞設為同義詞 key。

操作上，同義詞係 settings 層級嘅物件，所以改動佢唔需要重新索引文件 —— 引擎喺查詢時重新讀取同義詞表。呢個令同義詞成爲你手上最便宜嘅相關性槓桿之一，亦係最誘人過度使用嘅一個。有紀律嘅做法係將同義詞清單當成精心策劃嘅產物：從真實查詢日誌推導候選（零結果嘅查詢，或者用戶即刻改寫嘅查詢），小批量加入，並喺加更多之前量度佢對召回率同延遲嘅影響。一個無量度地增長嘅同義詞清單，會由資產變成相關性負債。

## Key Takeaway

Synonyms are a directional, literal lookup table that expands the query's candidate set at search time, so declare both directions explicitly for a mutual association and keep value arrays short and measured.

## Related Concepts
- Typo tolerance interaction with synonyms
- Query log driven relevance tuning

## Diagram
```mermaid
flowchart TD
    A[Query Token] --> B[Typo Tolerance]
    B --> C[Synonym Lookup]
    C --> D[One Way Mapping]
    D --> E[Expanded Terms]
    C --> F[Multi Word Phrase]
    F --> E
    E --> G[Searchable Documents]
    G --> H[Results]
    C --> I[Reverse Direction Missing]
    I --> H
```
