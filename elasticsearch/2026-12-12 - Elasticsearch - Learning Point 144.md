---
title: "2026-12-12 - Elasticsearch - Learning Point 144"
tags:
  - learning
  - elasticsearch
created: 2026-12-12
---

# The Alias Is a Pointer, Not a Copy: How Aliases Shape Routing and Rollover

## English

An index alias is a named pointer that resolves to one or more concrete indices at request time. When you write `POST /logs/_search`, and `logs` is an alias, Elasticsearch expands it into the actual index names behind it before the request is planned. This sounds like a trivial convenience, but it changes almost everything downstream: which shards get the request, how many shards the coordinating node has to fan out to, and whether writes are even permitted. An alias can be configured as a write index, meaning exactly one of its targets accepts indexing requests; reads go to all targets. This is the mechanism behind rollover, where a new backing index is created and the alias is atomically repointed so that writes land in the fresh index while reads still span the old and new data.

The important subtlety is that an alias is resolved at request time, not at query-authoring time. If you alias `products` to three indices, a single search against `products` fans out to every shard of every backing index. That is the intended behaviour for time-series data, but it can be a trap for anything else: an alias that quietly accumulates indices over months turns a cheap query into a broadcast across hundreds of shards. The alias does not merge the indices or deduplicate documents — it only multiplies the fan-out. Understanding this is the difference between using aliases as a routing tool and using them as an accidental performance cliff.

Aliases also carry filters and routing values. A filtered alias includes a query that is automatically applied to every request made through it, which lets you expose a 'tenant view' or a 'published content view' without trusting every client to add the filter. A routing alias pins requests to a specific shard, which is useful when you know a query only concerns one tenant's data. These features are powerful precisely because they are invisible to the client: the caller writes a normal query and gets a scoped result. But invisible behaviour is also hard to debug, so filtered aliases should be documented as part of the public contract of the index.

Atomicity is the reason aliases matter for zero-downtime operations. You can build a new index, populate it, and then swap an alias from the old index to the new one in a single cluster-state update. Clients never see an index that is half-populated. The `_aliases` API supports multiple actions in one request — add, remove, and remove_index — and they are applied together. This is the backbone of blue-green reindexing: the alias is the stable name your application depends on, and the concrete index behind it is an implementation detail you are free to replace.

One practical caution: aliases are not free of ambiguity. The same name cannot be both an index and an alias. An alias can point to an index that is itself hidden or closed, and reads will then fail or return partial results depending on the request flags. And because aliases are resolved per request, a wildcard pattern like `logs-*` may match more than you expect if old indices were never cleaned up. The discipline is to treat the alias namespace as a contract: name it for the access pattern, not for the storage layout, and keep the set of backing indices small and intentional.

## 中文

索引別名（index alias）是一個具名指標，在請求時解析為一個或多個具體索引。當你寫 `POST /logs/_search` 而 `logs` 是別名時，Elasticsearch 會在規劃請求之前，把它展開為背後實際的索引名稱。這聽起來只是微不足道的便利，但它改變了幾乎所有下游環節：哪些分片會收到請求、協調節點要分發到多少分片、以及是否允許寫入。別名可以配置為寫入索引，表示它的目標中恰好只有一個接受索引請求；讀取則會到所有目標。這就是 rollover 背後的機制：建立新的底層索引，並原子地重新指向別名，使寫入落在新索引，而讀取仍涵蓋新舊資料。

重要的微妙之處在於，別名是在請求時解析，而非在撰寫查詢時。如果你把 `products` 別名指向三個索引，對 `products` 的單次搜尋會分發到每個底層索引的每個分片。對時序資料而言這是預期行為，但對其他用途可能是陷阱：一個在數月間悄悄累積索引的別名，會把便宜的查詢變成橫跨數百個分片的廣播。別名不會合併索引或去重檔案——它只會放大分發。理解這一點，就是區分「把別名當路由工具」與「把別名當意外的效能懸崖」。

別名也攜帶篩選條件和路由值。帶篩選的別名包含一個查詢，會自動套用到透過它發出的每個請求，讓你暴露「租戶檢視」或「已釋出內容檢視」，而無需信任每個客戶端都加上篩選。路由別名把請求釘選到特定分片，當你知道查詢只涉及某個租戶的資料時很有用。這些功能之所以強大，正因為它們對客戶端不可見：呼叫方寫一個普通查詢，就得到限定範圍的結果。但不可見的行為也難以除錯，所以帶篩選的別名應作為索引公開契約的一部分加以記錄。

原子性是別名對零停機操作如此重要的原因。你可以建立新索引、填充資料，然後在一次叢集狀態更新中把別名從舊索引換到新索引。客戶端永遠不會看到只填充一半的索引。`_aliases` API 支援在一個請求中執行多個動作——新增、移除和 remove_index——它們會一起套用。這是藍綠重建索引的骨幹：別名是你的應用所依賴的穩定名稱，而背後的具體索引是你可自由替換的實作細節。

一個實際的警告：別名並非沒有歧義。同一個名稱不能既是索引又是別名。別名可以指向本身被隱藏或關閉的索引，此時讀取會失敗或根據請求旗標回傳部分結果。而且因為別名是逐請求解析，像 `logs-*` 這樣的萬用字元模式，若舊索引從未清理，可能會匹配到超乎預期的東西。紀律是把別名名稱空間視為契約：依存取模式命名，而非依儲存佈局命名，並讓底層索引集合保持小而有意圖。

## Key Takeaway

An alias is resolved per request into a set of concrete indices, so it multiplies shard fan-out and is the atomic switch that makes blue-green reindexing and rollover safe.

## Related Concepts
- Rollover
- Filtered alias

## Diagram
```mermaid
flowchart TD
    A[Client Request to Alias] --> B[Alias Resolved at Request Time]
    B --> C[Concrete Indices Expanded]
    C --> D[Reads Fan Out to All Targets]
    C --> E[Write Index Accepts Writes Only]
    E --> F[Rollover Creates New Index]
    F --> G[Alias Atomically Repointed]
    B --> H[Filters and Routing Applied]
```
