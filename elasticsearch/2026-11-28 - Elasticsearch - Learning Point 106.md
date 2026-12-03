---
title: "2026-11-28 - Elasticsearch - Learning Point 106"
tags:
  - learning
  - elasticsearch
created: 2026-11-28
---

# The `_field_caps` API: Asking the Cluster What Fields Actually Exist

## English

In a cluster with many indices, you often do not know exactly what fields exist, what type each one has, or whether the type agrees across indices. The `_field_caps` API answers that. Send `GET /index1,index2/_field_caps?fields=title,price` and you get back, per field name, the set of types present, whether the field is searchable, aggregatable, and (for some types) whether it is a metadata field. If you pass `fields=*` you get every field, which is useful for discovery but can be enormous on a wide index — narrow it with wildcards like `fields=user.*` when you can.

The API shines when you have indices created by different teams or at different times. Imagine `logs-2024.01` has `status` as a `keyword` and `logs-2024.06` has it as an `integer` because someone changed the template. A query using `status: "active"` will behave differently in each index, and `_field_caps` is the fastest way to see the disagreement before it bites you. The response groups by field and lists each type with the indices that carry it, so you can pinpoint which index is the odd one out and decide whether to reindex it, add a runtime field, or adjust the query.

The `searchable` and `aggregatable` flags matter more than they look. A `text` field is searchable but not aggregatable, because the inverted index has no per-document term ordering for bucketing. A `keyword` field is both. A field with `index: false` is neither. If an aggregation returns an error saying the field is not aggregatable, `_field_caps` will confirm the type in one call instead of you guessing. Similarly, if a query silently matches nothing, checking whether the field is searchable at all is a good first step.

There is also a cross-cluster flavour: `_field_caps` can be run against remote clusters in a cross-cluster search setup, so you can confirm that the remote side has the fields your query assumes. This is invaluable when a federated search returns partial results and you suspect a mapping mismatch rather than a network problem. The API is cheap, read-only, and safe to call from tooling or dashboards, which is why it is a common building block for query builders and admin UIs.

A useful habit: before writing a new query against an unfamiliar index pattern, run `_field_caps` with the fields you plan to use and read the types. It takes seconds and prevents the two most common silent failures — querying a `text` field as if it were a `keyword`, and aggregating on a field that was never meant to be aggregated. Think of it as `DESCRIBE TABLE` for a distributed search cluster, except it works across many indices at once and tells you when they disagree.

## 中文

在一個有很多索引的叢集裡，你往往不知道究竟有哪些欄位、每個欄位是甚麼類型，或者各索引之間的類型是否一致。`_field_caps` API 就是答案。送出 `GET /index1,index2/_field_caps?fields=title,price`，你會按欄位名稱取回：存在的類型集合、該欄位是否可搜尋（searchable）、是否可聚合（aggregatable），以及（對某些類型而言）是否屬於 metadata 欄位。如果你傳 `fields=*`，就會拿到所有欄位，這對探索很有用，但在寬索引上可能非常龐大 — 可以的話用 `fields=user.*` 這類萬用字元收窄。

當索引由不同團隊或不同時間建立時，這個 API 就大派用場。想像 `logs-2024.01` 的 `status` 是 `keyword`，而 `logs-2024.06` 因為有人改了 template 而變成 `integer`。用 `status: "active"` 查詢在兩個索引的行為會不同，而 `_field_caps` 就是最快看到這個分歧的方法，讓你在被咬之前發現。回應會按欄位分組，列出每個類型以及攜帶它的索引，所以你可以精確指出哪個索引是異類，再決定要重建索引、加 runtime field，還是調整查詢。

`searchable` 和 `aggregatable` 兩個旗標比表面看來更重要。`text` 欄位可搜尋但不可聚合，因為倒排索引沒有按文件排序的詞項結構可供分桶。`keyword` 欄位兩者皆可。設了 `index: false` 的欄位兩者皆不可。如果聚合回傳「欄位不可聚合」的錯誤，`_field_caps` 一次呼叫就能確認類型，不用你猜。同樣地，如果查詢靜靜地匹配不到任何東西，先檢查欄位究竟是否可搜尋，是好習慣。

它還有跨叢集的版本：在 cross-cluster search 設定中，`_field_caps` 可以對遠端叢集執行，讓你在查詢假設遠端有某些欄位之前先確認。當聯邦搜尋回傳部分結果，而你懷疑是 mapping 不匹配而非網絡問題時，這非常寶貴。這個 API 便宜、唯讀，可以安全地從工具或儀表板呼叫，所以它是查詢建構器和管理介面的常見積木。

一個好習慣：對不熟悉的索引模式寫新查詢之前，先用你打算用的欄位跑一次 `_field_caps`，讀一讀類型。只需幾秒，就能避免兩種最常見的靜默失敗 — 把 `text` 欄位當 `keyword` 來查，以及在本來就不該聚合的欄位上做聚合。把它想成分散式搜尋叢集的 `DESCRIBE TABLE`，分別在於它可以一次跨多個索引，並告訴你它們何時不一致。

## Key Takeaway

`_field_caps` is the cheapest way to discover what fields exist and where their types disagree across indices, before a query silently misbehaves.

## Related Concepts
- mapping types
- cross-cluster search

## Diagram
```mermaid
flowchart TD
    A[Client asks field caps] --> B[Specify indices and fields]
    B --> C[Cluster collects mappings]
    C --> D[Group results by field name]
    D --> E[Show types per index]
    D --> F[Show searchable flag]
    D --> G[Show aggregatable flag]
    E --> H[Spot type disagreement]
    F --> H
    G --> H
```
