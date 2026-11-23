---
title: "2026-11-20 - MCP - Learning Point 80"
tags:
  - learning
  - mcp
created: 2026-11-20
---

# The Same Tool, Two Truths: Reconciling What the Model Believes With What the Server Knows

## English

A subtle and underappreciated property of MCP is that the model and the server hold different, often stale, pictures of the same world. The model's picture comes from three sources: the tool descriptions it obtained from a `tools/list` response after the `initialize` handshake (which negotiates only the protocol version and capabilities), the results of previous calls in this conversation, and its own priors. The server's picture comes from its actual backing state — a database row, a file on disk, a remote service. These two pictures drift apart constantly, and almost every confusing tool failure is a symptom of that drift rather than a bug in either side.

Consider a simple example. A model calls `get_order_status` for order 1234 and receives `pending`. Five minutes and several turns later it calls `cancel_order` for the same order, reasoning that pending orders can be cancelled. Meanwhile the warehouse has shipped the order and the server's state is now `shipped`. The server correctly rejects the cancellation. From the model's perspective this looks arbitrary: it did everything right according to what it was told. The fix is not to make the server more permissive; it is to design tools whose results carry enough state information that the model's picture can be refreshed, and whose errors explicitly say "the world changed since you last looked."

This is why returning the current state in an error is so valuable. A rejection that says `cannot cancel: order is now shipped` lets the model update its belief and explain the outcome to the user. A rejection that says `invalid state transition` leaves the model guessing. The general principle is that tool results are not just answers to questions; they are belief updates for a stochastic reasoner that has no other way to learn what is true right now. Every result should leave the model's picture closer to the server's, or at least not further away.

A related trap is the model treating a cached description as ground truth about capabilities. If a server's `search` tool description says "searches the product catalogue" but the catalogue has since been partitioned and the tool now only searches one shard, the model will confidently answer questions about the whole catalogue and be wrong in a way no single call reveals. Servers that change semantics without changing descriptions are effectively lying to the model, and the lie compounds across every subsequent turn. When semantics change, the description must change, even if the code signature does not.

The practical discipline is to ask, for every tool, "what does the model believe after this call, and is that belief true?" Write results that carry the fresh state, not just a success flag. Write errors that name the current state, not just the violated rule. And when the server's semantics shift, treat the description as part of the change. Reconciling the two truths is not a technical problem you solve once; it is a design habit you apply to every tool you ship.

## 中文

MCP 有一個微妙而常被低估的特性：模型和伺服器對同一個世界，各自持有不同、而且往往已經過時的圖像。模型的圖像來自三個來源：握手時收到的工具描述、這段對話中先前呼叫的結果，以及它自己的先驗知識。伺服器的圖像則來自它真正背後的狀態——一列資料庫紀錄、磁碟上的一個檔案、一個遠端服務。這兩幅圖像會不斷漂移分離，而幾乎每一個令人困惑的工具故障，都是這種漂移的症狀，而不是任何一方的程式錯誤。

舉個簡單例子。模型為訂單 1234 呼叫 `get_order_status`，收到 `pending`。五分鐘和幾輪對話之後，它為同一張訂單呼叫 `cancel_order`，理由是 pending 的訂單應該可以取消。與此同時，倉庫已經出貨，伺服器的狀態現在是 `shipped`。伺服器正確地拒絕了取消。從模型的角度看，這顯得任意：它根據被告知的資訊，每一步都做對了。解決方法不是讓伺服器更寬鬆，而是設計一些工具，其結果攜帶足夠的狀態資訊，讓模型的圖像可以被更新，並且其錯誤明確地說出「自從你上次看之後，世界已經改變了」。

這就是為什麼在錯誤中回傳當前狀態如此有價值。一句 `cannot cancel: order is now shipped` 的拒絕，讓模型可以更新信念，並向使用者解釋結果。一句 `invalid state transition` 的拒絕，則讓模型只能猜。通則就是：工具結果不只是問題的答案，它們是對一個隨機推理者的信念更新，而這個推理者沒有其他方法得知此刻什麼是真的。每一個結果都應該讓模型的圖像更接近伺服器的圖像，至少不要更遠。

另一個相關的陷阱，是模型把快取的描述當成關於能力的事實。如果某個伺服器的 `search` 工具描述寫著「搜尋產品目錄」，但目錄後來被分區了，該工具現在只搜尋一個分片，模型就會自信地回答關於整個目錄的問題，並以一種沒有任何單次呼叫能揭露的方式出錯。那些改變語意卻不改變描述的伺服器，實際上是在對模型說謊，而這個謊言會在之後每一輪對話中複合累積。當語意改變時，描述必須改變，即使程式碼簽名沒有變。

實際的紀律是：對每一個工具問一句「這次呼叫之後，模型相信什麼，而那個信念是真的嗎？」寫出攜帶最新狀態的結果，而不只是一個成功旗標。寫出指名當前狀態的錯誤，而不只是被違反的規則。而當伺服器的語意轉變時，把描述視為改動的一部分。調和這兩種真相不是一次過的技術問題，而是你對每一個出貨工具都要套用的設計習慣。

## Key Takeaway

The model and the server hold separate, drifting pictures of the world, so every tool result and error should carry enough fresh state to pull the model's beliefs back toward the truth.

## Related Concepts
- The Tool Result Contract: What the Model Actually Sees After a Call
- Error Taxonomies: Classifying What Went Wrong So the Model Can React

## Diagram
```mermaid
flowchart TD
    A[Model Belief Stale] --> B[Call Tool]
    B --> C[Server Real State]
    C --> D{State Matches}
    D -->|Yes| E[Result Confirms Belief]
    D -->|No| F[Error With Current State]
    F --> G[Model Updates Belief]
    E --> G
    G --> H[User Explanation Accurate]
```
