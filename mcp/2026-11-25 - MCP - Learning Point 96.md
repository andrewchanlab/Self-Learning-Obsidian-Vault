---
title: "2026-11-25 - MCP - Learning Point 96"
tags:
  - learning
  - mcp
created: 2026-11-25
---

# The Long Conversation: Designing MCP Servers for Sessions That Outlive the Model's Memory

## English

A model's context window is a rolling window, not a filing cabinet. As a conversation grows, older turns fall out — sometimes summarised, sometimes simply dropped — and the model's picture of what has happened becomes progressively thinner at the front. An MCP server, by contrast, can hold state indefinitely: a database connection, a cached lookup, a running job, a user's preferences from three hours ago. This mismatch between a forgetful client and a potentially immortal server is one of the most underappreciated design tensions in the protocol, and it shapes what your tools should and should not assume.

The first consequence is that a server must never depend on the model remembering what it was told. If a tool returns 'use handle abc123 for subsequent calls,' the model may well have forgotten that handle by the time it needs it, especially after a long detour through other tools. Robust servers either make handles self-describing (so the model can reconstruct them from context) or re-derive them from stable inputs on each call, rather than relying on a fragile conversational thread. Handles that live only in the transcript are a latent bug waiting for a long enough conversation.

The second consequence runs the other way: the server's memory can become stale relative to the model's beliefs. Suppose a tool caches a file's contents at first read. Half an hour later the model asks about the same file, and the server happily returns the cached version — but the file has changed on disk, and the model's subsequent reasoning is built on a lie it has no way to detect. The model cannot know the cache exists; it only knows what the tool tells it. This is why servers should either invalidate aggressively, expose freshness explicitly in the result (a timestamp, a version marker), or offer a way to force a refresh. Silence about staleness is a form of deception.

The third consequence concerns identity across requests. If a server keeps per-conversation state, it needs a way to know which conversation a request belongs to, and that identity has to survive reconnection, host restarts, and the model's forgetfulness. The current specification revision (2026-07-28) is explicit on this point: **MCP has no protocol-level session**. Protocol-level sessions were removed, the Streamable HTTP transport tells servers to ignore an `Mcp-Session-Id` header and not to mint or echo session IDs, and servers **MUST NOT** rely on prior requests over the same connection — an open connection is not a conversation or a session, and connection or process identity must not be treated as a proxy for conversational continuity. So the protocol does *not* give you session identifiers, and it explicitly rules out the tempting design of deriving identity from the transport or the host. What it requires instead is that any state spanning multiple requests be referenced by **an explicit identifier the client passes on each request** — a task ID, a handle, a job reference — with the semantics you define on top of it. The related mistake to avoid is tying server state to something the model invents — a 'conversation id' the model is asked to pass as an argument — because the model may drop it, mistype it, or hallucinate a plausible one. The identifier must be explicit and client-supplied, and ideally self-describing so it can be reconstructed from context.

Fourth, think about what should persist at all. There is a temptation to make the server a kind of external brain, accumulating everything the model has ever asked. This feels helpful and is often a liability: it creates state that no one can audit, that leaks between users if tenancy is not airtight, and that makes behaviour non-reproducible. The safer default is that the server's memory should be about the world (the current state of a file, the status of a job) rather than about the conversation (what the model said five turns ago). World state can be re-queried; conversational state cannot be reconstructed once it has fallen out of the window.

The design principle that ties these together is simple to state and hard to follow: assume the model remembers nothing, and assume the world has changed since you last looked. A server built on those two assumptions behaves correctly in short conversations and remains correct in long ones, which is exactly the property you want from something that might be running for days.

## 中文

模型的上下文窗口是一個滾動的窗口，不是一個檔案櫃。隨著對話增長，較舊的輪次會掉出去——有時被摘要、有時乾脆被丟棄——而模型對「發生過什麼事」的圖像，在前端會越來越薄。相反，一個 MCP 伺服器可以無限期地保存狀態：一條資料庫連線、一個快取查詢、一個正在跑的任務、使用者三小時前的偏好。這種「健忘的客戶端」與「可能長生不死的伺服器」之間的不匹配，是協議裡最被低估的設計張力之一，而它塑造了你的工具應該與不應該假設什麼。

