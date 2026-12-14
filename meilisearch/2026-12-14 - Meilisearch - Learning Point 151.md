---
title: "2026-12-14 - Meilisearch - Learning Point 151"
tags:
  - learning
  - meilisearch
created: 2026-12-14
---

# Synonyms Are a Double-Edged Sword: Precision Lost in the Name of Recall

## English

Synonyms in Meilisearch are directional mappings: you declare that a query term should also match another term, and the engine expands the query accordingly. If you want the two words to be interchangeable you must declare both directions, and that is what the docs call a mutual association; a single direction is a one-way association, where a search for the reverse term can still surface the other one but ranks it lower. This is powerful for bridging vocabulary gaps, such as mapping 'laptop' to 'notebook' or 'sneakers' to 'trainers', and it directly improves recall, meaning more relevant documents surface. But every synonym you add also broadens the query, and broad queries dilute precision, meaning irrelevant documents creep into the top results. The danger compounds with multi-word synonyms and chains, where A maps to B and B maps to C, creating expansions you did not intend and cannot easily see in the results. The disciplined approach is to add synonyms only for genuine, observed vocabulary mismatches, ideally sourced from real query logs, and to keep the mapping set small and auditable. Test each addition against a small set of golden queries to see whether it helps the queries you care about without hurting the ones you do not. Remember that synonyms are a settings change, not a document change — but changing them triggers a full reindex of the affected index, along with stop words, typo tolerance, the dictionary, filterable and sortable attributes and several others. That makes each change more expensive than it looks, so experiment on a small index first and treat the synonyms object as something easy to accumulate into a tangle. Treat the synonyms object like a piece of code: version it, review it, and prune it when it stops earning its keep.

## 中文

Meilisearch 的同義詞是有方向的映射：你宣告某個查詢詞也應該匹配另一個詞，引擎就會相應地擴展查詢。若要兩個詞可以互換，就必須同時宣告兩個方向，官方文件稱之為「互惠關聯」；只宣告單一方向則是「單向關聯」，反向搜尋仍可能浮現另一個詞，但排名會較低。這對於跨越詞彙落差很有力，例如把「laptop」映射到「notebook」、把「sneakers」映射到「trainers」，它直接提升召回率（recall），也就是讓更多相關文件浮現。但你加的每一個同義詞同時也擴大了查詢，而寬泛的查詢會稀釋精確度（precision），意思是無關文件會悄悄爬進前段結果。多詞同義詞和鏈式映射會讓危險加倍，例如 A 映射到 B、B 映射到 C，產生你沒打算要、而且在結果裡也不容易看出來的擴展。有紀律的做法是：只為真正觀察到的詞彙落差加同義詞，最好來自真實的查詢日誌，並讓映射集保持小而可稽核。每一項新增都要用一小組黃金查詢來測試，看看它有沒有幫到你關心的查詢、又沒有害到其他查詢。記住同義詞是設定變更而不是文件變更——但改動它會觸發受影響索引的完整重建，與停用詞、容錯設定、字典、可過濾與可排序屬性等多項設定一樣。所以每次改動的代價都比表面看來的高，宜先在小型索引上實驗，同時也容易累積成一團亂麻。把同義詞物件當成程式碼來對待：納入版本控制、做審查，當它不再值得保留時就修剪掉。

## Key Takeaway

Synonyms raise recall but cost precision, so add them only for observed vocabulary gaps, test them against golden queries, and prune them like code.

## Related Concepts
- synonyms settings object
- recall versus precision trade-off

## Diagram
```mermaid
flowchart TD
    A[Query term] --> B[Synonyms object]
    B --> C[Query expansion]
    C --> D[More documents matched]
    D --> E[Higher recall]
    C --> F[Broader query]
    F --> G[Lower precision]
    G --> H[Prune and review]
```
