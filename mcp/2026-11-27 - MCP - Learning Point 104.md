---
title: "2026-11-27 - MCP - Learning Point 104"
tags:
  - learning
  - mcp
created: 2026-11-27
---

# The Context Budget Ledger: Accounting for Every Token a Tool Costs

## English

Every tool in a session costs tokens before it ever runs. The tool's name, description, and full JSON Schema for its parameters sit in the model's context on every turn, whether the tool is called or not. A single well-documented tool with nested parameter schemas can easily consume several hundred tokens. Multiply that by forty tools across five servers and you have spent thousands of tokens before the user has typed a single character. This is the schema tax, and it is paid on every request.

It helps to think of the context window as a ledger with several columns. One column is the tool surface: the names, descriptions, and schemas. Another is the conversation so far. Another is the results that came back from tool calls. A fourth is whatever room the model needs to actually think and generate its answer. When the first column grows, the others shrink. A host that exposes every tool from every connected server is quietly starving the model of room to reason.

Tool results are the second cost. A tool that returns a 50KB JSON blob does not just cost tokens once; if the host keeps it in the conversation, it costs those tokens on every subsequent turn as the model re-reads it. A single verbose tool result can dominate the budget for the rest of the session. This is why truncation, summarisation, and structured references (returning an ID that the model can use in a follow-up call rather than the full payload) are not optimisations but necessities.

There is also a hidden cost in descriptions that are too terse. A tool described in one line may be cheap in tokens but expensive in wrong calls, because the model has to guess what it does. A tool described in ten lines may cost more upfront but avoid three failed attempts that each burned a round trip and a result payload. The right length is the one that minimises total tokens spent across the session, not the one that minimises the schema alone.

Good hosts manage this ledger actively. They may hide tools behind a search step, load schemas lazily, or summarise old tool results once they are no longer relevant. Server authors can help by keeping schemas lean, returning compact results, and offering a resource or a follow-up tool that lets the model fetch detail only when it actually needs it. The mental model is a budget, not a free-for-all.

## 中文

喺一個 session 入面，每個工具喺真正執行之前就已經花咗 token。工具嘅名、描述、同埋佢參數嘅完整 JSON Schema，喺每一回合都會擺喺模型嘅 context 入面，無論個工具有冇被呼叫。一個寫得清楚、有巢狀參數 schema 嘅工具，好容易就食幾百個 token。乘大四十個工具、五個 server，你喺用戶打第一個字之前就已經用咗幾千個 token。呢個就係 schema 稅，而且每個請求都要畀一次。

可以將 context window 想像成一本有幾欄嘅帳簿。一欄係工具表面：名、描述、schema。另一欄係到目前為止嘅對話。第三欄係工具呼叫返嚟嘅結果。第四欄係模型真正用嚟思考同生成答案嘅空間。當第一欄變大，其他欄就會縮細。一個將所有連接 server 嘅所有工具都攤出嚟嘅 host，其實係靜靜雞餓死模型嘅推理空間。

工具結果係第二項成本。一個回傳 50KB JSON blob 嘅工具，唔止花一次 token；如果 host 將佢留喺對話度，之後每一回合模型重讀佢都要再花嗰啲 token。一個冗長嘅工具結果可以主宰咗成個 session 剩低嘅預算。呢個就係點解截斷、摘要、同結構化引用（回傳一個 ID，等模型喺後續呼叫用，而唔係回傳成個 payload）唔係優化，而係必需品。

描述寫得太簡短都有一個隱藏成本。一句話描述嘅工具喺 token 上可能好便宜，但喺錯誤呼叫上就好貴，因為模型要估佢做乜。十行描述嘅工具 upfront 可能貴啲，但可以避免三次失敗嘗試，而每次失敗都燒咗一個 round trip 同一個結果 payload。正確嘅長度係令成個 session 總共花嘅 token 最少，而唔係令 schema 本身最少。

好嘅 host 會主動管理呢本帳。佢哋可能會將工具收埋喺一個搜尋步驟後面、延遲載入 schema、或者喺舊工具結果唔再相關之後摘要佢。Server 作者可以幫手：保持 schema 精簡、回傳精簡結果、提供 resource 或者後續工具，等模型真係需要細節嗰陣先至去攞。心態應該係一個預算，而唔係任你食。

## Key Takeaway

Every tool schema and every retained tool result is a recurring token cost, so a server's real efficiency is measured across the whole session, not just per call.

## Related Concepts
- Context window management
- Lazy schema loading and tool search

## Diagram
```mermaid
flowchart TD
    A[Context Window Budget] --> B[Tool Surface Cost]
    A --> C[Conversation Cost]
    A --> D[Tool Result Cost]
    A --> E[Room To Reason]
    B --> F[Names Descriptions Schemas]
    F --> G[Schema Tax Every Turn]
    D --> H[Verbose Payload Re Read]
    H --> I[Truncate Summarise Reference]
    G --> E
    I --> E
```
