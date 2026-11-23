---
title: "2026-11-20 - MCP - Learning Point 81"
tags:
  - learning
  - mcp
created: 2026-11-20
---

# The Server's Memory Is Not the Model's Memory: Designing for a Conversation That Forgets

## English

A common mistake when building MCP servers is to assume the model remembers what happened earlier in the session. It does, in a limited sense — the conversation history is in its context — but that history is a lossy, truncated, and re-summarised record, not a reliable log. Hosts compact long conversations, drop old tool results, and re-order or summarise turns when the context window fills. From the server's perspective, the model is an amnesiac client that occasionally remembers fragments. Designing tools as if the model has durable memory leads to servers that are subtly unusable after the conversation grows long.

The classic symptom is a two-step tool pair: `begin_upload` returns a handle, and `finish_upload` takes that handle. Early in a conversation this works perfectly. Forty turns later, the handle has been compacted out of context, and the model either invents a plausible-looking handle or asks the user for one. The server has done nothing wrong, but the workflow is broken. The fix is to make the handle recoverable from the server side: a `list_pending_uploads` tool, or a `finish_upload` that accepts a natural identifier (a filename, a session label) instead of an opaque token. Opaque state that only the model can carry is fragile state.

There is a symmetric problem on the server side. Servers sometimes try to be helpful by remembering the last thing the model asked and assuming continuity — "the user is probably still talking about the same document." This works until the model switches topics, or a second user shares the same server instance, or the host reconnects and the model's context is rebuilt from a summary. Implicit server-side state that assumes a stable conversational thread is a latent bug. Prefer explicit identifiers passed as arguments, and make the server's state keyed on those identifiers rather than on an implicit "current" pointer.

The deeper point is that the model's working memory and the server's storage are two different things with two different lifetimes, and confusing them creates bugs in both directions. The model's memory is short, fuzzy, and controlled by the host; the server's is long, exact, and controlled by you. Good designs use the server's memory as the durable record and the model's memory only as a cache. When the model forgets, the server should be able to remind it cheaply — a list tool, a status tool, a search over the server's own history — rather than requiring the model to have remembered.

Practically, this means every multi-step workflow needs a recovery path. Ask: if the model forgets everything except the tool descriptions, can it still complete the task? If the answer is no, add a discovery tool. Ask: if two conversations interleave on the same server, do they interfere? If the answer is yes, key state on explicit identifiers. These questions feel paranoid until the first time a long conversation silently loses a handle and the user reports that "the assistant keeps asking me to re-upload the same file." Designing for a forgetful client is not pessimism; it is matching the architecture to the reality of how context windows actually behave.

## 中文

建構 MCP 伺服器時一個常見錯誤，是假設模型記得這次 session 早前發生過什麼。某程度上它記得——對話歷史就在它的 context 裡——但那段歷史是一份有損、被截斷、被重新摘要的紀錄，而不是可靠的日誌。當 context window 填滿時，host 會壓縮長對話、丟棄舊的工具結果、重排或摘要對話輪次。從伺服器的角度看，模型是一個偶爾記得片段的失憶客戶端。把工具設計成假設模型有持久記憶，會令伺服器在對話變長之後微妙地不可用。

典型症狀是一對兩步式工具：`begin_upload` 回傳一個 handle，`finish_upload` 接收那個 handle。對話早期這運作完美。四十輪之後，handle 已被壓縮出 context，模型要麼憑空發明一個看起來合理的 handle，要麼向使用者索取一個。伺服器什麼都沒做錯，但工作流程壞了。修法是讓 handle 可以從伺服器端取回：一個 `list_pending_uploads` 工具，或者一個接受自然識別碼（檔名、session 標籤）而非不透明 token 的 `finish_upload`。只有模型才能攜帶的不透明狀態，是脆弱的狀態。

伺服器端有一個對稱的問題。伺服器有時會想幫忙，記住模型上次問的東西，並假設連續性——「使用者大概還在講同一份檔案」。這一直有效，直到模型轉換話題，或者第二個使用者共用同一個伺服器例項，或者 host 重新連線而模型的 context 從摘要重建。假設對話執行緒穩定的隱含伺服器端狀態，是一個潛伏的 bug。較好做法是以引數傳遞明確識別碼，並讓伺服器狀態以那些識別碼為鍵，而不是以一個隱含的「當前」指標為鍵。

更深一層的重點是：模型的工作記憶和伺服器的儲存是兩樣壽命不同的東西，把兩者混淆會在兩個方向上製造 bug。模型的記憶短、模糊、由 host 控制；伺服器的記憶長、精確、由你控制。好的設計把伺服器的記憶當成持久紀錄，把模型的記憶只當成快取。當模型忘記時，伺服器應該能夠便宜地提醒它——一個列表工具、一個狀態工具、一次對伺服器自身歷史的搜尋——而不是要求模型必須記得。

實際而言，這意味著每一個多步工作流程都需要一條復原路徑。問一句：如果模型除了工具描述之外什麼都忘掉，它還能否完成任務？如果答案是否，就加一個探索工具。再問：如果兩段對話在同一個伺服器上交錯，它們會互相干擾嗎？如果答案是會，就以明確識別碼作為狀態的鍵。這些問題聽起來像偏執，直到第一次有長對話靜靜地丟失了一個 handle，而使用者回報「助理一直叫我重新上傳同一個檔案」。為一個會遺忘的客戶端設計不是悲觀主義，而是讓架構符合 context window 真實的行為。

## Key Takeaway

The model's working memory is short, lossy, and host-controlled while the server's storage is durable and yours, so every multi-step workflow needs a recovery path that does not depend on the model having remembered.

## Related Concepts
- MCP and the Limits of Model Memory: What Persists Across Sessions
- Statelessness and Session Identity: Who Is the Server Actually Talking To?

## Diagram
```mermaid
flowchart TD
    A[Model calls begin_upload] --> B[Server returns opaque handle]
    B --> C[Model holds handle in context]
    C --> D[Conversation grows long]
    D --> E[Host compacts history]
    E --> F[Handle lost from context]
    F --> G[Model invents or asks for handle]
    G --> H[Workflow breaks]
    B --> I[Server keeps recoverable state]
    I --> J[list_pending_uploads or natural id]
    J --> K[Model recovers handle]
    K --> L[Workflow survives]
```
