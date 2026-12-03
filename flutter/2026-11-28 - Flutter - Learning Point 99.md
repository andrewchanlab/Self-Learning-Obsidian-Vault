---
title: "2026-11-28 - Flutter - Learning Point 99"
tags:
  - learning
  - flutter
created: 2026-11-28
---

# The Single-Threaded UI Thread and What Actually Blocks It

## English

Flutter's UI work happens on one Dart thread, and that thread is also the one that runs your build() methods, your event handlers, and your layout pass. When people say Flutter is single-threaded, they mean the Dart isolate that owns the UI does not run your code in parallel with itself. Two callbacks never run at the same instant. This is why a synchronous loop of a few hundred milliseconds freezes the interface completely: the framework cannot schedule a frame while your function is still on the stack. The event loop is cooperative; nothing preempts you.

The subtlety is that 'blocking' is not only about long loops. A single expensive build() that allocates a huge list, a synchronous JSON decode of a megabyte payload, or a regex that backtracks catastrophically all stall the same thread. Even a Future does not help if the work before the first await is synchronous. `await` yields control only at the await point, so `await someSyncHeavyFunction()` still runs the heavy part on the UI thread.

The escape hatch is another isolate. Dart isolates do not share memory; they communicate by passing messages, and since Dart 2.15 those messages can include most object graphs because the runtime can transfer or copy them efficiently. That means you cannot hand an isolate a reference to your widget and expect it to mutate your state. You send data in, get data out, and apply the result back on the UI isolate.

A practical pattern: keep the UI thread for cheap, synchronous work that must happen every frame, and move anything whose cost scales with input size to a worker. Image decoding, parsing large files, cryptography, and search over big collections are classic candidates. The `compute` helper and the `Isolate.run` API make one-shot offloading ergonomic, while long-lived workers suit repeated jobs.

Finally, remember that the UI thread is not the only thread. The engine has a raster thread and a platform thread, and jank can originate there too. A frame can miss its budget because your build is slow, or because the GPU is overloaded with expensive shaders. Profiling tells you which.

## 中文

Flutter 的 UI 工作全部發生在一條 Dart 執行緒上，而這條執行緒同時負責跑你的 build() 方法、事件處理器，以及版面配置階段。當人們說 Flutter 是單執行緒的，意思是擁有 UI 的那個 Dart isolate 不會與自己並行執行程式碼。兩個回呼永遠不會在同一瞬間執行。這就是為何一段幾百毫秒的同步迴圈會完全凍結介面：只要你的函式還在呼叫堆疊上，框架就無法排定任何一個畫格。事件迴圈是協作式的，沒有人會搶佔你。

微妙之處在於，「阻塞」不只是關於冗長的迴圈。一個配置了大量記憶體的昂貴 build()、對一 MB 載荷的同步 JSON 解碼，或是一個災難性回溯的正規表達式，全都會卡住同一條執行緒。即使是 Future 也救不了你，如果第一個 await 之前的工作是同步的。`await` 只在 await 那一點讓出控制權，所以 `await someSyncHeavyFunction()` 仍然在 UI 執行緒上跑完沉重的部分。

逃生出口是另一個 isolate。Dart isolate 不共享記憶體，它們透過傳遞訊息溝通，而自 Dart 2.15 起，這些訊息可以包含大部分的物件圖，因為執行環境能有效率地轉移或複製它們。這意味著你不能把 widget 的參照交給 isolate，然後期望它去改你的狀態。你把資料送進去、把資料拿出來，再在 UI isolate 上套用結果。

實務上的模式是：UI 執行緒只留給每個畫格都必須發生的便宜同步工作，任何成本會隨輸入大小增長的東西都移到 worker。影像解碼、解析大型檔案、密碼學運算，以及在大集合上搜尋，都是典型候選。`compute` 輔助函式與 `Isolate.run` API 讓一次性卸載變得順手，而長壽命的 worker 則適合重複性的工作。

最後，請記住 UI 執行緒不是唯一的執行緒。引擎還有 raster 執行緒與 platform 執行緒，卡頓也可能源自那裡。一個畫格可能因為你的 build 太慢而錯過預算，也可能因為 GPU 被昂貴的 shader 壓垮。效能分析會告訴你是哪一種。

## Key Takeaway

The UI isolate is cooperative and single-threaded, so any synchronous work you do there directly steals frame budget; move size-dependent work to another isolate.

## Related Concepts
- Dart event loop
- Isolate message passing

## Diagram
```mermaid
flowchart TD
    A[Event Loop UI Thread] --> B[Synchronous Callback Runs]
    B --> C{Work Blocks Thread}
    C -->|yes| D[No Frame Scheduled]
    D --> E[Interface Freezes]
    C -->|no| F[Frame Renders]
    B --> G[Await Yields Control]
    G --> A
    E --> H[Move Work To Isolate]
    H --> A
```
