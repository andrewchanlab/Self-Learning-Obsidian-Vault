---
title: "2026-12-15 - MCP - Learning Point 154"
tags:
  - learning
  - mcp
created: 2026-12-15
---

# Underspecification: The Gap Between a Valid Call and a Correct Call

## English

A JSON Schema can tell you that a parameter is a string with a maximum length, but it cannot tell you that the string must be an ISO 4217 currency code, or that the value must exist in the caller's billing account, or that the date must not be in the past. Every tool schema is underspecified by construction: it describes the *shape* of a request, never the *preconditions* of a successful one. This is why a model can produce a syntactically perfect tool call that the server must reject, and why the rejection is a design failure rather than a model failure. The schema is the part of the contract a machine can check; the rest lives in prose, in the server's validation logic, and in the error messages it returns.

The practical consequence is that you have three places to put the missing information, and each has a different cost. You can add it to the description text, where it competes for the model's attention and burns context tokens on every session. You can encode it in the schema as tightly as the vocabulary allows — enumerations instead of free strings, format hints, required fields, mutually exclusive branches via oneOf — which is free at runtime because the host can validate before the call is even sent. Or you can leave it to the server and pay for it in round trips: the model guesses, the server rejects, the model reads the error and tries again. That third option is not wrong, but it is slow, and it fails badly when the error message is vague.

A concrete example: a tool that books a meeting room takes `start` and `end` as strings. The schema says "string". The server needs ISO 8601 with a timezone offset, needs `end` after `start`, needs the room to be free, and needs the request to be no more than ninety days out. Four of those five constraints are invisible to the model. If the server returns `{"error": "invalid request"}`, the model has learned nothing and will likely repeat the mistake. If it returns `{"error": "start must include a timezone offset, e.g. 2024-06-01T09:00:00+08:00"}`, the model corrects itself in one step. The error message is doing the work the schema could not.

The general lesson is to push each constraint as far left as it will go. Anything the host can check statically belongs in the schema. Anything that depends on live state — availability, permissions, current balance — belongs in server validation, but the rejection must name the constraint and ideally show a valid example. Anything that is a matter of taste or policy belongs in the description, and should be written once, clearly, rather than scattered across error paths. A useful discipline is to write down, for each tool, the list of conditions under which a call is *correct* but not *valid*, and then ask where each one is enforced.

Finally, underspecification compounds. A model that has been burned by a vague rejection becomes conservative: it asks for confirmation, it hedges, it calls a read-only tool first to check. That caution is rational but expensive. The cheapest underspecification to fix is the one you find by reading your own error messages and asking whether a stranger could act on them.

## 中文

JSON Schema 可以告訴你某個參數是字串、有最大長度，但它無法告訴你這個字串必須是 ISO 4217 貨幣代碼，或者這個值必須存在於呼叫者的帳單帳戶之中，又或者這個日期不可以是過去的日期。每一個工具 schema 在結構上都是欠指定的（underspecified）：它描述的是請求的「形狀」，從來不是成功呼叫的「前置條件」。這就是為何模型可以產生一個語法上完美、但伺服器必須拒絕的工具呼叫，也為何這種拒絕是設計上的失敗，而不是模型的失敗。Schema 是合約中機器能檢查的那一部分；其餘的部分存在於文字描述、伺服器的驗證邏輯，以及它回傳的錯誤訊息之中。

實際的後果是：你有三個地方可以放置缺失的資訊，而每個地方的成本都不同。你可以把它加進描述文字，但那會與其他工具爭奪模型的注意力，並且在每次工作階段都消耗 context token。你可以盡量把它編碼進 schema —— 用列舉取代自由字串、加上格式提示、標記必填欄位、用 oneOf 表達互斥分支 —— 這在執行時幾乎免費，因為 host 可以在呼叫送出之前就先驗證。又或者你可以把它留給伺服器，並以來回往返作為代價：模型猜一次、伺服器拒絕、模型讀錯誤訊息再試一次。第三種做法並非錯誤，但它很慢，而且當錯誤訊息含糊時會失敗得很慘。

舉個具體例子：一個預訂會議室的工具接受 `start` 與 `end` 兩個字串。Schema 只說「字串」。伺服器實際上需要帶時區偏移的 ISO 8601 格式、需要 `end` 晚於 `start`、需要該會議室當時是空閒的、而且需要請求日期不超過九十天之後。這五個限制中有四個對模型而言是隱形的。如果伺服器回傳 `{"error": "invalid request"}`，模型什麼都沒學到，很可能會重複同樣的錯誤。如果它回傳 `{"error": "start 必須包含時區偏移，例如 2024-06-01T09:00:00+08:00"}`，模型就能一步修正。錯誤訊息正在做 schema 做不到的工作。

一般的教訓是：把每一個限制盡量往左推。凡是 host 能靜態檢查的，就放進 schema。凡是依賴即時狀態的 —— 可用性、權限、目前餘額 —— 就屬於伺服器驗證，但拒絕訊息必須點名那個限制，最好還附上一個有效範例。凡是屬於品味或政策的，就放進描述，並且一次寫清楚，而不是散落在各條錯誤路徑上。一個有用的紀律是：為每個工具寫下「呼叫是正確的（correct）但不是有效的（valid）」的所有情況，然後逐一問自己每一個情況在哪裡被執行。

最後，欠指定是會複合的。一個曾被含糊拒絕刺痛過的模型會變得保守：它會要求確認、會語帶保留、會先呼叫一個唯讀工具去查證。這種謹慎是理性的，但代價高昂。最便宜的一種欠指定，就是你讀自己的錯誤訊息、然後問「一個陌生人能照著行動嗎？」時所發現的那一種。

## Key Takeaway

Schemas describe shape, not preconditions, so every tool has an invisible list of correctness conditions that must be pushed as far left as possible — into the schema, into specific error messages, or into the description.

## Related Concepts
- Schema Fidelity
- Error Taxonomies

## Diagram
```mermaid
flowchart TD
    A[Tool Schema] --> B[Shape Only]
    B --> C[Model Guesses]
    C --> D[Valid Call Sent]
    D --> E[Server Rejects]
    E --> F[Error Returned]
    F --> G[Model Retries]
    A --> H[Missing Preconditions]
    H --> E
```
