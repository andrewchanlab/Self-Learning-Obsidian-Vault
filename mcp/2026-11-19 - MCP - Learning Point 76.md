---
title: "2026-11-19 - MCP - Learning Point 76"
tags:
  - learning
  - mcp
created: 2026-11-19
---

# The Model's Working Memory Is Not the Server's Memory

## English

A common misconception is that an MCP server 'remembers' what the model has been doing. In reality, the server only knows what has been sent to it in this session, on this connection, in the messages it received. The model, meanwhile, only knows what the host has packed into its context window. These are two separate memories with different lifetimes, different contents, and different failure modes. Picture a translator at a meeting: the translator (the server) only knows what was said aloud in this room, while the person taking notes (the model) only knows what made it into the notebook. Neither has the other's full picture.

MCP no longer defines a session concept. Session IDs and the `Mcp-Session-Id` header existed in the 2025-03-26 through 2025-11-25 revisions, but the 2026-07-28 revision removed protocol-level sessions and the `initialize` handshake entirely: MCP is now stateless, and list endpoints no longer vary per connection. Under the current revision there is no protocol-level session in which to keep state such as a shopping cart, an open database transaction, or a cursor into a paginated result. A server that needs such state must mint explicit handles and pass them back to the model as ordinary tool arguments, and since there is no protocol-level session, there is nothing to expire or lose on reconnect — stale references in the model's context are the model's problem alone.

The inverse problem is just as real. Suppose a tool call returns a large JSON document. The host may truncate it, summarise it, or drop it entirely before it ever reaches the model. The server believes it delivered the data; the model may never have seen it. This is why good MCP design treats every tool result as a self-contained message: it should carry enough context to be understood on its own, not rely on the model having seen an earlier call. If a tool needs to refer back to previous work, it should accept an explicit identifier as an argument rather than assuming the server 'remembers'.

In practice this means you should decide deliberately where state lives. State on the server is cheap to maintain but fragile across reconnects and hard to audit from the model's side. State in the model's context is transparent but expensive in tokens and easily lost to truncation. State passed explicitly as arguments is the most honest: the model can see exactly what it is telling the server, and the server can validate it. Many production servers end up with a hybrid: a session-scoped cache for performance, plus explicit identifiers in every tool signature so the model can always re-establish context if the session is lost.

Finally, remember that the host is the arbiter. It decides which messages reach the model, when to start a new session, and whether to persist anything across sessions. A server that assumes the model 'saw' everything it sent will eventually be wrong. Design tools that are safe to call from a cold context — with all necessary inputs explicit — and you will avoid the most common class of 'it worked in testing but failed in production' bugs.

## 中文

很多人有一個誤解，以為 MCP 伺服器會「記得」模型做過什麼。實際上，伺服器只知道這次工作階段、這條連線上、它收到的訊息裡面有什麼。而模型只知道主機（host）塞進它上下文視窗裡的東西。這是兩份獨立的記憶，壽命不同、內容不同、出錯方式也不同。打個比方：會議上的傳譯員（伺服器）只知道這個房間裡有人說出口的話，而做筆記的人（模型）只知道筆記本上寫下的東西。兩者都沒有對方的全貌。

MCP 已經不再定義工作階段（session）的概念。工作階段識別碼與 `Mcp-Session-Id` 標頭存在於 2025-03-26 至 2025-11-25 的各個修訂版本，但 2026-07-28 的修訂把協定層級的工作階段與 `initialize` 握手整個移除：MCP 現在是無狀態的，list 端點也不再因連線而異。在現行修訂之下，並沒有可以在其中保存狀態的協定層級工作階段——購物車、未提交的資料庫交易、分頁結果的遊標等等皆然。需要這類狀態的伺服器必須自行簽發明確的 handle，並以一般工具參數的形式交回給模型；而既然已無協定層級的工作階段，自然也沒有會過期或因重連而遺失的東西——模型上下文裡的過期引用，那是模型自己的問題。

反過來的問題也同樣真實。假設某個工具呼叫回傳一份很大的 JSON 檔案，主機可能在它到達模型之前就把它截斷、摘要，甚至整個丟棄。伺服器以為自己送出了資料，模型卻可能從未見過。這就是為什麼良好的 MCP 設計要把每一個工具結果都當成獨立完整的訊息：它應該自帶足夠的上下文，讓別人單獨看也能理解，而不是依賴模型記得先前某次呼叫。如果工具需要引用之前的工作，就應該接受一個明確的識別碼作為引數，而不是假設伺服器「記得」。

實務上，這代表你要刻意決定狀態放在哪裡。放在伺服器上的狀態維護成本低，但跨重連很脆弱，而且從模型那邊很難稽核。放在模型上下文裡的狀態透明，但很耗 token，而且容易被截斷弄丟。以引數明確傳遞的狀態最誠實：模型看得到自己正在告訴伺服器什麼，伺服器也可以驗證。很多生產環境的伺服器最後都採混合做法：用工作階段範圍的快取來提升效能，同時在每個工具簽章裡保留明確的識別碼，讓模型在工作階段遺失時總能重新建立上下文。

最後要記住，主機才是最終的裁決者。它決定哪些訊息會到達模型、什麼時候開新工作階段、要不要跨工作階段儲存任何東西。如果伺服器假設模型「看過」它送出的所有東西，早晚會出錯。設計工具時讓它們從冷啟動的上下文呼叫也安全——所有必要的輸入都明確列出——你就能避開最常見的那一類「測試時好好的、上線就掛掉」的錯誤。

## Key Takeaway

Server-side session state and model-side context are two separate memories with different lifetimes, so every tool result must be self-contained and every tool call must pass its context explicitly.

## Related Concepts
- Statelessness and session identity
- Context window management

## Diagram
```mermaid
flowchart TD
    A[Host Context Window] --> B[Client Sends Request]
    B --> C[Server Session Memory]
    C --> D[Tool Result Returned]
    D --> E[Host Filters Result]
    E --> A
    C --> F[Session Expires or Restart]
    F --> G[Server Memory Lost]
    E --> H[Model Never Sees Data]
    A --> I[Model Keeps Stale References]
```
