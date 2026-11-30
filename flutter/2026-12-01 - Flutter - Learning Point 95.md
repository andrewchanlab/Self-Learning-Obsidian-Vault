---
title: "2026-12-01 - Flutter - Learning Point 95"
tags:
  - learning
  - flutter
created: 2026-12-01
---

# Debugging Layout Without Guesswork: The Render Tree Inspector and Common Overflow Patterns

## English

When a layout goes wrong in Flutter, the error message is usually a wall of yellow-and-black text and a stack of constraints. The skill is reading it systematically. Start with DevTools' Widget Inspector: select a widget on screen, and it shows you the widget, element, and render object side by side, along with the exact constraints passed down and the size returned up. That single view answers 'why is this zero-height' more reliably than any amount of print debugging. In a running app, `debugDumpRenderTree()` prints the same information to the console, and `debugPaintSizeEnabled = true` overlays every box with its bounds so you can see what is actually being laid out.

The classic overflow error, 'A RenderFlex overflowed by N pixels on the right', means a `Row` had children whose combined intrinsic width exceeded the incoming max width. The message names the offending widget, which is your biggest clue. The fix is almost never 'wrap in a smaller font'; it is one of three: wrap the child in `Expanded` or `Flexible` so it can shrink, wrap the `Row` in a `SingleChildScrollView(scrollDirection: Axis.horizontal)` so overflow becomes scroll, or constrain the child with `SizedBox` and let it ellipsize. Choosing among them is a design decision, not a bug fix, and the error is telling you the design has not made that decision yet.

The opposite problem, 'unbounded height' or 'an infinite height constraint', comes from putting a `Column` or `ListView` inside something that does not bound its height, like a `Column` inside a `SingleChildScrollView`. The scroll view offers infinite height to its child, the `Column` tries to size itself to its children, and if any child is also flexible the maths is undefined. The fix is to give the inner content a bounded box: use `shrinkWrap: true` on the list (with the performance caveat that it builds all children), or better, restructure so the scroll view is the outermost widget and the `Column` sits inside it.

Intrinsic sizing errors are subtler. 'RenderBox was not laid out' or 'Cannot hit test a render box with no size' usually means you called `context.size` or did a `GlobalKey` lookup before the first layout pass completed. The widget exists, but its render object has no size yet. Use `WidgetsBinding.instance.addPostFrameCallback` to defer the read until after layout, or `LayoutBuilder` to react to constraints during build instead of reading sizes after the fact. The `GlobalKey` pattern of measuring a widget is a common source of this error and is usually replaceable with `LayoutBuilder` or `CustomMultiChildLayout`.

The meta-skill is to treat every layout error as a question the framework is asking: 'what size do you want this to be?' If you cannot answer in one sentence, the layout is ambiguous by design and you should add an explicit constraint (a `SizedBox`, an `Expanded`, a `Flexible`) to resolve it. Debugging layout is less about fixing code and more about making your intent explicit in the widget tree.

## 中文

當 Flutter 的版面出錯，錯誤訊息通常是一大段黃黑相間的警告文字加上一疊約束。技巧是有系統地讀它。先從 DevTools 的 Widget Inspector 開始：在畫面上選一個 widget，它會並排顯示 widget、element 與 render object，連同往下傳的確切約束與往上回傳的尺寸。這個單一檢視比任何 print 除錯都更可靠地回答「為什麼高度是 0」。在執行中的 app 裡，`debugDumpRenderTree()` 會把同樣的資訊印到主控臺，而 `debugPaintSizeEnabled = true` 會在每個盒子上疊加邊界，讓你看見實際被排版的是什麼。

經典的溢位錯誤「A RenderFlex overflowed by N pixels on the right」，意思是某個 `Row` 的子項合起來的固有寬度超過了傳入的最大寬度。訊息會指出肇事的 widget，這是你最大的線索。修正方式幾乎從來不是「把字型改小」；而是三選一：把子項包進 `Expanded` 或 `Flexible` 讓它可縮、把 `Row` 包進 `SingleChildScrollView(scrollDirection: Axis.horizontal)` 讓溢位變成捲動，或用 `SizedBox` 約束子項並讓它省略號截斷。在這三者中選擇是設計決策，不是 bug 修正，而錯誤是在告訴你設計還沒做出這個決定。

相反的問題，「unbounded height」或「infinite height constraint」，來自把 `Column` 或 `ListView` 放進不限制高度的東西裡，例如 `SingleChildScrollView` 裡的 `Column`。捲動檢視對子項提供無限高度，`Column` 想依子項決定自己的尺寸，而若任何子項也是彈性的，數學就無解。修正方式是給內部內容一個有界的盒子：在清單上用 `shrinkWrap: true`（效能上要留意它會建構所有子項），或更好的是重構讓捲動檢視成為最外層，`Column` 放在裡面。

固有尺寸的錯誤更細微。「RenderBox was not laid out」或「Cannot hit test a render box with no size」通常表示你在第一次 layout 完成前就呼叫了 `context.size` 或做了 `GlobalKey` 查詢。widget 存在，但它的 render object 還沒有尺寸。用 `WidgetsBinding.instance.addPostFrameCallback` 把讀取延後到 layout 之後，或用 `LayoutBuilder` 在 build 期間對約束做出反應，而不是事後讀尺寸。用 `GlobalKey` 量測 widget 的模式是這個錯誤的常見來源，通常可以用 `LayoutBuilder` 或 `CustomMultiChildLayout` 取代。

後設技巧是把每個版面錯誤當成框架在問你的一個問題：「你希望這個多大？」如果你無法用一句話回答，版面在設計上就是模糊的，你應該加上明確的約束（`SizedBox`、`Expanded`、`Flexible`）來解決它。除錯版面與其說是在修程式碼，不如說是在 widget 樹裡把你的意圖講清楚。

## Key Takeaway

Read layout errors as questions about intent, use the Widget Inspector to see constraints and sizes directly, and resolve ambiguity with explicit constraints rather than trial and error.

## Related Concepts
- RenderFlex overflow and Expanded
- LayoutBuilder and post-frame callbacks

## Diagram
```mermaid
flowchart TD
    A[Layout error appears] --> B[Open Widget Inspector]
    B --> C[Select widget on screen]
    C --> D[Read constraints down and size up]
    D --> E{Error type}
    E --> F[RenderFlex overflow]
    E --> G[Unbounded height]
    F --> H[Choose Expanded scroll or SizedBox]
    G --> I[Give inner content bounded box]
```
