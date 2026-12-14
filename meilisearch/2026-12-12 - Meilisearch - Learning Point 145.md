---
title: "2026-12-12 - Meilisearch - Learning Point 145"
tags:
  - learning
  - meilisearch
created: 2026-12-12
---

# The Document Is Not the Index: Why Updating a Field Can Trigger a Full Reindex

## English

It is tempting to think of a Meilisearch index as a table where each document is a row and each field is a column, so that updating one field costs roughly the same as updating one cell. That mental model is wrong, and the mismatch explains a lot of surprising performance behaviour. The index is a set of data structures built from the documents: inverted lists mapping terms to document IDs, prefix structures for as-you-type matching, filter indexes for filterable attributes, and so on. When a document is added or replaced, the engine has to work out how those structures change. For a small document with a few fields, that is cheap. For a large document, or one whose searchable fields are numerous, it is not.

The key asymmetry is between what you change and what must be recomputed. If you send a full replacement of a document with one field changed, the engine does not diff the old and new versions at the field level. It processes the incoming document as a unit: tokenise its searchable fields, update the inverted lists, update filter indexes for filterable attributes, and so on. The old document's contributions are removed and the new one's are added. This means that changing one character in a long description field costs the same as replacing the entire description, because the whole document is the unit of work.

Partial updates change the picture. When you send a partial update containing only the fields that changed, the engine merges those fields into the stored document and then reindexes the merged result. The merge saves you bandwidth and avoids clobbering fields you did not mention, but it does not save you from the reindex. The reindexed document is the full merged document, so a partial update to one field of a fat document still pays the cost of indexing every searchable field in that document. The saving is on the wire, not in the indexer.

What can you do with this knowledge? First, keep searchable fields lean. If a long body of text does not need to be searchable but only displayed, leave it out of searchableAttributes so it is stored but not indexed. Second, batch writes. Each write is a task in the queue, and the engine can process tasks more efficiently in batches than one at a time, so a thousand small updates sent as a handful of batches will usually beat a thousand individual requests. Third, avoid the pattern of updating a frequently changing counter field (view counts, stock levels) on every page view if that field is part of a document that is otherwise expensive to index; consider keeping volatile counters elsewhere and joining them at display time.

The deeper lesson is that indexing cost is paid at write time, and it is proportional to the searchable surface of the document, not to the size of the change. Design your write path with that in mind, and the engine will feel as fast as its reputation suggests.

## 中文

人們很容易把 Meilisearch 索引想成一張表，每份文件是一行、每個欄位是一欄，於是更新一個欄位的成本大致等於更新一個儲存格。這個心智模型是錯的，而這個落差解釋了許多令人意外的效能行為。索引是一組由文件建構出來的資料結構：把詞映射到文件 ID 的倒排清單、用於即時輸入匹配的前綴結構、用於可過濾屬性的過濾索引等等。當一份文件被加入或取代時，引擎必須算出這些結構如何改變。對於一份只有幾個欄位的小文件，這很便宜。對於一份大文件，或一份可搜尋欄位眾多的文件，就不便宜了。

關鍵的不對稱，在於你改變了什麼、以及什麼必須被重算。如果你送出整份文件的完整取代、只改了一個欄位，引擎不會在欄位層級比對新舊版本。它把進來的文件當作一個單位處理：切詞它的可搜尋欄位、更新倒排清單、更新可過濾屬性的過濾索引等等。舊文件的貢獻被移除，新文件的被加入。這意味著在一個長描述欄位裡改一個字，成本等於取代整段描述，因為整份文件才是工作的單位。

部分更新改變了局面。當你送出的部分更新只含改變了的欄位，引擎會把那些欄位合併進已儲存的文件，然後重新索引合併後的結果。合併省下了頻寬，也避免覆蓋你沒提到的欄位，但它沒有讓你免於重新索引。被重新索引的是合併後完整的文件，所以對一份肥文件的一個欄位做部分更新，仍然要付出索引該文件每一個可搜尋欄位的成本。省的是傳輸，不是索引器。

有了這個認識，你可以做什麼？第一，保持可搜尋欄位精簡。如果一大段正文不需要可搜尋、只需要顯示，就把它排除在 searchableAttributes 之外，讓它被儲存但不被索引。第二，批次寫入。每次寫入都是佇列中的一個任務，而引擎批次處理任務比逐個處理更有效率，所以把一千個小更新分成幾批送出，通常會勝過一千個獨立請求。第三，如果你有一個頻繁變動的計數欄位（瀏覽次數、庫存水平），而它所在的文件本來就索引昂貴，不要每次頁面瀏覽都更新它；考慮把易變的計數器放在別處，顯示時再 join。

更深的教訓是：索引成本在寫入時支付，而它與文件的可搜尋面成正比，不是與變更的大小成正比。帶著這個認識設計你的寫入路徑，引擎就會如它的名聲所說的那麼快。

## Key Takeaway

Indexing cost scales with a document's searchable surface, not with the size of your edit, so lean searchable attributes and batched writes matter more than clever diffing.

## Related Concepts
- Indexing cost is paid at write time
- Partial updates and the merge key

## Diagram
```mermaid
flowchart TD
    A[Update Request] --> B{Full or Partial}
    B -->|Full| C[Process Incoming Document]
    B -->|Partial| D[Merge Fields Into Stored Document]
    D --> C
    C --> E[Tokenise Searchable Fields]
    E --> F[Update Inverted Lists]
    F --> G[Update Filter Indexes]
    G --> H[Document Reindexed]
```
