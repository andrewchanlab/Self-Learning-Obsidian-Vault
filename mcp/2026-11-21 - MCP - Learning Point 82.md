---
title: "2026-11-21 - MCP - Learning Point 82"
tags:
  - learning
  - mcp
created: 2026-11-21
---

# Why MCP Chose JSON-RPC Instead of REST or gRPC

## English

Every protocol design is a series of trade-offs, and MCP's decision to build on JSON-RPC 2.0 rather than REST or gRPC tells you a lot about what the protocol is optimised for. REST assumes a stateless request-response world where each call stands alone and the server is addressed by URL paths and HTTP verbs. gRPC assumes a strongly typed contract defined in a schema language (Protocol Buffers) and compiled into client stubs. JSON-RPC assumes almost nothing: it is a tiny envelope with three fields — jsonrpc, method, and params — plus an id for matching responses to requests. That minimalism is the point. MCP needs to run over stdio pipes between a host and a local child process, over HTTP for remote servers, and potentially over transports that do not exist yet. JSON-RPC is transport-agnostic: it only cares that you can send a line or a frame of text and receive one back.

Consider what REST would have demanded. REST's vocabulary is HTTP-shaped: methods, status codes, resource paths, headers. A local MCP server launched as a subprocess has no HTTP server, no sockets, no verbs — it has two file descriptors. You could bolt an HTTP server onto every local server, but you would be paying for a network stack you do not need. gRPC would be even heavier: you would need a .proto file for every tool, a code-generation step at build time, and a runtime that understands HTTP/2 framing. That works beautifully when both ends are compiled together inside one organisation, but MCP's whole premise is that a host written in one language talks to a server written in another, by a different author, shipped separately. Requiring a shared code-generation pipeline would have killed the ecosystem before it started.

JSON-RPC also gives MCP a natural shape for bidirectional calls. In MCP, not only does the client call the server (tools/call, resources/read), the server can call back into the client (sampling/createMessage, roots/list, elicitation requests). Each direction just sends a JSON-RPC request with its own id and waits for a matching response. In REST, this would require the server to somehow hold an open callback channel — awkward. In gRPC it is natural (bidirectional streaming), but at the cost of the compiled contract. JSON-RPC gives you the bidirectionality of gRPC with the loose coupling of REST.

The cost of this choice is real and worth naming. JSON-RPC has no built-in notion of caching, no standard status codes, no content negotiation, no HTTP-level observability (no standard access logs, no standard metrics). Error handling is a two-level system: transport errors versus protocol errors versus tool-level errors, and you have to be disciplined about which level a failure belongs to. Schema validation is not part of JSON-RPC itself — MCP layers JSON Schema on top for tool inputs and outputs. So MCP is really JSON-RPC plus a set of conventions: a version string in initialize, a specific set of methods, a specific content-block format. The protocol is thin, and the conventions carry the weight.

For a builder, the practical lesson is that MCP's simplicity is not laziness — it is an intentional bet that the widest possible set of implementations will beat the most efficient possible implementation. When you write an MCP server, you are writing a JSON-RPC endpoint with a well-known set of methods. When you debug one, you are looking at JSON envelopes. When you extend one, you can add methods without breaking older clients as long as the version negotiation allows it. Understanding this lineage helps you predict where the protocol will feel elegant (adding new tools, supporting new transports) and where it will feel thin (observability, caching, error taxonomy) — because those are the things JSON-RPC deliberately does not give you.

## 中文

每個協定設計都係一連串取捨，而 MCP 揀咗建基於 JSON-RPC 2.0 而唔係 REST 或 gRPC，正好反映佢想優化啲乜。REST 假設一個無狀態嘅請求-回應世界，每次呼叫都係獨立嘅，伺服器用 URL 路徑同 HTTP 動詞去定位。gRPC 假設一個強型別嘅合約，用 schema 語言（Protocol Buffers）定義，再編譯成客戶端 stub。JSON-RPC 幾乎乜都唔假設：佢只係一個細細嘅信封，有三個欄位——jsonrpc、method、params——再加一個 id 用嚟配對請求同回應。呢種極簡主義正是重點。MCP 需要喺 host 同本機子程序之間嘅 stdio 管道上跑，亦要喺遠端伺服器嘅 HTTP 上跑，將來仲可能要喺未存在嘅傳輸上跑。JSON-RPC 同傳輸無關：佢只在乎你能唔能夠送一行或一幀文字出去，再收返一行返嚟。

