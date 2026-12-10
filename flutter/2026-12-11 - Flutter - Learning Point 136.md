---
title: "2026-12-11 - Flutter - Learning Point 136"
tags:
  - learning
  - flutter
created: 2026-12-11
---

# Testing Widgets Without a Device: The FlutterTester and FakeAsync World

## English

A widget test does not run on a phone, an emulator, or even a real GPU. It runs inside a special host binary called flutter_tester, which embeds the Flutter engine in a headless mode and renders to a software surface. That is why widget tests are fast — hundreds can run in seconds — and also why they cannot catch everything: anything that depends on real platform channels, actual fonts, or the GPU will behave differently or be missing. Knowing what the tester actually provides is the difference between a test suite that gives confidence and one that gives false comfort.

The centrepiece is WidgetTester.pumpWidget, which builds your widget into a test binding and then pump() advances a single frame. Crucially, time in these tests is fake. FakeAsync intercepts timers, microtasks, and the scheduler so that pump(Duration(seconds: 3)) does not actually wait three seconds — it jumps the clock forward and fires whatever timers were scheduled. This is why you can test a five-second animation instantly, and also why forgetting to pump can leave a FutureBuilder showing its loading spinner forever: nothing has advanced the clock.

Beyond the clock, the tester gives you finders. find.text('Save') looks through the element tree for a Text widget with that string; find.byType, find.byKey, and find.byWidgetPredicate let you target more precisely. Then expect(finder, findsOneWidget) asserts on the result, and tester.tap(finder) or tester.enterText(finder, 'hello') simulates input by dispatching real pointer or text events through the gesture and input systems — not by calling your callback directly. That distinction matters: a tap goes through hit testing and the gesture arena, so a widget that is covered by an overlay will not receive it, just like in production.

Platform channels are the usual stumbling block. In a widget test there is no native side, so any MethodChannel call will hang or throw. You handle this by installing a mock handler via TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger.setMockMethodCallHandler, returning canned responses. Similarly, plugins that need a real device (camera, sensors) must be abstracted behind an interface you can fake. Golden tests extend this world by rendering to an image and comparing pixels, but they are sensitive to font availability and platform rendering differences, which is why they are usually run in a pinned CI container.

The practical discipline is to write most of your logic as pure Dart that needs no tester at all, a middle layer of widget tests that exercise interactions and state, and a thin top layer of integration tests that run on a real device for the things only a real device can prove. Widget tests are not a cheaper version of integration tests — they are a different instrument, best at verifying that your UI responds correctly to state and input.

## 中文

一個 widget test 並不在手機、模擬器，甚至真實 GPU 上執行。它跑在一個叫 flutter_tester 的特殊宿主執行檔裡，該執行檔以無頭模式嵌入 Flutter 引擎，並渲染到軟體表面。這就是 widget test 為何快——數百個可以在幾秒內跑完——也是為何它抓不到所有東西：任何依賴真實平臺 channel、真實字型或 GPU 的東西，行為都會不同或根本不存在。知道 tester 實際提供了什麼，就是一個能給你信心的測試套件，與一個只給你虛假安慰的套件之間的差別。

核心是 WidgetTester.pumpWidget，它把你的元件建進一個 test binding，然後 pump() 推進單一影格。關鍵在於，這些測試裡的時間是假的。FakeAsync 會攔截 timer、microtask 與排程器，所以 pump(Duration(seconds: 3)) 並不會真的等三秒——它把時鐘往前跳，並觸發所有已排定的 timer。這就是為何你能瞬間測試五秒的動畫，也是為何忘記 pump 會讓一個 FutureBuilder 永遠停在載入轉圈：沒有任何東西推進時鐘。

除了時鐘，tester 還給你 finder。find.text('Save') 會在 element 樹中尋找帶有該字串的 Text 元件；find.byType、find.byKey 與 find.byWidgetPredicate 讓你更精準地定位。然後 expect(finder, findsOneWidget) 對結果做斷言，而 tester.tap(finder) 或 tester.enterText(finder, 'hello') 會透過手勢與輸入系統派送真實的指標或文字事件來模擬輸入——而不是直接呼叫你的回呼。這個差別很重要：一次點選會經過 hit testing 與手勢競技場，所以被覆蓋層蓋住的元件收不到它，就跟正式環境一樣。

平臺 channel 是常見的絆腳石。在 widget test 裡沒有原生端，所以任何 MethodChannel 呼叫都會卡住或拋錯。你要透過 TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger.setMockMethodCallHandler 安裝 mock handler，回傳預設的回應來處理。同樣地，需要真實裝置的外掛（相機、感測器）必須抽象在一個你能偽造的介面後面。Golden test 把這個世界再延伸一層，渲染成影像並比較畫素，但它對字型可用性與平臺渲染差異很敏感，這就是為何它們通常在釘死版本的 CI 容器裡執行。

實務上的紀律是：把大部分邏輯寫成完全不需要 tester 的純 Dart，中間一層 widget test 驗證互動與狀態，最上層薄薄一層 integration test 在真實裝置上跑那些只有真裝置才能證明的事。Widget test 不是 integration test 的便宜版本——它是不同的樂器，最擅長驗證你的 UI 對狀態與輸入的反應是否正確。

## Key Takeaway

Widget tests run in a headless engine with a fake clock, so they are fast and precise about UI logic but blind to anything that requires a real platform.

## Related Concepts
- FakeAsync
- Golden Tests

## Diagram
```mermaid
flowchart TD
    A[Widget Test Starts] --> B[flutter_tester Headless Engine]
    B --> C[pumpWidget Builds Tree]
    C --> D[FakeAsync Controls Clock]
    D --> E[pump Advances One Frame]
    E --> F[Finders Locate Widgets]
    F --> G[tap and enterText Dispatch Events]
    G --> H[Expect Asserts Result]
```
