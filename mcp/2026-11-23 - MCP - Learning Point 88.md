---
title: "2026-11-23 - MCP - Learning Point 88"
tags:
  - learning
  - mcp
created: 2026-11-23
---

# MCP and the Model's Tool-Call Grammar: Why the Protocol Is Only Half the Story

## English

It is tempting to think of MCP as the thing that lets a model call tools, but that is only half true. MCP is a wire protocol between a host application and a server: it defines how tools are advertised, how a call is framed as a JSON-RPC request, and how a result comes back as a content block. It says nothing about how the model itself emits a tool call. That second half lives in the model's own tool-calling format, which is a property of the model and the API you are using, not of MCP. When you debug a failed tool call, you are often debugging the seam between these two grammars rather than either one alone.

Consider a concrete example. A host receives a user question, includes the server's tool schemas in the prompt or in the API's tools parameter, and the model responds with something like a structured object naming a tool and arguments. The host then translates that object into an MCP tools/call request, sends it over stdio or HTTP, waits for the JSON-RPC response, and feeds the result content blocks back to the model as a new message. Every arrow in that chain is a translation. A malformed argument, a tool name the model hallucinated, or a result the model cannot parse can each break the chain at a different point.

This matters because the failure modes look similar from the outside. If the model emits an argument that violates the schema, MCP itself may be perfectly happy to forward it and the server rejects it. If the model invents a tool name that does not exist, the host usually rejects it before MCP is even involved. If the server returns a result in a shape the model does not understand, the call succeeded at the protocol level but failed at the reasoning level. Knowing which layer owns which failure is the difference between fixing a schema and fixing a prompt.

A useful mental model is a postal system. MCP is the envelope, the addressing rules, and the delivery confirmation. The model's tool-calling format is the handwriting on the letter and the decision about what to write. A letter can be perfectly delivered and still be unreadable, and a beautifully written letter can be lost because the address was wrong. You need to inspect both the envelope and the contents to diagnose a problem, and each has its own vocabulary.

In practice, this suggests instrumenting both sides. Log the raw model output (the tool name and arguments it chose) alongside the MCP request the host constructed and the response the server returned. When those three artifacts line up cleanly, a failure is almost always about model judgment. When they diverge, you have found a translation bug in the host, which is often the easiest layer to fix and the hardest to notice.

## 中文

很多人會以為 MCP 就是「讓模型呼叫工具」的那個東西，但這只對了一半。MCP 是主機應用程式與伺服器之間的線路協定：它定義工具如何被宣告、呼叫如何被封裝成 JSON-RPC 請求、結果如何以內容區塊回傳。它完全沒有規定模型本身如何發出工具呼叫。那另一半存在於模型自己的工具呼叫格式裡，屬於模型與你所使用 API 的性質，而非 MCP 的性質。當你除錯一個失敗的工具呼叫時，你往往是在除錯這兩套語法之間的接縫，而不是其中任何一套。

舉個具體例子。主機收到使用者問題，把伺服器的工具結構描述放進提示或 API 的 tools 參數，模型回應一個結構化物件，指名某個工具與引數。主機再把這個物件翻譯成 MCP 的 tools/call 請求，經由 stdio 或 HTTP 送出，等待 JSON-RPC 回應，最後把結果內容區塊當成新訊息餵回模型。這條鏈上的每一個箭頭都是一次翻譯。格式錯誤的引數、模型憑空捏造的工具名稱、或模型無法解析的結果，都可能在不同環節打斷這條鏈。

這件事重要，是因為從外面看，各種失敗模式長得很像。如果模型發出的引數違反結構描述，MCP 本身可能毫不在意地轉發，然後由伺服器拒絕。如果模型編造了不存在的工具名稱，主機通常在 MCP 還沒登場前就擋掉了。如果伺服器回傳的結果形狀模型看不懂，呼叫在協定層面成功了，卻在推理層面失敗了。知道哪一層該負責哪種失敗，就是修結構描述與修提示之間的差別。

一個好用的心智模型是郵政系統。MCP 是信封、地址規則與送達確認。模型的工具呼叫格式則是信上的字跡，以及決定要寫什麼。一封信可以完美送達卻難以辨讀，也可以寫得漂亮卻因為地址寫錯而遺失。要診斷問題，你得同時檢查信封與內容，而兩者各有自己的詞彙。

實務上，這意味著兩邊都要加觀測。把模型的原始輸出（它選了哪個工具、哪些引數）與主機建構出的 MCP 請求、伺服器回傳的回應一起記錄下來。當這三份證據整齊對得上，失敗幾乎總是關於模型的判斷。當它們出現分歧，你就找到主機裡的翻譯錯誤，而這往往是最容易修、也最難察覺的一層。

## Key Takeaway

MCP governs the wire between host and server, while the model's own tool-calling format governs the wire between model and host; diagnosing failures requires knowing which layer you are looking at.

## Related Concepts
- JSON-RPC 2.0 Under the Hood
- The Tool Result Contract

## Diagram
```mermaid
flowchart TD
    A[User Question] --> B[Host Builds Prompt With Tool Schemas]
    B --> C[Model Emits Tool Call Object]
    C --> D[Host Translates To MCP Request]
    D --> E[MCP Server Executes Tool]
    E --> F[Server Returns Content Blocks]
    F --> G[Host Feeds Result To Model]
    G --> H[Model Produces Final Answer]
```
