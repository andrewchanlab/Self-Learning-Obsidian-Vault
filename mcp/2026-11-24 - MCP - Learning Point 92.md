---
title: "2026-11-24 - MCP - Learning Point 92"
tags:
  - learning
  - mcp
created: 2026-11-24
---

# Migrating a Server Between Protocol Versions Without Breaking Clients

## English

MCP versions itself with a date string exchanged during the initialize handshake: the client proposes a protocol version, and the server replies with the version it will use. The important detail is that the server chooses, and it should choose a version both sides understand. If a client asks for a version the server does not support, the server responds with the latest version it does support, and the client decides whether to proceed or disconnect. This is a negotiation, not a demand, and it gives you a lever for gradual migration.

A practical migration strategy is to keep the server capable of speaking the old version while you add the new one. Because the handshake happens once per session, you can branch on the negotiated version for the rest of that session: older clients get the old field shapes, newer clients get the new ones. This is the same idea as content negotiation in HTTP, where the same resource is served in different representations depending on what the client asks for. The cost is that your server carries two code paths, so you need tests that exercise both.

Breaking changes are not always obvious. Adding a required field to a tool's input schema is breaking for clients that generate their arguments from the schema, because they will not know to fill it in. Renaming a tool is breaking because the model's learned associations and any cached tool lists will point at the old name. Changing the meaning of an existing field, even without changing its type, is the sneakiest break of all: the JSON still validates, but the semantics have shifted. A version bump in the handshake does not automatically protect you from these; you have to reason about them.

One useful discipline is to treat the tool surface as a versioned public API. Keep a changelog of every tool, resource, and prompt you expose, note which protocol version introduced it, and mark removals with a deprecation window. When you remove a tool, some hosts will simply stop seeing it and the model will stop choosing it, which is usually graceful. But if the model has a strong habit of calling it because it appears in conversation history, the removal can produce confusing failures. Deprecation messages inside the tool description, or a replacement tool with a similar name, soften the transition.

Finally, remember that the protocol version and your server's own version are different things. The protocol version describes the wire format and the available methods; your server version describes your tool set. You can ship a new tool without changing the protocol version, and you can support a new protocol version without changing any tools. Keeping these two version numbers conceptually separate makes it much easier to reason about what a given client will actually see.

## 中文

MCP 用一個日期字串為自己版本編號，喺 initialize 握手時交換：client 提出一個協定版本，server 就回覆佢會用嘅版本。關鍵細節係：由 server 揀，而且佢應該揀一個雙方都明嘅版本。如果 client 要求一個 server 唔支援嘅版本，server 會回覆佢支援嘅最新版本，再由 client 決定繼續定斷線。呢個係協商，唔係命令，亦都俾你一個逐步遷移嘅槓桿。

一個實際嘅遷移策略係：喺加入新版本嘅同時，保持 server 能夠講舊版本。因為握手每個 session 只做一次，你可以喺嗰個 session 之後嘅時間，根據協商出嚟嘅版本去分支：舊 client 攞舊嘅欄位形狀，新 client 攞新嘅。呢個同 HTTP 嘅內容協商（content negotiation）係同一個諗法：同一個資源，按 client 要求以唔同表示形式提供。代價係你嘅 server 要孭住兩條程式路徑，所以你需要測試去行勻兩邊。

破壞性變更（breaking change）唔係成日都咁明顯。喺工具嘅輸入 schema 加一個必填欄位，對�啲由 schema 產生參數嘅 client 嚟講就係破壞性，因為佢哋唔會知道要填。改工具名係破壞性，因為模型學到嘅聯想同任何快取咗嘅工具清單都會指向舊名。改變一個現有欄位嘅意思，即使型別唔變，都係最陰險嘅破壞：JSON 依然驗證通過，但語義已經移咗位。握手入面嘅版本升級唔會自動保護你免受呢啲影響；你要自己去推理。

一個有用嘅紀律係：將工具表面當成一個有版本嘅公開 API。為你暴露嘅每個 tool、resource、prompt 保留 changelog，記低邊個協定版本引入佢，並為移除標記一段棄用期（deprecation window）。當你移除一個工具，有啲 host 會單純唔再見到佢，模型亦都唔會再揀佢，通常都好順暢。但如果模型因為佢喺對話歷史入面出現過而養成強烈習慣去呼叫佢，移除就可能產生令人困惑嘅失敗。喺工具描述入面加棄用訊息，或者提供一個名相似嘅替代工具，都可以緩和過渡。

最後，記住協定版本同你 server 自己嘅版本係兩樣嘢。協定版本描述線上格式同可用嘅 method；server 版本描述你嘅工具集。你可以唔改協定版本就出一個新工具，亦都可以支援新協定版本而唔改任何工具。喺概念上將呢兩個版本號分開，會令你更容易推理一個特定 client 實際會見到啲乜。

## Key Takeaway

MCP version negotiation is a server-chosen handshake, so you can run old and new protocol paths side by side and migrate clients gradually instead of all at once.

## Related Concepts
- Lifecycle and Version Negotiation: The initialize Handshake
- Schema Evolution Without Breaking the Model: Changing Tool Contracts Safely

## Diagram
```mermaid
flowchart TD
    A[Client proposes protocol version] --> B[Server checks supported versions]
    B --> C{Version supported}
    C -->|Yes| D[Server replies with that version]
    C -->|No| E[Server replies with latest supported version]
    D --> F[Client decides to proceed]
    E --> F
    F --> G[Session branches on negotiated version]
    G --> H[Old clients get old shapes]
    G --> I[New clients get new shapes]
```
