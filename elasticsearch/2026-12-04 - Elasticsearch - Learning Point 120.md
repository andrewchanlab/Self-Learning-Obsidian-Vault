---
title: "2026-12-04 - Elasticsearch - Learning Point 120"
tags:
  - learning
  - elasticsearch
created: 2026-12-04
---

# The `terms` Query and Its Lookup Variant: Matching Many Values Without Writing Them Out

## English

The `terms` query is the workhorse for 'match any of these values' — `{"terms": {"category": ["shoes", "boots", "sandals"]}}`. Unlike `term`, which matches a single exact value, `terms` takes an array and matches documents whose field contains any of the listed values. This is the query you reach for when you have a list of IDs from another system, a set of tags chosen by a user, or a batch of status codes to include. It is a filter-context query in spirit — it does not analyse its input, it compares against the indexed terms directly — so it belongs inside `filter` whenever you do not need it to score.

There is a hard limit hiding in plain sight: `index.max_terms_count`, which defaults to 65536. If you pass more values than that, the query fails with an error rather than silently truncating. This matters when you are matching against a large list of IDs pulled from a database — a few tens of thousands is fine, a few hundred thousand is not. The workaround is not to raise the limit (though you can) but to rethink the approach: either pre-filter on the source system, or use the `terms` lookup mechanism, or restructure the data so you are matching on a smaller key. Raising `max_terms_count` increases memory pressure on every shard that evaluates the query, because the term set must be held in memory during execution.

The `terms` lookup variant solves the 'I have a big list somewhere else' problem elegantly. Instead of embedding the values in the query body, you point at a document that already contains them: `{"terms": {"user_id": {"index": "users", "id": "42", "path": "friend_ids"}}}`. Elasticsearch fetches document 42 from the `users` index, reads the `friend_ids` array from its `_source` (or from a stored field), and uses those values as the term set. This keeps the query small and lets the list live where it belongs — in a document that can be updated independently. The lookup document must exist on the same cluster (or be reachable via cross-cluster search), and the field must be a `keyword` or numeric type so the values are usable as exact terms.

The lookup has a cost that is easy to overlook: it is a per-shard fetch. Each shard that evaluates the query must retrieve the lookup document, which means the lookup document itself must be present on that shard (or fetched over the network). If the lookup index has few shards and the target index has many, every target shard pays the fetch cost. For high-throughput queries this can dominate. A common pattern is to keep the lookup document small, cache the term set in the application layer when it changes rarely, and only fall back to the lookup variant when the list genuinely changes too often to cache. There is no free lunch — you are trading query size for a per-shard read.

A frequent mistake is using `terms` on an analysed `text` field. The `terms` query does not run the analyser; it compares the raw input against the indexed terms. If your field is `text` with the standard analyser, the indexed terms are lowercased and tokenised, so `{"terms": {"title": ["The Quick Fox"]}}` will not match a document whose title is 'The Quick Fox' — the indexed terms are `the`, `quick`, `fox`, and the query term is the whole phrase. This is why `terms` is almost always paired with `keyword` fields or numeric fields. If you need to match analysed text, use `match` instead; if you need exact matching on a text field, add a `keyword` sub-field via multi-fields and query that.

Finally, `terms` is not the same as `term` with multiple values, and it is not the same as `match` with `operator: and`. `terms` is an OR over exact values; `match` with `and` is an AND over analysed tokens. Knowing which one you want is the difference between 'any of these categories' and 'all of these words'. When you find yourself building a `bool` with many `should` clauses each holding a single `term`, that is a signal to collapse them into one `terms` query — it is shorter, faster, and easier for the engine to optimise.

## 中文

`terms` 查詢是「匹配這些值中的任何一個」的主力——`{"terms": {"category": ["shoes", "boots", "sandals"]}}`。有別於 `term` 只匹配單一精確值，`terms` 接受一個陣列，匹配欄位中含有任一列出值的檔案。當你手上有一份來自其他系統的 ID 清單、一組使用者選定的標籤、或一批要包含的狀態碼時，就是用它。它本質上是 filter context 的查詢——不分析輸入，直接與索引中的詞項比對——所以當你不需要它計分時，就該放進 `filter`。

