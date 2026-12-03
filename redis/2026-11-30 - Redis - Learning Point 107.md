---
title: "2026-11-30 - Redis - Learning Point 107"
tags:
  - learning
  - redis
created: 2026-11-30
---

# The Cost of a Command in Flight: Buffers, Client Output Limits, and the Slow Consumer

## English

Every connected client has two buffers on the server side: an input buffer (query buffer) that accumulates bytes until a complete command is parsed, and an output buffer that holds replies waiting to be written to the socket. Both are invisible in normal operation but become decisive under pressure. The input buffer grows if a client sends a huge command — say, a single SET with a 500 MB value, or a pipeline of thousands of commands arriving in one burst — because Redis must read the whole thing before it can execute or reject it. The output buffer grows when the server produces replies faster than the network can drain them, which happens when a client asks for a lot of data and reads slowly.

This is the classic slow consumer problem. Imagine a monitoring script that runs KEYS * or a large LRANGE on a big list, then processes the response byte by byte in a slow language runtime. Redis finishes the command in milliseconds, but the reply sits in the output buffer, and the kernel socket send buffer fills up, and the network is the bottleneck. Meanwhile the client's memory on the server keeps growing. If the client never reads, that memory is never freed, and the server's used_memory climbs for reasons that have nothing to do with your data.

Redis defends against this with client output buffer limits, configured via the client-output-buffer-limit directive. It has three classes: normal (ordinary clients), slave (replicas), and pubsub (pub/sub subscribers). Each class takes a hard limit, a soft limit, and a soft-limit duration. Exceed the hard limit, or stay above the soft limit for the duration, and the server forcibly disconnects the client. The defaults for normal clients are 0 0 0, meaning unlimited — a deliberate choice so ordinary clients are not killed unexpectedly, but also a foot-gun if you have a misbehaving consumer. Pub/sub subscribers default to a finite limit because a subscriber that stops reading is a well-known failure mode: messages pile up in its output buffer forever.

The input side has its own guard: the proto-max-bulk-len setting caps the size of a single bulk string (default 512 MB), and client-query-buffer-limit caps the total input buffer per client (default 1 GB). A client that sends a partial command and then stalls will hold that buffer indefinitely, which is why some deployments lower these limits. You can inspect per-client buffer usage with CLIENT LIST, which reports qbuf (query buffer bytes), qbuf-free, obl (output buffer length), and omem (output buffer memory). Watching omem for a specific client is often how you discover that a subscriber or a slow reader is the real memory culprit.

In practice, the lesson is to treat buffers as part of your capacity plan. If you allow unbounded output buffers, a single slow client can consume gigabytes. If you allow unbounded input buffers, a client sending a giant MULTI or a malformed pipeline can do the same. Setting explicit limits converts a silent memory leak into a loud, diagnosable disconnect — which is almost always the better failure mode.

## 中文

每個連上的客戶端，在伺服器端都有兩個緩衝區：輸入緩衝區（query buffer）累積位元組，直到解析出一條完整指令；輸出緩衝區（output buffer）存放等待寫入 socket 的回覆。兩者在正常運作時都看不見，但在壓力下就變得關鍵。若客戶端送來超大指令——例如單一 SET 帶 500 MB 的值，或一次抵達的數千條 pipeline 指令——輸入緩衝區就會膨脹，因為 Redis 必須先讀完整段內容，才能執行或拒絕。當伺服器產生回覆的速度快於網路排空的速度，輸出緩衝區就會膨脹，這發生在客戶端要求大量資料卻讀得很慢時。

這就是典型的慢消費者（slow consumer）問題。想像一個監控指令碼執行 KEYS * 或對一個大 list 做 LRANGE，然後用很慢的語言執行環境逐位元組處理回應。Redis 幾毫秒就執行完，但回覆卡在輸出緩衝區，核心的 socket 傳送緩衝區滿了，網路成為瓶頸。同時，伺服器上該客戶端的記憶體持續增長。若客戶端永遠不讀，那塊記憶體永遠不釋放，伺服器的 used_memory 就因為與你的資料無關的原因節節上升。

Redis 用客戶端輸出緩衝區上限（client-output-buffer-limit 指令）防禦此問題。它分三類：normal（一般客戶端）、slave（副本）、pubsub（釋出訂閱者）。每類接受一個硬上限、一個軟上限、一個軟上限持續時間。超過硬上限，或持續超過軟上限達指定時間，伺服器就強制斷開該客戶端。normal 類的預設是 0 0 0，即無限制——這是刻意的選擇，讓一般客戶端不會意外被殺，但也是有問題的消費者存在時的陷阱。pubsub 訂閱者的預設則有上限，因為「訂閱者停止讀取」是眾所周知的故障模式：訊息會永遠堆在它的輸出緩衝區。

輸入端有自己的防線：proto-max-bulk-len 限制單一 bulk string 的大小（預設 512 MB），client-query-buffer-limit 限制每個客戶端的輸入緩衝區總量（預設 1 GB）。一個送出半條指令後就停住的客戶端，會無限期佔住那塊緩衝區，所以有些部署會調低這些上限。你可以用 CLIENT LIST 檢查每個客戶端的緩衝區用量，它會回報 qbuf（查詢緩衝區位元組）、qbuf-free、obl（輸出緩衝區長度）與 omem（輸出緩衝區記憶體）。盯著某個客戶端的 omem，往往就是你發現「真正的記憶體元兇是某個訂閱者或慢讀者」的方式。

實務上的教訓是：把緩衝區納入容量規劃。若允許無上限的輸出緩衝區，單一慢客戶端就能吃掉數 GB。若允許無上限的輸入緩衝區，一個送出巨大 MULTI 或畸形 pipeline 的客戶端也一樣。設定明確上限，能把無聲的記憶體洩漏轉變成響亮、可診斷的斷線——而那幾乎總是更好的失敗模式。

## Key Takeaway

Client input and output buffers are real server memory, so explicit buffer limits turn a silent leak into a diagnosable disconnect.

## Related Concepts
- Handling Backpressure: When the Producer Outruns the Server
- Debugging with CLIENT LIST

## Diagram
```mermaid
flowchart TD
    A[Client sends command] --> B[Input buffer grows]
    B --> C[Redis parses and executes]
    C --> D[Reply written to output buffer]
    D --> E{Client reads fast}
    E -->|Yes| F[Buffer drained memory freed]
    E -->|No| G[Output buffer grows]
    G --> H{Limit exceeded}
    H -->|Yes| I[Client disconnected]
    H -->|No| G
```
