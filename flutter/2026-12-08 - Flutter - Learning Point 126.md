---
title: "2026-12-08 - Flutter - Learning Point 126"
tags:
  - learning
  - flutter
created: 2026-12-08
---

# How a Flutter App Starts: The Bootstrap Chain From main() to the First Frame

## English

Every Flutter app begins with a function that looks almost insultingly simple: main() calls runApp(MyApp()). But between that call and the first pixel appearing on screen, a whole chain of machinery wakes up, and understanding it explains a surprising number of confusing errors you will meet later. The first thing runApp does is ensure a WidgetsFlutterBinding exists. The binding is the glue object that connects the Flutter framework (the Dart-side widget/element/render machinery) to the engine (the C++ side that owns the platform thread, the raster thread, and the GPU). If you call something like SharedPreferences.getInstance() or Firebase.initializeApp() before runApp, you may see an error about a missing binding; that is because those plugins need a channel to talk to native code, and channels need a binding to be registered. Calling WidgetsFlutterBinding.ensureInitialized() explicitly in main() fixes this, and it is idempotent, so calling it twice is harmless.

Once the binding exists, runApp attaches your root widget to a RenderView, which is the single RenderObject that represents the whole screen. The framework then schedules the first frame. Scheduling here does not mean drawing immediately; it means asking the engine to call back on the next vsync, the moment the display is ready to show a new frame. This is why nothing you do in main() draws anything synchronously. The engine, meanwhile, has already done a lot of work before your Dart code even ran: it initialized the platform channels, created the FlutterView that hosts the rendering surface, and loaded the Dart VM snapshot containing your compiled code.

The first frame is special and expensive. The framework must build the entire widget tree from scratch, create elements for every widget, lay them out, paint them, and upload the resulting layer tree to the GPU. If you have heavy synchronous work in the build methods of your first screen, or if you await something in main() before runApp, the user sees a blank screen for longer than necessary. A common pattern is to call runApp immediately with a lightweight splash or loading widget, then do async initialization inside a StatefulWidget or a FutureBuilder. This trades a slightly more complex widget tree for a much faster time-to-first-frame, which is the metric users actually feel.

There is also a subtle ordering question: what happens if the engine sends events before your tree is ready? For example, a deep link arrives, or the OS delivers a lifecycle message. The binding buffers some of these and replays them once the first frame has been scheduled, which is why deep links that arrive at cold start still reach your router. The binding also owns the scheduler, so any code that calls SchedulerBinding.instance.addPostFrameCallback is queuing work that runs after the current frame finishes, not immediately. That distinction matters: post-frame callbacks are how you safely measure a widget's size after it has been laid out, or scroll to a position after the list has been built.

Finally, the bootstrap is where Flutter sets up error handling. By default, errors thrown during build, layout, or paint are caught by the framework and reported via FlutterError.onError, which prints the familiar red screen in debug mode and a log in release mode. If you want to forward those to a crash reporter, you override that handler in main() before runApp. Similarly, errors in async code that escape the framework's zones are caught by runZonedGuarded, which is why wrapping runApp in a zone is the standard crash-reporting setup. None of this is exotic; it is just the scaffolding that every app stands on, and knowing it turns mysterious startup errors into obvious ones.

## 中文

每個 Flutter 應用都從一個看似簡單到近乎冒犯的函式開始：main() 呼叫 runApp(MyApp())。但從這一行到第一個畫素出現在螢幕上，中間有一整條機械鏈被喚醒，理解它有助於解釋你日後會遇到的許多令人困惑的錯誤。runApp 做的第一件事是確保 WidgetsFlutterBinding 存在。binding 是那個把 Flutter 框架（Dart 這一側的 widget/element/render 機制）連線到引擎（C++ 那一側，掌管平臺執行緒、光柵化執行緒與 GPU）的膠水物件。如果你在 runApp 之前呼叫 SharedPreferences.getInstance() 或 Firebase.initializeApp() 之類的東西，可能會看到關於缺少 binding 的錯誤；這是因為那些外掛需要一條與原生程式碼通訊的 channel，而 channel 需要 binding 才能註冊。在 main() 中明確呼叫 WidgetsFlutterBinding.ensureInitialized() 可以解決這個問題，而且它是冪等的，呼叫兩次也無害。

binding 一旦存在，runApp 就會把你的根 widget 掛到一個 RenderView 上，那是代表整個螢幕的單一 RenderObject。接著框架排定第一幀。這裡的「排定」不是立刻繪製，而是請引擎在下一次 vsync 時回呼，也就是顯示器準備好呈現新幀的那一刻。這就是為什麼你在 main() 裡做的任何事都不會同步地畫出東西。與此同時，引擎在你的 Dart 程式碼還沒執行之前就已經做了大量工作：它初始化了平臺通道、建立了承載繪製表面的 FlutterView，並載入了包含你編譯後程式碼的 Dart VM 快照。

第一幀很特別，也很昂貴。框架必須從零開始建構整棵 widget 樹、為每個 widget 建立 element、進行佈局、繪製，並把產生的 layer 樹上傳到 GPU。如果你第一個畫面的 build 方法裡有沉重的同步工作，或者你在 runApp 之前 await 了什麼，使用者就會看到比必要更久的空白畫面。一個常見模式是立刻用一個輕量的啟動畫面或載入 widget 呼叫 runApp，然後在 StatefulWidget 或 FutureBuilder 裡做非同步初始化。這用稍微複雜一點的 widget 樹，換來快得多的首次繪製時間，而那才是使用者真正感受到的指標。

還有一個微妙的順序問題：如果引擎在你的樹準備好之前就送來事件呢？例如深層連結到達，或作業系統送來生命週期訊息。binding 會緩衝其中一些事件，並在第一幀排定之後重播，這就是為什麼冷啟動時到達的深層連結仍能送達你的路由器。binding 也擁有排程器，所以任何呼叫 SchedulerBinding.instance.addPostFrameCallback 的程式碼，都是在排入「當前幀結束後」才執行的工作，而非立即執行。這個區別很重要：post-frame callback 正是你在 widget 佈局完成後安全量測其尺寸、或在清單建構完成後捲動到某個位置的方法。

最後，啟動階段也是 Flutter 設定錯誤處理的地方。預設情況下，build、layout 或 paint 期間丟擲的錯誤會被框架捕捉，並經由 FlutterError.onError 回報；它在 debug 模式印出熟悉的紅色畫面，在 release 模式則寫入日誌。如果你想把它們轉發給崩潰回報服務，就在 runApp 之前覆寫那個處理器。同樣地，逃出框架 zone 的非同步錯誤會由 runZonedGuarded 捕捉，這就是為什麼把 runApp 包在一個 zone 裡是標準的崩潰回報設定。這些都不算冷門；它們只是每個應用都站立的鷹架，而認識它能把神秘的啟動錯誤變成顯而易見的錯誤。

## Key Takeaway

runApp is not where the app starts drawing; it is where the framework asks the engine for the first frame, and the binding created in that moment is what makes plugins, error handling, and post-frame callbacks possible.

## Related Concepts
- WidgetsFlutterBinding
- SchedulerBinding

## Diagram
```mermaid
flowchart TD
    A[main calls runApp] --> B[ensureInitialized binding]
    B --> C[Binding connects framework to engine]
    C --> D[Attach root widget to RenderView]
    D --> E[Schedule first frame at vsync]
    E --> F[Build widget tree and elements]
    F --> G[Layout and paint]
    G --> H[First pixel on screen]
```
