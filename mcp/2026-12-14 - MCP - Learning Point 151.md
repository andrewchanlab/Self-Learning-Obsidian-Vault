---
title: "2026-12-14 - MCP - Learning Point 151"
tags:
  - learning
  - mcp
created: 2026-12-14
---

# The Server's View of Time: Clocks, Deadlines, and Relative Ordering

## English

Every tool call carries at least three different notions of time, and confusing them is a classic source of subtle bugs. The first is wall-clock time on the server: what a timestamp returned in a tool result actually means, and in which timezone or offset. The second is monotonic time, the kind that never jumps backward and is what you should use to measure durations — a laptop that sleeps and wakes, or an NTP correction, can move wall-clock time by minutes while monotonic time keeps counting sensibly. The third is the model's notion of time, which is essentially none: the model sees a conversation as an ordered sequence of messages, not a timeline, and it cannot tell whether two tool calls happened a second or an hour apart unless you tell it.

This matters because a server that returns raw timestamps is quietly asking the model to reason about a clock it does not have. A tool that says a file was modified at 14:03:22 is nearly useless to a model that does not know what time it is now; a tool that says the file was modified 40 seconds ago, or before the last backup, is far easier to reason about. The general principle is to express time relative to something the model can anchor on — the current request, a previous tool result, or the session start — rather than in absolute terms the model must reconstruct.

Deadlines are the other half of the problem. When a host imposes a timeout on a tool call, the server does not automatically learn about it; the request simply stops being waited on. A well-behaved server therefore treats its own work as cancellable and checks for cancellation between steps rather than only at the beginning. Long-running operations should record enough state that a retried or resumed call can pick up where the abandoned one left off, because a timed-out call is not the same as a call that never happened — the side effects may already be in flight.

Ordering is a related trap. Two calls that arrive close together may execute concurrently inside the server, and if they touch shared state the results can be interleaved in ways neither the model nor the user expects. If your tool surface has operations that must happen in a particular order, encode that dependency in the schema and the descriptions, or make the operations idempotent enough that ordering does not matter. Relying on the model to call things in the right order is a bet on its planning, not a guarantee from the protocol.

Finally, remember that the model's sense of 'now' is frozen at the moment its context was assembled. A conversation that spans a long session can drift: the model may believe it is still morning when hours have passed. Servers that care about freshness should return explicit freshness metadata — when the data was captured, how stale it might be — instead of assuming the model tracks the passage of time. Treat the model as a reader with no watch and design your time-related outputs accordingly.

## 中文

每一次工具呼叫，其實同時帶著至少三種不同的「時間」概念；把它們混為一談，是許多隱微錯誤的經典來源。第一種是伺服器上的牆鐘時間（wall-clock time）：工具結果裡回傳的時間戳記到底代表什麼，又是哪個時區或偏移量。第二種是單調時間（monotonic time），它永遠不會倒退，你應該用它來量度時距——手提電腦休眠再喚醒，或者 NTP 校正，都可能令牆鐘時間跳動幾分鐘，但單調時間仍然合理地持續累加。第三種是模型對時間的概念，而它基本上等於「沒有」：模型把對話看成一連串有次序的訊息，而不是一條時間線；除非你告訴它，否則它分不清兩次工具呼叫是相隔一秒還是一小時。

這件事之所以重要，是因為一個直接回傳原始時間戳記的伺服器，等於暗中要求模型去推理一個它根本沒有的時鐘。工具說某個檔案在 14:03:22 被修改，對一個不知道自己現在幾點的模型來說幾乎毫無用處；工具說該檔案在 40 秒前被修改，或者在最後一次備份之前被修改，模型就容易推理得多。通則是把時間表達成相對於某個模型可以錨定的東西——本次請求、先前的工具結果，或者工作階段開始時間——而不是要模型自行重建的絕對時間。

截止時間（deadline）是問題的另一半。當主機（host）對工具呼叫施加逾時限制，伺服器不會自動得知；請求只是不再被等待而已。因此，行為良好的伺服器會把自己的工作視為可取消，並且在每個步驟之間檢查是否已被取消，而不是只在開始時檢查一次。長時間執行的操作應該記錄足夠的狀態，令重試或續跑的呼叫可以接續被放棄的那一次——因為逾時的呼叫並不等於從未發生的呼叫，副作用可能已經在途中。

次序是另一個陷阱。兩次幾乎同時到達的呼叫，可能在伺服器內部並行執行；如果它們觸及共用狀態，結果交錯的方式可能既非模型、也非使用者所預期。如果你的工具表面（tool surface）有必須依特定次序發生的操作，就把這個依賴寫進結構描述（schema）和描述文字裡，或者把操作做得足夠冪等（idempotent），令次序變得無關緊要。指望模型自己按正確次序呼叫，是在賭它的規劃能力，而不是協議給你的保證。

最後要記住，模型的「現在」凍結在它的上下文被組裝的那一刻。橫跨長時間工作階段的對話會漂移：明明已過了數小時，模型仍可能以為還是早上。關心資料新鮮度的伺服器，應該回傳明確的新鮮度中繼資料——資料何時擷取、可能有多舊——而不是假設模型會追蹤時間流逝。把模型當成一個沒有手錶的讀者，並據此設計你所有與時間相關的輸出。

## Key Takeaway

Express time relative to anchors the model can see, and never assume the model shares your clock.

## Related Concepts
- Cancellation and Abandonment
- Concurrency Inside a Server

## Diagram
```mermaid
flowchart TD
    A[Tool Call Arrives] --> B[Read Wall Clock]
    A --> C[Read Monotonic Clock]
    B --> D[Return Relative Time Anchored To Request]
    C --> E[Measure Durations Safely]
    D --> F[Model Reasons About Ordering]
    E --> G[Check Cancellation Between Steps]
    G --> H[Save State For Resume]
```
