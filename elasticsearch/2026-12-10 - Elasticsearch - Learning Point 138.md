---
title: "2026-12-10 - Elasticsearch - Learning Point 138"
tags:
  - learning
  - elasticsearch
created: 2026-12-10
---

# The `_source` Is Not the Document: Understanding What You Can and Cannot Reconstruct

## English

When you `GET` a document from Elasticsearch, you get back a JSON object that looks exactly like what you indexed. This is the `_source` field, and it is tempting to think of it as "the document." But the `_source` is only one of several representations of your data stored on disk, and understanding the difference is essential to knowing what Elasticsearch can and cannot do. The `_source` is the original JSON you sent, stored verbatim (optionally compressed). It is not indexed — you cannot search it directly. What you search is the inverted index built from the analyzed fields; what you sort and aggregate on is the doc values columnar store; what you retrieve in a `stored_fields` request is the stored-fields section. The `_source` is what you get back when you ask for the document body, and it exists mainly so that you can reindex, update, and display the original.

This distinction matters because you can disable `_source` entirely with `"_source": {"enabled": false}` in the mapping. Doing so saves disk space, but it breaks several things: you can no longer use the `_update` API (which needs the original to merge changes), you can no longer reindex from this index (there is nothing to copy), and you can no longer retrieve the original document. You can still search and aggregate, because those use the inverted index and doc values, not `_source`. This is a legitimate configuration for very large, write-once indices where you only need search results, not the original payload — but it is a one-way door. Once disabled, the data is gone unless you have it elsewhere.

The `_source` also has a filtering feature: `"_source": {"includes": ["title", "author"], "excludes": ["body"]}` lets you return only part of the original document on a search. This is often confused with stored fields. The difference: `_source` filtering still reads and parses the full `_source` from disk, then trims it before returning; stored fields read only the specific fields from a separate on-disk structure. For a document with a huge `body` field that you rarely need, storing only the small fields and disabling `_source` can be dramatically faster, at the cost of not being able to reconstruct the full document.

Updates illustrate the point vividly. When you call `POST /index/_update/id`, Elasticsearch reads the current `_source`, applies the partial change (a script or a `doc` merge), and reindexes the whole document. It cannot do a surgical field update on disk, because the inverted index, doc values, and stored fields are all built from the complete document and are immutable once written. This is why updates are expensive: they are really delete-and-reinsert. If `_source` is disabled, `_update` fails outright, because there is nothing to read and merge.

A useful mental model: think of the `_source` as the original manuscript, the inverted index as the concordance, the doc values as the sorted index cards, and the stored fields as a few selected excerpts kept on hand. You can search the concordance, sort the cards, and hand out the excerpts — but only the manuscript lets you reproduce the whole text. Choosing which of these to keep is a storage-versus-flexibility trade, and it is decided at mapping time, before you know you need it.

## 中文

當你從 Elasticsearch `GET` 一份文件，拿回來的 JSON 物件看起來跟你索引進去的一模一樣。這就是 `_source` 欄位，很容易讓人以為它就是「文件」。但 `_source` 只是磁碟上你資料的其中一種表示法，搞懂這個差別，才能知道 Elasticsearch 能做什麼、不能做什麼。`_source` 是你送出的原始 JSON，原封不動地存著（可選擇壓縮）。它沒有被索引——你不能直接搜它。你搜尋的是由分析過的欄位建成的倒排索引；你排序與聚合用的是 doc values 這個欄式儲存；你在 `stored_fields` 請求裡取回的是 stored fields 區段。`_source` 是你索取文件本文時拿回的東西，它存在主要是為了讓你重新索引、更新、以及顯示原始內容。

這個區別很重要，因為你可以在 mapping 裡用 `"_source": {"enabled": false}` 完全關掉 `_source`。這樣做省磁碟空間，但會弄壞好幾件事：你不能再使用 `_update` API（它需要原始內容來合併變更），你不能再從這個索引重新索引（沒有東西可複製），你也再取不回原始文件。你仍然可以搜尋與聚合，因為那些用的是倒排索引和 doc values，不是 `_source`。對非常大、只寫一次的索引，而你只需要搜尋結果、不需要原始內容時，這是合理的設定——但這是一扇單向門。一旦關掉，除非資料在別處還有，否則就沒了。

`_source` 還有一個過濾功能：`"_source": {"includes": ["title", "author"], "excludes": ["body"]}` 讓你在搜尋時只回傳原始文件的一部分。這常跟 stored fields 搞混。差別在於：`_source` 過濾仍然會從磁碟讀出並解析完整的 `_source`，然後在回傳前裁掉；stored fields 則只從另一個獨立的磁碟結構讀取指定欄位。對一份有巨大 `body` 欄位、而你很少需要的文件，只儲存小欄位並關掉 `_source` 可以快得多，代價是無法重建完整文件。

更新這件事最能說明問題。當你呼叫 `POST /index/_update/id`，Elasticsearch 讀取目前的 `_source`，套用部分變更（腳本或 `doc` 合併），然後重新索引整份文件。它無法在磁碟上做外科手術式的單欄位更新，因為倒排索引、doc values、stored fields 全都是從完整文件建出來的，而且一旦寫入就不可變。這就是更新昂貴的原因：它其實是刪除再插入。如果 `_source` 被關掉，`_update` 會直接失敗，因為沒有東西可讀、可合併。

一個好用的心智模型：把 `_source` 想成原稿，倒排索引想成語詞索引，doc values 想成排好序的索引卡，stored fields 想成手邊留著的幾段摘錄。你可以查語詞索引、排索引卡、發摘錄——但只有原稿能讓你重現整段文字。要保留其中哪幾樣，是儲存與彈性之間的取捨，而且是在 mapping 時就決定的，早於你知道自己會需要它。

## Key Takeaway

`_source` is only one of several on-disk representations of your data; disabling it saves space but forecloses updates, reindexing, and retrieval.

## Related Concepts
- Stored fields
- Doc values

## Diagram
```mermaid
flowchart TD
    A[Original JSON Sent] --> B[_source Stored Verbatim]
    A --> C[Inverted Index For Search]
    A --> D[Doc Values For Sort Agg]
    A --> E[Stored Fields For Retrieval]
    B --> F[GET Returns Document Body]
    B --> G[Update And Reindex Depend On It]
    B --> H[Disable Source Saves Space But Breaks]
```
