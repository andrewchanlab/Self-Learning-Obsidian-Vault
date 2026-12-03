---
title: "2026-12-04 - Flutter - Learning Point 115"
tags:
  - learning
  - flutter
created: 2026-12-04
---

# Isolates in Practice: Offloading Work Without Touching the UI Thread

## English

Dart's concurrency model is not threads with shared memory — it is isolates. Each isolate has its own heap, its own event loop, and its own garbage collector. Two isolates cannot share mutable objects. They communicate only by sending messages, and those messages are copied (or, for some types, transferred) across the isolate boundary. This design eliminates data races by construction: you never need a mutex because there is nothing to lock. The cost is that passing large objects between isolates means copying them, which is why Dart added TransferableTypedData and, more recently, the ability to send certain immutable objects by reference within an isolate group.

The most common mistake is thinking 'I will just call a compute function and be done'. The compute() helper from flutter/foundation spawns an isolate, runs a top-level or static function, and returns a Future with the result. That works great for CPU-bound tasks like parsing a large JSON file, decoding an image, or running a cryptographic hash. But compute() cannot be used for functions that need to touch the UI, that capture closures over non-sendable state, or that rely on plugins — plugins are bound to the root isolate's binary messenger. If your background work needs to call a platform channel, you must either do it on the root isolate or use a background isolate that registers its own messenger via BackgroundIsolateBinaryMessenger.

For long-lived background work — a WebSocket listener, a sensor stream, a database worker — spawning a new isolate per task is wasteful. Instead you keep an isolate alive and pass messages back and forth over a SendPort/ReceivePort pair. The pattern is: the main isolate creates a ReceivePort, spawns the worker isolate with the SendPort of that port, and then listens for messages. The worker creates its own ReceivePort, sends its SendPort back so the main isolate can talk to it, and then loops on its own port handling requests. This is essentially an actor model: each isolate owns its state and processes messages sequentially.

A subtlety is that Dart's event loop inside a single isolate is cooperative. If you write a tight synchronous loop (say, a for loop over a million items doing math), you block that isolate's event loop and no messages get processed — including UI frames if it is the root isolate. This is the real reason heavy work causes jank. Isolates solve it by moving the loop to another event loop entirely. But if you cannot spawn an isolate (e.g. on the web, where Dart compiles to JS and isolates are emulated with web workers), you must break the work into chunks and yield with await Future.delayed(Duration.zero) between them.

The practical rule of thumb: anything that takes more than a few milliseconds of pure computation should go to an isolate. Anything that is I/O-bound (network, disk) is already asynchronous and does not need one — the OS handles the waiting, and Dart's event loop resumes your Future when data arrives. Confusing CPU-bound and I/O-bound work is the single biggest source of unnecessary isolates and unnecessary jank in Flutter apps.

## 中文

Dart 的並行模型不是共享記憶體的執行緒——而是 isolate。每個 isolate 有自己的堆積、自己的 event loop、自己的垃圾回收器。兩個 isolate 不能共享可變物件。它們只能透過傳送訊息溝通，而那些訊息在 isolate 邊界上會被複製（或對某些型別而言是轉移）。這個設計從結構上消除了資料競爭：你永遠不需要 mutex，因為根本沒有東西要鎖。代價是大型物件在 isolate 之間傳遞意味著複製，這就是為什麼 Dart 加入了 TransferableTypedData，以及較近期在 isolate group 內以參照方式傳送某些不可變物件的能力。

最常見的錯誤是以為「我只要呼叫一個 compute 函式就搞定」。flutter/foundation 的 compute() 輔助函式會啟動一個 isolate、執行頂層或靜態函式，並回傳帶結果的 Future。這對 CPU 密集任務非常有效，例如解析大型 JSON 檔、解碼影像、執行密碼學雜湊。但 compute() 不能用於需要碰 UI 的函式、捕獲不可傳送狀態的閉包，或依賴外掛的函式——外掛繫結在根 isolate 的 binary messenger 上。如果你的背景工作需要呼叫平臺 channel，你必須在根 isolate 上做，或使用透過 BackgroundIsolateBinaryMessenger 註冊自己 messenger 的背景 isolate。

對於長時間執行的背景工作——WebSocket 監聽器、感測器串流、資料庫 worker——每個任務都 spawn 一個新 isolate 很浪費。相反地，你讓一個 isolate 保持存活，透過一對 SendPort/ReceivePort 來回傳訊息。模式是：主 isolate 建立 ReceivePort、用該 port 的 SendPort spawn worker isolate，然後監聽訊息。worker 建立自己的 ReceivePort、把自己的 SendPort 送回去讓主 isolate 能跟它說話，然後在自己的 port 上迴圈處理請求。這本質上是 actor 模型：每個 isolate 擁有自己的狀態，並依序處理訊息。

一個微妙之處是單一 isolate 內部的 Dart event loop 是協作的。如果你寫了一個緊密的同步迴圈（例如對一百萬個專案做數學運算的 for 迴圈），你就阻塞了該 isolate 的 event loop，沒有任何訊息會被處理——如果那是根 isolate，連 UI 幀也不會。這才是重工作造成卡頓的真正原因。isolate 透過把迴圈移到完全另一個 event loop 來解決。但如果你不能 spawn isolate（例如在 web 上，Dart 編譯成 JS，isolate 是用 web worker 模擬的），你必須把工作切成小塊，並在之間用 await Future.delayed(Duration.zero) 讓出。

實務經驗法則：任何超過幾毫秒的純運算都應該丟到 isolate。任何 I/O 密集的工作（網路、磁碟）本來就是非同步的，不需要 isolate——作業系統負責等待，資料抵達時 Dart 的 event loop 會恢復你的 Future。搞混 CPU 密集和 I/O 密集的工作，是 Flutter 應用中不必要 isolate 和不必要卡頓的最大來源。

## Key Takeaway

Isolates are shared-nothing event loops that communicate by copying messages, so offload CPU-bound work to them but leave I/O-bound work to Dart's async futures.

## Related Concepts
- compute()
- SendPort and ReceivePort

## Diagram
```mermaid
flowchart TD
    A[Main Isolate] --> B[Create ReceivePort]
    B --> C[Spawn Worker Isolate]
    C --> D[SendPort Handoff]
    D --> E[Worker Own Heap]
    E --> F[Worker Event Loop]
    F --> G[Copy Message Back]
    G --> A
    A --> H[UI Thread Stays Free]
```
