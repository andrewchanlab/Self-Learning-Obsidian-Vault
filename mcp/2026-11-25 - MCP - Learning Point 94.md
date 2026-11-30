---
title: "2026-11-25 - MCP - Learning Point 94"
tags:
  - learning
  - mcp
created: 2026-11-25
---

# Cancellation and Abandonment: What Happens to a Tool Call Nobody Wants Anymore

## English

Every protocol that lets one side ask another side to do work eventually has to answer an awkward question: what if the asker changes its mind? In MCP this matters more than in a typical RPC system, because the asker is a model whose attention can shift the instant a user types a new message. Cancellation is **transport-specific** in the current specification revision (2026-07-28). Over **stdio**, the client **MUST** send a `notifications/cancelled` notification — a message that says, in effect, 'forget request with this ID, I no longer care about the answer.' Over **Streamable HTTP**, closing the SSE response stream *is* the cancellation signal, and no `notifications/cancelled` message is required or expected. Moreover, in the current revision `notifications/cancelled` is primarily a **server→client** signal tied to tearing down a `subscriptions/listen` stream: a server **MUST** send it referencing that request ID, and **MUST NOT** send it for any other purpose. Crucially, it is a notification, not a request: there is no reply. That asymmetry is the whole story. The client is telling the server 'I am no longer listening,' which is a statement about the client, not a command to the server.

This distinction has real consequences. A server that receives a cancellation for a tool that reads a file can simply stop and free the resources. A server that receives a cancellation halfway through charging a credit card cannot un-charge it. The specification is stronger than 'no guarantee that the work stopped': a server that receives a cancellation notification **SHOULD** stop processing the request, free associated resources, and **not** send a response for it; only in enumerated cases — an unknown request, processing already completed, or a request that cannot be cancelled — **MAY** it ignore the notification. The client **SHOULD** ignore any response to a cancelled request that arrives afterwards. Even so, the protocol cannot give you atomicity across a side effect that has already escaped into the world. Good server design therefore separates the cheap, interruptible part of a tool (fetching, parsing, formatting) from the expensive, irreversible part (writing, sending, committing), and checks for cancellation between the two. If the cancellation arrives before the commit point, you abort cleanly. If it arrives after, you finish and report what happened, because a half-finished side effect is worse than a completed one nobody asked for.

There is also a subtler failure mode on the client side: the orphaned result. Suppose the model cancels a long-running search because the user asked something else, but the server finishes anyway and sends a result. The client must be prepared to receive responses for request IDs it no longer tracks, and it must drop them silently rather than surfacing them as if they were fresh answers. This is why mature hosts keep a small 'recently cancelled' table rather than deleting the ID outright — otherwise a late response looks like a protocol violation when it is really just a race.

Finally, think about what cancellation means for the model's own reasoning. When a tool call is abandoned, the model's context may already contain a partial plan that assumed the result would arrive. The host has to decide whether to tell the model 'that call was cancelled' or to say nothing. Saying nothing risks the model hallucinating a result it never saw; saying something costs a turn but keeps the transcript honest. The protocol does not decide this for you — it only carries the signal. The design judgement about how to narrate abandonment back into the conversation is yours.

The practical takeaway is that cancellation is a courtesy, not a contract. Treat it as a hint that lets well-behaved servers save work, and design every tool so that being interrupted at an arbitrary moment leaves the world in a state you can describe truthfully.

## 中文

