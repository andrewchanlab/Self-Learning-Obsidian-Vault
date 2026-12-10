---
title: "2026-12-06 - MCP - Learning Point 128"
tags:
  - learning
  - mcp
created: 2026-12-06
---

# The Session as a Container: What Lives Between Two Requests

## English

A single MCP conversation is not a series of independent calls; it is a session with a beginning, a middle, and an end. During the `initialize` handshake the client and server agree on a protocol version and exchange capabilities, and for transports that support it, the server may issue a session identifier (the Streamable HTTP transport uses an `Mcp-Session-Id` header for this). Everything after that — the negotiated capabilities, any subscriptions the client has registered, in-flight progress tokens, pending sampling requests — hangs off that session. Terminate the session and all of it evaporates.

This is the part that surprises people coming from a REST mindset. In REST, the server is a stateless function: every request carries everything needed to answer it. In MCP, a server can legitimately remember that this particular client registered a subscription to a resource, that a particular progress token belongs to a long-running job, or that a previous `tools/list` was answered and the client is now using those tool names. None of that is in the model's context; it lives in the server process, keyed by the session. The model sees a tool call and a tool result; underneath, the server is holding a small amount of conversation-scoped state.

The analogy is a phone call rather than a series of letters. When you ring someone, you do not re-introduce yourself on every sentence; the connection itself carries the shared assumption that you are still the same two people. Hang up and redial, and the other party may not know who you are. This is why session termination matters: a client that drops a session and starts a new one is not resuming where it left off, it is starting over, and any server-side state — cached lookups, subscription registrations, half-finished work — is gone.

The design consequence is that servers must decide deliberately what to keep in session memory and what to keep nowhere. Anything cached in the session is fast but fragile: it dies with the session, and it may not be visible to a second client talking to the same server. Anything re-derived per request is slower but survives reconnects and scales across instances. A good rule of thumb is that session state should be an optimisation, never a correctness requirement — if the server cannot answer correctly after a session restart, it was relying on something it should have persisted or re-fetched. Servers deployed behind load balancers also need to think about session affinity, because a session that lands on a different process is a session that no longer exists.

## 中文

一次 MCP 對話並不是一連串獨立的呼叫，而是一個有開始、有中段、有結束的 session。在 `initialize` 握手期間，客戶端與伺服器就協定版本達成共識並交換能力；對於支援的傳輸方式，伺服器可以發出 session 識別碼（Streamable HTTP 傳輸便用 `Mcp-Session-Id` 標頭處理這件事）。此後的一切——協商好的能力、客戶端已登記的訂閱、進行中的進度 token、待處理的 sampling 請求——都掛在這個 session 之下。一旦終止 session，這一切都會煙消雲散。

這正是從 REST 思維過來的人最容易感到意外的地方。在 REST 裡，伺服器是無狀態函數：每個請求都自帶回答所需的全部資訊。在 MCP 裡，伺服器可以合理地記住：這個客戶端登記了對某資源的訂閱、某個進度 token 屬於某個長時間執行的任務、上一次 `tools/list` 已經答覆而客戶端正在使用那些工具名稱。這些東西都不在模型的上下文裡，而是活在伺服器行程內、以 session 為鍵。模型只看到一次工具呼叫與一個工具結果；在底下，伺服器其實握著少量屬於該對話的狀態。

打個比喻：這是一通電話，而不是一連串書信。你打電話給某人時，不會每說一句就重新自我介紹；連線本身就承載著「我們仍然是同兩個人」的共享假設。掛線再重撥，對方可能就不知道你是誰了。這正是 session 終止如此重要的原因：一個丟棄 session 再開新 session 的客戶端，並不是在續接之前的進度，而是從頭開始；任何伺服器端狀態——快取的查詢結果、訂閱登記、做了一半的工作——都已消失。

設計上的推論是：伺服器必須刻意決定哪些東西放進 session 記憶、哪些東西哪裡都不放。放在 session 裡的快取很快，但很脆弱：它隨 session 而死，而且對同一個伺服器的第二個客戶端可能並不可見。每次請求重新推導的東西較慢，但能跨越重連、也能橫向擴展。一個好用的經驗法則是：session 狀態應該是優化，而永遠不是正確性的必要條件——如果伺服器在 session 重啟後無法正確回答，那它就依賴了本應持久化或重新抓取的東西。部署在負載平衡器後面的伺服器，還得考慮 session 親和性，因為落到另一個行程上的 session，就是一個已經不存在的 session。

## Key Takeaway

An MCP session is real, conversation-scoped state held by the server, so design it as an optimisation that can vanish rather than a correctness requirement.

## Related Concepts
- Statelessness and session identity
- Lifecycle and version negotiation

## Diagram
```mermaid
flowchart TD
    A[Client] --> B[initialize handshake]
    B --> C[Agree protocol version]
    B --> D[Exchange capabilities]
    C --> E[Session established]
    D --> E
    E --> F[Server side session state]
    F --> G[Subscriptions progress tokens pending requests]
    E --> H[Terminate session]
    H --> I[All state evaporates]
```