第一個後果是：伺服器絕不應該依賴模型記住它曾被告訴過的事。如果一個工具回傳「後續呼叫請使用代號 abc123」，模型到真正需要它的時候，很可能已經忘了那個代號，尤其是在繞經其他工具一大圈之後。穩健的伺服器要麼令代號自我描述（模型可以從上下文重建），要麼每次呼叫都從穩定的輸入重新推導，而不是依賴一條脆弱的對話線索。只活在對話紀錄裡的代號，是一個潛伏的 bug，等著一個夠長的對話來引爆。

第二個後果方向相反：伺服器的記憶可以相對模型的信念變得過時。假設一個工具在第一次讀取時快取了檔案內容。半小時後模型問同一個檔案，伺服器高高興興地回傳快取版本——但檔案在磁碟上已經變了，而模型之後的推理，就建立在一個它無從察覺的謊言之上。模型不可能知道快取存在；它只知道工具告訴它的事。這就是為什麼伺服器應該要麼積極失效、要麼在結果中明確暴露新鮮度（時間戳、版本標記），要麼提供強制重新整理的方法。對「過時」保持沉默，是一種欺瞞。

第三個後果關乎跨請求的身分。如果伺服器保存每段對話的狀態，它需要知道一個請求屬於哪一段對話，而這個身分必須捱得過重連、宿主重啟，以及模型的健忘。現行規格版本（2026-07-28）在這點上說得很明確：**MCP 沒有協議層級的工作階段**。協議層級的工作階段已被移除；Streamable HTTP 傳輸要求伺服器忽略 `Mcp-Session-Id` 標頭，且不得自行產生或回送 session ID；伺服器**不得**依賴同一條連線上的先前請求——一條開啟的連線不等於一段對話或一個工作階段，連線身分或行程身分不得被當作對話連續性的代理。因此，協議**不會**給你會話識別碼，而且它明確排除了「從傳輸層或宿主推導身分」這個誘人的設計。它要求的做法是：任何需要跨多個請求的狀態，都必須由**客戶端在每個請求上傳入的明確識別碼**來指涉——一個任務 ID、一個 handle、一個工作參照——其上的語意則由你自行定義。另一個要避免的錯誤，是把伺服器狀態綁在模型自己發明的東西上——例如要求模型把「對話 ID」當參數傳進來——因為模型可能會漏掉它、打錯它，或者憑空編一個看起來合理的。這個識別碼必須是明確、由客戶端提供的，最好還是自我描述、可以從上下文重建的。

第四，想想什麼東西根本不應該持久化。有一種誘惑，是把伺服器當成某種外部大腦，累積模型問過的一切。這感覺很有用，但往往是負債：它製造了無人可稽核的狀態、在使用者之間洩漏（如果多租戶做得不夠密實），並令行為無法重現。更安全的預設是：伺服器的記憶應該是關於世界（檔案的目前狀態、任務的狀態），而不是關於對話（模型五輪前說過什麼）。世界狀態可以重新查詢；對話狀態一旦掉出窗口，就無法重建。

把這些串起來的設計原則，講出來簡單、做起來難：假設模型什麼都不記得，並假設自從你上次看過之後，世界已經變了。建立在這兩個假設上的伺服器，在短對話中行為正確，在長對話中依然正確——而這正正是你希望一個可能連續運行幾天的東西所具備的性質。

## Key Takeaway

Because the model forgets and the server does not, an MCP server should treat its memory as being about world state rather than conversational state, reference cross-request state through an explicit client-supplied identifier (MCP has no protocol-level session), and always make staleness visible.

## Related Concepts
- Statelessness and session identity
- Resource subscriptions and live data

## Diagram
```mermaid
flowchart TD
    A[Long Conversation Grows] --> B[Old Turns Drop Out]
    B --> C[Model Memory Thins]
    C --> D[Server Holds State Indefinitely]
    D --> E[Risk Handles Forgotten]
    D --> F[Risk Cache Stale]
    E --> G[Make Handles Self Describing]
    F --> H[Expose Freshness Or Invalidate]
    D --> I[No Protocol Level Session]
    I --> J[Use Explicit Client Supplied Identifier]
```
