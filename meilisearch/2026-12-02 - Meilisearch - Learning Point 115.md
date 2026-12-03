---
title: "2026-12-02 - Meilisearch - Learning Point 115"
tags:
  - learning
  - meilisearch
created: 2026-12-02
---

# The Two Faces of a Search Result: Hits and the Metadata Around Them

## English

A Meilisearch search response is not just an array of documents. It is a structured object with several fields, and learning to read them turns the response from opaque JSON into a diagnostic instrument. The most obvious field is 'hits' — the documents themselves, in ranked order, each shaped by whatever you asked for via the 'attributesToRetrieve' parameter. If you omit that parameter you get the whole document back; if you pass a list of field names you get only those, which is a cheap way to shrink payloads for a list view.

Alongside each hit you may find a '_formatted' object. This appears when you request formatting, highlighting, or cropping. It contains the same fields as the hit, but with matched query terms wrapped in your chosen highlight tags (by default, em around the match) and long text fields cropped to a window around the match with a crop marker. This is the raw material for a search results page: you render '_formatted.title' instead of 'title' so the user sees why the result matched. There is also '_matchesPosition' when you ask for it, telling you exactly where in each field the match occurred — useful if you want to do your own highlighting rather than rely on the engine's.

The outer object carries engine-level metadata. 'query' echoes the query as the engine understood it. 'processingTimeMs' tells you how long the search itself took, excluding network transit — a number worth logging because it is the honest measure of engine work. 'limit', 'offset', and 'estimatedTotalHits' describe the pagination context; note the word 'estimated' — Meilisearch does not always compute an exact total because doing so can be expensive on large indexes, so treat this number as a hint for building pagination controls, not as a precise count. 'facetDistribution' appears when you request facets, giving you the counts per facet value that drive filter sidebars. 'facetStats' shows min and max for numeric facets.

A common beginner mistake is to treat 'estimatedTotalHits' as gospel and render '1–20 of 4,317 results' with confidence. On a big index that number can drift from the true count, especially with typo tolerance producing fuzzy matches. If you need an exact count for a specific query, you may need a separate count-style request or to accept the estimate. The engine is optimised for returning the top page fast; exhaustive counting is a different problem.

Reading the response carefully also helps when a search returns nothing. An empty 'hits' array with a non-zero 'processingTimeMs' means the engine did work and found nothing — check your filters, your searchable attributes allowlist, and whether the query terms survive tokenisation. An empty array with near-zero time often means the request was rejected or short-circuited before searching. Learning these signatures is faster than guessing. Treat the response as a report, not just a payload.

## 中文

Meilisearch 嘅搜尋回應唔止係一個文件陣列。佢係一個有幾個欄位嘅結構化物件，學識睇呢啲欄位，就可以將回應由不透明嘅 JSON 變成診斷工具。最明顯嘅係「hits」——即係文件本身，按排名排序，每份文件嘅形狀由你透過「attributesToRetrieve」參數要求嘅內容決定。如果你唔傳呢個參數，就會攞到整份文件；如果你傳一串欄位名，就只會攞到嗰啲欄位，係縮細列表檢視負載嘅平價方法。

每條 hit 旁邊可能會有個「_formatted」物件。當你要求格式化、高亮或者裁剪（cropping）嗰陣就會出現。佢包含同 hit 一樣嘅欄位，但匹配到嘅查詢詞會用你揀嘅高亮標籤包住（預設係 em 包住匹配），而長文本欄位就會裁剪到匹配位置附近嘅一個窗口，並加上裁剪標記。呢啲就係搜尋結果頁嘅原材料：你渲染「_formatted.title」而唔係「title」，用戶就睇到點解呢個結果匹配。當你要求嗰陣亦會有「_matchesPosition」，準確話你每個欄位邊個位置匹配——如果你想自己做好高亮而唔靠引擎，呢個就啱用。

外層物件帶住引擎層級嘅元數據。「query」會回傳引擎所理解嘅查詢。「processingTimeMs」話你搜尋本身用咗幾耐，唔計網絡傳輸——呢個數字值得記錄，因為佢係引擎工作量嘅誠實度量。「limit」、「offset」同「estimatedTotalHits」描述分頁上下文；留意「estimated」呢個字——Meilisearch 唔一定會計精確總數，因為喺大索引上咁做可以好貴，所以將呢個數字當成建立分頁控件嘅提示，唔好當精確計數。「facetDistribution」喺你要求分面嗰陣出現，俾你每個分面值嘅計數，用嚟驅動篩選側欄。「facetStats」就顯示數值分面嘅最小同最大值。

新手常見錯誤係將「estimatedTotalHits」當成金科玉律，好有信心咁顯示「4,317 個結果中嘅第 1–20 個」。喺大索引上呢個數字可能同真實數量有偏差，尤其係錯字容忍產生模糊匹配嗰陣。如果你需要某條查詢嘅精確計數，你可能要另外發一個計數式請求，或者接受估算。引擎係為快速返回第一頁而優化；窮舉計數係另一個問題。

仔細閱讀回應，喺搜尋乜都搵唔到嗰陣亦好有用。「hits」係空陣列但「processingTimeMs」唔係零，代表引擎做過嘢但搵唔到——檢查你嘅過濾、可搜尋屬性白名單、同查詢詞有冇喺分詞後存活。空陣列但時間接近零，通常代表請求被拒或者喺搜尋前就被短路。學識呢啲特徵，比靠估快得多。將回應當成報告，唔止係負載。

## Key Takeaway

The search response is a structured report — hits, formatted snippets, timing, estimated totals, and facet counts — and reading each field turns debugging from guesswork into diagnosis.

## Related Concepts
- Reading the Search Response: What Each Field Tells You About the Engine's Work
- The Search Response as a Debugging Instrument

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B[Meilisearch Response]
    B --> C[hits ranked documents]
    B --> D[formatted object]
    B --> E[matchesPosition object]
    B --> F[Metadata fields]
    C --> G[attributesToRetrieve shapes hits]
    D --> H[Highlight tags and crop window]
    F --> I[query processingTimeMs pagination facetDistribution]
```
