---
title: "2026-11-25 - Meilisearch - Learning Point 93"
tags:
  - learning
  - meilisearch
created: 2026-11-25
---

# The Document Endpoint as a Bulk Tool: Upserts, Deletes, and Partial Updates

## English

Meilisearch exposes two ways to touch documents: the index endpoint (which owns settings and metadata) and the document endpoint (which owns the records themselves). The document endpoint is where bulk operations live, and the distinction between its two write modes is worth internalising. A POST to the documents route is an add-or-replace: each incoming document is matched by its primary key, and if a document with that key already exists it is replaced wholesale. Fields you omitted in the new payload vanish. A PUT to the documents route, by contrast, is a partial update: only the fields you send are merged into the existing document, leaving other fields intact.

This matters enormously for real applications. Imagine a product catalogue where a price-sync job runs every hour. If that job sends only {id, price} via POST, every other field — title, description, image URL — is wiped, and your search results suddenly have no titles. The same job sent via PUT merges the price into each record and leaves the rest alone. Pick the wrong verb and you silently destroy data; the engine will not warn you, because replacing a document is a perfectly legal operation.

Deletes come in three flavours, but not on the same route: `DELETE /indexes/{uid}/documents/{id}` removes one document by its primary key, `POST /indexes/{uid}/documents/delete-batch` removes a batch of primary keys sent as a JSON array, and `DELETE /indexes/{uid}/documents` removes every document in the index. (There is also `POST /indexes/{uid}/documents/delete`, which deletes by filter expression.) All of them are asynchronous tasks, so the HTTP response tells you the task was accepted, not that the deletion happened. A common mistake is to delete and immediately re-query, expecting the results to be gone; instead you should poll the task until it reports success. Bulk deletes are also where soft-deletion and compaction behaviour becomes visible: the records disappear from search as soon as the task completes, but the disk file does not shrink on its own — compaction is never triggered automatically, so you have to call `POST /indexes/{uid}/compact` yourself when you want the space reclaimed.

Finally, remember that the document endpoint accepts JSON, CSV, and newline-delimited JSON payloads, and that the primary key can be declared explicitly with the `primaryKey` query parameter. Being explicit is safer for bulk loads. If you leave it out, Meilisearch infers it from your first document by looking for an attribute whose name ends in `id` (case-insensitive) — `id`, `uid`, `BookId` all qualify. If it finds exactly one such attribute, that becomes the primary key; if it finds several, or none, it refuses the whole batch with `index_primary_key_multiple_candidates_found` or `index_primary_key_no_candidate_found` rather than guessing. A single document with a malformed or missing primary key value fails the entire batch, because document addition requests are atomic.

## 中文

Meilisearch 提供兩種接觸文件的方式：索引端點（掌管設定與中繼資料）與文件端點（掌管記錄本身）。文件端點是批量操作所在之處，而它兩種寫入模式之間的區別值得內化。對文件路由發 POST 是新增或取代：每份傳入的文件依主鍵配對，若該主鍵的文件已存在，就整份被取代。你在新載荷中省略的欄位會消失。相反，對文件路由發 PUT 是局部更新：只有你送出的欄位會合併進現有文件，其餘欄位保持不變。

這對真實應用影響極大。想像一個每小時執行一次的價格同步工作。如果該工作只透過 POST 送出 {id, price}，其餘每個欄位——標題、描述、圖片網址——都會被抹掉，搜尋結果突然全都沒有標題。同一個工作改用 PUT 送出，就會把價格合併進每筆記錄，其餘不動。選錯動詞，你會悄悄毀掉資料；引擎不會警告你，因為取代文件是完全合法的操作。

刪除有三種形式，但它們不在同一條路由上：`DELETE /indexes/{uid}/documents/{id}` 依主鍵刪除單一文件，`POST /indexes/{uid}/documents/delete-batch` 批量刪除（請求主體是一個主鍵的 JSON 陣列），`DELETE /indexes/{uid}/documents` 刪除索引內所有文件。（另外還有 `POST /indexes/{uid}/documents/delete`，以過濾式刪除。）三者都是非同步任務，所以 HTTP 回應只告訴你任務已被接受，而不是刪除已經發生。常見錯誤是刪除後立刻重新查詢、期望結果已消失；你應該改為輪詢任務直到回報成功。批量刪除也是軟刪除與壓實（compaction）行為變得可見的地方：任務完成後記錄立刻從搜尋中消失，但磁碟檔案不會自己縮小——壓實從不自動觸發，你必須自己呼叫 `POST /indexes/{uid}/compact` 才能收回空間。

最後，記住文件端點接受 JSON、CSV 與換行分隔 JSON 載荷，而主鍵可以用 `primaryKey` 查詢參數明確宣告。對批量載入而言，明確宣告更安全。若你沒有宣告，Meilisearch 會從第一份文件推斷：它尋找名稱以 `id` 結尾（不分大小寫）的屬性——`id`、`uid`、`BookId` 都符合。若剛好找到一個，該屬性就成為主鍵；若找到多個或一個都找不到，整批會被拒絕，並回報 `index_primary_key_multiple_candidates_found` 或 `index_primary_key_no_candidate_found`，而不是亂猜。單一文件的主鍵值格式錯誤或缺失，會令整批失敗，因為文件新增請求是原子的。

## Key Takeaway

POST replaces a document wholesale while PUT merges fields into it, so choosing the wrong verb during a bulk sync silently erases data.

## Related Concepts
- Understanding the Difference Between the Index Endpoint and the Document Endpoint
- Soft Deletion, Compaction, and Why Your Disk Does Not Shrink After a Delete

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Choose Route}
    B --> C[Index Endpoint]
    B --> D[Document Endpoint]
    D --> E{Choose Verb}
    E --> F[POST add or replace]
    E --> G[PUT partial update]
    E --> H[DELETE one by key or POST delete batch]
    F --> I[Task Accepted]
    G --> I
    H --> I
    I --> J[Poll Task Until Success]
```
