---
title: "2026-12-11 - MCP - Learning Point 142"
tags:
  - learning
  - mcp
created: 2026-12-11
---

# The Tool Call as a Negotiation: When the Model and Server Disagree About What Was Asked

## English

A tool call looks like a simple command-and-response, but underneath it is closer to a negotiation between two parties who each hold half the information. The model has a fuzzy, natural-language intention — 「find me the invoice from last March」 — and it must compress that intention into a rigid JSON object that matches the server's input schema. The server, meanwhile, receives only that JSON, with none of the surrounding conversational nuance, and must decide what the arguments actually mean. When these two interpretations diverge, you get the most confusing class of MCP failure: a call that succeeds at the protocol level, returns a valid result, and is still wrong.

Consider a schema with a field called `date` typed as a string with no format annotation. The model might send `"2024-03"`, `"March 2024"`, or `"last month"`, all of which are valid strings. The server parses them with its own assumptions and may silently interpret `"2024-03"` as the first of March while the model meant the whole month. Nothing errored. The schema permitted it. The result is a plausible-looking answer to a slightly different question. This is why format hints, enums, and explicit descriptions matter — they are the negotiation terms, not decoration.

The negotiation extends to ambiguity the model cannot resolve on its own. If a tool requires a `customer_id` but the user said 「the Acme account」, the model has three options: guess, call a different tool first to look up the ID, or ask the user. Which one it picks depends on how the schema and description frame the cost of guessing. A server that says `customer_id: required, must be the numeric ID from list_customers` nudges the model toward the lookup path. A server that just says `customer_id: string` invites a guess.

There is also a temporal dimension: the model's belief about the tool is formed from the schema at discovery time and rarely refreshed. If the server's behaviour drifts — a new required field, a changed default — the model keeps negotiating against the old terms until something visibly breaks. Designing for this means treating the schema as a contract you cannot quietly amend, because the other party will not notice you did.

The practical takeaway is to read every tool call as a question the model is asking in a language it only half speaks. Make the schema expressive enough that a wrong interpretation is impossible rather than merely unlikely, and make the description explicit about what the server will do with ambiguous input. Negotiation succeeds when both sides end up with the same picture of what was agreed.

## 中文

工具呼叫表面上像簡單的指令與回應，但底層其實更接近一場談判：雙方各持一半資訊。模型有一個模糊的自然語言意圖——「幫我找三月那張發票」——必須把它壓縮成符合伺服器輸入結構的嚴格 JSON 物件。伺服器則只收到那個 JSON，完全沒有周圍的對話脈絡，必須自行判斷參數到底是什麼意思。當兩邊的解讀出現分歧，就會產生 MCP 最令人困惑的一類失敗：在協定層面成功、回傳合法結果、但仍然是錯的。

試想一個 schema 裡有個叫 `date` 的欄位，型別是字串但沒有標註格式。模型可能送出 `"2024-03"`、`"March 2024"` 或 `"last month"`，全部都是合法字串。伺服器用自己的假設去解析，可能默默把 `"2024-03"` 解讀成三月一日，而模型指的是整個三月。完全沒有報錯。Schema 允許這樣做。結果就是對一個稍微不同的問題給出了看似合理的答案。這就是為什麼格式提示、enum 和明確的描述很重要——它們是談判條款，不是裝飾。

談判也延伸到模型無法自行解決的歧義。如果某個工具需要 `customer_id`，但使用者說的是「Acme 那個帳號」，模型有三條路：猜、先呼叫別的工具查 ID、或問使用者。它選哪條，取決於 schema 和描述如何框架化「猜錯的代價」。一個寫著 `customer_id: required, must be the numeric ID from list_customers` 的伺服器，會把模型推向查詢路徑；一個只寫 `customer_id: string` 的伺服器，則是在邀請模型亂猜。

還有一個時間維度：模型對工具的理解是在探索階段從 schema 形成的，之後極少更新。如果伺服器行為漂移——新增必填欄位、改了預設值——模型會繼續用舊條款談判，直到某處明顯壞掉為止。為此設計，意味著要把 schema 當成不能悄悄修改的契約，因為對方不會注意到你改了。

實務上的結論是：把每一次工具呼叫都讀成模型用一種只懂一半的語言在提問。讓 schema 表達力足夠強，使錯誤解讀變成不可能而不只是不太可能；並在描述中明確說明伺服器會如何處理模糊輸入。當雙方最後對「談定了什麼」有同一幅圖像，談判才算成功。

## Key Takeaway

A tool call is a negotiation between a fuzzy human intention and a rigid schema, so make the schema expressive enough that misinterpretation is impossible rather than merely unlikely.

## Related Concepts
- Schema Fidelity
- Tool Descriptions as Prompt Engineering

## Diagram
```mermaid
flowchart TD
    A[User fuzzy intention] --> B[Model compresses to JSON]
    B --> C[Server receives JSON only]
    C --> D[Server parses with own assumptions]
    D --> E{Interpretations match}
    E -->|Yes| F[Correct result]
    E -->|No| G[Valid but wrong result]
    G --> H[Schema hints and descriptions as negotiation terms]
    H --> D
```
