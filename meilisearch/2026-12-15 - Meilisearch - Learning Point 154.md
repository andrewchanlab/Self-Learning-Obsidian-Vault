---
title: "2026-12-15 - Meilisearch - Learning Point 154"
tags:
  - learning
  - meilisearch
created: 2026-12-15
---

# The Query Object as a Versioned Contract: Schema Validation and Backward-Compatible Search

## English

Most teams treat the search request as an implementation detail buried inside a helper function. That works until the day a query object changes shape — a filter syntax is tightened, a parameter is renamed, a default flips — and nobody notices because the caller and the engine silently disagree about what was asked. Treating the query object as an explicit, versioned contract is what turns search from an accident into an interface you can defend.

In practice this means validating the request before it leaves your service. Define a schema (JSON Schema, a typed struct, a Pydantic model, or whatever your language offers) that declares which keys are allowed, their types, and which are required. Reject unknown keys loudly rather than passing them through. Against Meilisearch itself a typo like `filter` spelled `filters` is rejected with an HTTP 400 `bad_request`, because unknown fields are a generic error rather than something silently ignored — but many client and framework layers drop unknown JSON keys before the request ever reaches the engine, and that is where the quiet unfiltered result comes from. Validation also gives you a single place to enforce limits: maximum page size, maximum offset, maximum number of filter expressions, so a client cannot accidentally ask for something expensive.

Versioning the contract matters when you run more than one client. A web app, a mobile app that users have not updated, and an internal tool will all send slightly different queries. If you change the meaning of a parameter in place, the old clients break silently. Instead, keep the wire format stable and translate: an internal mapping layer converts each caller's version into the canonical query the engine receives. When you must change semantics, add a new parameter rather than redefining an old one, and give the old one a deprecation window you can measure.

Finally, the contract should be testable without a running engine. Because the query object is just data, you can unit-test the translation layer, snapshot the exact JSON your service will send, and assert that a given user input produces the expected request. That is far cheaper than discovering the difference in production, and it makes the search behaviour reviewable in a code review the same way any other API change is.

## 中文

大多數團隊把搜尋請求當成埋在輔助函式裡的實作細節。這樣做一直相安無事，直到某天查詢物件的形狀變了——過濾語法收緊了、某個參數改名了、某個預設值翻轉了——而沒有人察覺，因為呼叫方與引擎對「到底問了什麼」默默有了分歧。把查詢物件當成一份明確且有版本號的契約，才能讓搜尋從一場意外變成一個你守得住的介面。

在實務上，這意味著在請求離開你的服務之前先做驗證。定義一份結構描述（JSON Schema、具型別的 struct、Pydantic 模型，或你所用語言提供的任何工具），宣告哪些鍵允許出現、它們的型別是什麼、哪些是必填的。遇到未知的鍵要大聲拒絕，而不是讓它穿過去。對 Meilisearch 本身而言，像把 `filter` 拼成 `filters` 這種錯字，會被以 HTTP 400 `bad_request` 拒絕，因為未知欄位是一個通用錯誤，而唔會被靜靜略過——但許多用戶端同框架層會喺請求到達引擎之前就丟走未知的 JSON 鍵，而悄悄回傳未過濾結果嘅風險就出喺嗰度。驗證同時給你一個集中執法的地方：最大頁面大小、最大偏移量、最多幾個過濾表示式，讓用戶端不可能無意間要求一件昂貴的事。

當你同時服務多個用戶端時，契約的版本管理就變得關鍵。網頁應用、尚未更新的手機應用、以及內部工具，送出的查詢都略有不同。如果你原地改變某個參數的語意，舊用戶端會無聲地壞掉。反之，應保持線上格式穩定並在中間翻譯：一個內部的對映層把每個呼叫方的版本轉換成引擎實際收到的正規查詢。若必須改變語意，就新增一個參數，而不是重新定義舊的，並給舊參數一段可量測的淘汰期。

最後，這份契約應該能在沒有引擎運行的情況下被測試。因為查詢物件終究只是資料，你可以對翻譯層做單元測試、把服務將送出的確切 JSON 快照下來、並斷言某個使用者輸入會產生預期的請求。這遠比在生產環境發現差異便宜得多，也讓搜尋行為能像其他任何 API 變更一樣，在程式碼審查中被審視。

## Key Takeaway

Validate search requests against an explicit schema, translate between client versions rather than redefining parameters, and test the query object without a live engine.

## Related Concepts
- The Query Object as a Contract You Can Test
- The HTTP Contract: Status Codes, Error Payloads, and Idempotency

## Diagram
```mermaid
flowchart TD
    A[Caller Sends Query] --> B[Schema Validation]
    B --> C{Unknown Keys}
    C -->|Reject| D[Return Error]
    C -->|Accept| E[Version Mapping Layer]
    E --> F[Canonical Query]
    F --> G[Meilisearch Engine]
    G --> H[Validated Results]
```
