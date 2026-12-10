---
title: "2026-12-08 - MCP - Learning Point 133"
tags:
  - learning
  - mcp
created: 2026-12-08
---

# The Retry Safety Spectrum: Classifying Tools by What a Second Call Costs

## English

Not every tool call is equally safe to repeat, and the difference is not binary. Consider a tool that reads a file: calling it twice costs a little latency and returns the same bytes, so retrying is free. Now consider a tool that appends a row to a ledger: calling it twice writes two rows, and the second row is a lie about how many events actually happened. Between those extremes sits a wide middle ground. A tool that sends an email is not idempotent, but a tool that sets a record's status to 'approved' is idempotent even though it mutates state, because the final state is the same whether you call it once or five times. A tool that increments a counter is the worst case: every call changes the answer, so a retry silently corrupts the data.

The practical lesson is that retry safety is a property of the operation, not of the transport. The protocol can deliver a message reliably or not, but it cannot tell you whether replaying that message is harmless. That decision lives in the tool's design. A well-designed server makes the classification explicit: it documents which tools are pure reads, which are idempotent writes, and which are one-shot effects that must never be repeated. When a tool cannot be made idempotent, the server can offer a way to make it so — for example, by accepting a caller-supplied request identifier and deduplicating on it, so that a second call with the same identifier returns the first call's result instead of doing the work again.

Why does this matter so much in an agentic setting? Because the model does not always know whether its previous call succeeded. A timeout, a dropped connection, or a truncated response all look the same from the model's side: it asked, and it did not clearly hear back. The natural human response is to try again. If the tool is a read, that is fine. If the tool is a payment, that is a double charge. The model has no intuition for this distinction unless the tool surface teaches it.

A useful mental model is to imagine each tool carrying a label that says what a second identical call costs. Free: the answer is the same and nothing changed. Cheap: something changed but converged to the same state. Expensive: something changed and the change compounds. Forbidden: a second call is a new event, not a repeat. Designers who label their tools this way, and who expose the labelling in the description the model reads, make retries safe by construction rather than by luck.

There is also a subtler point about partial failure. A tool that writes three records and then fails on the fourth leaves the world in a state that neither the model nor the user expected. From the model's perspective the call failed; from the world's perspective it half-succeeded. The retry question then becomes: do I redo the first three, skip them, or start over? A server that returns a structured account of what it did before failing gives the model enough information to answer that question honestly, instead of guessing and hoping.

## 中文

並非每一次工具呼叫都同樣適合重複執行，而當中的差別也不是非黑即白。設想一個讀取檔案的工貝：呼叫兩次只多花一點延遲，回傳的位元組完全相同，所以重試是免費的。再設想一個在帳簿尾端追加一行的工具：呼叫兩次就寫入兩行，而第二行是關於「實際發生了多少事件」的謊言。在這兩個極端之間，存在一大片廣闊的中間地帶。一個寄送電郵的工具並非冪等（idempotent，即重複執行結果相同），但一個把紀錄狀態設為「已批准」的工具雖然會改變狀態，卻是冪等的，因為不論你呼叫一次還是五次，最終狀態都一樣。最糟的情況是遞增計數器的工具：每呼叫一次答案就改變，重試會悄悄汙染資料。

實用的教訓是：重試安全是操作本身的屬性，而不是傳輸層的屬性。協定可以可靠或不可靠地送達訊息，但它無法告訴你重播該訊息是否無害。這個判斷存在於工具的設計裡。設計良好的伺服器會把分類講清楚：哪些工具是純讀取、哪些是冪等寫入、哪些是一次性效果絕不可重複。當工具無法做到冪等時，伺服器可以提供讓它變冪等的方法——例如接受呼叫方提供的請求識別碼，並依此去重，讓同一識別碼的第二次呼叫回傳第一次的結果，而不是重做工作。

為何這在代理式（agentic）情境下如此重要？因為模型並不總是知道自己上一次呼叫是否成功。逾時、連線中斷、回應被截斷，從模型的角度看起來都一樣：它問了，但沒有清楚聽到回覆。人類的自然反應就是再試一次。如果工具是讀取，那沒問題；如果工具是付款，那就是重複扣款。除非工具介面教會它，否則模型對這個差別毫無直覺。

一個有用的心智模型，是想像每個工具都貼著一張標籤，說明「第二次相同呼叫的代價」。免費：答案相同且世界沒變。便宜：有東西變了，但收斂到相同狀態。昂貴：有東西變了，而且變化會累積。禁止：第二次呼叫是全新事件，而非重複。用這種方式標註工具、並把標註寫進模型會讀到的描述裡的設計者，讓重試在結構上安全，而不是靠運氣。

還有一點更微妙：部分失敗。一個工具寫入三筆紀錄、在第四筆失敗，會讓世界處於一個模型與使用者都沒預期的狀態。從模型的角度，呼叫失敗了；從世界的角度，它半成功了。此時重試的問題變成：我該重做前三筆、跳過它們，還是全部重來？一個在失敗前回傳「它做了什麼」的結構化紀錄的伺服器，能給模型足夠資訊誠實回答這問題，而不是靠猜測與祈禱。

## Key Takeaway

Retry safety is a property of each tool's design, not of the protocol, so servers should label every tool by what a second identical call costs.

## Related Concepts
- Idempotency and side effects
- Failure as a first-class result

## Diagram
```mermaid
flowchart TD
    A[Tool Call] --> B[Retry Safety]
    B --> C[Pure Read]
    B --> D[Idempotent Write]
    B --> E[One Shot Effect]
    C --> F[Repeat Free]
    D --> G[Same Final State]
    E --> H[Never Repeat]
    F --> I[Safe Retry]
    G --> I
    H --> J[Request Id Dedup]
```
