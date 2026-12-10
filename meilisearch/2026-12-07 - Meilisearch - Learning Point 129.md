---
title: "2026-12-07 - Meilisearch - Learning Point 129"
tags:
  - learning
  - meilisearch
created: 2026-12-07
---

# Designing a Search UI That Tells the Truth When Nothing Matches

## English

The hardest moment in any search interface is the empty result. A well-built UI treats zero hits as information, not as a dead end. The engine gives you several signals to work with: the hits array is empty, estimatedTotalHits is zero, and possibly the query was normalised in a way you did not expect. Before you show 'No results found', ask what the engine actually searched for. If you enabled typo tolerance, a query with a misspelling may still match; if you did not, it may not. If your searchable attributes allowlist excludes the field the user is thinking of, the query will silently miss it.

A useful pattern is progressive relaxation. Start with the user's query as typed. If it returns nothing, retry with a looser configuration: drop filters, widen the matching strategy, or search across more attributes. Meilisearch exposes this through query-time parameters, so you can make a second request with different settings without changing the index. The UI can then say 'No exact matches, but here are results for a broader search', which is far more helpful than a blank page. The cost is an extra round trip, so debounce and only relax when the first query truly returns nothing.

Another pattern is suggestion rather than silence. If the query is close to a known term, you can surface 'Did you mean...?' by issuing a second query with a synonym or a corrected spelling. Because Meilisearch supports synonyms as an index setting, you can also bake common corrections into the index itself. The distinction matters: query-time correction is dynamic and per-request, while synonym mappings are persistent and apply to everyone. Choose based on whether the correction is universal or user-specific.

Empty states should also explain the constraints the user cannot see. If your UI applies a filter by default (say, only published items), a user searching for a draft will get nothing and be confused. Surfacing the active filters as removable chips turns an invisible constraint into a visible one. This is a UX decision, but it is grounded in how the engine works: filters are applied before ranking, so they can eliminate candidates entirely.

Finally, log the empty queries. A query that returns nothing is the most valuable data you have, because it tells you exactly where your index, your synonyms, or your document coverage is failing. Feed those queries back into your relevance work: add synonyms, adjust searchable attributes, or fix ingestion. The empty state is not a failure of the UI; it is a signal from the engine that your corpus and your users disagree, and the UI's job is to make that disagreement legible rather than hide it.

## 中文

任何搜尋介面最難處理的時刻，就是空結果。做得好的介面會把「零命中」視為資訊，而不是死胡同。引擎給你幾個可用的訊號：hits 陣列是空的、estimatedTotalHits 為零，而且查詢可能已被正規化成你意想不到的樣子。在你顯示「找不到結果」之前，先問問引擎實際搜尋了什麼。若你啟用了錯字容忍，拼錯的查詢仍可能命中；若沒啟用，就可能完全落空。若你的可搜尋屬性允許清單排除了使用者心裡想的那個欄位，查詢就會無聲地錯過它。

一個有用的模式是「逐步放寬」。先以使用者輸入的原樣查詢。若毫無結果，就用更寬鬆的設定重試：移除過濾、放寬匹配策略，或擴大搜尋屬性範圍。Meilisearch 透過查詢時參數暴露這些能力，所以你可以用不同設定發出第二次請求，而無需改動索引。介面接著可以說「沒有完全符合的結果，但以下是更廣泛搜尋的結果」，這比一片空白有用得多。代價是多一次往返，所以要做防抖（debounce），並且只在第一次查詢真的毫無結果時才放寬。

另一個模式是「建議」而非「沉默」。若查詢與某個已知詞彙很接近，你可以用同義詞或修正拼寫發出第二次查詢，呈現「你是不是想找……？」。由於 Meilisearch 把同義詞當作索引設定，你也可以把常見的修正直接烘焙進索引。這個區別很重要：查詢時修正是動態的、逐次請求的；同義詞映射則是持久的，對所有人生效。選擇取決於該修正是否普遍適用。

空狀態也應該解釋使用者看不見的限制。若你的介面預設套用某個過濾（例如只顯示已發佈項目），使用者搜尋草稿就會一無所獲並感到困惑。把生效中的過濾以可移除的標籤呈現，能把看不見的限制變成看得見的。這是 UX 決定，但根植於引擎的運作方式：過濾在排名之前套用，所以它們能徹底消滅候選文件。

最後，記錄空查詢。毫無結果的查詢是你手上最有價值的資料，因為它精確告訴你索引、同義詞或文件覆蓋率在哪裡失效。把這些查詢回饋到你的相關度工作中：加入同義詞、調整可搜尋屬性，或修正資料匯入。空狀態不是介面的失敗，而是引擎發出的訊號，表示你的語料庫與使用者意見不合，而介面的職責是讓這個分歧變得可讀，而不是把它藏起來。

## Key Takeaway

A zero-result search is a signal to be surfaced and logged, not hidden; progressive relaxation and visible filters turn an empty page into useful feedback.

## Related Concepts
- Debugging a Search That Returns Nothing: A Diagnostic Order of Operations
- Matching Strategy: Last Word, All Words, and Frequency

## Diagram
```mermaid
flowchart TD
    A[User Query] --> B[Search Request]
    B --> C{Hits Found}
    C -->|yes| D[Show Results]
    C -->|no| E[Check Query Signals]
    E --> F[Relaxed Search]
    F --> G{Hits Found}
    G -->|yes| H[Show Broader Results]
    G -->|no| I[Explain Empty State]
```
