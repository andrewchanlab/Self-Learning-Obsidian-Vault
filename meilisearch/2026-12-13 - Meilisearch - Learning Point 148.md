---
title: "2026-12-13 - Meilisearch - Learning Point 148"
tags:
  - learning
  - meilisearch
created: 2026-12-13
---

# Search Is a Conversation: Designing the Empty, Partial, and Ambiguous States

## English

A search box is not a lookup form; it is a conversation with someone who is still typing. That means most of the states your UI will actually be in are not 'good results'. They are: nothing typed yet, one character typed, a typo, a query that matches nothing, and a query that matches too much. Each of these deserves a designed response, and Meilisearch gives you signals to build them.

The empty state is the most under-designed. When the query is empty, you can either show nothing, show a curated default (popular items, recently added), or show everything. Showing everything is usually wrong because it forces the engine to rank a full corpus for no reason. A better pattern is to send an empty query with a small limit only if you genuinely want a default listing, and otherwise render a prompt. The partial state is where instant search shines: because prefix matching is on by default, one or two characters already return candidates, so you can show results immediately rather than waiting for a 'search' button. But you should also debounce keystrokes so you are not firing a request per character; a short delay of a couple hundred milliseconds is usually invisible to users and cuts load dramatically.

The ambiguous state is the interesting one. If a query returns results but the top hit is clearly wrong, the user has no way to tell you. Meilisearch exposes estimatedTotalHits and per-hit ranking details, which you can use to decide whether to show 'showing 3 of 240 results' or to surface a 'did you mean' style hint. You can also inspect which attributes matched and use that to render a short explanation, or to decide whether to fall back to a broader query. The engine will not do this reasoning for you; it gives you the raw material.

The empty-result state must tell the truth. A blank page is a dead end. Good designs offer the nearest thing: relax filters, drop the last word, or show the closest matches by removing a constraint. Because Meilisearch returns matched terms and you control the query, you can implement a simple ladder: try the full query, then try without filters, then try with a looser matching strategy, and finally show a friendly 'no results, here are popular items' panel. Crucially, never silently show unrelated results as if they matched; that erodes trust faster than an honest empty state.

Finally, remember that the UI is the only place relevance becomes visible. Logging which queries return zero results, and which ones users abandon after seeing results, is the cheapest relevance feedback you will ever get. Those logs tell you which synonyms to add, which fields to make searchable, and which filters are too strict. The conversation is not over when results render; it continues in what users do next.

## 中文

搜尋框不是查詢表格，而是與一個還在打字的人對話。這意味著你的 UI 實際會處於的大部分狀態都不是「有好結果」，而是：未打字、打了一個字、打錯字、查詢完全沒有匹配、以及查詢匹配太多。每個狀態都值得設計回應，而 Meilisearch 給你訊號去建立它們。

空白狀態是最少被設計的。當查詢為空，你可以選擇什麼都不顯示、顯示精選預設（熱門項目、最近新增），或顯示全部。顯示全部通常是錯的，因為它迫使引擎無謂地為整個語料排名。更好的模式是：只有在你真的想要預設清單時，才用空查詢配小 limit，否則顯示提示。部分輸入狀態正是即時搜尋發光的地方：因為前綴匹配預設開啟，一兩個字元已經回傳候選，所以你可以立即顯示結果，而不必等「搜尋」按鈕。但你也應該對按鍵做 debounce，避免每個字元發一個請求；兩百毫秒左右的延遲對用戶通常不可見，卻大幅削減負載。

模糊狀態最有趣。如果查詢有結果但最頂那條明顯不對，用戶無法告訴你。Meilisearch 提供 estimatedTotalHits 與每條結果的排名細節，你可以用來決定顯示「顯示 240 條中的 3 條」，或浮現「你是不是想找」式的提示。你也可以檢視哪些屬性匹配，用來渲染簡短解釋，或決定是否退回更寬鬆的查詢。引擎不會替你做這個推理，它給你原料。

零結果狀態必須說真話。空白頁是死胡同。好的設計提供最接近的東西：放寬過濾、去掉最後一個詞，或移除一個約束顯示最接近的匹配。因為 Meilisearch 回傳匹配詞項而你控制查詢，你可以實作簡單的階梯：先試完整查詢，再試去掉過濾，再試更寬鬆的 matching strategy，最後顯示友善的「沒有結果，這裡是熱門項目」面板。至關重要的是，永遠不要靜默地顯示不相關結果當作匹配；那比誠實的空白狀態更快侵蝕信任。

最後，記住 UI 是相關性唯一變得可見的地方。記錄哪些查詢回傳零結果、哪些用戶看到結果後放棄，是你最便宜就能得到的相關性回饋。那些日誌告訴你要加哪些同義詞、哪些欄位該設成可搜尋、哪些過濾太嚴。結果渲染出來不代表對話結束；它在用戶下一步做什麼之中繼續。

## Key Takeaway

Design the empty, partial, ambiguous, and zero-result states explicitly, because those are the states users actually spend most of their time in.

## Related Concepts
- Designing a search UI that tells the truth when nothing matches
- Search analytics as a relevance feedback loop

## Diagram
```mermaid
flowchart TD
    A[User types query] --> B{Query state}
    B --> C[Empty state]
    B --> D[Partial state]
    B --> E[Ambiguous state]
    B --> F[No results state]
    C --> G[Render prompt or curated default]
    D --> H[Debounce then show instant results]
    E --> I[Use hit counts and matched attributes for hints]
    F --> J[Explain why and suggest broader query]
```
