---
title: "2026-12-07 - Meilisearch - Learning Point 128"
tags:
  - learning
  - meilisearch
created: 2026-12-07
---

# What the Search Engine Actually Returns: Hits Versus the Envelope

## English

When you POST to /indexes/{uid}/search, the JSON body you get back is not just an array of documents. It is an envelope with a fixed shape, and learning to read it is half of debugging search. The core field is hits: an array of objects, each of which is your original document (or a projection of it, if you passed attributesToRetrieve). Each hit may carry an extra _formatted object when you ask for formatting, containing HTML-wrapped highlight and crop snippets. Alongside hits sit metadata fields that describe the query rather than the results: query echoes the normalised query string, processingTimeMs reports how long the engine spent, limit and offset mirror your pagination inputs, and estimatedTotalHits gives an approximate count of matching documents.

That word approximate matters. Meilisearch does not compute an exact total for every query because doing so would require walking every matching document, which is precisely the cost a search engine is trying to avoid. estimatedTotalHits is derived from the candidate set the engine already had to build, so it is usually right and occasionally a little off. If you build a UI that says '1,234 results', understand you are showing an estimate. If you need an exact count, page through results or accept the estimate.

Other fields appear conditionally. facetDistribution shows up only when you request facets, mapping each faceted attribute to a value-to-count dictionary. facetStats appears when you request facet statistics and gives min and max for numeric facets. matchesPosition, when requested, tells you where in each attribute a query term matched, which is useful for building custom highlighting. If you ask for rankingScore, each hit gains a _rankingScore between 0 and 1 expressing how well it matched relative to the ranking rules. These optional fields are not free: each one costs work on the server, so request only what you render.

A subtle but important detail is that hits are ordered by relevance, and that order is the whole point. The array is not sorted by your primary key or insertion time. If you find yourself re-sorting hits client-side, ask whether you should have used a sort parameter instead, because client-side sorting destroys the ranking signals the engine computed.

The practical lesson: treat the response as a contract. Write down which fields your UI depends on, assert them in tests, and be deliberate about which optional fields you enable. When a search 'looks wrong', the envelope often tells you why: a tiny estimatedTotalHits means your query matched almost nothing, a large processingTimeMs means an expensive filter, and a low _rankingScore on the top hit means your ranking rules are not rewarding what you expected.

## 中文

當你向 /indexes/{uid}/search 發出 POST 請求，回傳的 JSON 並不只是檔案陣列，而是一個有固定形狀的信封（envelope），學懂讀它，等於解決了一半的除錯工作。核心欄位是 hits：一個物件陣列，每個物件是你原本的檔案（若你傳了 attributesToRetrieve，則是檔案的投影）。當你要求格式化時，每個 hit 可能附帶一個 _formatted 物件，內含以 HTML 包裹的 highlight 與 crop 片段。hits 旁邊是描述「查詢」而非「結果」的中繼資料：query 回顯正規化後的查詢字串，processingTimeMs 報告引擎花了多少時間，limit 與 offset 反映你傳入的分頁引數，而 estimatedTotalHits 則給出符合檔案數的近似值。

「近似」這個詞很重要。Meilisearch 不會為每條查詢計算精確總數，因為那需要走訪每一份符合的檔案，而這正是搜尋引擎想避免的成本。estimatedTotalHits 是從引擎本來就必須建立的候選集合推導而來，所以通常準確，偶爾略有偏差。如果你的介面寫著「1,234 個結果」，要明白你展示的是估算值。若你確實需要精確數字，就得逐頁翻完，或者接受估算。

其他欄位是有條件出現的。facetDistribution 只在你要求 facets 時出現，把每個可分面屬性對映到「值對應數量」的字典。facetStats 在你要求分面統計時出現，為數值型分面提供 min 與 max。matchesPosition 若被要求，會告訴你查詢詞在每個屬性中何處命中，對自訂 highlight 很有用。若你要求 rankingScore，每個 hit 會多一個介於 0 與 1 的 _rankingScore，表達它相對於排名規則的匹配程度。這些可選欄位並非免費：每個都在伺服器上花費運算，所以只要求你真的會渲染的欄位。

一個微妙但重要的細節：hits 是按相關度排序的，而這個順序正是重點。陣列不是按你的主鍵或插入時間排序。如果你發現自己在客戶端重新排序 hits，先問問是否應該改用 sort 引數，因為客戶端排序會破壞引擎已計算好的排名訊號。

實用的教訓是：把回應視為一份契約。寫下你的介面依賴哪些欄位，在測試中斷言它們，並審慎決定啟用哪些可選欄位。當搜尋「看起來不對」時，信封往往會告訴你原因：estimatedTotalHits 極小代表查詢幾乎沒命中任何東西；processingTimeMs 很大代表某個過濾條件很貴；而第一名 hit 的 _rankingScore 偏低，代表你的排名規則沒有獎勵你預期的東西。

## Key Takeaway

The search response is a structured envelope, not just a list of documents; reading its metadata fields is often faster than guessing why a query behaved oddly.

## Related Concepts
- The Search Response as a Debugging Instrument
- Pagination Strategies: Offset, Limit, and the Cost of Deep Pages

## Diagram
```mermaid
flowchart TD
    A[POST search request] --> B[Search engine builds candidate set]
    B --> C[Envelope response]
    C --> D[Hits array of documents]
    C --> E[Metadata fields]
    D --> F[Formatted object optional]
    E --> G[Query limit offset processingTimeMs]
    E --> H[estimatedTotalHits approximate]
    E --> I[Conditional fields facets stats positions scores]
```
