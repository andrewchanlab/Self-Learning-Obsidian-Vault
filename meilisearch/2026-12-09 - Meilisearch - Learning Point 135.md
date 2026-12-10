---
title: "2026-12-09 - Meilisearch - Learning Point 135"
tags:
  - learning
  - meilisearch
created: 2026-12-09
---

# Document IDs as the Merge Key: Upserts, Partial Updates, and the Cost of Getting It Wrong

## English

Every document in a Meilisearch index is identified by a primary key, a field whose value must be unique across the index and must be either a string or an integer. When you add documents, Meilisearch does not blindly append: it looks up each incoming document by that key and either inserts a new record or replaces the existing one. This is an upsert, and it is the single most important behaviour to internalise because it determines what happens when your source data drifts.

Replacement is whole-document, not field-by-field. If a document with key `42` already exists with fields `title`, `body`, and `tags`, and you send a new document with key `42` containing only `title`, the stored record ends up with only `title` — the other fields are gone. This surprises people who expect merge semantics. Meilisearch does offer a separate update endpoint that performs a partial update, merging the supplied fields into the existing document without removing the rest. Knowing which of the two you are calling is essential; the difference between them is the difference between a working index and one where half your searchable text silently disappeared.

The primary key itself is decided once, at index creation or at the first document addition, and changing it later is not a simple setting flip. If you realise your IDs are wrong after loading a million documents, the usual remedy is to build a fresh index with the correct key and swap it in — which is why choosing the key early, and choosing something stable, is worth real thought. Auto-incrementing integers from your source database are fine as long as they never change; natural keys like a slug are fine as long as they never get renamed. A key that mutates turns every rename into a delete-plus-insert, and any stale copy of the old key lingers until you delete it explicitly.

A related trap is type drift. The string `"42"` and the integer `42` are different primary key values as far as the engine is concerned. If one import path sends integers and another sends strings — say, one service reads from a database and another from a CSV — you can end up with duplicate logical records that search will happily return twice. Pick one type and enforce it at the boundary.

None of this is exotic; it is the ordinary discipline of any key-value store wearing a search engine's clothes. The practical habit is to treat your document ID as a contract: document it, validate it in your import code, and write a test that asserts a re-import of unchanged data produces no net change in document count.

## 中文

Meilisearch 索引中的每份檔案都由主鍵識別，主鍵是一個在整個索引中必須唯一、而且必須是字串或整數的欄位。當你新增檔案時，Meilisearch 並不是盲目附加：它會用該鍵查詢每份傳入的檔案，然後決定是插入新記錄還是取代既有記錄。這就是 upsert（有則更新、無則插入），也是你必須內化的最重要行為，因為它決定了當來源資料漂移時會發生什麼事。

取代是整份檔案取代，不是逐欄位合併。如果鍵為 `42` 的檔案已經存在，含有 `title`、`body`、`tags` 三個欄位，而你送出一份鍵同為 `42`、只含 `title` 的新檔案，最終儲存的記錄就只剩 `title`——其餘欄位消失了。這會讓期待合併語意的人大吃一驚。Meilisearch 另外提供更新端點，執行的是部分更新，把送來的欄位合併進既有檔案而不移除其餘欄位。搞清楚你呼叫的是哪一個至關重要；兩者的差別，就是一個可用的索引與一個搜尋文字悄悄消失了一半的索引之間的差別。

主鍵本身在索引建立時或第一次新增檔案時就決定，之後要改並不是切換一個設定那麼簡單。如果你在載入一百萬份檔案之後才發現 ID 選錯了，通常的補救方法是建立一個使用正確主鍵的新索引再換上去——這就是為什麼及早選鍵、並且選一個穩定的鍵，值得認真思考。來源資料庫的自增整數沒問題，只要它永不改變；像 slug 這樣的自然鍵也沒問題，只要它永不被改名。會變動的鍵會把每一次改名變成刪除加插入，而且舊鍵的殘留副本會一直留著，直到你明確刪除它。

相關的陷阱是型別漂移。對引擎而言，字串 `"42"` 和整數 `42` 是兩個不同的主鍵值。如果一條匯入路徑送整數、另一條送字串——比如一個服務從資料庫讀、另一個從 CSV 讀——你可能得到重複的邏輯記錄，而搜尋會樂意把它回傳兩次。挑一種型別，並在邊界上強制執行。

這些都不是什麼稀奇的事；這只是任何鍵值儲存披上搜尋引擎外衣之後的日常紀律。實務上的習慣是把檔案 ID 當成一份契約：寫進檔案、在匯入程式碼中驗證、並寫一個測試斷言「重新匯入未變更的資料不會令檔案總數出現淨變化」。

## Key Takeaway

Adding a document replaces it wholesale by primary key, so choose a stable key type early and know whether you are calling the replace or the partial-update endpoint.

## Related Concepts
- Primary key contract
- Partial update endpoint

## Diagram
```mermaid
flowchart TD
    A[Incoming document] --> B[Lookup by primary key]
    B --> C{Key exists}
    C -->|No| D[Insert new record]
    C -->|Yes| E{Which endpoint}
    E -->|Add| F[Replace whole document]
    E -->|Update| G[Merge supplied fields]
    D --> H[Index ready]
    F --> H
    G --> H
```
