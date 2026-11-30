---
title: "2026-11-24 - MCP - Learning Point 91"
tags:
  - learning
  - mcp
created: 2026-11-24
---

# MCP Across Languages: What the SDKs Actually Give You

## English

MCP is a protocol, not a library. The specification defines JSON-RPC 2.0 messages on the wire, but the official and community software development kits (SDKs) in different languages make very different choices about what to hide and what to expose. A Python SDK tends to feel decorator-driven: you write a function, decorate it with a name and a schema, and the framework generates the tool descriptor and dispatches incoming calls to it. A TypeScript SDK typically works with explicit objects and typed handler maps, which means the type system catches a misspelled tool name at compile time. A Go SDK usually exposes an interface you implement, so you register handlers explicitly. None of these differences appear on the wire; they are ergonomic choices layered on top of the same protocol.

The practical consequence is that the same logical server can behave subtly differently depending on which SDK built it. For example, schema generation from function signatures is convenient but can produce a tool description that omits important constraints, because the SDK infers the JSON Schema from type annotations rather than from your intent. A hand-written schema in a language without a rich reflection layer might be more verbose but more honest. Similarly, error handling differs: some SDKs catch exceptions and convert them into JSON-RPC error objects automatically, while others pass them through, which changes what the model sees when something fails.

Another axis is how each SDK models the three primitives. Some treat tools, resources, and prompts as separate registration APIs with their own decorators; others use a single handler registry keyed by method name. When you are debugging a server, knowing which layer is doing work matters. If a tool call returns an unexpected error, the trace could be in your handler, in the SDK's dispatch layer, or in the transport. Reading the SDK source for the dispatch path is often faster than guessing.

SDK maturity also varies. Some SDKs implement the full specification including sampling, elicitation, and resource subscriptions; others implement only tools and resources. A server that looks complete in one language may be missing features in another. Before committing to a language for an MCP server, check the SDK's changelog and its coverage of the specification version you intend to target. The protocol is stable, but the bindings are not uniformly complete.

Finally, interoperability is the point. A server written in one language must be usable by a host written in another, and the only thing that guarantees this is that both sides speak the same JSON-RPC dialect. When you test an MCP server, test it against more than one client implementation. If it only works with the SDK it was built with, you may have accidentally depended on a quirk of that SDK rather than on the protocol.

## 中文

MCP 係一套協定，唔係一個函式庫。規格定義咗線上傳輸嘅 JSON-RPC 2.0 訊息，但唔同語言嘅官方同社群 SDK（軟體開發套件）對於「隱藏啲乜、暴露啲乜」有非常唔同嘅取態。Python SDK 通常偏向裝飾器（decorator）風格：你寫一個函式，用名稱同 schema 裝飾佢，框架就會自動產生工具描述，並將收到嘅呼叫分派去嗰個函式。TypeScript SDK 就多數用明確嘅物件同有型別嘅 handler map，好處係打錯工具名嘅話，編譯階段就會捉到。Go SDK 就通常暴露一個 interface 俾你實作，所以要自己明確註冊 handler。呢啲差異喺線上傳輸完全睇唔到，佢哋只係疊喺同一套協定上面嘅人體工學選擇。

實際後果係：同一個邏輯上嘅 server，用唔同 SDK 寫出嚟，行為可能會有微妙差別。例如由函式簽名自動產生 schema 好方便，但可能產生一個漏咗重要限制嘅工具描述，因為 SDK 係由型別標註推斷 JSON Schema，而唔係由你嘅意圖推斷。喺冇豐富反射（reflection）能力嘅語言入面，手寫 schema 可能更冗長，但更誠實。錯誤處理亦都唔同：有啲 SDK 會捕捉例外並自動轉成 JSON-RPC 錯誤物件，有啲就原封不動傳出去，直接影響模型喺失敗時見到啲乜。

另一個維度係每個 SDK 點樣建模三大原語（primitive）。有啲將 tools、resources、prompts 當成獨立嘅註冊 API，各有自己嘅裝飾器；有啲就用單一嘅 handler registry，用 method 名做 key。當你除錯一個 server 嘅時候，知道邊一層做緊嘢好重要。如果一個工具呼叫回傳咗預期之外嘅錯誤，trace 可能喺你嘅 handler、喺 SDK 嘅分派層、或者喺傳輸層。直接去讀 SDK 嘅分派路徑原始碼，往往比瞎猜快。

SDK 嘅成熟程度亦都參差。有啲 SDK 實作咗完整規格，包括 sampling、elicitation 同 resource subscriptions；有啲就只實作 tools 同 resources。一個喺某語言睇落好完整嘅 server，喺另一個語言可能缺功能。喺決定用邊個語言寫 MCP server 之前，睇嚇嗰個 SDK 嘅 changelog 同佢對你想 target 嘅規格版本嘅覆蓋程度。協定本身穩定，但唔同語言嘅繫結（binding）完成度並唔一致。

最後，互通性先係重點。用一個語言寫嘅 server，必須俾另一個語言寫嘅 host 用到，而唯一保證呢點嘅，就係雙方講同一套 JSON-RPC 方言。當你測試一個 MCP server，要用多過一個 client 實作去測。如果佢只係喺自己用嚟建構嗰個 SDK 上面行得通，你可能唔小心依賴咗嗰個 SDK 嘅某個怪癖，而唔係依賴協定本身。

## Key Takeaway

The MCP specification is language-neutral, but each SDK makes different ergonomic and completeness trade-offs, so test your server against more than one client.

## Related Concepts
- JSON-RPC 2.0 Under the Hood: Messages, IDs, and Errors
- Interoperability Debt: When Two Correct Servers Disagree

## Diagram
```mermaid
flowchart TD
    A[Same MCP Protocol] --> B[Python SDK]
    A --> C[TypeScript SDK]
    A --> D[Go SDK]
    B --> E[Decorator Driven]
    C --> F[Typed Handler Maps]
    D --> G[Interface Implemented]
    E --> H[Wire Behavior Differs]
    F --> H
    G --> H
```