任何一個協議，只要容許一方要求另一方做事，遲早都要回答一個尷尬的問題：如果提出要求的一方改變主意怎麼辦？在 MCP 裡面，這件事比一般 RPC 系統更加重要，因為提出要求的是模型，而模型的注意力可以隨著使用者打一句新訊息就瞬間轉移。在目前的規格版本（2026-07-28）中，取消是**依傳輸層而異**的。在 **stdio** 上，客戶端**必須**送出 `notifications/cancelled` 通知——即一句「忘記這個 ID 的請求吧，我不再關心答案了」。在 **Streamable HTTP** 上，關閉 SSE 回應串流*本身就是*取消訊號，不需要也不預期有 `notifications/cancelled` 訊息。此外，在現行版本中 `notifications/cancelled` 主要是**伺服器→客戶端**的訊號，用於拆除 `subscriptions/listen` 串流：伺服器**必須**送出一則引用該請求 ID 的 `notifications/cancelled`，並且**不得**用於其他任何目的。關鍵是：它是通知，不是請求；沒有回覆。這個不對稱就是整個故事的核心。客戶端其實是在講「我不再聽了」，這是關於客戶端自己的陳述，而不是對伺服器的命令。

這個區別有實質後果。一個伺服器收到取消通知，如果那個工具只是讀檔案，它可以乾脆停下、釋放資源。但如果伺服器正在扣信用卡，扣到一半收到取消，它不可能「反扣」。規格的要求比「不保證工作真的停了」還要強：收到取消通知的伺服器**應該**停止處理該請求、釋放相關資源，並且**不**送出該請求的回應；只有在列舉的情況——未知的請求、處理早已完成、或該請求無法取消——**才可**忽略這個通知。客戶端則**應該**忽略任何在被取消之後才送達的回應。即便如此，協議仍無法為一個已經逃逸到現實世界的副作用提供原子性。所以良好的伺服器設計，會把工具裡便宜、可中斷的部分（抓取、解析、格式化）與昂貴、不可逆的部分（寫入、發送、提交）分開，並在兩者之間檢查有沒有取消。若取消在提交點之前到達，就乾淨地中止；若在之後到達，就完成並如實報告發生了什麼，因為一個做了一半的副作用，比一個沒人要求但已完成的副作用更糟。

客戶端那邊還有一個更細微的失敗模式：被遺棄的結果。假設模型因為使用者問了別的東西，取消了一個長時間的搜尋，但伺服器最終還是完成了，並送來結果。客戶端必須準備好接收那些它已經不再追蹤的請求 ID 的回應，並且要靜靜地丟棄，而不是當成新鮮答案呈現出來。這就是為什麼成熟的宿主會保留一個小小的「最近取消」表，而不是直接把 ID 刪掉——否則一個遲來的回應看起來像協議違規，但其實只是競爭條件。

最後，想想取消對模型自身推理的意義。當一個工具呼叫被放棄，模型的上下文裡面可能已經有一個假設「結果會到」的部分計劃。宿主必須決定：是告訴模型「那個呼叫被取消了」，還是什麼都不說。不說，模型可能會憑空編造一個它從未見過的結果；說出來，要多花一輪，但讓對話紀錄保持誠實。協議不替你決定這件事——它只負責傳遞訊號。如何把「放棄」這件事敘述回對話裡面，是你的設計判斷。

實務上的結論是：取消是一種禮貌，不是一份合約。把它當成一個提示，讓行為良好的伺服器可以省下工作；並且把每一個工具設計成：在任何一刻被打斷，世界都仍然處於一個你能夠如實描述的狀態。

## Key Takeaway

Cancellation in MCP is transport-specific and one-way: over stdio the client sends `notifications/cancelled`, over Streamable HTTP closing the SSE stream is the signal. Servers should stop work and not respond, and clients must be prepared to discard late results — so place irreversible side effects after a cancellation checkpoint.

## Related Concepts
- Idempotency and side effects
- Progress tokens and long-running tool calls

## Diagram
```mermaid
flowchart TD
    A[Client sends request] --> B[Server starts tool work]
    B --> C{Cancellation signal received}
    C -->|before commit| D[Abort cleanly]
    C -->|after commit| E[Finish and report]
    B --> F[Server finishes anyway]
    F --> G[Client drops orphaned result]
    D --> H[Resources freed]
    E --> H
```
