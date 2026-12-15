---
title: "2026-12-15 - Flutter - Learning Point 149"
tags:
  - learning
  - flutter
created: 2026-12-15
---

# Widget Tests Without a Device: Pumping, Scheduling, and the Test Binding

## English

A widget test does not run on a phone. It runs inside the Dart VM using flutter_test, which swaps Flutter's real binding for a test binding that drives frames manually and replaces the clock with a fake one. That is why tests are fast and deterministic: no real vsync, no real timers, no network. Understanding this fake environment is what separates tests that pass reliably from tests that flake.

The core API is the pump family. tester.pumpWidget builds the tree and schedules a frame; tester.pump(duration) advances the fake clock by that duration and pumps one frame; tester.pumpAndSettle repeatedly pumps until no more frames are scheduled, which is how you wait out animations. Because the clock is fake, a Future.delayed of ten seconds in your code will not make the test wait ten seconds — but it also will not fire unless you pump for that duration. Async work that uses real I/O (files, sockets, platform channels) will not complete at all unless you mock it, since the test binding has no platform behind it.

Finding widgets is done through finders: find.text, find.byType, find.byKey, find.byIcon, and combinators like find.descendant or find.ancestor. Finders match against the widget tree, and the element tree underneath, so a widget that is built but off-screen in a lazy list may not be found until you scroll it into view — use tester.scrollUntilVisible or tester.drag for that. Assertions like expect(find.text('Hello'), findsOneWidget) are the bread and butter, and tester.tap, tester.enterText, and tester.drag simulate user input by dispatching pointer events through the real gesture pipeline.

Platform behaviour must be faked explicitly. TestDefaultBinaryMessengerBinding lets you register a mock handler for a MethodChannel so that your code calling a plugin receives a canned response instead of failing. MediaQuery, screen size, and text scaling can be overridden by wrapping the pumped widget in a MediaQuery with your own data. For anything involving time or repeated frames, tester.binding's clock and the FakeAsync zone give you precise control.

A subtle point: pumpWidget must be called before any other tester method, and state does not persist between tests — each test gets a fresh binding state. If a test needs a specific screen size, set tester.view.physicalSize and devicePixelRatio and reset them in tearDown. And because pumpAndSettle throws if an animation never ends (an infinite spinner, for instance), prefer explicit pump calls with known durations when you have a perpetual animation on screen.

## 中文

元件測試並不在手機上執行。它是在 Dart VM 內用 flutter_test 執行，後者把 Flutter 真正的 binding 換成一個測試 binding，手動驅動影格，並用假時鐘取代真實時鐘。這就是為什麼測試又快又具決定性：沒有真正的 vsync、沒有真正的計時器、沒有網路。理解這個模擬環境，就是區分「穩定透過的測試」與「時好時壞的測試」的關鍵。

核心 API 是 pump 系列。tester.pumpWidget 建構元件樹並排定一個影格；tester.pump(duration) 把假時鐘推進該時長並泵出一個影格；tester.pumpAndSettle 則反覆泵出直到沒有更多影格被排定，這就是等待動畫結束的方法。因為時鐘是假的，你程式碼中的 Future.delayed 十秒不會讓測試真的等十秒 — 但除非你泵出那個時長，否則它也不會觸發。使用真實 I/O（檔案、socket、平臺通道）的非同步工作根本不會完成，除非你把它模擬掉，因為測試 binding 背後沒有平臺。

尋找元件靠 finder：find.text、find.byType、find.byKey、find.byIcon，以及 find.descendant 或 find.ancestor 之類的組合器。Finder 比對的是元件樹，以及其下的 element 樹，所以一個已建構但在延遲建構清單中位於畫面外的元件，可能要等你把它捲進視野才找得到 — 這時要用 tester.scrollUntilVisible 或 tester.drag。像 expect(find.text('Hello'), findsOneWidget) 這樣的斷言是基本功，而 tester.tap、tester.enterText、tester.drag 則透過真正的手勢管線派送指標事件來模擬使用者輸入。

平臺行為必須明確地模擬。TestDefaultBinaryMessengerBinding 讓你為 MethodChannel 註冊一個模擬處理器，使你的程式碼呼叫外掛時收到預設回應而不是失敗。MediaQuery、螢幕尺寸與文字縮放可以用你自己的資料包住被泵出的元件來覆寫。至於任何涉及時間或重複影格的東西，tester.binding 的時鐘與 FakeAsync zone 給你精確的控制。

一個微妙的重點：pumpWidget 必須在任何其他 tester 方法之前呼叫，而且測試之間狀態不會保留 — 每個測試都拿到全新的 binding 狀態。如果測試需要特定螢幕尺寸，設定 tester.view.physicalSize 與 devicePixelRatio，並在 tearDown 中重設。另外，由於 pumpAndSettle 在動畫永不結束時（例如無限旋轉的載入指示器）會丟擲錯誤，當畫面上有永恆動畫時，最好改用明確指定時長的 pump 呼叫。

## Key Takeaway

Widget tests run on a fake clock and manual frame pump, so waiting for async work or animations means pumping explicit durations rather than sleeping.

## Related Concepts
- FakeAsync and the test binding
- Finder APIs and hit testing in tests

## Diagram
```mermaid
flowchart TD
    A[Widget Test Starts] --> B[Test Binding Replaces Real Binding]
    B --> C[Fake Clock And Manual Frames]
    C --> D[pumpWidget Builds Tree]
    D --> E[pump Advances Fake Time]
    E --> F[pumpAndSettle Waits Animations]
    F --> G[Finders And Taps Assert UI]
    G --> H[Mock Platform Channels]
```
