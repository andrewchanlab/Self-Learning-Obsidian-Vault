---
title: "2026-12-12 - Flutter - Learning Point 140"
tags:
  - learning
  - flutter
created: 2026-12-12
---

# DevTools and the VM Service: Inspecting a Running App

## English

Flutter apps in debug and profile mode expose a Dart VM Service — a WebSocket endpoint that lets external tools inspect and control the running isolate. When you run `flutter run`, the tool prints a URL like `http://127.0.0.1:PORT/TOKEN/`; that is the VM Service. Flutter DevTools, a browser-based suite, connects to this endpoint and gives you a set of inspectors: the widget inspector, the performance view, the memory view, the network view, and the debugger. The key idea is that your app is not a black box — it is a live process you can query.

The widget inspector is the most-used tool. It shows the live widget tree, the element tree, and the render tree side by side. You can tap a widget on screen and the inspector highlights it in the tree, showing its properties, its constraints, and its size. This is how you answer questions like "why is this padding so large?" or "which widget is actually painting this pixel?" without adding print statements. The inspector also shows the constraints passed down and the size returned up, which connects directly to Flutter's layout model.

The performance view records a timeline of frames, breaking each frame into build, layout, paint, and raster phases. You can see exactly which phase is over budget on a janky frame, and whether the problem is on the UI thread (your Dart code) or the raster thread (the engine drawing). This distinction is crucial: optimising Dart code will not help if the raster thread is the bottleneck, and vice versa. The view also shows shader compilation events, which is how you confirm or rule out first-run jank.

The memory view shows allocations over time, lets you take heap snapshots, and can force a garbage collection. In a garbage-collected language like Dart, leaks are usually not dangling pointers but retained objects — something still holds a reference to an object you thought was gone. The memory view helps you find those by comparing snapshots before and after an action and looking for objects that should have been collected but were not.

The debugger lets you set breakpoints, step through code, and evaluate expressions in the current scope. Because Dart supports hot reload, you can edit code and continue without restarting, which makes the debugger far more pleasant than in a compiled language. All of this is available without a device-specific IDE plugin, which is why DevTools is often the first place to look when something behaves unexpectedly. The VM Service is also scriptable, so CI systems can connect and extract performance data automatically.

## 中文

Flutter 應用在 debug 和 profile 模式下會暴露一個 Dart VM Service——一個 WebSocket 端點，讓外部工具檢查和控制正在執行的 isolate。當你執行 `flutter run` 時，工具會印出像 `http://127.0.0.1:PORT/TOKEN/` 的網址；那就是 VM Service。Flutter DevTools 是一套以瀏覽器為基礎的工具，連接這個端點並提供一系列檢查器：widget inspector、效能檢視、記憶體檢視、網絡檢視和除錯器。關鍵概念是：你的應用不是黑盒——它是一個你可以查詢的活程序。

Widget inspector 是最常用的工具。它並排顯示活的 widget 樹、element 樹和 render 樹。你可以在螢幕上點選一個 widget，inspector 會在樹中突顯它，顯示其屬性、約束和大小。這就是你回答「為何這個內距這麼大？」或「究竟是哪個 widget 在繪製這個像素？」之類問題的方法，而不必加入 print 陳述式。Inspector 亦顯示向下傳遞的約束和向上回傳的大小，這直接連繫到 Flutter 的佈局模型。

效能檢視會記錄影格時間線，把每一格分解為 build、layout、paint 和 raster 階段。你可以清楚看到在某個卡頓影格中哪個階段超出預算，以及問題是在 UI 執行緒（你的 Dart 程式碼）還是 raster 執行緒（引擎繪製）。這個區分至關重要：如果瓶頸在 raster 執行緒，優化 Dart 程式碼幫不上忙，反之亦然。該檢視亦顯示著色器編譯事件，這是你確認或排除首次執行卡頓的方法。

記憶體檢視顯示隨時間的配置、讓你擷取堆積快照，並可強制垃圾回收。在像 Dart 這種有垃圾回收的語言中，洩漏通常不是懸空指標，而是被保留的物件——有東西仍然持有你以為已消失的物件的參照。記憶體檢視透過比較某個動作前後的快照，並尋找本應被回收卻沒有的物件，幫你找出它們。

除錯器讓你設定中斷點、逐步執行程式碼，並在目前作用域中求值運算式。因為 Dart 支援 hot reload，你可以編輯程式碼並繼續而無需重新啟動，這令除錯器比在編譯語言中愉快得多。所有這些都無需裝置專屬的 IDE 外掛即可使用，這就是為何當行為不如預期時，DevTools 往往是第一個查看的地方。VM Service 亦可被腳本化，所以 CI 系統可以連接並自動提取效能數據。

## Key Takeaway

The Dart VM Service exposes a live, queryable view of a running app, and DevTools is the friendly front end for inspecting widgets, frames, and memory.

## Related Concepts
- Dart VM Service protocol
- Timeline and frame profiling

## Diagram
```mermaid
flowchart TD
    A[Flutter run] --> B[VM Service URL]
    B --> C[DevTools connects]
    C --> D[Widget Inspector]
    C --> E[Performance View]
    C --> F[Memory View]
    D --> G[Widget and Render Trees]
    E --> H[Frame Phases UI and Raster]
```
