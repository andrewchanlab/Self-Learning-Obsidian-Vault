---
title: "2026-11-24 - Elasticsearch - Learning Point 89"
tags:
  - learning
  - elasticsearch
created: 2026-11-24
---

# The Mapping Explosion Problem: Why Too Many Fields Break the Cluster

## English

Every field you add to a mapping is not free. Elasticsearch keeps a data structure called the cluster state — a blob of metadata describing every index, its mappings, its settings, and where every shard lives — and this state is held in memory on every node and synchronised through the master node. When you add a field to an index, the mapping changes, which bumps the cluster state version and forces every node to receive and apply an update. A handful of field additions per day is invisible. Thousands per day is a flood. This is why Elasticsearch has a setting called `index.mapping.total_fields.limit`, which defaults to 1000 fields per index. Cross that limit and indexing starts failing with a `Limit of total fields [1000] has been exceeded` error.

The classic way to hit this wall is dynamic mapping combined with uncontrolled document shapes. Imagine an index that stores HTTP request logs. Someone decides to record every query parameter as a top-level field: `?user=alice&page=3&sort=price` becomes `query.user`, `query.page`, `query.sort`. Now imagine a URL where the query parameter names are themselves data — `?filter[color]=red&filter[size]=L`. A naive ingest pipeline might create fields called `filter.color`, `filter.size`, and then next week `filter.material`, `filter.brand`, `filter.weight`. Each new parameter name is a new field in the mapping. Multiply by ten services and a year of deployments and you have tens of thousands of fields. The cluster state can balloon to hundreds of megabytes, master elections slow down, and every node spends memory holding a mapping it does not need.

The fix is to stop letting the data dictate the schema. There are three main tools. First, disable dynamic mapping on the index (`"dynamic": false` stores unknown fields in `_source` but does not index them, while `"dynamic": "strict"` rejects documents with unknown fields outright). Second, use a `flattened` field type for the messy part of the document — it stores an entire object of key-value pairs as a single indexed field, so `filter.color`, `filter.size`, and `filter.material` all live inside one `flattened` field with no per-key mapping cost. Third, use a runtime field or a `copy_to` into a known field if you need to search across the values. The `flattened` type is the usual answer for logs, tags, and user-supplied attributes.

A subtler variant of the same problem is high-cardinality fields that get mapped as `keyword` by default. A `keyword` field keeps a term dictionary of every distinct value, which is fine for a few thousand user IDs but disastrous for a UUID generated per request. Every distinct UUID is a term, and the term dictionary grows without bound. If you only need to filter on such a field occasionally, consider `index: false` and accept that the field is not searchable, or store it in a `flattened` field. The rule of thumb: fields with millions of distinct values are a smell; fields with millions of distinct names are a catastrophe.

Finally, watch for mapping explosion hidden in nested documents and multi-fields. A `nested` field with a dynamic inner object can multiply your field count by the number of distinct inner keys. A `text` field with several multi-fields (`keyword`, `english`, `shingle`, `edge_ngram`) counts each sub-field separately against the limit. When you design a mapping, count the fields you are about to create, multiply by the number of indices you plan to keep open, and check that number against your cluster's memory budget. The `_cat/indices` API with `h=index,docs.count,store.size` and the `_cluster/stats` API are the fastest way to see which index is quietly hoarding fields.

## 中文

你在 mapping 裡加的每一個欄位都不是免費的。Elasticsearch 維護一個叫 cluster state 的東西——那是一大塊描述每個 index、它的 mapping、它的 settings，以及每個 shard 放在哪裡的 metadata——這份 state 存在每個節點的記憶體裡，並經由 master node 同步。當你在一個 index 加一個欄位，mapping 就變了，cluster state 的版本號就跟著跳，逼每個節點接收並套用一次更新。一天加幾個欄位是看不見的；一天加幾千個就是一場洪水。這就是為何 Elasticsearch 有個叫 `index.mapping.total_fields.limit` 的設定，預設每個 index 一千個欄位。越過這條線，索引就開始失敗，報 `Limit of total fields [1000] has been exceeded` 的錯。

撞上這堵牆的經典方式，是 dynamic mapping 加上不受控的文件形狀。想像一個存 HTTP request log 的 index。有人決定把每個 query parameter 都記成頂層欄位：`?user=alice&page=3&sort=price` 變成 `query.user`、`query.page`、`query.sort`。再想像一個 URL，query parameter 的名字本身就是資料——`?filter[color]=red&filter[size]=L`。一個天真的 ingest pipeline 可能會造出叫 `filter.color`、`filter.size` 的欄位，然後下星期又多了 `filter.material`、`filter.brand`、`filter.weight`。每個新的 parameter 名字就是 mapping 裡的一個新欄位。乘以十個 service、一年的部署，你就有幾萬個欄位。Cluster state 可以膨脹到幾百 MB，master 選舉變慢，每個節點都在花記憶體捧著一份它根本不需要的 mapping。

解法是不要再讓資料決定 schema。主要工具有三個。第一，在 index 上關掉 dynamic mapping（`"dynamic": false` 會把未知欄位存進 `_source` 但不索引它們，而 `"dynamic": "strict"` 會直接拒絕含未知欄位的文件）。第二，對文件裡亂糟糟的那部分用 `flattened` 欄位型別——它把一整個 key-value 物件存成單一被索引的欄位，所以 `filter.color`、`filter.size`、`filter.material` 全都住在一個 `flattened` 欄位裡，沒有逐 key 的 mapping 成本。第三，如果你需要跨值搜尋，就用 runtime field 或 `copy_to` 到一個已知欄位。`flattened` 型別通常是 logs、tags 和使用者自訂屬性 的答案。

同一個問題還有更細緻的變體：高基數（high-cardinality）欄位預設被 map 成 `keyword`。一個 `keyword` 欄位會為每個不同的值保留一份 term dictionary，幾千個 user ID 還行，但每個 request 產生的 UUID 就是一場災難。每個不同的 UUID 就是一個 term，term dictionary 無邊無際地長。如果你只是偶爾要對這種欄位做 filter，可以考慮 `index: false`，接受它不可搜尋，或把它塞進 `flattened` 欄位。經驗法則：有幾百萬個不同值的欄位是警訊；有幾百萬個不同名字的欄位是浩劫。

最後，要留意藏在 nested 文件和 multi-field 裡的 mapping 爆炸。一個帶有動態內層物件的 `nested` 欄位，可以把你欄位數乘以內層不同 key 的數量。一個帶好幾個 multi-field（`keyword`、`english`、`shingle`、`edge_ngram`）的 `text` 欄位，每個子欄位都分開算進上限。設計 mapping 時，數一數你即將創造的欄位，乘以你打算保持開啟的 index 數量，再拿這個數字對照你 cluster 的記憶體預算。`_cat/indices` API 配 `h=index,docs.count,store.size`，還有 `_cluster/stats` API，是看清哪個 index 在偷偷囤積欄位最快的方法。

## Key Takeaway

Mapping explosion is a slow-motion outage caused by letting dynamic mapping follow uncontrolled document shapes; cap it with `dynamic: strict`, `flattened` fields, and a field-count budget you actually watch.

## Related Concepts
- Dynamic mapping
- Flattened field type

## Diagram
```mermaid
flowchart TD
    A[New document arrives] --> B[Dynamic mapping enabled]
    B --> C[New field added to mapping]
    C --> D[Cluster state version bumps]
    D --> E[Every node receives update]
    E --> F[Field count grows]
    F --> G[Total fields limit 1000 exceeded]
    G --> H[Indexing fails]
```