有一個硬性上限藏在明處：`index.max_terms_count`，預設 65536。若你傳入的值超過這個數，查詢會直接報錯，而不是悄悄截斷。當你要對從資料庫拉出的一大串 ID 做匹配時，這點很重要——幾萬個沒問題，幾十萬個就不行。解法不是調高上限（雖然可以），而是重新思考做法：要麼在來源系統先過濾，要麼改用 `terms` lookup 機制，要麼重構資料讓你匹配的是更小的鍵。調高 `max_terms_count` 會增加每個評估此查詢的分片的記憶體壓力，因為詞項集合在執行期間必須常駐記憶體。

`terms` lookup 變體優雅地解決了「我有一大串清單在別處」的問題。你不把值寫進查詢本體，而是指向一份已含有這些值的檔案：`{"terms": {"user_id": {"index": "users", "id": "42", "path": "friend_ids"}}}`。Elasticsearch 會從 `users` 索引取出檔案 42，從它的 `_source`（或 stored field）讀出 `friend_ids` 陣列，並把這些值當作詞項集合。這讓查詢保持精簡，也讓清單住在它該住的地方——一份可獨立更新的檔案。lookup 檔案必須存在於同一叢集（或可透過跨叢集搜尋觸及），且該欄位必須是 `keyword` 或數值型別，值才能當作精確詞項使用。

lookup 有一個容易被忽略的成本：它是逐分片的抓取。每個評估查詢的分片都必須取得 lookup 檔案，這意味著 lookup 檔案本身必須存在於該分片上（或透過網路抓取）。如果 lookup 索引分片少、目標索引分片多，每個目標分片都要付抓取成本。對高吞吐查詢而言，這可能成為主要開銷。常見做法是：讓 lookup 檔案保持精簡、在應用層快取詞項集合（當它很少變動時），只在清單真的變動太頻繁而無法快取時才退回 lookup 變體。天下沒有白吃的午餐——你是用查詢大小換取逐分片的讀取。

一個常見錯誤是在 analysed 的 `text` 欄位上使用 `terms`。`terms` 查詢不執行分析器；它把原始輸入與索引中的詞項直接比對。若你的欄位是 `text` 並使用 standard 分析器，索引中的詞項是轉小寫並分詞過的，所以 `{"terms": {"title": ["The Quick Fox"]}}` 不會匹配標題為 'The Quick Fox' 的檔案——索引詞項是 `the`、`quick`、`fox`，而查詢詞項是整個片語。這就是為什麼 `terms` 幾乎總是搭配 `keyword` 欄位或數值欄位。若你需要匹配 analysed 文字，請改用 `match`；若需要在 text 欄位上做精確匹配，透過 multi-fields 加一個 `keyword` 子欄位，再查詢它。

最後，`terms` 不等於多值的 `term`，也不等於帶 `operator: and` 的 `match`。`terms` 是對精確值的 OR；帶 `and` 的 `match` 是對 analysed 詞項的 AND。搞清楚你要哪一個，就是「這些分類中的任何一個」和「這些字全部」之間的差別。當你發現自己在建一個含許多 `should` 子句、每個各放一個 `term` 的 `bool`，那就是該把它們收攏成一個 `terms` 查詢的訊號——更短、更快，也更容易讓引擎最佳化。

## Key Takeaway

The `terms` query matches exact values in bulk, and its lookup variant lets a document elsewhere supply the list — but both have per-shard costs and a hard term-count ceiling worth knowing.

## Related Concepts
- term query vs terms query
- index.max_terms_count

## Diagram
```mermaid
flowchart TD
    A[Query Request] --> B{Choose Terms Form}
    B --> C[Inline Terms Array]
    B --> D[Terms Lookup Variant]
    C --> E[Check max terms count]
    E --> F[Match any indexed term]
    D --> G[Fetch source document]
    G --> H[Use array as term set]
    H --> F
```
