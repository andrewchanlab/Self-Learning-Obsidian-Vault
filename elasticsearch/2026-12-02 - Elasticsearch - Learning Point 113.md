---
title: "2026-12-02 - Elasticsearch - Learning Point 113"
tags:
  - learning
  - elasticsearch
created: 2026-12-02
---

# The `_source` Filtering Payoff: How Network Bandwidth Becomes the Real Bottleneck

## English

Every search hit you request carries a full copy of the stored `_source` document back across the network, from the shard that holds it, through the coordinating node, and out to your client. When a query matches 10,000 documents and each `_source` is 5 KB of JSON, you are shipping roughly 50 MB of data just to display twenty results on a page. This is why `_source` filtering matters: the `_source` parameter in a search request lets you include or exclude specific fields, so the fetch phase reconstructs only what the client actually needs rather than the whole document. A query like `{"_source": ["title", "published_at"], "query": {...}}` returns hits with only those two fields populated, cutting payload size dramatically. You can also use `{"_source": {"includes": ["user.*"], "excludes": ["user.password_hash"]}}` with wildcard patterns, which is both a bandwidth optimisation and a security measure.

The subtlety is where this filtering happens. The `_source` is stored as a single compressed blob per document on disk. Filtering does not reduce disk I/O during the fetch phase — the shard still reads and decompresses the whole blob — but it does reduce the serialisation cost of building the response and, more importantly, the network bytes leaving the node. For a single-node cluster on localhost this is invisible; across availability zones or to a client on the public internet it is often the dominant cost. This is why `"_source": false` is a legitimate choice for aggregation-only queries: if you only want counts and buckets, you do not need any document bodies at all, and the fetch phase can be skipped entirely for those hits.

A common mistake is to think `stored_fields` and `_source` filtering are equivalent. They are not. `_source` filtering returns slices of the original JSON document as it was indexed. `stored_fields` returns fields that were explicitly marked `"store": true` in the mapping, which are stored in a separate on-disk structure and can be retrieved without decompressing `_source` at all. If you have a very large document but only ever need one small field for display, marking that field as stored lets the fetch phase avoid touching the big blob. The trade-off is extra disk space and mapping complexity, so most teams start with `_source` filtering and only reach for `stored_fields` when profiling shows the decompression cost is real.

Another lever is `"_source": {"excludes": [...]}` combined with `docvalue_fields` for sorting and aggregating. Doc values are column-oriented structures stored separately from `_source`, so a query that only needs to aggregate on `price` never needs the document body at all. Understanding this three-way split — `_source` for display, doc values for sorting and aggregation, stored fields for the rare case where you need a single field without the blob — is what lets you design responses that stay small as your index grows. The mental model is: every field you return is a cost you chose, and the default of returning everything is rarely the right one in production.

Finally, consider the practical pattern of a search API that has two endpoints: a lightweight list endpoint that returns `_source` filtered to title, snippet, and ID, and a detail endpoint that fetches the full document by ID with a `_get` or `mget` call. This mirrors how most web applications already work and keeps the search response small and fast. The search engine is doing the filtering and ranking; the detail view is a separate, cacheable lookup. Separating these concerns is one of the highest-leverage decisions in a search-backed application.

## 中文

每次你要求搜尋結果，每一筆命中都會把儲存在 `_source` 的完整文件複本，從持有它的分片，經協調節點，一路傳回你的用戶端。當一個查詢命中一萬份文件、而每份 `_source` 是 5 KB 的 JSON，你光是為了在頁面上顯示二十筆結果，就要搬運大約 50 MB 的資料。這就是 `_source` 過濾重要的原因：搜尋請求裡的 `_source` 參數讓你指定要包含或排除哪些欄位，於是 fetch 階段只重建用戶端真正需要的內容，而不是整份文件。像 `{"_source": ["title", "published_at"], "query": {...}}` 這樣的查詢，回傳的命中只會填入這兩個欄位，大幅縮減酬載大小。你也可以用 `{"_source": {"includes": ["user.*"], "excludes": ["user.password_hash"]}}` 搭配萬用字元樣式，這既是頻寬優化，也是安全措施。

微妙之處在於過濾發生的位置。`_source` 在磁碟上是以每份文件一個壓縮 blob 的形式儲存。過濾並不會減少 fetch 階段的磁碟 I/O——分片仍然要讀取並解壓縮整個 blob——但它確實減少了建立回應的序列化成本，更重要的是減少了離開節點的網路位元組。對於本機單節點叢集，這根本看不出來；但跨可用區、或對公網上的用戶端而言，它往往是主要成本。這就是為什麼 `"_source": false` 對純聚合查詢是合理選擇：如果你只要計數和桶，你根本不需要任何文件本體，而那些命中的 fetch 階段可以完全跳過。

一個常見的誤解，是以為 `stored_fields` 和 `_source` 過濾是等價的。它們並不是。`_source` 過濾回傳的是原始 JSON 文件在索引時的樣子的一部份切片。`stored_fields` 回傳的是在 mapping 裡明確標記 `"store": true` 的欄位，它們存放在另一個獨立的磁碟結構裡，可以完全不解壓縮 `_source` 就取得。如果你有一份非常大的文件，但顯示時永遠只需要一個小欄位，把該欄位標記為 stored，就能讓 fetch 階段避開那個大 blob。代價是額外的磁碟空間和 mapping 複雜度，所以大多數團隊會先從 `_source` 過濾開始，只有在剖析顯示解壓縮成本確實存在時，才動用 `stored_fields`。

另一個槓桿是 `"_source": {"excludes": [...]}`，搭配用於排序和聚合的 `docvalue_fields`。Doc values 是與 `_source` 分開存放、以欄為導向的結構，所以一個只需要對 `price` 做聚合的查詢，完全不需要文件本體。理解這個三向分工——`_source` 負責顯示、doc values 負責排序與聚合、stored fields 負責「需要單一欄位但又不想碰 blob」的罕見情況——正是讓你的回應在索引成長時仍保持精簡的關鍵。心智模型是：你回傳的每個欄位都是你選擇付出的成本，而「預設回傳全部」在生產環境中很少是正確答案。

最後，考慮一個實務模式：一個搜尋 API 有兩個端點——一個輕量的列表端點，回傳過濾到標題、摘要和 ID 的 `_source`；另一個明細端點，用 `_get` 或 `mget` 呼叫依 ID 取得完整文件。這與大多數 Web 應用程式原本的運作方式一致，能讓搜尋回應保持精簡快速。搜尋引擎負責過濾與排序；明細檢視則是另一個可快取的查詢。把這兩個關注點分開，是搜尋應用中報酬率最高的決策之一。

## Key Takeaway

Filtering `_source` and skipping the fetch phase entirely for aggregation-only queries are two cheap, high-leverage ways to shrink the network cost of every search response.

## Related Concepts
- The `_source` Field, `_reindex`, and the Difference Between Stored and Indexed Data
- Stored Fields, Doc Values, and _source: Three Copies of the Same Truth

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Coordinating Node]
    B --> C[Shard Search Phase]
    C --> D[Fetch Phase]
    D --> E[Read Full Source Blob]
    E --> F[Apply Source Filter]
    F --> G[Serialize Filtered Fields]
    G --> H[Return Hits To Client]
```
