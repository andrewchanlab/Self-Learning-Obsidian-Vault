---
title: "2026-11-28 - Meilisearch - Learning Point 105"
tags:
  - learning
  - meilisearch
created: 2026-11-28
---

# The Query Object as a Contract You Can Test

## English

Most teams treat the search request as a bag of parameters they tweak by feel: add a filter here, bump the limit there, sprinkle in a sort. The more disciplined approach is to treat each query shape as a contract with a name, a purpose, and a test. Concretely, a product search page, an autocomplete dropdown, and an admin lookup tool are three different contracts even if they hit the same index. They differ in which attributes they search, how many hits they return, whether they paginate, whether they request facet distribution, and whether they include ranking scores. Writing these down as named query templates in your codebase, rather than inline literals scattered across components, makes them reviewable and testable.

The reason this matters is that Meilisearch's response shape is rich and its defaults are generous. By default a search returns hits with all attributes, plus estimated total hits, processing time, and query metadata. On a large document with many fields, that payload can be many times larger than what the UI actually renders. Requesting only the attributes you need, capping the limit, and deciding deliberately whether you need facet distribution or ranking scores turns a generic call into a purpose-built one. Facet distribution in particular is computed across the result set, so asking for it on a query where nobody renders facets is pure waste.

A second dimension of the contract is the matching strategy and the behaviour when results are thin. If a user types three words and only two match, do you want the engine to relax to fewer words, or do you want to show zero results and offer a suggestion? That is a product decision, and it belongs in the query template, not in a developer's head. Similarly, the decision to use a distinct attribute to collapse near-duplicate hits is a product decision about what a 'result' means, and it changes the count the user sees.

Testing these contracts is where the discipline pays off. You can write integration tests that fire a fixed query template against a fixture index and assert on stable properties: that the top hit has a particular primary key, that the number of hits is within a range, that a known filter excludes a known document. You should not assert on exact ranking scores, because those shift with corpus statistics. Asserting on order and membership is robust; asserting on scores is brittle. This is the same principle as testing a sort function by its output order rather than its internal comparisons.

Finally, versioning the contract matters. When you change a query template, you are changing user-visible behaviour, and that change deserves the same scrutiny as a schema migration. Keeping templates in one module, with comments explaining why each parameter is set, means the next person to touch search can see the intent rather than reverse-engineering it from a wall of options. The query object stops being configuration and becomes documentation.

## 中文

大部分團隊都當搜尋請求係一堆憑感覺調校嘅參數：呢度加個 filter，嗰度調高 limit，再撒少少 sort 落去。更有紀律嘅做法，係將每個查詢形態視為一份有名字、有目的、有測試嘅合約。具體嚟講，產品搜尋頁、自動完成下拉選單，同管理員查詢工具，即使打同一個索引，都係三份唔同嘅合約。佢哋喺搜尋邊啲屬性、回傳幾多個結果、要唔要分頁、要唔要 facet distribution、要唔要包含 ranking score 上面都唔同。將呢啲寫成程式碼庫入面有名字嘅查詢範本，而唔係散落喺各個組件嘅 inline 字面值，就可以令佢哋可審閱、可測試。

點解咁重要？因為 Meilisearch 嘅回應結構好豐富，而預設值好慷慨。預設情況下，一個搜尋會回傳包含所有屬性嘅 hits，再加 estimated total hits、processing time 同查詢中繼資料。對於一份欄位好多嘅大文件，嗰個 payload 可以係 UI 真正渲染嘅內容嘅好多倍。只要求你需要嘅屬性、為 limit 設上限，同埋刻意決定要唔要 facet distribution 或者 ranking score，就可以將一個通用呼叫變成度身訂造嘅呼叫。特別係 facet distribution，佢係喺整個結果集上面計出嚟嘅，所以喺冇人會渲染 facet 嘅查詢上面要求佢，純粹係浪費。

合約嘅第二個維度，係匹配策略（matching strategy），同埋結果稀少嗰陣嘅行為。如果用戶打三個字，但只有兩個匹配，你想引擎放寬到用少啲字，定係想顯示零結果再提供建議？呢個係產品決定，應該屬於查詢範本，而唔係開發者腦入面。同樣，用 distinct attribute 去摺疊近乎重複嘅結果，係一個關於「乜嘢算係一個結果」嘅產品決定，而佢會改變用戶見到嘅數量。

測試呢啲合約，就係紀律回報嘅地方。你可以寫整合測試，對住一個 fixture 索引發出固定嘅查詢範本，然後斷言穩定嘅性質：最頂嘅結果有某個 primary key、結果數量喺某個範圍之內、某個已知 filter 會排除某份已知文件。你唔應該斷言精確嘅 ranking score，因為佢哋會隨語料庫統計而移動。斷言次序同成員資格係穩健嘅；斷言分數就脆弱。呢個同「用輸出次序而唔係內部比較去測試一個排序函數」係同一個原則。

最後，為合約做版本管理好重要。當你改一個查詢範本，你改緊嘅係用戶見到嘅行為，呢個改變值得同 schema migration 一樣嘅審視。將範本放喺一個模組，用註解解釋每個參數點解咁設，就可以令下一個掂搜尋嘅人見到意圖，而唔係要由一大堆選項反推。查詢物件就唔再係設定，而係文件。

## Key Takeaway

Treat each query shape as a named, tested contract so that search behaviour is reviewed and versioned like any other user-facing interface.

## Related Concepts
- Response shaping with attributesToRetrieve
- Integration testing with fixture indexes

## Diagram
```mermaid
flowchart TD
    A[Search Request Bag of Params] --> B[Name the Query Shape]
    B --> C[Product Search Contract]
    B --> D[Autocomplete Contract]
    B --> E[Admin Lookup Contract]
    C --> F[Limit Attributes and Hits]
    D --> F
    E --> F
    F --> G[Decide Facets Scores Matching]
    G --> H[Test Each Contract]
```
