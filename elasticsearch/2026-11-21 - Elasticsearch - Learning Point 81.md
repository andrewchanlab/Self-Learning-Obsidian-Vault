---
title: "2026-11-21 - Elasticsearch - Learning Point 81"
tags:
  - learning
  - elasticsearch
created: 2026-11-21
---

# Index Settings You Cannot Change Later (And What To Do About It)

## English

Elasticsearch draws a hard line between settings you can adjust on a live index and settings that are frozen at creation time. The most consequential frozen setting is the number of primary shards. Once an index is created with, say, five primary shards, you cannot change that number in place. You can add replicas freely, because replicas are just copies, but the primary shard count is baked into the index's identity. This is not an arbitrary limitation; it comes from how documents are routed. The routing formula hashes the document ID and takes the remainder modulo the number of primary shards, so changing that number would silently move every document to a different shard and break lookups.

The practical escape hatch is the split and shrink APIs. If you need more primary shards, you can create a new index with a higher number using the split API, which requires the source index to be read-only and to have a shard count that is a factor of the target. If you need fewer, the shrink API combines shards, again requiring the source to be read-only and all shards to live on the same node. Both operations copy data, so they are not free, but they avoid a full reindex from source. The cleaner long-term answer is to reindex into a new index and swap an alias, which also lets you fix mapping mistakes at the same time.

Other settings are similarly locked. The analyzer attached to a `text` field is fixed once documents are indexed, because the analyzer determines the tokens that were written into the inverted index; changing it would make existing tokens meaningless. Mapping field types are also immutable for the same reason: a field indexed as `keyword` cannot later become `text` without reindexing. What you can change at runtime includes refresh interval, replica count, and many merge and allocation settings, which is why operations teams keep a mental list of which knobs are hot-swappable.

The lesson is to treat index creation as a design decision, not an afterthought. Before creating an index, decide the shard count based on expected data volume and growth, choose analyzers deliberately, and plan for the possibility that you will need to reindex. Use index templates so that every new index inherits sane defaults rather than relying on whatever the cluster default happens to be. And keep an alias in front of every index from day one, so that a future reindex or split can be swapped in without changing application code.

A useful mental model is that an index is a contract. The parts of the contract that affect how bytes are laid out on disk (shard count, analyzers, field types) are signed at creation. The parts that affect how the cluster manages those bytes (replicas, refresh interval, allocation) remain negotiable. Knowing which is which saves you from discovering a limitation at the worst possible moment, usually during a traffic spike when you least want to reindex.

## 中文

Elasticsearch 喺可以喺線上索引調整嘅設定同建立時就凍結嘅設定之間劃咗條硬線。最具影響力嘅凍結設定就係主分片數量。一旦索引以例如五個主分片建立，你就唔可以原地改變呢個數字。你可以自由增加副本，因為副本只係複本，但主分片數量已經烙入索引嘅身份。呢個唔係任意嘅限制；佢嚟自檔案點樣被路由。路由公式會將檔案 ID 做雜湊再對主分片數量取餘數，所以改變嗰個數字會靜靜雞將每份檔案搬去唔同分片，令查詢失效。

實際嘅逃生門係 split 同 shrink API。如果你需要更多主分片，你可以用 split API 建立一個主分片數目更高嘅新索引，前提係來源索引要設為唯讀，而且分片數量要係目標數量嘅因數。如果你需要更少，shrink API 會合併分片，同樣要求來源唯讀而且所有分片喺同一個節點。兩個操作都會複製資料，所以唔係免費，但佢哋避免咗由源頭完整 reindex。更乾淨嘅長遠答案係 reindex 去新索引再交換 alias，咁亦同時可以順手修正 mapping 錯誤。

其他設定同樣被鎖定。附加喺 `text` 欄位嘅 analyzer 一旦檔案索引咗就固定，因為 analyzer 決定咗寫入倒排索引嘅 token；改變佢會令現有 token 變得無意義。Mapping 欄位型別亦因為同一原因不可變：索引為 `keyword` 嘅欄位唔可以之後變成 `text` 而唔 reindex。你可以喺執行時改變嘅包括 refresh 間隔、副本數量，以及好多 merge 同 allocation 設定，所以運維團隊會記住邊啲旋鈕係可以熱插拔嘅。

教訓係要將索引建立當成設計決定，而唔係後補。建立索引之前，按預期資料量同增長決定分片數，刻意選擇 analyzer，並為可能需要 reindex 嘅情況做好準備。用 index template 令每個新索引繼承合理預設，而唔係依賴叢集預設碰巧係咩。而且由第一日起喺每個索引前面放一個 alias，咁將來 reindex 或者 split 就可以無縫替換，唔使改應用程式碼。

一個有用嘅心智模型係：索引係一份合約。影響位元組喺磁碟上點樣排布嘅部分（分片數、analyzer、欄位型別）喺建立時簽署。影響叢集點樣管理呢啲位元組嘅部分（副本、refresh 間隔、allocation）就仍然可以談判。知道邊樣係邊樣，可以令你唔會喺最壞嘅時刻——通常係流量高峰、你最唔想 reindex 嗰陣——先發現某個限制。

## Key Takeaway

Shard count, analyzers, and field types are frozen at index creation, so treat index design as a contract signed up front.

## Related Concepts
- Split and shrink APIs
- Index aliases

## Diagram
```mermaid
flowchart TD
    A[Create Index] --> B[Primary Shard Count Frozen]
    B --> C[Routing Hash Modulo Shards]
    C --> D[Documents Pinned To Shards]
    B --> E[Replicas Adjustable]
    D --> F[Need More Shards]
    D --> G[Need Fewer Shards]
    F --> H[Split API ReadOnly]
    G --> I[Shrink API SameNode]
    H --> J[Reindex And Swap Alias]
    I --> J
```
