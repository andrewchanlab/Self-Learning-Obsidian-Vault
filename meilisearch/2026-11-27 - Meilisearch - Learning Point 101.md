---
title: "2026-11-27 - Meilisearch - Learning Point 101"
tags:
  - learning
  - meilisearch
created: 2026-11-27
---

# Matching Strategy: Last Word, All Words, and Frequency

## English

When you type several words into Meilisearch, the engine does not simply demand that every word appear. It walks down a ladder of matching strategies, and each rung loosens the constraint a little further. The first and strictest strategy requires every query term to match, with the final word treated as a prefix so that typing 「solar pa」 can still hit 「solar panel」. If that yields nothing, the engine drops the last word entirely and tries again; if that also fails, it removes words one at a time, and eventually falls back to matching only the most important word left. This is why a query like 「red leather jacket vintage」 can still return something useful even when no document contains all four words in that exact form.

The order in which words are dropped is not arbitrary. Meilisearch removes the least important words first, and importance here is derived from how rare a word is across the index. A word that appears in almost every document — think 「the」 or 「product」 — carries little discriminating power, so dropping it costs little. A distinctive word like a brand name or a model number is expensive to drop, so it survives longest. This is a lightweight, statistics-driven notion of importance, not a full language model, which keeps it fast and language-agnostic.

Frequency matters too. For each matched word, the engine counts how many times it occurs in a document and how many times it occurs in the field, and a document that mentions the query term repeatedly in its title will generally outrank one that mentions it once in a footnote. This is a simplified cousin of the classic term-frequency signal in information retrieval: no inverse document frequency weighting in the textbook sense, but a comparable instinct that frequent, early, and prominent occurrences are better evidence of relevance.

There is an important consequence for how you write queries and how you design documents. Because the last word is treated as a prefix, users get forgiving behaviour for free at the end of their query, but not in the middle. And because dropping words happens automatically, a search for a very specific phrase may silently degrade into a broader match rather than returning zero results — which is usually what you want for a search box, but can surprise you if you expected strict AND semantics. If you genuinely need all words present, that is a job for filters or a different query shape, not for the default matching behaviour.

Finally, matching strategy interacts with ranking. The engine first finds candidates using the loosest strategy that returns any hits, then ranks them; a document that matched more of the query words tends to rise because the ranking rules reward proximity and attribute position among matched terms. So the ladder is not just a fallback mechanism — it shapes which documents enter the candidate pool at all, and therefore what the ranking rules get to choose between.

## 中文

當你在 Meilisearch 輸入幾個字詞，引擎並不是簡單地要求每個字都出現。它會沿著一道「匹配策略」的階梯往下走，每一級都把限制放寬一點。最嚴格的第一級要求所有查詢字詞都匹配，而最後一個字會當作前綴處理，所以輸入「solar pa」仍然可以命中「solar panel」。如果這樣找不到結果，引擎就乾脆丟掉最後一個字再試；若仍然失敗，就逐個字刪去，最後退到只用剩下的最重要那個字來匹配。這就是為何像「red leather jacket vintage」這種查詢，即使沒有任何文件同時包含這四個字，仍然可能返回有用的結果。

丟字的次序並非隨機。Meilisearch 會先刪去最不重要的字，而「重要」是根據該字在整個索引中有多罕見來判斷。一個幾乎每份文件都出現的字——例如「the」或「product」——鑑別力很低，丟掉它代價很小。相反，品牌名或型號這類獨特的字丟掉代價很高，所以會留到最後。這是一種輕量、由統計驅動的重要性概念，而不是完整語言模型，因此既快又與語言無關。

字頻也很重要。對每個匹配到的字，引擎會計算它在某份文件中出現多少次、在該欄位中出現多少次；一份在標題中反覆提到查詢詞的文件，通常會排在只在腳註提過一次的文件之上。這是傳統資訊檢索中「詞頻」訊號的簡化親戚：沒有教科書式的逆文件頻率加權，但有著相同的直覺——頻繁、靠前、顯眼的出現，是相關性的較好證據。

這對你如何寫查詢、如何設計文件都有重要影響。由於最後一個字被當作前綴，使用者在查詢結尾免費得到寬容行為，但查詢中間並沒有。而由於丟字是自動發生的，一個非常具體的短語查詢可能會悄悄退化成較寬鬆的匹配，而不是返回零結果——對搜尋框而言這通常正是你想要的，但如果你期望嚴格的 AND 語義就會感到意外。若你真的需要所有字都出現，那是過濾器或另一種查詢形式的責任，而不是預設匹配行為的責任。

最後，匹配策略與排名互相影響。引擎先用能返回任何結果的最寬鬆策略找出候選文件，然後才排名；匹配到較多查詢詞的文件通常會上升，因為排名規則會在已匹配的字詞之間獎勵鄰近度和欄位位置。所以這道階梯不只是後備機制——它決定了哪些文件能進入候選池，從而決定排名規則可以在哪些文件之間作選擇。

## Key Takeaway

Meilisearch matches by progressively loosening constraints — dropping the least distinctive words first and treating the final word as a prefix — so recall is high by default and strict AND semantics must be requested explicitly.

## Related Concepts
- Ranking rules as a lexicographic sort
- Prefix search and word-prefix matching

## Diagram
```mermaid
flowchart TD
    A[Query Words] --> B[All Words Last Prefix]
    B --> C{Match Found}
    C -->|yes| D[Rank By Frequency]
    C -->|no| E[Drop Last Word]
    E --> F[Drop Least Important Words]
    F --> G[Match Most Important Word]
    G --> D
```
