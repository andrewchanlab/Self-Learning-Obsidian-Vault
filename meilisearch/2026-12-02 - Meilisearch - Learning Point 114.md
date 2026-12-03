---
title: "2026-12-02 - Meilisearch - Learning Point 114"
tags:
  - learning
  - meilisearch
created: 2026-12-02
---

# Document IDs and the Hidden Cost of Renaming a Primary Key

## English

Every Meilisearch index has a primary key: the field whose value uniquely identifies a document. You can let Meilisearch guess it — it looks for a field literally named 'id', or any field whose name ends in 'id' — or you can declare it explicitly when you create the index or add the first batch of documents. Once chosen, the primary key is effectively frozen for the life of that index. You cannot change it in place. The only supported path is to create a new index with the new primary key, re-add every document, and swap the indexes so the new one takes over the old UID. Understanding why this is so rigid tells you a lot about how the engine works.

Internally, the primary key is not just a label on a field. It is the anchor for the document's identity in the underlying key-value store. When you upsert a document, Meilisearch looks up its internal document ID by the primary key value, then rewrites all the derived structures — the inverted index entries, the facet databases, the vector store links — that point at that internal ID. If you could change the primary key field after the fact, every one of those internal references would need to be recomputed, and there is no cheap way to do it incrementally. Rather than ship a slow, half-working migration command, Meilisearch makes you do the honest thing: rebuild.

The practical lesson is to choose the primary key carefully the first time. Prefer stable, compact, opaque identifiers — a UUID, a database sequence number, a slug — over anything derived from mutable content. If your primary key is a product name and someone renames the product, you now have a delete-plus-insert instead of an update, which means the document briefly disappears from search and its ranking signals may be re-derived. If your primary key is a composite of several fields concatenated into a string, be aware that any change to any component is a delete-plus-insert too. The primary key should be the thing that never changes about the record.

There is a subtler trap: the primary key field is also a normal field, so it can be searched, filtered, and returned in results like any other. That is often useful — you can filter by ID ranges — but it also means you should not casually include a huge, noisy value as the primary key just because it happens to be unique. Keep it small. Every document stores it, every internal lookup hashes it, and every result payload may echo it back.

When you genuinely must change the primary key, plan the swap like a deploy. Create the new index with the correct primary key, stream all documents into it in batches, wait for the task queue to drain, verify counts and a handful of spot-check queries, then perform the index swap. The old index can be deleted once you are confident. Treat this as a rare, deliberate operation — not something you do on a whim because you disliked the field name.

## 中文

每個 Meilisearch 索引都有一個主鍵（primary key）：用嚟唯一識別一份文件嘅欄位。你可以俾 Meilisearch 自己猜——佢會搵一個字面叫「id」嘅欄位，或者任何以「id」結尾嘅欄位名——又或者喺建立索引、加第一批文件嗰陣明確指定。一旦揀定，主鍵喺嗰個索引嘅生命週期內基本上就凍結咗。你唔可以原地改。唯一支援嘅路徑係：用新主鍵開一個新索引，重新加入所有文件，然後做索引交換（swap），令新索引接管舊嘅 UID。理解點解咁死板，會令你對引擎點運作有更深體會。

喺內部，主鍵唔單止係欄位上嘅一個標籤。佢係文件喺底層 key-value 儲存入面身份嘅錨點。當你 upsert 一份文件，Meilisearch 會用主鍵值搵返佢嘅內部文件 ID，然後重寫所有衍生結構——倒排索引條目、分面資料庫、向量儲存連結——全部指向嗰個內部 ID。如果你可以事後改主鍵欄位，每一個內部引用都要重算，而冇平價嘅增量做法。與其出一個又慢又半桶水嘅遷移指令，Meilisearch 要你做老實嘅事：重建。

實際教訓係：第一次就要小心揀主鍵。優先揀穩定、精簡、不透明嘅識別碼——UUID、資料庫序列號、slug——而唔係任何由可變內容衍生出嚟嘅嘢。如果你嘅主鍵係產品名，而有人改咗產品名，你就由「更新」變成「刪除加插入」，即係話文件會短暫喺搜尋度消失，佢嘅排名訊號亦可能要重新推導。如果你嘅主鍵係幾個欄位串埋一齊嘅複合字串，要留意任何一個組成部分改變都係刪除加插入。主鍵應該係紀錄裡面永遠唔會變嘅嗰樣嘢。

有個更隱蔽嘅陷阱：主鍵欄位同時係普通欄位，所以佢可以好似其他欄位咁被搜尋、被過濾、喺結果度返回。呢點通常有用——你可以按 ID 範圍過濾——但亦代表你唔應該因為某個又大又雜嘅值啱啱好唯一，就隨便攞佢做。保持細。每份文件都儲住佢，每次內部查找都要雜湊佢，每個結果負載都可能原樣回傳佢。

當你真係一定要改主鍵，就要好似部署咁計劃個交換。用正確主鍵開新索引，分批將所有文件灌入去，等任務佇列清空，核對數量同抽查幾條查詢，然後做索引交換。有信心之後就可以刪舊索引。當呢個係罕有、審慎嘅操作——唔好因為唔鍾意個欄位名就隨手做。

## Key Takeaway

The primary key is effectively immutable in Meilisearch; choosing a small, stable, never-changing identifier up front avoids a full rebuild later.

## Related Concepts
- The Primary Key Contract
- Index Swaps in Practice: Atomic Cutover Without Downtime

## Diagram
```mermaid
flowchart TD
    A[Document arrives] --> B[Read primary key value]
    B --> C[Look up internal document ID]
    C --> D[Write inverted index entries]
    C --> E[Write facet databases]
    C --> F[Write vector store links]
    D --> G[Primary key change request]
    E --> G
    F --> G
    G --> H[Rebuild new index and swap UIDs]
```
