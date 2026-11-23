---
title: "2026-11-22 - Meilisearch - Learning Point 85"
tags:
  - learning
  - meilisearch
created: 2026-11-22
---

# The Query Object in Practice: Pagination, Attributes, and Response Shaping

## English

A Meilisearch search request is more than a query string. The request body carries a set of orthogonal parameters that control how much work the engine does and how much data it sends back, and understanding each one is the difference between a fast, cheap endpoint and one that quietly transfers megabytes per keystroke. The core parameters are `q` (the query), `limit` and `offset` (pagination), `attributesToRetrieve` (which fields to return), `attributesToSearchOn` (which fields to match against), and `attributesToHighlight` / `attributesToCrop` (snippet shaping).

Pagination deserves special attention because it is the most common source of accidental cost. `limit` defaults to 20 and `offset` defaults to 0. Offset-based pagination is simple but degrades on deep pages: to return results 990–1000, the engine must still rank the earlier results. For user interfaces that only show the first few pages, this is fine. For infinite scroll, prefer `limit` with a modest cap and accept that very deep pagination is expensive, or design your UI around a finite result set. Meilisearch does not expose a cursor-based pagination mode, so the practical answer is to keep `limit` small and avoid exposing page numbers beyond a reasonable depth.

`attributesToRetrieve` is a bandwidth lever. By default, every field in the document is returned. If your documents contain long descriptions or metadata you do not display in a result card, list only the fields you need: `"attributesToRetrieve": ["id", "name", "price"]`. This reduces serialisation work on the server and bytes on the wire, which matters most for search-as-you-type where a request fires on every keystroke. Pair this with `attributesToSearchOn` when you want to restrict matching to a subset of searchable fields for a particular query, for example searching only titles in a "quick jump" mode.

Highlighting and cropping shape the snippet without changing the ranking. `attributesToHighlight` wraps matched terms in `<em>` tags by default (configurable via `highlightPreTag` and `highlightPostTag`), and `attributesToCrop` truncates a long field around the match, with `cropLength` controlling how many words are kept. These are computed server-side, which is convenient but adds per-result work; if you do not display snippets, turn them off. A common pattern is to highlight the title and crop the description, giving users a scannable result card without shipping the full body text.

The response object itself is worth reading carefully. It contains `hits` (the ranked documents), `query`, `processingTimeMs`, `limit`, `offset`, `estimatedTotalHits`, and optionally `facetDistribution` and `facetStats` if you requested facets. `estimatedTotalHits` is an estimate, not an exact count, precisely because exact counting is expensive; do not build UI that depends on it being exact. `processingTimeMs` is a useful signal for spotting slow queries during development, but it measures engine time, not network or serialisation time, so treat it as a lower bound on user-perceived latency.

## 中文

Meilisearch 的搜尋請求不只是查詢字串。請求主體攜帶一組正交引數，控制引擎做多少工作、回傳多少資料，理解每一個引數，就是快速便宜端點與每次按鍵都悄悄傳輸數 MB 的端點之間的差別。核心引數包括 `q`（查詢）、`limit` 與 `offset`（分頁）、`attributesToRetrieve`（回傳哪些欄位）、`attributesToSearchOn`（對哪些欄位匹配），以及 `attributesToHighlight` / `attributesToCrop`（片段塑形）。

分頁值得特別注意，因為它是最常見的意外成本來源。`limit` 預設為 20，`offset` 預設為 0。以 offset 分頁簡單，但在深頁會退化：要回傳第 990–1000 筆結果，引擎仍必須為較早的結果排名。對只顯示前幾頁的使用者介面，這沒問題。對無限滾動，寧可用 `limit` 加上適度上限，並接受極深分頁很貴，或圍繞有限結果集設計介面。Meilisearch 並不提供遊標式分頁模式，所以實務答案是保持 `limit` 小，並避免暴露超過合理深度的頁碼。

`attributesToRetrieve` 是頻寬槓桿。預設會回傳檔案中的每個欄位。若你的檔案含長描述或不會在結果卡顯示的中繼資料，只列出你需要的欄位：`"attributesToRetrieve": ["id", "name", "price"]`。這減少伺服器端的序列化工作與網路上的位元組，對每次按鍵都發請求的即時搜尋最為重要。搭配 `attributesToSearchOn`，當你想為某個特定查詢把匹配限制在可搜尋欄位的子集時使用，例如在「快速跳轉」模式只搜標題。

高亮與裁切塑形片段而不改變排名。`attributesToHighlight` 預設用 `<em>` 標籤包住匹配詞（可透過 `highlightPreTag` 與 `highlightPostTag` 設定），而 `attributesToCrop` 會在匹配處附近截斷長欄位，`cropLength` 控制保留多少詞。這些在伺服器端計算，方便但增加每筆結果的工作量；若不顯示片段就關掉。常見模式是高亮標題、裁切描述，給使用者可掃視的結果卡而不必傳送完整正文。

回應物件本身值得細讀。它包含 `hits`（已排名的檔案）、`query`、`processingTimeMs`、`limit`、`offset`、`estimatedTotalHits`，若你要求分面還會有 `facetDistribution` 與 `facetStats`。`estimatedTotalHits` 是估計值而非精確計數，正因精確計數很貴；不要建立依賴它精確的介面。`processingTimeMs` 是開發時發現慢查詢的有用訊號，但它量度的是引擎時間，不含網路或序列化時間，所以應視為使用者感知延遲的下限。

## Key Takeaway

Treat the search request body as a cost-control surface: constrain limit, trim attributesToRetrieve, and only compute highlights and crops you actually render.

## Related Concepts
- Pagination Strategies: Offset, Limit, and the Cost of Deep Pages
- Reading the Search Response: What Each Field Tells You About the Engine's Work

## Diagram
```mermaid
flowchart TD
    A[Search Request Body] --> B[q query string]
    A --> C[limit and offset pagination]
    A --> D[attributesToRetrieve fields]
    A --> E[attributesToSearchOn fields]
    A --> F[attributesToHighlight and Crop]
    C --> G[Small limit shallow offset keeps cost low]
    D --> H[Fewer fields less bandwidth per keystroke]
```
