---
title: "2026-11-19 - MCP - Learning Point 78"
tags:
  - learning
  - mcp
created: 2026-11-19
---

# Interoperability Debt: When Two Correct Servers Disagree

## English

MCP gives you a shared wire format, but a shared format is not the same as shared meaning. Two servers can both be perfectly compliant — correct JSON-RPC framing, valid schemas, sensible descriptions — and still produce results that the model cannot compare or combine. This is interoperability debt: the accumulated cost of small semantic disagreements that only show up when you try to use several servers together. It is the MCP equivalent of two teams both using ISO dates but one meaning local time and the other UTC.

A concrete example: two calendar servers. One returns event times as ISO 8601 strings with an explicit offset, the other returns epoch milliseconds as integers. Both are valid choices; both are documented; both work fine in isolation. But a model trying to answer 'what is on my calendar next Tuesday across both accounts' now has to reason about two different representations and convert between them, and it may get that wrong. If the host tries to merge results, it has to know which server uses which convention. The protocol did not fail; the ecosystem did, quietly.

These disagreements show up in many small places. One server returns an empty list for 'no results', another returns null, a third returns an error with a 'not found' code. One uses zero-based pagination, another one-based. One names its identifier field `id`, another `ID`, another `uuid`. One treats a missing optional argument as 'use the default', another as 'unset, do nothing'. Each choice is defensible on its own; together they multiply the number of special cases a host or model must handle, and every special case is a place where a tool call can silently go wrong.

The fix is not more protocol features — MCP already gives you schemas, structured output, and error taxonomies. The fix is convention. Within a single organisation or product family, pick a house style and apply it everywhere: always ISO 8601 with offsets, always zero-based pagination, always an explicit `items` array even when empty, always the same error shape for the same class of failure. Document the style alongside the tools. When you wrap a legacy system, translate its quirks into the house style at the boundary rather than exposing them to the model.

For the wider ecosystem, the pressure is toward shared vocabularies — common schema fragments, common error codes, common conventions for identifiers and timestamps — the way the web converged on a handful of date and media-type formats. Until that convergence happens, the practical advice is to be explicit. Say in the tool description what format you return, what an empty result looks like, and what units you use. A model that is told 'returns ISO 8601 with UTC offset' will handle it correctly; a model that has to guess will eventually guess wrong.

## 中文

MCP 提供了一套共用的線上格式（wire format），但共用格式不等於共用語意。兩個伺服器可以都完全合規——JSON-RPC 框架正確、結構定義有效、描述合理——卻仍然產出模型無法比較或合併的結果。這就是互通性債（interoperability debt）：那些只有在你想把好幾個伺服器一起用時才會浮現的、細微語意分歧所累積的成本。這就像兩個團隊都用 ISO 日期格式，但一個指本地時間、另一個指 UTC。

舉個具體例子：兩個行事曆伺服器。一個把活動時間回傳成帶明確時區偏移的 ISO 8601 字串，另一個回傳成整數的 epoch 毫秒。兩者都是合理選擇，都有文件說明，單獨使用都沒問題。但當模型想回答「我兩個帳號下星期二的行事曆有什麼」時，它就必須處理兩種不同的表示法並互相轉換，而且可能會轉錯。如果主機想合併結果，它就得知道哪個伺服器用哪種慣例。協定沒有失敗，是生態系悄悄地失敗了。

這些分歧出現在很多小地方。一個伺服器對「沒有結果」回傳空陣列，另一個回傳 null，第三個回傳帶「找不到」錯誤碼的錯誤。一個用從零開始的分頁，另一個從一開始。一個把識別欄位叫 `id`，另一個叫 `ID`，再一個叫 `uuid`。一個把缺少的選填參數當成「使用預設值」，另一個當成「未設定、什麼都不做」。每個選擇單獨看都站得住腳；合在一起，就讓主機或模型必須處理的特例數量相乘，而每一個特例都是工具呼叫可能默默出錯的地方。

解法不是增加更多協定功能——MCP 已經提供結構定義、結構化輸出和錯誤分類。解法是慣例。在同一個組織或產品家族裡，選定一套內部風格並全面套用：永遠用帶偏移的 ISO 8601、永遠用從零開始的分頁、永遠回傳明確的 `items` 陣列（即使是空的）、同一類失敗永遠用同一種錯誤形狀。把這套風格和工具一起寫進文件。當你包裝舊系統時，在邊界上把它的怪癖翻譯成內部風格，而不是直接暴露給模型。

對更廣大的生態系來說，壓力會推向共用的詞彙表——共用的結構定義片段、共用的錯誤碼、共用的識別碼與時間戳慣例——就像網路世界最終收斂到少數幾種日期和媒體類型格式一樣。在收斂發生之前，實用建議就是明確講清楚。在工具描述裡說明你回傳什麼格式、空結果長什麼樣、用什麼單位。被告知「回傳帶 UTC 偏移的 ISO 8601」的模型會正確處理；必須猜的模型，早晚會猜錯。

## Key Takeaway

A shared protocol does not guarantee shared semantics, so pick a house style for formats, empty results, and errors, and state it explicitly in every tool description.

## Related Concepts
- Schema evolution without breaking the model
- The tool result contract

## Diagram
```mermaid
flowchart TD
    A[Two Compliant Servers] --> B[Shared Wire Format]
    B --> C[Divergent Semantics]
    C --> D[Date Format Mismatch]
    C --> E[Null vs Empty List]
    C --> F[Pagination Base Mismatch]
    C --> G[Field Naming Mismatch]
    D --> H[Interoperability Debt]
    E --> H
    F --> H
    G --> H
```
