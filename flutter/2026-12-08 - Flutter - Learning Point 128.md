---
title: "2026-12-08 - Flutter - Learning Point 128"
tags:
  - learning
  - flutter
created: 2026-12-08
---

# Reading Flutter's Error Output: Why the Red Screen Is a Diagnostic Tool, Not a Crash

## English

New Flutter developers often describe the red screen of death as a crash. It is not. When an exception is thrown during build, layout, or paint, the framework catches it, prints a structured error report to the console, and in debug mode paints a red box in place of the widget that failed. The app keeps running. This is deliberate: a single broken widget should not take down the whole app, and a developer should see exactly which widget failed and why. Learning to read that report is arguably the highest-leverage debugging skill in Flutter, because the framework is unusually generous with context.

The report has a predictable shape. It begins with the exception type and message, then shows the widget that threw, then a section titled "The relevant error-causing widget was", then the full widget tree from the root down to the failing widget, and finally a stack trace. The widget tree portion is the goldmine. It is not the source of the error but the location, and it tells you exactly which Container, which Column, which Padding is involved. If the error is a layout error, such as a RenderFlex overflow, the report also includes the constraints that were passed to the failing RenderObject and the size it attempted to take. That is why the message says things like "the overflowing RenderFlex has an orientation of Axis.horizontal" and shows the exact pixel overflow amount.

A RenderFlex overflow deserves its own explanation because it is the most common Flutter error. A Row or Column lays out its children along one axis, and if the sum of their sizes exceeds the available space, the overflow is drawn as a yellow-and-black striped bar at the edge. The report tells you by how many pixels it overflowed. The fix is almost never to wrap the whole thing in a SingleChildScrollView. It is to ask which child should be flexible: wrapping one child in Expanded or Flexible lets it shrink, and the overflow disappears. The error message is not telling you that something is too big; it is telling you that nothing was allowed to be small.

Other errors have their own signatures. An "unbounded height" error means a widget that requires a finite height (a ListView, for example) was placed inside a parent that gives it infinite height, such as a Column without a bounded parent. The fix is usually to wrap the list in Expanded or to give it a SizedBox with a fixed height. A "setState() called after dispose()" error means an async callback completed after the widget was removed from the tree. The fix is to check mounted before calling setState, or to cancel the future or subscription in dispose. A "Multiple widgets used the same GlobalKey" error means two widgets in the tree share a GlobalKey, which breaks the framework's ability to match elements across rebuilds. Each of these errors has a canonical cause and a canonical fix, and the report almost always names the widget involved.

The deeper lesson is that Flutter treats errors as first-class output. In debug mode, FlutterError.onError prints a verbose report and the red box. In release mode, the same error is logged but the red box is not shown, because users should not see internal details. You can override FlutterError.onError to forward reports to a crash service, and you can also override ErrorWidget.builder to render a custom fallback instead of the red box. Teams sometimes do this in debug builds too, to make failures look less alarming during demos. Understanding that the red screen is a diagnostic, not a crash, changes how you react to it: instead of restarting the app and hoping, you read the report, find the named widget, and fix the specific thing it describes.

## 中文

新手 Flutter 開發者常把紅色死亡畫面形容為「當機」。其實不是。當 build、layout 或 paint 期間丟擲例外，框架會捕捉它、在控制檯印出結構化的錯誤報告，並在 debug 模式下於失敗的 widget 位置畫一個紅色方塊。應用程式繼續執行。這是刻意的：一個壞掉的 widget 不應該拖垮整個應用，而開發者應該確切看到哪個 widget 失敗、為什麼失敗。學會讀那份報告，可以說是 Flutter 裡投報率最高的除錯技能，因為框架提供的上下文異常豐富。

報告有可預期的結構。它先顯示例外型別與訊息，接著顯示丟擲例外的 widget，然後是一段標題為「The relevant error-causing widget was」的內容，接著是從根節點一路到失敗 widget 的完整 widget 樹，最後是堆疊追蹤。widget 樹那部分是金礦。它不是錯誤的來源，而是錯誤的位置，它會告訴你確切是哪個 Container、哪個 Column、哪個 Padding 牽涉其中。如果錯誤是佈局錯誤，例如 RenderFlex 溢位，報告還會包含傳給失敗 RenderObject 的約束，以及它試圖取得的尺寸。這就是為什麼訊息會說「the overflowing RenderFlex has an orientation of Axis.horizontal」，並顯示確切的畫素溢位量。

RenderFlex 溢位值得單獨解釋，因為它是最常見的 Flutter 錯誤。Row 或 Column 沿著一個軸佈局其子節點，如果子節點尺寸總和超過可用空間，溢位部分會以黃黑條紋在邊緣畫出。報告會告訴你溢位了多少畫素。修正方法幾乎從來不是把整個東西包進 SingleChildScrollView，而是問哪個子節點應該有彈性：把其中一個子節點包進 Expanded 或 Flexible 讓它能縮小，溢位就消失了。這個錯誤訊息不是告訴你某個東西太大；它是在告訴你，沒有任何東西被允許變小。

其他錯誤各有自己的簽名。「unbounded height」錯誤意味著一個需要有限高度的 widget（例如 ListView）被放進一個給它無限高度的父節點裡，例如一個沒有有界父節點的 Column。修正方法通常是將清單包進 Expanded，或用 SizedBox 給它固定高度。「setState() called after dispose()」錯誤意味著一個非同步回呼在 widget 已從樹中移除後才完成。修正方法是在呼叫 setState 前檢查 mounted，或在 dispose 中取消 future 或訂閱。「Multiple widgets used the same GlobalKey」錯誤意味著樹中有兩個 widget 共用一個 GlobalKey，破壞了框架在重建之間配對 element 的能力。這些錯誤各有典型成因與典型修正，而報告幾乎總是會點名牽涉其中的 widget。

更深的教訓是，Flutter 把錯誤當作一等公民的輸出。在 debug 模式，FlutterError.onError 會印出詳細報告與紅色方塊。在 release 模式，同一個錯誤會被記錄，但不會顯示紅色方塊，因為使用者不該看到內部細節。你可以覆寫 FlutterError.onError 把報告轉發給崩潰服務，也可以覆寫 ErrorWidget.builder 來繪製自訂的備援畫面而非紅色方塊。團隊有時在 debug 版本也這樣做，讓示範時的失敗看起來不那麼嚇人。理解紅色畫面是診斷工具而非當機，會改變你對它的反應：不再重啟應用然後祈禱，而是讀報告、找到被點名的 widget、修正它描述的具體問題。

## Key Takeaway

Flutter's red screen is a structured diagnostic that names the failing widget and the constraints involved, so the fastest path to a fix is reading the report rather than restarting the app.

## Related Concepts
- FlutterError.onError
- RenderFlex Overflow

## Diagram
```mermaid
flowchart TD
    A[Exception thrown during build layout or paint] --> B[Framework catches exception]
    B --> C[Prints structured error report to console]
    B --> D[Paints red box in place of failing widget]
    C --> E[Exception type and message]
    C --> F[Error causing widget and widget tree]
    C --> G[Constraints and overflow amount]
    D --> H[App keeps running]
    F --> H
    G --> H
```
