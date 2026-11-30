---
title: "2026-11-26 - Meilisearch - Learning Point 95"
tags:
  - learning
  - meilisearch
created: 2026-11-26
---

# The Primary Key Contract: What Makes a Document Unique and Why It Matters

## English

Every document in a Meilisearch index must carry a primary key: a field whose value uniquely identifies that document among all others in the same index. If you do not nominate one explicitly when you create the index or send the first batch of documents, Meilisearch looks for an attribute whose *name* ends in `id` (case-insensitive) — `uid`, `BookId`, `_id`, `product_id` all qualify. Exactly one candidate is required: if the engine finds several it fails with `index_primary_key_multiple_candidates_found`, and if it finds none it fails with `index_primary_key_no_candidate_found`; either way the indexing task fails and no documents are written. (The alphanumeric-plus-hyphens-plus-underscores rule applies to the primary key *value*, not to the field name.) That failure is not a bug; it is the engine refusing to guess which of your fields is the identity.

The primary key is not just a label. It is the handle the engine uses to reconcile writes. When you add a document whose primary key value already exists, Meilisearch treats it as an update: fields present in the new payload replace the old ones, and fields absent from the payload are removed, because the document endpoint performs a full replacement by default. Partial updates use a different endpoint. Understanding this distinction prevents the classic surprise where a slim re-send of a document silently wipes fields you thought were still there.

Once the index contains documents, the primary key can no longer be changed — the only way to switch is to build a new index with the desired key, re-import the data, then swap. While the index is still empty you can simply re-issue `PUT /indexes/:uid` with a different primary key. This is why choosing the primary key is a schema decision made at the beginning, not an operational afterthought. A stable, immutable identifier from your source system (a database ID, a UUID, a slug) is almost always a better choice than a mutable business field like an email address or a title.

Consider a product catalogue. If you use the SKU as the primary key, a supplier changing the SKU means you must delete the old document and add a new one, and any external references to that document break. If you use an internal immutable product ID, the SKU can live as an ordinary searchable and filterable field and change freely. The primary key should be the one thing about a document that never changes.

A practical habit: decide the primary key before you write your first import script, document it in the same place you document your index settings, and validate that your source data actually has unique values for it. Duplicate primary keys within a single batch are resolved by keeping the last occurrence, which is a quiet way to lose data if your export contains accidental duplicates.

## 中文

Meilisearch 索引中的每一份文件都必須帶有一個主鍵（primary key）：即一個欄位，其值在同一索引的所有文件中獨一無二，用以識別該文件。如果你在建立索引或送出第一批文件時沒有明確指定，Meilisearch 會尋找一個**名稱以 `id` 結尾**（大小寫不拘）的屬性——`uid`、`BookId`、`_id`、`product_id` 都算。而且必須剛好只有一個候選：如果找到多個，會以 `index_primary_key_multiple_candidates_found` 失敗；一個都找不到，則以 `index_primary_key_no_candidate_found` 失敗；兩種情況下索引任務都會失敗，而且不會寫入任何文件。（只包含英數字、連字號與底線這條規則，限制的是主鍵的**值**，不是欄位名稱。）這個失敗不是程式錯誤，而是引擎拒絕替你猜測哪個欄位代表身分。

主鍵不只是標籤，它是引擎用來調和寫入的把手。當你加入一份主鍵值已存在的文件時，Meilisearch 會視之為更新：新酬載中出現的欄位會取代舊值，而新酬載中缺席的欄位會被移除，因為文件端點（document endpoint）預設執行的是完整取代。部分更新（partial update）要使用另一個端點。理解這個差別，可以避免那種經典的意外：你以為只是重新送出精簡版文件，結果悄悄抹掉了原本還在的欄位。

一旦索引中已有文件，主鍵就不能再更改——唯一做法是建立一個使用新主鍵的新索引、重新匯入資料，然後交換（swap）。不過在索引仍然是空的時候，你可以直接重新發 `PUT /indexes/:uid` 並指定另一個主鍵。這就是為何選擇主鍵是專案開始時的結構決策，而非日後的操作補救。來自來源系統的穩定、不可變識別碼（資料庫 ID、UUID、slug）幾乎總是比會變動的業務欄位（例如電郵地址或標題）更好的選擇。

以產品目錄為例。若你用 SKU 作主鍵，供應商更改 SKU 就意味著你必須刪除舊文件、加入新文件，而任何指向該文件的外部引用都會斷掉。若你用內部的不可變產品 ID，SKU 就可以作為普通可搜尋、可過濾的欄位自由變動。主鍵應該是文件中唯一永不改變的東西。

一個實用習慣：在寫第一個匯入腳本之前就決定主鍵，把它記錄在你記錄索引設定的同一個地方，並驗證來源資料中該欄位確實有唯一值。同一批次內出現重複主鍵時，會保留最後一筆，若你的匯出檔意外含有重複，這就是一種無聲的資料流失。

## Key Takeaway

The primary key is an immutable identity contract chosen at index creation time, and the document endpoint's full-replacement semantics make that choice consequential for every later write.

## Related Concepts
- Choosing a Primary Key and Shaping Documents for Good Relevance
- The Document Endpoint as a Bulk Tool: Upserts, Deletes, and Partial Updates

## Diagram
```mermaid
flowchart TD
    A[Send first documents] --> B[Primary key nominated]
    B --> C[Field id found case insensitive]
    C --> D[Indexing succeeds]
    B --> E[No explicit key and no id field]
    E --> F[Indexing task fails]
    D --> G[Same key value means update]
    G --> H[Full replacement removes missing fields]
    D --> I[Primary key frozen for index life]
```
