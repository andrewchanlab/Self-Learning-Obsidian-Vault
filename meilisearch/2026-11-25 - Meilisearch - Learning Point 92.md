---
title: "2026-11-25 - Meilisearch - Learning Point 92"
tags:
  - learning
  - meilisearch
created: 2026-11-25
---

# The Settings Object Lifecycle: Resets, Swaps, and What Survives a Change

## English

Every index in Meilisearch carries a settings object: a bundle of knobs covering searchable attributes, ranking rules, stop words, synonyms, filterable attributes, and more. What surprises newcomers is that this object has a lifecycle of its own, separate from the documents. When you send a settings update, you do not have to resend the whole object — Meilisearch merges the partial payload into the existing settings. Send only {searchableAttributes: [...]} and every other setting stays untouched. This partial-update semantics is why you can tune relevance on a live index without fear of accidentally wiping your synonyms.

The counterpart is the reset. Most settings endpoints have a companion DELETE route that restores that field to its default value rather than to an empty value. Resetting searchableAttributes, for example, restores the default of "all attributes are searchable" — it does not make the index unsearchable. Resetting ranking rules restores the built-in default list rather than clearing it. There are two ways to reset a field: the DELETE route, or sending `null` for that field in a PATCH request — `null` means "restore my default", whereas an empty array is a real value that says "there are none". Understanding this distinction matters because the engine has an opinion about what "unset" means, and that opinion is usually the sensible default.

Closely related is the index swap. Meilisearch exposes a `POST /swap-indexes` endpoint that exchanges the documents, primary key, settings, and task history of two indexes, atomically. This is invaluable during a blue-green reindex — you build a fresh index with a new schema, tune its settings, then swap it in with one call, and search traffic never sees a partial state or a changed index name. Note that there is no endpoint that copies one index's settings onto another: if you want the same result without swapping, you read the settings with `GET /indexes/{uid}/settings` and send them to the other index yourself, field by field.

One practical trap: settings changes are themselves asynchronous tasks queued behind document writes. If you fire a large import and then immediately push a settings change, the settings task may wait behind the import. Reading the task status — not just the HTTP 202 response — is how you know the setting actually took effect. Treat settings as versioned configuration: record what you changed, when, and why, because a settings object that drifts silently is one of the hardest relevance bugs to diagnose.

## 中文

每個 Meilisearch 索引都帶有一個設定物件（settings object）：一組涵蓋可搜尋屬性、排名規則、停用詞、同義詞、可過濾屬性等項目的旋鈕。令新手意外的是，這個物件有自己的生命週期，與文件分開。當你送出設定更新時，你不必重送整個物件——Meilisearch 會把局部載荷合併進現有設定。只送 {searchableAttributes: [...]}，其餘設定原封不動。這種局部更新語義，正是你可以在線上索引上調校相關性、而不怕誤刪同義詞的原因。

相對的一面是重設（reset）。大多數設定端點都有一個配套的 DELETE 路由，把該欄位還原為預設值，而不是還原為空值。例如重設 searchableAttributes，會還原成「所有屬性皆可搜尋」的預設，而不是令索引變得不可搜尋；重設排名規則會還原內建的預設清單，而不是清空它。重設欄位有兩種做法：對應的 DELETE 路由，或是在 PATCH 請求中把該欄位傳成 `null`——`null` 的意思是「還原成我的預設值」，而空陣列則是一個真實的值，代表「一個都沒有」。理解這個區別很重要，因為引擎對「未設定」有自己的一套看法，而那套看法通常就是合理的預設。

與此接近的是索引交換（index swap）。Meilisearch 提供 `POST /swap-indexes` 端點，會原子地交換兩個索引的文件、主鍵、設定與任務歷史。這在藍綠重新索引（blue-green reindex）時極為寶貴——你用新結構建立一個全新索引、調校好它的設定，然後用一次呼叫交換過去，搜尋流量完全不會看到半完成的狀態，也不會看到改變的索引名稱。注意，並沒有把某個索引的設定複製到另一個索引的端點：若你想要同樣的結果但不交換，你就得用 `GET /indexes/{uid}/settings` 讀出設定，再逐欄送到另一個索引。

一個實務陷阱：設定變更本身是排在意料之外的任務，排在文件寫入之後的非同步任務。如果你先丟一個大型匯入、再立刻推送設定變更，設定任務可能排在匯入後面等待。讀取任務狀態——而不是只看 HTTP 202 回應——才是你知道設定真正生效的方法。把設定當作有版本的配置來看待：記錄你改了什麼、何時改、為何改，因為一個悄悄漂移的設定物件，是最難診斷的相關性錯誤之一。

## Key Takeaway

Settings are a partially-updatable, resettable configuration object with its own async lifecycle, so treat them as versioned configuration rather than as fields you overwrite wholesale.

## Related Concepts
- Index Settings as a Versioned Configuration Object
- Keeping the Index in Sync: Tasks, Batching, and Asynchronous Writes

## Diagram
```mermaid
flowchart TD
    A[Settings Object] --> B[Partial Update]
    A --> C[Reset Field]
    A --> D[Swap Indexes]
    B --> E[Merge Into Existing]
    E --> F[Other Fields Untouched]
    C --> G[Restore Default Value]
    D --> H[Exchange Docs and Settings Atomically]
    F --> I[Safe Relevance Tuning]
    G --> I
    H --> I
```
