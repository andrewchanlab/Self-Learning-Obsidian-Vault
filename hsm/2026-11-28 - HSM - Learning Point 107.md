---
title: "2026-11-28 - HSM - Learning Point 107"
tags:
  - learning
  - hsm
created: 2026-11-28
---

# The HSM as an Impedance Mismatch: Synchronous Vaults in Asynchronous Systems

## English

Most modern application architectures are built to be non-blocking: event loops, coroutines, reactive streams, and message queues all assume that a unit of work can be suspended cheaply and resumed later. An HSM, by contrast, is fundamentally a synchronous, call-and-wait device. When you call a PKCS#11 function such as C_Sign, the calling thread blocks until the vault returns. There is no callback, no future, no promise. This mismatch is not a bug in either side; it is a consequence of the HSM being a shared, stateful, hardware resource behind a serialising interface. Threads park on a mutex or a socket read, and the operating system scheduler decides when they wake up.

The practical consequence is that HSM latency, which might be a few hundred microseconds to a few milliseconds per operation, gets amplified by whatever concurrency model sits above it. In a thread-per-request server, that is fine: each blocked thread costs a stack. In a single-threaded event loop, blocking on the HSM stalls every other request behind it. Teams therefore wrap HSM calls in a thread pool, which introduces its own queue, its own backpressure, and its own failure mode: when the pool saturates, requests pile up in a buffer that has nothing to do with the vault's own capacity.

A subtler point is that the HSM's session model is itself stateful and not freely shareable. A PKCS#11 session is bound to a slot and a login state, and most client libraries serialise access to a session or require careful per-thread session handling. This means the natural unit of concurrency in your application (the request) does not map cleanly onto the natural unit of concurrency in the HSM (the session). You end up building a session pool, and a session pool is a queue with extra steps.

The design lesson is to treat the HSM as a bounded, synchronous dependency and to place it behind a boundary that matches its nature. That usually means an explicit worker pool with a fixed size, a queue with a defined depth, and a timeout on every call. It also means measuring the queue, not just the vault, because the vault may be healthy while the queue in front of it is the actual bottleneck. If your system is asynchronous everywhere else, the HSM boundary is where you deliberately become synchronous, and you should make that transition visible in the code and in the metrics.

Finally, beware of the temptation to hide the mismatch behind a generic async wrapper. An async facade over a blocking call does not make the call non-blocking; it only moves the blocking somewhere less obvious. The honest approach is to name the boundary, size it, monitor it, and accept that the vault imposes a rhythm on your system that your architecture must accommodate rather than pretend away.

## 中文

大部分現代應用架構都建立在非阻塞的前提上：事件迴圈、協程、反應式串流、訊息佇列，全都假設一個工作單位可以便宜地暫停、稍後恢復。相比之下，HSM 本質上是一個同步的、呼叫後等待的裝置。當你呼叫 C_Sign 這類 PKCS#11 函式時，呼叫的執行緒會一直阻塞，直到金庫回應為止。沒有回呼、沒有 future、沒有 promise。這種不匹配不是任何一方的缺陷，而是 HSM 作為一個共享、有狀態、位於序列化介面之後的硬件資源所帶來的必然結果。執行緒會停在互斥鎖或 socket 讀取上，由作業系統排程器決定何時喚醒它。

實際後果是：HSM 的延遲（每次操作可能由數百微秒到數毫秒）會被它上方的併發模型放大。在「每請求一執行緒」的伺服器裡問題不大，因為每個被阻塞的執行緒只花費一個堆疊。但在單執行緒事件迴圈裡，阻塞在 HSM 上會令後面所有請求一起停擺。因此團隊通常把 HSM 呼叫包進執行緒池，但這又引入自己的佇列、自己的背壓、自己的失效模式：當執行緒池飽和時，請求會堆積在一個與金庫本身容量無關的緩衝區裡。

更微妙的是，HSM 的會話模型本身是有狀態的，而且不能隨意共享。一個 PKCS#11 會話綁定到某個 slot 與某個登入狀態，多數用戶端程式庫會序列化對同一會話的存取，或要求每個執行緒小心處理自己的會話。這意味著應用程式自然的併發單位（請求）無法乾淨地對應到 HSM 自然的併發單位（會話）。你最終要建立一個會話池，而會話池說穿了就是一個多了幾層包裝的佇列。

設計上的教訓是：把 HSM 視為一個有界、同步的依賴，並把它放在符合其本質的邊界之後。這通常意味著一個固定大小的明確工作池、一個有定義深度的佇列，以及每次呼叫都設逾時。同時你也要量測佇列，而不只是量測金庫，因為金庫可能健康，而它前面的佇列才是真正的瓶頸。如果你的系統在其他地方都是異步的，HSM 邊界就是你刻意選擇變成同步的地方，而你應該讓這個轉換在程式碼與指標中都清晰可見。

最後，要小心把這種不匹配藏在通用異步包裝器背後的誘惑。在阻塞呼叫外面套一層異步外觀，並不會讓呼叫變成非阻塞，只是把阻塞搬到較不明顯的地方。誠實的做法是：為邊界命名、為它設定大小、監控它，並接受金庫會為你的系統加上一種節奏，而架構應該遷就這種節奏，而不是假裝它不存在。

## Key Takeaway

An HSM is a synchronous, stateful, serialising dependency; wrap it in an explicitly sized worker and session pool with timeouts, and measure the queue rather than pretending an async facade makes it non-blocking.

## Related Concepts
- The HSM as a Shared Bottleneck: Queues, Sessions, and Backpressure
- The HSM as a Stateful Session Host: Login States, Handles, and What Happens When You Forget to Log Out

## Diagram
```mermaid
flowchart TD
    A[Application Request] --> B[Call HSM Function]
    B --> C[Thread Blocks Waiting]
    C --> D[HSM Session Serialises]
    D --> E[Vault Returns Result]
    E --> F[Thread Resumes]
    F --> G[Response Sent]
    C --> H[Thread Pool Wrapper]
    H --> D
```
