---
title: "2026-12-11 - Meilisearch - Learning Point 141"
tags:
  - learning
  - meilisearch
created: 2026-12-11
---

# Error Codes and Failure Modes: A Field Guide to What Meilisearch Refuses

## English

Meilisearch fails loudly and specifically, and learning its error vocabulary saves hours. Errors arrive in a consistent JSON shape with a code, a message, a link to documentation, and a type. The type tells you where the problem lives: invalid_request means your payload was malformed or a parameter was wrong; invalid_api_key means authentication failed; missing_authorization_header means you forgot the bearer token entirely; internal means the engine itself hit something unexpected; and unretrievable_document means a document you referenced does not exist. The HTTP status accompanying these is usually 400 for bad input, 401 for auth, 404 for a missing index or route, and 429 when you exceed rate limits on a managed instance.

A very common first-time error is missing_payload or a 400 complaining about the primary key. If you push documents without specifying a primary key and the engine cannot infer one, you get an error explaining that no primary key could be found — it looks for a field literally named 'id' or ending in 'id' with the right type, and if none qualifies it refuses. A related trap is an immutable primary key: once an index has a primary key, changing it requires deleting and recreating the index, because the key is baked into how documents are stored. The error message says exactly this, but it is easy to skim past.

Another family of errors comes from settings. Setting filterableAttributes or sortableAttributes to a field that does not exist is allowed (settings are schema-free), but filtering on a field that is not in filterableAttributes returns a 400 with a message naming the offending attribute — this is the single most common 'my filter does nothing' mistake. Similarly, an invalid ranking rule name or a malformed synonyms object produces a validation error at settings-update time rather than at search time, which is helpful: you find out immediately, not when a user queries.

Finally, remember that writes are asynchronous. A document-add request that returns 202 Accepted is not a success — it is a queued task. If the task later fails (for example, a document missing its primary key, or a field value of an unsupported type), the HTTP response you already received said nothing about it. You must read the task's status and error fields to learn the truth. Treating a 202 as success is the most common source of 'my documents are not there' confusion, and the fix is always the same: wait on the task and inspect its result before assuming the write landed.

## 中文

Meilisearch 的錯誤既響亮又具體，學會它的錯誤詞彙可以省下數小時。錯誤以一致的 JSON 形狀送達，包含 code、message、指向文件的 link，以及 type。type 告訴你問題出在哪裡：invalid_request 表示你的載荷格式錯誤或某個參數不對；invalid_api_key 表示認證失敗；missing_authorization_header 表示你完全忘了 bearer token；internal 表示引擎本身遇到意外狀況；unretrievable_document 表示你引用的文件不存在。伴隨這些的 HTTP 狀態通常是：輸入錯誤為 400、認證問題為 401、索引或路由不存在為 404，而在託管實例上超過速率限制則為 429。

一個非常常見的首次錯誤是 missing_payload，或關於主鍵（primary key）的 400。如果你推送文件時沒有指定主鍵，而引擎無法推斷出一個，你會收到錯誤說明找不到主鍵——它會尋找字面上名為 'id' 或以 'id' 結尾且型別正確的欄位，若沒有符合的就拒絕。相關的陷阱是不可變主鍵：一旦索引有了主鍵，要更改就必須刪除並重建索引，因為主鍵已深植於文件的儲存方式中。錯誤訊息正是這樣說的，但很容易掃視而過。

另一類錯誤來自設定。把 filterableAttributes 或 sortableAttributes 設為不存在的欄位是允許的（設定不受結構描述約束），但對不在 filterableAttributes 中的欄位進行過濾會回傳 400，訊息會點名該屬性——這是「我的過濾沒作用」最常見的錯誤。同樣地，無效的排序規則名稱或格式錯誤的同義詞物件會在更新設定時產生驗證錯誤，而不是在搜尋時，這很有幫助：你立即就知道，而不是等到使用者查詢時才發現。

最後，記住寫入是非同步的。回傳 202 Accepted 的新增文件請求不是成功——它是一個已排隊的任務。如果該任務後來失敗（例如文件缺少主鍵，或欄位值型別不支援），你早已收到的 HTTP 回應對此隻字未提。你必須讀取任務的 status 與 error 欄位才能得知真相。把 202 當成成功，是「我的文件不見了」困惑最常見的來源，而修正方法永遠一樣：等待任務並檢查其結果，再假設寫入已落地。

## Key Takeaway

Meilisearch's typed error payloads name the exact field or parameter at fault, and a 202 on a write means 'queued', never 'done'.

## Related Concepts
- Task status
- Primary key

## Diagram
```mermaid
flowchart TD
    A[Request to Meilisearch] --> B{Error returned}
    B --> C[invalid_request]
    B --> D[invalid_api_key]
    B --> E[missing_authorization_header]
    B --> F[internal]
    B --> G[unretrievable_document]
    C --> H[Fix payload or parameter]
    D --> I[Fix credentials]
    E --> I
    F --> J[Engine unexpected]
    G --> K[Check document exists]
```
