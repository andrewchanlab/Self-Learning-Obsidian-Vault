---
title: "2026-11-20 - Meilisearch - Learning Point 78"
tags:
  - learning
  - meilisearch
created: 2026-11-20
---

# Indexes Are Cheap to Create and Expensive to Keep Consistent

## English

In Meilisearch, an index is a named container with its own settings, its own documents, and its own statistics. Creating one is nearly free: you can spin up an index per tenant, per language, per content type, or per environment, and the engine will not complain. This encourages a design habit that is unusual in older search systems, where adding an index was a heavyweight decision. The real cost is not creation but consistency: every index you add is another thing that must be populated, updated, and kept in step with your source of truth.

Consider a marketplace with products, sellers, and reviews. One option is a single index where every document has a type field, and queries filter by that field. Another is three indexes, each shaped for its own queries. The single-index approach makes cross-type queries trivial and keeps one write path, but it forces every document to share a schema, and a filter on type becomes a mandatory part of nearly every query. The multi-index approach lets each index have its own searchable attributes, ranking rules, and typo settings, which often produces better relevance, but now three pipelines must stay in sync and a cross-type search becomes a multi-search request.

A subtlety is that settings and documents are separate concerns. Changing a searchable-attribute order or a ranking rule is a settings update that the engine can apply without re-ingesting your documents, but the effect on results can be immediate and dramatic. That means an index is not just a bucket of data; it is a configuration object that determines how that data is interpreted. Two indexes with identical documents but different settings behave like two different search engines. When you clone an index or rebuild it for a blue-green swap, you must carry the settings along with the documents, or the rebuilt index will answer differently.

Naming and lifecycle discipline matter more than people expect. Index UIDs are part of your public API surface: they appear in URLs, in SDK calls, and in any client-side code. Renaming an index usually means creating a new one and swapping, because clients hold references to UIDs. Deleting an index is irreversible and asynchronous: the delete task removes the index along with its documents, settings and task history. Compaction is a separate operation that reclaims the fragmentation inside an index left behind by document updates and deletions, and it is never triggered automatically. A practical habit is to treat index UIDs as versioned artefacts, keep the settings that produced them under source control, and make the creation-plus-population path a scripted, repeatable operation rather than a manual sequence of dashboard clicks.

The mental model is a set of notebooks rather than one giant ledger. Adding a notebook costs nothing, but every notebook you keep must be written in, cross-referenced, and eventually archived. The question is never 'can I create another index?' because you always can; the question is 'who keeps this one correct, and what breaks if it drifts?'

## 中文

在 Meilisearch 裡，索引（index）是一個具名容器，擁有自己的設定、自己的文件、自己的統計數字。建立索引幾乎不花成本：你可以為每個租戶、每種語言、每種內容類型或每個環境各開一個索引，引擎不會抱怨。這鼓勵了一種在舊式搜尋系統裡很不尋常的設計習慣——在那些系統裡，新增索引是個重量級決策。真正的成本不在建立，而在一致性：你每多一個索引，就多一樣必須被填充、更新、並與真實資料來源保持同步的東西。

設想一個有商品、賣家、評論的市集。一種做法是單一索引，每份文件都有一個 type 欄位，查詢時用該欄位過濾。另一種做法是三個索引，各自為自己的查詢量身打造。單索引讓跨類型查詢變得輕而易舉，且只有一條寫入路徑，但它強迫所有文件共用同一套結構，而對 type 的過濾幾乎變成每個查詢的強制部分。多索引則讓每個索引擁有自己的可搜尋屬性、排名規則與錯字設定，往往帶來更好的相關性，但現在有三條管線必須保持同步，而跨類型搜尋則變成一個 multi-search 請求。

一個微妙之處在於：設定與文件是兩件不同的事。改變可搜尋屬性的順序或某條排名規則，是一次設定更新，引擎不需要重新匯入你的文件就能套用，但它對結果的影響可以立竿見影且巨大。這意味著索引不只是一桶資料，它是一個決定「那些資料如何被解讀」的設定物件。兩份文件完全相同但設定不同的索引，行為就像兩個不同的搜尋引擎。當你複製索引、或為了藍綠切換而重建索引時，你必須連設定一起搬過去，否則重建後的索引會給出不同的答案。

命名與生命週期紀律比人們預期的更重要。索引 UID 是你公開 API 表面的一部分：它出現在 URL、SDK 呼叫，以及任何客戶端程式碼裡。重新命名索引通常意味著建立新的再切換，因為客戶端握有 UID 的引用。刪除索引不可逆且是非同步的：刪除任務會把索引連同其文件、設定與任務歷史一併移除。壓縮（compaction）則是另一個操作，用來回收索引內因文件更新與刪除而留下的碎片，而且它永遠不會自動觸發。一個實用習慣是：把索引 UID 當作有版本的產物，把產生它們的設定納入版本控制，並讓「建立加填充」成為可腳本化、可重複的操作，而不是在儀表板上手動點一連串按鈕。

心智模型是一疊筆記本，而不是一本巨型帳簿。多買一本筆記本不花錢，但你留下的每一本都得寫、都得交叉引用、最終都得歸檔。問題從來不是「我還能不能再開一個索引？」——你永遠可以；問題是「誰負責讓這一本保持正確？如果它走鐘了，什麼會壞掉？」

## Key Takeaway

Creating an index is nearly free, but every index is a configuration object plus a data pipeline you must keep consistent, so index count is a maintenance decision rather than a technical limit.

## Related Concepts
- Index UID lifecycle
- Settings versus documents

## Diagram
```mermaid
flowchart TD
    A[Marketplace Data] --> B[Single Index Design]
    A --> C[Multi Index Design]
    B --> D[Shared Schema Type Filter]
    B --> E[One Write Path]
    C --> F[Products Index]
    C --> G[Sellers Index]
    C --> H[Reviews Index]
    F --> I[Sync Pipelines]
    G --> I
    H --> I
```
