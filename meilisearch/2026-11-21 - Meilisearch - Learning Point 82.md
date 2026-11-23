---
title: "2026-11-21 - Meilisearch - Learning Point 82"
tags:
  - learning
  - meilisearch
created: 2026-11-21
---

# Documents, Fields, and the Shape of a Record: What Meilisearch Actually Stores

## English

It is tempting to think of a Meilisearch index as a table and a document as a row, but the analogy breaks in ways that matter. A document is a JSON object — a bag of fields — and Meilisearch stores the whole object so it can return it in search results. That means the engine is partly a search index and partly a document store. When you search, the ranked hits include the full document by default, which is convenient but also why fat documents cost memory and network bandwidth. You can trim what comes back with the `fields` parameter on a search request, returning only the attributes you intend to render.

Fields are typed by their JSON values: strings, numbers, booleans, arrays, objects, and null. The engine treats them differently depending on role. A field listed in `searchableAttributes` is tokenised and indexed for matching; a field listed in `filterableAttributes` is indexed for filtering and faceting; a field listed in `sortableAttributes` is indexed for ordering. A field in none of these lists is still stored and returned, but it is inert for search purposes — dead weight that inflates storage without helping relevance. This is why shaping documents is a design decision, not an afterthought: every field you keep is a field you pay to store and ship.

Arrays deserve special mention because they are how Meilisearch models one-to-many relationships. A document with a `tags` array of strings is searchable and filterable across all its elements; filtering on a tag matches the document if any element equals it. Nested objects are handled by flattening: a field like `author.name` can be addressed in settings using dot notation, so you can make the nested name searchable without making the whole author object searchable. This flat addressing is what lets you point at exactly the sub-field you care about rather than the entire subtree.

Every document needs a primary key: a field whose value uniquely identifies it. You can let Meilisearch infer it if a field named `id` exists, or declare it explicitly in the index settings. The primary key's type must be consistent — Meilisearch accepts strings and numbers, and mixing them across documents in the same index causes task failures. Because the primary key is the identity of the document, re-adding a document with the same key updates it rather than duplicating it. That is the mechanism behind idempotent upserts, and it is also why a sloppy primary key turns an import into a mess of overwrites.

A final practical consequence: because documents are stored whole, a write is not just an index update but also a storage update, and a delete does not necessarily shrink disk immediately. The mental model that survives contact with reality is this: Meilisearch indexes the fields you declare searchable, filters on the fields you declare filterable, sorts on the fields you declare sortable, and stores everything else verbatim for you to fetch. Design the document shape around what you will search, filter, sort, and display — and drop the rest before it reaches the index.

## 中文

人很容易把 Meilisearch 的索引想成資料表、把文件想成資料列，但這個類比在幾個關鍵處會失效。文件是一個 JSON 物件——一袋欄位——而 Meilisearch 會把整個物件存起來，好在搜尋結果中回傳。這意味著引擎一部分是搜尋索引，一部分是文件儲存。搜尋時，排名後的命中預設包含完整文件，這很方便，卻也正是肥大的文件會耗用記憶體與網路頻寬的原因。你可以用搜尋請求上的 `fields` 參數裁剪回傳內容，只回傳打算渲染的屬性。

欄位依其 JSON 值而有型別：字串、數字、布林、陣列、物件、null。引擎依角色不同而區別對待。列在 `searchableAttributes` 的欄位會被分詞並建立索引以供比對；列在 `filterableAttributes` 的欄位會被索引以供過濾與分面；列在 `sortableAttributes` 的欄位會被索引以供排序。三個清單都沒列到的欄位仍會被儲存並回傳，但對搜尋而言是惰性的——只會膨脹儲存而不助於相關性。這就是為何塑造文件是設計決策而非事後補救：你保留的每個欄位，都是你要付費儲存與傳輸的欄位。

陣列值得特別一提，因為它是 Meilisearch 表達一對多關係的方式。一份文件若有字串陣列 `tags`，則其所有元素都可被搜尋與過濾；以某個標籤過濾時，只要任一元素等於它就算命中。巢狀物件則以攤平方式處理：像 `author.name` 這樣的欄位可在設定中用點號表示法指向，於是你能讓巢狀的 name 可搜尋，而不必讓整個 author 物件可搜尋。這種扁平定址讓你精準指向真正在意的子欄位，而非整個子樹。

每份文件都需要主鍵：一個值能唯一識別該文件的欄位。若存在名為 `id` 的欄位，可讓 Meilisearch 自動推斷，也可在索引設定中明確宣告。主鍵的型別必須一致——Meilisearch 接受字串與數字，但在同一索引中混用會導致任務失敗。由於主鍵就是文件的身分，以相同主鍵重新加入文件會更新而非重複。這正是冪等 upsert 的機制，也是為何草率的主鍵會把匯入變成一團覆寫災難。

最後一個實際後果：因為文件是整份儲存的，寫入不只是索引更新，也是儲存更新，而刪除不一定會立刻讓磁碟縮小。能經得起現實考驗的心智模型是這樣：Meilisearch 為你宣告可搜尋的欄位建索引、在你宣告可過濾的欄位上過濾、在你宣告可排序的欄位上排序，其餘一切原樣儲存供你取用。請圍繞你將如何搜尋、過濾、排序、顯示來設計文件形狀——並在它進入索引之前丟掉其餘部分。

## Key Takeaway

A Meilisearch document is a stored JSON object, so only fields you declare as searchable, filterable, or sortable earn their keep — everything else is stored payload you pay for but never search.

## Related Concepts
- Primary key inference and upsert semantics
- Nested field flattening with dot notation

## Diagram
```mermaid
flowchart TD
    A[Document JSON object] --> B[Fields typed by value]
    B --> C[Searchable attributes]
    B --> D[Filterable attributes]
    B --> E[Sortable attributes]
    B --> F[Inert stored fields]
    C --> G[Tokenised and indexed]
    D --> H[Indexed for filtering]
    E --> I[Indexed for sorting]
    G --> J[Ranked hits return full document]
    H --> J
    I --> J
    F --> J
```
