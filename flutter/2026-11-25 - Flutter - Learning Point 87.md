---
title: "2026-11-25 - Flutter - Learning Point 87"
tags:
  - learning
  - flutter
created: 2026-11-25
---

# DevTools Memory View and Allocation Profiling: Finding Leaks in a GC Language

## English

Dart is garbage collected, so many developers assume memory leaks are impossible. They are not — a leak in Dart means an object is still reachable from a GC root when you no longer want it, so the collector politely refuses to free it. The classic Flutter example: a listener registered on a long-lived object. Suppose a screen subscribes to a global Stream or a ChangeNotifier in initState and forgets to cancel in dispose. The stream holds a reference to the callback, the callback's closure holds a reference to the State object, the State holds the whole subtree of widgets and their data, and that screen's memory never comes back no matter how many times you navigate away and return. Each visit adds another listener, so the leak compounds.

Flutter DevTools ships a Memory view that makes this visible. You can watch the heap grow in real time — the chart polls roughly every 500 ms — toggle **Refresh on GC** so the view refreshes when the Dart VM reports a garbage collection, and take snapshots of live objects. The most useful technique is the diff: take a snapshot, navigate into a screen and back out, take another snapshot, and compare the two. Objects that should have been collected but are still present are your suspects. **Diff Snapshots** is where you see counts of live instances per class, so you can spot, for example, that two hundred instances of a particular State subclass are alive when only one should be; **Profile Memory** is the tab that shows the current allocation grouped by class and by memory type.

The companion tool is **Trace Instances**. You pick a set of classes, and DevTools traces their allocation, showing the stack traces and bottom-up call-tree attribution that created them — so you can answer not just 'what is leaking' but 'where in my code was it allocated'. This is how you discover that a builder function creates a new object on every frame, or that a cache map grows without bound because nothing ever evicts from it. A cache with no eviction policy is a leak by design, and it is one of the most common real-world causes.

Practical habits matter more than tools. Always pair addListener with removeListener and subscriptions with cancel, ideally in dispose. Be suspicious of static or top-level variables holding widget-related data — those live for the life of the isolate. Be careful with closures passed to long-lived objects, because they silently capture everything in scope. And remember that *memory bloat* is one of the common ways apps waste memory — large images, unbounded buffers, and shaders are the named culprits; the image cache has a size limit you can tune, and decoding a huge photo at full resolution when you only display it in a 100-pixel thumbnail wastes enormous memory.

Finally, distinguish between a leak and a spike. A spike — memory rises during a heavy operation then falls after GC — is normal and not a bug. A leak is a staircase: each navigation or each interaction raises the floor and it never comes back down. Watching the heap graph over repeated identical actions is the fastest way to tell the two apart.

## 中文

Dart 有垃圾回收，所以很多開發者以為記憶體洩漏不可能發生。其實不然——在 Dart 裡，「洩漏」的意思是某個物件仍然可以從 GC root 被追溯到，因此回收器禮貌地拒絕釋放它。Flutter 的經典例子：在長生命週期的物件上註冊了監聽器。假設某個畫面在 initState 裡訂閱了一個全域 Stream 或 ChangeNotifier，卻忘記在 dispose 裡取消。Stream 持有回呼的參考，回呼的閉包持有 State 物件的參考，State 又持有整棵 widget 子樹及其資料，於是無論你來回導航多少次，那個畫面的記憶體都回不來。每進一次就多一個監聽器，洩漏會不斷疊加。

Flutter DevTools 內建 Memory 檢視，能把這件事變得可見。你可以即時觀察堆積成長——圖表大約每 500 毫秒輪詢一次——切換 **Refresh on GC**，讓檢視在 Dart VM 回報垃圾回收時自動重新整理，並對存活物件拍快照。最有用的技巧是差異比對：拍一張快照，進入某個畫面再退出，再拍一張，然後比較。本該被回收卻仍存在的物件就是嫌疑人。**Diff Snapshots** 才會顯示各類別的存活例項數量，所以你能看到例如某個 State 子類有兩百個例項存活，而正確情況應該只有一個；**Profile Memory** 則是顯示當下依類別與記憶體類型分組的配置量。

搭配的工具是 **Trace Instances**（追蹤例項）。你挑選一組類別，DevTools 就追蹤它們的配置，顯示建立它們的堆疊追蹤與由下而上的呼叫樹歸因，因此你不只回答「什麼在洩漏」，還能回答「在我程式碼的哪裡被配置」。這正是你發現某個 builder 函式每一幀都建立新物件，或某個快取 map 無上限成長（因為從來沒有東西被淘汰）的方法。沒有淘汰策略的快取，本質上就是設計出來的洩漏，也是現實中最常見的成因之一。

實務習慣比工具更重要。永遠把 addListener 配 removeListener、把訂閱配 cancel，最好都放在 dispose 裡。對持有 widget 相關資料的 static 或頂層變數要保持警覺——它們會活到整個 isolate 結束。對傳給長生命週期物件的閉包也要小心，因為它們會默默捕獲作用域裡的一切。還要記得，*記憶體膨脹*（memory bloat）是應用浪費記憶體的常見方式之一——大圖片、無上限的緩衝區與著色器都是官方點名的元兇；圖片快取有可調整的大小上限，而把一張巨大照片以全解析度解碼、卻只顯示在 100 畫素的縮圖裡，會浪費驚人的記憶體。

最後，要區分「洩漏」與「尖峰」。尖峰——記憶體在繁重操作中上升、GC 後回落——是正常的，不是 bug。洩漏則是階梯：每次導航或每次互動都把地板抬高，而且永遠降不回來。在重複相同動作時觀察堆積曲線，是分辨兩者最快的方法。

## Key Takeaway

In a garbage-collected language a leak means an unwanted reference from a live object, so the fix is almost always pairing every listener and subscription with a matching cancel in dispose.

## Related Concepts
- DevTools memory snapshots
- dispose and listener cleanup

## Diagram
```mermaid
flowchart TD
    A[Screen initState] --> B[Subscribe to long lived Stream]
    B --> C[Stream holds callback closure]
    C --> D[Closure holds State object]
    D --> E[State holds widget subtree and data]
    E --> F[Missing cancel in dispose]
    F --> G[Object stays reachable from GC root]
    G --> H[Heap grows and leak compounds]
```
