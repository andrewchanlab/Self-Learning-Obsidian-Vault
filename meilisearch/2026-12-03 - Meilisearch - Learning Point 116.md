---
title: "2026-12-03 - Meilisearch - Learning Point 116"
tags:
  - learning
  - meilisearch
created: 2026-12-03
---

# The Two-Phase Query: Candidate Retrieval Before Ranking

## English

Most people imagine a search engine as a sorting machine that scores every document and then orders them. Meilisearch does not work that way. A query is split into two distinct phases: retrieval, where the engine consults its inverted index to find the set of documents that could possibly match, and ranking, where only that candidate set is scored against the ranking rules. The inverted index maps each term to a posting list — the list of document IDs containing that term — so retrieval is essentially a series of list intersections and unions rather than a scan over the whole corpus. This is why a million-document index can answer in single-digit milliseconds: the work scales with how many documents contain your words, not with how many documents exist.

The retrieval phase is where several of the engine's signature behaviours are actually implemented. Prefix search means that for the final word of a query, the engine must find every term in its dictionary that starts with those characters, then union their posting lists. Typo tolerance means the engine expands each query term into neighbouring terms within a certain edit distance, again unioning posting lists. Stop words and separators have already been stripped at index time, so they never enter retrieval at all. Each of these features multiplies the number of posting lists that must be touched, which is the real reason a sloppy one-word query can be more expensive than a precise three-word one.

The candidate set is then handed to ranking, which applies the ranking rules in order as a lexicographic sort: words, typo, proximity, attribute, sort, exactness, and any custom rules you have added. Crucially, ranking never sees documents that retrieval did not produce. If your searchable attributes allowlist silently excludes the field a user is searching for, retrieval returns nothing and ranking has nothing to sort — no amount of relevance tuning will help. This is the single most common reason a search 'returns nothing even though the data is there'.

A useful analogy is a library. Retrieval is the card catalogue: you look up a word, get a drawer of index cards, and combine drawers when you have several words. Ranking is the librarian glancing at that stack of cards and deciding which to hand you first, based on how well the title matches, how close the words sit together, and which field the word appeared in. The librarian never walks the shelves; the catalogue already narrowed the world down.

Understanding this split changes how you debug. When results are missing, the problem is almost always in retrieval: a document was never indexed, a field is not searchable, a word was removed as a stop word, or the matching strategy required all words and one was misspelled beyond tolerance. When results are present but badly ordered, the problem is in ranking: rules, attribute order, or custom signals. Diagnosing which phase is misbehaving is the first step in every relevance investigation.

## 中文

大部分人想像搜尋引擎是一部排序機器：為每份文件打分，然後排好次序。Meilisearch 並不是這樣運作。一個查詢會分成兩個截然不同的階段：擷取（retrieval），即引擎查閱它的倒排索引，找出「有可能符合」的文件集合；以及排名（ranking），只對這批候選文件依排名規則評分。倒排索引把每個詞彙對應到一條 posting list（倒排列表）——即包含該詞的文件 ID 清單——所以擷取本質上是一連串清單的交集與聯集，而不是掃描整個語料庫。這就是為何一個百萬份文件的索引可以在個位數毫秒內回應：工作量取決於「有多少文件含你的字」，而不是「總共有多少文件」。

擷取階段正是引擎幾項招牌行為真正實現的地方。前綴搜尋（prefix search）意思是：對於查詢的最後一個字，引擎要在自己的詞典裡找出所有以該串字元開頭的詞，再把它們的 posting list 聯集起來。錯字容忍（typo tolerance）意思是：引擎把每個查詢詞擴展成某個編輯距離內的鄰近詞，同樣做聯集。停用詞（stop words）與分隔符（separators）在建立索引時已被剔除，所以根本不會進入擷取。以上每個功能都會令需要觸碰的 posting list 數量倍增，這才是「一個馬虎的單字查詢可能比精確的三字查詢更貴」的真正原因。

候選集合之後交給排名，排名把排名規則依序當作字典序排序（lexicographic sort）套用：words、typo、proximity、attribute、sort、exactness，以及你自訂的規則。關鍵是：排名永遠看不到擷取沒有產生的文件。如果你設定的可搜尋屬性白名單（searchable attributes allowlist）悄悄排除了使用者正在搜尋的欄位，擷取就會回傳空集合，排名也就無從排序——再怎麼調校相關性都救不了。這是「資料明明在，搜尋卻回傳空白」最常見的單一原因。

一個貼切的比喻是圖書館。擷取就是卡片目錄：你查一個詞，拿到一抽屜索引卡，有多個詞時就把幾屜卡片合併。排名就是館員瞄一眼那疊卡片，根據標題吻合程度、詞語彼此距離、詞語出現在哪個欄位，決定先交哪一張給你。館員從不走去書架；目錄早已把世界收窄了。

明白這個分界會改變你除錯的方式。結果缺失時，問題幾乎總在擷取：文件從未建立索引、欄位不可搜尋、某個詞被當成停用詞剔除，或者匹配策略要求所有詞而其中一個拼錯到超出容忍範圍。結果存在但排序很差時，問題就在排名：規則、屬性次序或自訂信號。判斷是哪個階段出錯，是每次相關性調查的第一步。

## Key Takeaway

A Meilisearch query is retrieval first (inverted-index posting lists) and ranking second (lexicographic rules), so missing results are a retrieval bug and badly ordered results are a ranking bug.

## Related Concepts
- Inverted index posting lists
- Lexicographic ranking rules

## Diagram
```mermaid
flowchart TD
    A[User Query] --> B[Strip Stop Words]
    B --> C[Inverted Index Lookup]
    C --> D[Prefix Expansion]
    D --> E[Typo Expansion]
    E --> F[Candidate Set]
    F --> G[Ranking Rules]
    G --> H[Ordered Results]
```
