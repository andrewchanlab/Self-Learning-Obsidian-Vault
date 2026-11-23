---
title: "2026-11-21 - Meilisearch - Learning Point 81"
tags:
  - learning
  - meilisearch
created: 2026-11-21
---

# Reading the Error Payload: How Meilisearch Tells You What Went Wrong

## English

Every HTTP API has a failure vocabulary, and Meilisearch's is unusually consistent: errors come back as JSON objects with a `message`, a `code`, a `type`, and a `link` pointing to documentation for that specific error code. Learning to read those four fields turns vague debugging into a lookup. The `code` is a stable machine-readable string such as `missing_authorization_header`, `invalid_api_key`, `index_not_found`, `invalid_search_filter`, or `payload_too_large`; the `message` is a human sentence that often names the offending field or value; the `type` groups errors into families; and the `link` saves you from guessing what the code means.

A crucial distinction is between synchronous errors and asynchronous task failures. A malformed request — bad JSON, a missing required field, an invalid filter expression, an unknown index in the URL path — fails immediately with a 4xx status and an error payload, because the server can reject it without doing any work. But a write that is syntactically valid is accepted with a 202 and a task UID, and any failure happens later, inside the task queue. That failure does not appear in the original HTTP response; it appears when you fetch the task, whose `status` becomes `failed` and whose `error` object carries the same `message`/`code`/`type` shape. If you only check the initial response, a rejected document looks like a success.

Status codes follow familiar HTTP semantics and are worth memorising because they tell you where to look. A 400 means the request itself is malformed or semantically invalid — a filter referencing a non-filterable attribute is a classic. A 401 means authentication is missing or wrong; a 403 means the key is valid but lacks the action or index scope for this operation, which is a permissions problem, not a typo problem. A 404 usually means the index does not exist or the route is wrong. A 413 means the payload exceeded the size ceiling. A 429 signals rate limiting. Distinguishing 401 from 403 alone resolves a large share of 'it works locally but not in production' incidents, because locally you may be using the master key while production uses a scoped search key.

Some errors are best understood as contract violations rather than bugs. Sending a document whose primary key field is missing, or whose primary key type is inconsistent across documents, produces a task failure that names the document. Supplying a filter on an attribute not declared filterable produces an invalid filter error at query time. Requesting a sort on a non-sortable attribute fails similarly. These are not engine defects; they are the engine enforcing the index's declared contract. The productive response is to inspect the index settings, not to retry the request.

A practical habit is to build a thin error-handling layer in your client that does three things: logs the `code` and `link` for synchronous errors, polls or subscribes to task status for accepted writes, and surfaces both into the same alerting channel. That way a failed bulk import and a malformed query look like the same class of event to your operators, and the error code — not the prose message — becomes the key you search on when something breaks at three in the morning.

## 中文

每個 HTTP API 都有一套失敗詞彙，而 Meilisearch 的詞彙格外一致：錯誤會以 JSON 物件回傳，包含 `message`、`code`、`type`，以及一個指向該錯誤碼專屬文件的 `link`。學會讀這四個欄位，就能把模糊的除錯變成查表。`code` 是穩定的機器可讀字串，例如 `missing_authorization_header`、`invalid_api_key`、`index_not_found`、`invalid_search_filter`、`payload_too_large`；`message` 是一句人類可讀的說明，通常會指出出錯的欄位或值；`type` 把錯誤歸入幾個家族；`link` 則省去你猜測錯誤碼含義的功夫。

一個關鍵區別是同步錯誤與非同步任務失敗。格式錯誤的請求——壞掉的 JSON、缺少必填欄位、無效的過濾表達式、URL 路徑中不存在的索引——會立刻以 4xx 狀態和錯誤內容失敗，因為伺服器不必做任何工作就能拒絕它。但語法正確的寫入會以 202 和一個任務 UID 被接受，任何失敗都發生在稍後的任務佇列裡。那個失敗不會出現在原本的 HTTP 回應中，而是出現在你查詢任務時：任務的 `status` 變成 `failed`，其 `error` 物件帶著同樣的 `message`／`code`／`type` 結構。若你只看初始回應，一份被拒絕的文件看起來就像成功了。

狀態碼遵循熟悉的 HTTP 語義，值得記住，因為它們告訴你該往哪裡找。400 表示請求本身格式錯誤或語義無效——過濾條件引用了不可過濾的屬性就是典型例子。401 表示缺少認證或認證錯誤；403 表示金鑰有效但缺少此操作所需的動作或索引範圍，這是權限問題而非打錯字。404 通常表示索引不存在或路由錯誤。413 表示內容超過大小上限。429 表示被限流。單單分清 401 與 403，就能解決一大票「本機可以、正式環境不行」的事故，因為本機你可能用 master key，正式環境卻用受限的搜尋金鑰。

有些錯誤更適合理解為契約違反，而非程式錯誤。送出缺少主鍵欄位的文件，或主鍵型別在不同文件間不一致，會產生指名該文件的任務失敗。對未宣告為可過濾的屬性下過濾條件，會在查詢時產生無效過濾錯誤。對不可排序的屬性要求排序也同樣失敗。這些不是引擎缺陷，而是引擎在執行索引所宣告的契約。有生產力的回應是去檢視索引設定，而不是重試請求。

一個實用習慣是在客戶端建立薄薄的錯誤處理層，做三件事：為同步錯誤記錄 `code` 與 `link`；為已接受的寫入輪詢或訂閱任務狀態；並把兩者送進同一個告警管道。如此一來，失敗的批量匯入和格式錯誤的查詢對維運人員而言就是同一類事件，而錯誤碼——而非散文式的訊息——就成為凌晨三點出事時你拿來搜尋的鍵。

## Key Takeaway

Meilisearch separates immediate 4xx request errors from deferred task failures, and the stable error `code` rather than the prose message is what you should log, alert on, and look up.

## Related Concepts
- Task status and error objects
- API key action and index scopes

## Diagram
```mermaid
flowchart TD
    A[Client sends request] --> B{Request valid}
    B -->|No| C[4xx error payload]
    C --> D[Read message code type link]
    B -->|Yes write| E[202 accepted with task UID]
    E --> F[Fetch task later]
    F --> G{Task status failed}
    G -->|Yes| H[Read task error object]
    G -->|No| I[Task succeeded]
```
