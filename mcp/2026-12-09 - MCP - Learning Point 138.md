---
title: "2026-12-09 - MCP - Learning Point 138"
tags:
  - learning
  - mcp
created: 2026-12-09
---

# Payload Shape as a Design Choice: Why the Same Data Can Be Sent Three Ways

## English

MCP gives a server several ways to return the same underlying information, and the choice is not cosmetic. A tool can return a text content block, a structured JSON object, an embedded resource, or a mix. Each shape reaches the model differently, costs a different number of tokens, and influences what the model can do next.

A plain text block is the most universal. Every host can render it, every model can read it, and it is the safest fallback. But text is ambiguous: a list of numbers as text forces the model to parse, and parsing is where mistakes happen. A structured object, by contrast, arrives as JSON the model can reason about field by field, and the host can also validate it against the tool's output schema. The cost is tokens: JSON repeats key names, adds punctuation, and can be far larger than the equivalent prose.

Embedded resources are the third option, and they are often misunderstood. A resource is a reference to data the host can fetch separately, not a blob stuffed into the context. Returning a resource URI instead of the full contents lets the host decide whether to load it, cache it, or ignore it. For a large document, this is the difference between spending thousands of tokens on every call and spending a handful on a pointer. The model sees that a resource exists; the host decides what to do with it.

There is also a hybrid pattern worth knowing: return a short human-readable summary as text, plus a structured object for machine consumption, plus a resource reference for the full payload. The model reads the summary, uses the structure for precise values, and can ask for the resource if it needs more. This mirrors how good APIs return a summary with a link, rather than forcing the client to choose between a teaser and a dump.

The design question is not "which shape is best" but "what does the model need to do next." If the next step is a decision, structured data wins. If the next step is a human reading, text wins. If the next step is uncertain, a pointer wins because it defers the cost. Servers that return the same shape for every tool are usually optimising for the author's convenience, not the conversation's budget.

## 中文

MCP 讓伺服器有好幾種方式回傳同樣的底層資訊，而這個選擇並非表面功夫。一個工具可以回傳文字內容區塊、結構化 JSON 物件、內嵌資源，或混合形式。每種形狀到達模型的方式不同、花費的 token 數不同，也影響模型接下來能做什麼。

純文字區塊最為通用。每個主機都能呈現它，每個模型都能讀它，它也是最安全的退路。但文字有歧義：把一串數字當成文字，會迫使模型去解析，而解析正是出錯之處。相較之下，結構化物件以 JSON 抵達，模型可以逐欄位推理，主機也能依工具的輸出結構描述驗證它。代價是 token：JSON 重複鍵名、加上標點，可能遠比等量的散文更大。

內嵌資源是第三種選項，而且常被誤解。資源是主機可以另外取得的資料參照，不是塞進上下文的整塊資料。回傳資源 URI 而不是完整內容，讓主機自行決定要載入、快取還是忽略。對一份大文件而言，這是每次呼叫花掉數千 token 與花掉少數幾個 token 的差別。模型看到資源存在；主機決定怎麼處理它。

還有一種值得知道的混合模式：以文字回傳簡短的人類可讀摘要，加上供機器消費的結構化物件，再加上指向完整內容的資源參照。模型讀摘要，用結構取得精確數值，需要更多時再要求資源。這就像好的 API 回傳摘要加連結，而不是逼用戶端在預告與全 dump 之間二選一。

設計問題不是「哪種形狀最好」，而是「模型接下來需要做什麼」。如果下一步是決策，結構化資料勝出。如果下一步是人類閱讀，文字勝出。如果下一步不確定，指標勝出，因為它把成本延後。對每個工具都回傳同一種形狀的伺服器，通常是為了作者的方便，而不是對話的預算。

## Key Takeaway

Text, structured JSON, and resource pointers are three different cost profiles for the same data, and the right choice depends on what the model must do next, not on what is easiest to emit.

## Related Concepts
- Content Blocks and Structured Data: How MCP Carries Rich Payloads
- MCP and the Artifact Problem: Passing Large Things Without Stuffing the Context

## Diagram
```mermaid
flowchart TD
    A[Tool Call Returns Data] --> B{Choose Payload Shape}
    B --> C[Text Content Block]
    B --> D[Structured JSON Object]
    B --> E[Embedded Resource Reference]
    B --> F[Hybrid Summary Plus JSON Plus Resource]
    C --> G[Universal but Ambiguous Parsing Risk]
    D --> H[Precise Field Reasoning Higher Tokens]
    E --> I[Host Decides Fetch Cache or Ignore]
    F --> J[Model Reads Summary Uses Structure Fetches Resource]
```