試想想 REST 會要求啲乜。REST 嘅詞彙係 HTTP 形狀嘅：方法、狀態碼、資源路徑、標頭。一個以子程序形式啟動嘅本機 MCP 伺服器冇 HTTP 伺服器、冇 socket、冇動詞——佢只有兩個檔案描述符。你當然可以喺每個本機伺服器上都加一個 HTTP 伺服器，但你就要為一個唔需要嘅網絡堆疊付出代價。gRPC 就更重：每個工具都要一個 .proto 檔、一個建置時嘅程式碼生成步驟、一個識 HTTP/2 分幀嘅執行環境。當兩端都喺同一個組織內一齊編譯，呢個做法好靚；但 MCP 嘅整個前提，就係一個用某種語言寫嘅 host 同另一個作者、另一個語言、獨立發佈嘅伺服器溝通。要求一個共用嘅程式碼生成流程，會喺生態未起步之前就扼殺佢。

JSON-RPC 亦為 MCP 提供咗一個自然嘅雙向呼叫形狀。喺 MCP 裡面，唔單止客戶端會呼叫伺服器（tools/call、resources/read），伺服器亦可以回過頭呼叫客戶端（sampling/createMessage、roots/list、elicit 請求）。每個方向都只係送一個帶自己 id 嘅 JSON-RPC 請求，再等一個配對嘅回應。喺 REST 裡面，呢個要伺服器唔知點樣維持一條開放嘅回呼通道——好尷尬。喺 gRPC 裡面呢個好自然（雙向串流），但代價係嗰份編譯出嚟嘅合約。JSON-RPC 就俾你 gRPC 嘅雙向性，同時有 REST 嘅鬆散耦合。

呢個選擇嘅代價係真實嘅，值得講清楚。JSON-RPC 冇內建快取概念、冇標準狀態碼、冇內容協商、冇 HTTP 層嘅可觀測性（冇標準存取日誌、冇標準指標）。錯誤處理係兩層系統：傳輸錯誤、協定錯誤、工具層錯誤，你要有紀律咁分清一個失敗屬於邊一層。Schema 驗證唔屬於 JSON-RPC 本身——MCP 喺工具輸入輸出上面再鋪一層 JSON Schema。所以 MCP 其實係 JSON-RPC 加一套慣例：initialize 入面嘅版本字串、一組特定嘅方法、一個特定嘅內容區塊格式。協定本身好薄，係啲慣例孭住重量。

對一個開發者嚟講，實際嘅教訓係：MCP 嘅簡潔唔係懶惰，而係一個刻意的賭注——賭最廣泛嘅實作數量會贏過最高效率嘅單一實作。當你寫一個 MCP 伺服器，你其實係喺寫一個有已知方法集嘅 JSON-RPC 端點。當你除錯一個，你睇嘅係 JSON 信封。當你擴充一個，只要版本協商容許，你可以加方法而唔會整爛舊客戶端。理解呢個血統，可以幫你預測個協定邊度會覺得優雅（加新工具、支援新傳輸），邊度會覺得單薄（可觀測性、快取、錯誤分類）——因為嗰啲正正係 JSON-RPC 刻意唔俾你嘅嘢。

## Key Takeaway

MCP chose JSON-RPC because it is transport-agnostic and bidirectional with minimal ceremony, trading built-in observability and caching for the widest possible set of implementations.

## Related Concepts
- JSON-RPC 2.0 Under the Hood: Messages, IDs, and Errors
- Transport Deep Dive: stdio Pipes vs Streamable HTTP

## Diagram
```mermaid
flowchart TD
    A[MCP Protocol] --> B[Transport Agnostic]
    B --> C[stdio Pipes]
    B --> D[HTTP Remote]
    B --> E[Future Transports]
    A --> F[JSON RPC Envelope]
    F --> G[Method and Params]
    F --> H[Request Id Matching]
    A --> I[No Shared Schema]
    I --> J[Cross Language Ecosystem]
```
