---
title: "2026-12-05 - Meilisearch - Learning Point 122"
tags:
  - learning
  - meilisearch
created: 2026-12-05
---

# The Default Ranking Rules, Explained One by One

## English

Meilisearch ships with a fixed, ordered list of ranking rules that act like a series of tie-breakers in a sports league table: the first rule decides as much as it can, and only when two candidates are still equal does the next rule get a say. Understanding that order is the single most useful piece of knowledge for predicting why a result appears where it does. The default order is: words, typo, proximity, attributeRank, sort, wordPosition, exactness. Each rule is a comparison function applied to every matching document, and the engine sorts lexicographically across them. (Older Meilisearch releases shipped a single combined 'attribute' rule, which is equivalent to using attributeRank and wordPosition together; the two cannot be combined with it.)

The 'words' rule counts how many of the query terms a document actually matched, so a document containing all three query words outranks one containing only two. The 'typo' rule compares the total number of typos the engine had to tolerate to match the query, so a document matched with zero edits beats one matched with two. 'Proximity' measures how close together the matched query terms appear in the document — words adjacent to each other score better than words scattered across separate paragraphs. This is why a phrase like 'red shoes' ranks a document saying 'red shoes' above one saying 'red ... (three paragraphs later) ... shoes'.

The 'attributeRank' rule uses the position of the matched field in your searchableAttributes list: a hit in the first attribute outranks a hit in the third, even if everything else is identical, while 'wordPosition' breaks ties by the position of the matched word inside that field. The 'sort' rule is a built-in rule that handles the query-time 'sort' parameter, so it is active by default rather than an empty slot. Custom ranking rules (written as 'attribute:asc' or 'attribute:desc') are appended after all the built-in rules, at the bottom of the list, which means they only break ties among documents that are otherwise equally relevant. Finally, 'exactness' rewards documents whose matched words appear exactly as typed rather than as a prefix or a stemmed variant.

Two practical consequences follow. First, because the list is ordered and evaluated lexicographically, a document that wins on 'words' cannot be overtaken by a document that only wins on 'proximity' — the earlier rule is absolute. Second, you can reorder the list or insert custom rules, but you cannot make ranking rules 'weighted' in the way a machine-learning ranker would; each rule is a strict comparison, not a score you can multiply by 0.3. If you want a business signal (say, inventory in stock) to dominate typo tolerance, you place it earlier in the list. That is the whole tuning model, and it is worth internalising before you touch anything else.

## 中文

Meilisearch 內建一組固定且有次序的排名規則（ranking rules），運作方式就像體育聯賽積分表上的一連串決勝條件：第一條規則會盡可能分出高下，只有當兩個候選結果仍然打成平手時，下一條規則才有發言權。理解這個次序，是預測某個結果為何排在某個位置最有用的一件事。預設次序是：words、typo、proximity、attributeRank、sort、wordPosition、exactness。每條規則都是一個套用到每份符合文件上的比較函式，而引擎會依這個次序做字典式（lexicographic）排序。（較舊版本的 Meilisearch 只有一條合併的「attribute」規則，等同於同時使用 attributeRank 與 wordPosition，而且不可與後兩者並存。）

「words」規則計算文件實際命中了多少個查詢詞，所以包含全部三個查詢詞的文件會排在只包含兩個的文件前面。「typo」規則比較引擎為了命中查詢而容忍的錯字總數，所以零次編輯就命中的文件會勝過需要兩次編輯的文件。「proximity」衡量命中的查詢詞在文件中的距離有多近——彼此相鄰的詞得分優於散落在不同段落的詞。這就是為何「red shoes」這種詞組會把寫著「red shoes」的文件排在寫著「red……（三段之後）……shoes」的文件前面。

「attributeRank」規則使用命中欄位在 searchableAttributes 清單中的位置：命中第一個屬性的結果會勝過命中第三個屬性的結果，即使其他一切完全相同；「wordPosition」則以命中詞在該欄位內的位置作為次級決勝條件。「sort」本身是內建規則，負責處理查詢時的「sort」參數，因此預設已經生效，並非一個空插槽。自訂排名規則（寫成「attribute:asc」或「attribute:desc」）會附加在所有內建規則之後、清單的最底部，因此只在其他條件同樣相關的文件之間才起破同分作用。最後，「exactness」會獎勵那些命中詞以你輸入的原樣出現、而非以字首或詞幹變體出現的文件。

由此可得出兩個實際後果。第一，因為清單有次序並以字典序評估，在「words」上勝出的文件不可能被只在「proximity」上勝出的文件超越——較早的規則是絕對的。第二，你可以重排清單或插入自訂規則，但你無法讓排名規則變成機器學習排序器那種「加權」形式；每條規則都是嚴格的比較，而不是可以乘上 0.3 的分數。如果你希望某個商業訊號（例如有現貨）壓過錯字容忍，就把它放在清單較前的位置。這就是整個調校模型，在動手改任何東西之前值得先內化。

## Key Takeaway

Meilisearch's ranking rules are an ordered list of strict tie-breakers evaluated lexicographically, so the position of a rule matters more than any notion of weight.

## Related Concepts
- Ranking Rules as a Lexicographic Sort
- Custom Ranking Rules

## Diagram
```mermaid
flowchart TD
    A[Query matches documents] --> B[Rule 1 words]
    B --> C[Rule 2 typo]
    C --> D[Rule 3 proximity]
    D --> E[Rule 4 attributeRank]
    E --> F[Rule 5 sort]
    F --> G[Rule 6 wordPosition]
    G --> H[Rule 7 exactness]
    H --> I[Final ranked results]
    B -->|tie| C
    C -->|tie| D
    D -->|tie| E
    E -->|tie| F
    F -->|tie| G
    G -->|tie| H
    H --> J[Custom rules appended last]
    J --> I
```
