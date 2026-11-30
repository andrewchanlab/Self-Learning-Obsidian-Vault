---
title: "2026-11-24 - Meilisearch - Learning Point 91"
tags:
  - learning
  - meilisearch
created: 2026-11-24
---

# Understanding the Difference Between the Index Endpoint and the Document Endpoint

## English

Meilisearch exposes two broad families of routes that beginners often conflate: index-level operations and document-level operations. The index endpoint (/indexes/{uid}) manages the container itself: creating it, deleting it, reading its settings, statistics, and task history. The document endpoint (/indexes/{uid}/documents) manages the records inside it: adding, updating, deleting, and fetching individual documents. Confusing the two leads to code that tries to configure search through document writes, or that deletes an entire index when it meant to remove one record.

The distinction matters because the two families have very different cost profiles. Writing documents changes the inverted index and must go through the task queue, so it is asynchronous and potentially slow. Changing settings like ranking rules or synonyms is also asynchronous but often does not require a full reindex, which is why it can be done on a live index. Deleting an index, by contrast, is a single container-level operation that removes everything at once and cannot be undone. Understanding which family a given operation belongs to tells you immediately whether to expect a task UID back and whether to worry about reindexing cost.

A concrete trap: adding a document with the same primary key as an existing one replaces that document by default, but it does not delete fields you omitted unless you use the update semantics correctly. The add-or-replace versus add-or-update distinction lives at the document endpoint, and getting it wrong means fields silently disappear or silently persist. Meanwhile, configuring which fields are filterable is an index-level settings change, not a document write, and mixing the two in one code path makes debugging miserable because the symptoms look identical from the client side.

A useful mental model is that the index is a schema plus a store, and documents are rows. You tune the schema with index-level calls and you populate the store with document-level calls. When something behaves unexpectedly, the first diagnostic question should be: did I change the container or the contents? If a search returns nothing after a bulk load, the likely culprit is a settings call that excluded your fields from search, not a document write that failed.

Practically, wrapping these two families in separate client modules pays off. One module owns index lifecycle and settings; another owns document ingestion. Each can log its task UIDs and be tested independently. This separation also makes it obvious in code review when someone is about to delete an index instead of a document, which is the kind of mistake that is cheap to prevent and expensive to recover from.

## 中文

Meilisearch 提供兩大類路由，初學者常把它們混為一談：索引層級操作與檔案層級操作。索引端點（/indexes/{uid}）管理容器本身：建立、刪除、讀取設定、統計與任務歷史。檔案端點（/indexes/{uid}/documents）管理其中的記錄：新增、更新、刪除與取得個別檔案。混淆兩者會導致程式碼試圖透過檔案寫入來設定搜尋，或在想刪除單一記錄時刪掉整個索引。

這個區別之所以重要，是因為兩類操作的代價曲線差異很大。寫入檔案會改變倒排索引，且必須經過任務佇列，因此是非同步且可能很慢的。變更排名規則或同義詞這類設定同樣是非同步，但往往不需要完整重建索引，這就是它可以線上上索引上進行的原因。相對地，刪除索引是單一的容器層級操作，一次移除所有東西且無法復原。瞭解某個操作屬於哪一類，能讓你立刻知道是否會拿回任務 UID，以及是否該擔心重建索引的代價。

一個具體的陷阱：以相同主鍵新增檔案預設會取代該檔案，但除非你正確使用更新語意，否則它不會刪除你省略的欄位。新增即取代與新增即更新的差別存在於檔案端點，弄錯就意味著欄位悄悄消失或悄悄留存。同時，設定哪些欄位可過濾是索引層級的設定變更，而非檔案寫入；把兩者混在同一條程式路徑會讓除錯變得痛苦，因為從使用者端看症狀一模一樣。

一個有用的心智模型是：索引是結構描述加上儲存庫，檔案是資料列。你用索引層級呼叫調整結構描述，用檔案層級呼叫填充儲存庫。當行為不如預期時，第一個診斷問題應該是：我改的是容器還是內容？若大量載入後搜尋回傳空結果，可疑的元兇很可能是某個把欄位排除在搜尋之外的設定呼叫，而不是失敗的檔案寫入。

實務上，把這兩類包成各自獨立的使用者端模組會有回報。一個模組負責索引生命週期與設定，另一個負責檔案攝入。兩者都能記錄自己的任務 UID 並獨立測試。這種分離也讓程式碼審查時一眼就看出有人即將刪除索引而非檔案，這是那種防範成本很低、復原成本很高的錯誤。

## Key Takeaway

Separate index-level lifecycle and settings calls from document-level writes in both your mental model and your code, because their cost profiles and failure modes are completely different.

## Related Concepts
- Indexes as Independent Universes: Settings, Stats, and the Admin Surface
- The Task Queue as the Source of Truth for Writes

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Target Endpoint}
    B -->|Index| C[Index Endpoint]
    B -->|Document| D[Document Endpoint]
    C --> E[Container Operations]
    E --> F[Create Delete Settings Stats]
    D --> G[Record Operations]
    G --> H[Add Update Delete Fetch]
    F --> I[Task Queue Async]
    H --> I
```
