---
title: "2026-12-03 - Flutter - Learning Point 111"
tags:
  - learning
  - flutter
created: 2026-12-03
---

# The Build Method Contract: What Flutter Expects From build() and What It Forbids

## English

The build method looks like an ordinary function, but Flutter treats it with strict rules that are easy to violate accidentally. The contract is: build() must be pure with respect to the widget's own state, must return a widget synchronously, and must not have side effects such as starting network requests, mutating fields, or calling setState. The reason is that Flutter may call build() far more often than you expect — when the parent rebuilds, when an InheritedWidget above changes, when the theme changes, when MediaQuery reports a new size, when a locale changes, or when the framework decides an element needs to be re-inflated. A build method that kicks off a fetch will kick off that fetch many times, and a build method that mutates a field will produce different results on different calls, which breaks the framework's assumption that build() is a pure function of inputs.

The classic mistake is starting async work in build(). If you write `FutureBuilder(future: fetchUser())` inline, the future is created on every rebuild, so the FutureBuilder restarts its loading spinner each time the parent rebuilds, and the user sees flicker. The fix is to create the future once — in initState for a StatefulWidget, or in a memoised field — and pass the same Future instance in. The same logic applies to AnimationController, ScrollController, and TextEditingController: these are objects with identity and lifecycle, so they belong in State, not in build().

Another rule: build() must return a widget, not null, and must not throw. If it throws, Flutter catches the error and paints an ErrorWidget (the red box in debug, a grey box in release). That red box is not just cosmetic — it is the framework telling you that a subtree has failed to build, and in release mode the user sees a blank grey area with no information. Wrapping risky subtrees in ErrorWidget.builder overrides or in a custom boundary widget is how production apps avoid shipping a grey void.

There is also a subtle performance rule: build() should be cheap. Flutter calls build() on every dirty element during a frame, and a frame has a budget (roughly 16ms at 60Hz, 8ms at 120Hz). If build() does heavy computation — sorting a list, parsing JSON, computing a layout — that cost is paid on the UI thread and eats the frame budget. Heavy work belongs in initState, didChangeDependencies, or an isolate, and the result should be stored in a field so build() only reads it. The mental model: build() is a describe function, not a do function.

Finally, build() should not depend on anything that is not passed in or read via context. If it reads a global variable, a singleton, or a static field, changes to that value will not trigger a rebuild, and the UI will go stale. The framework only knows to rebuild when setState, an InheritedWidget dependency, or a parent rebuild signals it. So the discipline is: inputs come from constructor parameters, context lookups, or State fields, and nothing else. That keeps the widget tree predictable and makes hot reload behave the way you expect.

## 中文

build 方法表面上看就像一個普通函式，但 Flutter 對它有一套嚴格規則，而且很容易不小心違反。這份契約是：build() 對 widget 自身的狀態而言必須是純粹的（pure），必須同步回傳一個 widget，而且不能有副作用，例如發起網路請求、修改欄位，或呼叫 setState。原因在於 Flutter 呼叫 build() 的頻率遠比你想像中高——父 widget 重建時、上層的 InheritedWidget 改變時、主題改變時、MediaQuery 回報新尺寸時、locale 改變時，或框架判斷某個 element 需要重新膨脹（re-inflate）時，都會呼叫它。若 build 方法會發起請求，那個請求就會被發起很多次；若 build 方法會修改欄位，不同次呼叫就會得到不同結果，破壞框架「build() 是輸入的純函式」這個假設。

最經典的錯誤是在 build() 裡啟動非同步工作。如果你寫 `FutureBuilder(future: fetchUser())` 並直接內聯，這個 future 會在每次重建時重新建立，於是 FutureBuilder 每次父層重建都會重新開始載入動畫，使用者就會看到閃爍。正確做法是隻建立一次 future——在 StatefulWidget 的 initState 建立，或存成一個記憶化（memoised）的欄位——然後每次傳入同一個 Future 例項。同樣的邏輯適用於 AnimationController、ScrollController 和 TextEditingController：這些物件有身份（identity）與生命週期，所以應該放在 State 裡，而不是 build() 裡。

另一條規則是：build() 必須回傳 widget，不能回傳 null，也不能丟擲例外。如果它丟擲例外，Flutter 會攔截錯誤並畫出 ErrorWidget（debug 模式下是紅框，release 模式下是灰框）。紅框不只是裝飾——它是框架在告訴你某個子樹建構失敗；而在 release 模式下，使用者只會看到一片空白灰區，沒有任何資訊。把有風險的子樹包在 ErrorWidget.builder 覆寫或自訂邊界 widget 裡，就是正式應用避免出貨一片灰色虛空的方法。

還有一條微妙的效能規則：build() 應該很便宜。Flutter 會在每一幀對每個 dirty element 呼叫 build()，而一幀是有預算的（60Hz 下約 16ms，120Hz 下約 8ms）。如果 build() 做了重運算——排序清單、解析 JSON、計算佈局——這個成本就由 UI 執行緒支付，會吃掉幀預算。重工作應該放在 initState、didChangeDependencies 或 isolate 裡，結果存進欄位，讓 build() 只負責讀取。心智模型是：build() 是「描述」函式，不是「執行」函式。

最後，build() 不應該依賴任何沒有透過引數傳入、或沒有透過 context 讀取的東西。如果它讀取全域變數、單例或靜態欄位，那些值的改變不會觸發重建，UI 就會過時。框架只知道要在 setState、InheritedWidget 依賴改變或父層重建時重建。所以紀律是：輸入只來自建構子引數、context 查詢或 State 欄位，別無其他。這樣能讓 widget 樹可預測，也讓 hot reload 如你所願地運作。

## Key Takeaway

Treat build() as a pure, cheap describe function: no side effects, no async work, no heavy computation, and no reads from anything that cannot trigger a rebuild.

## Related Concepts
- Widget lifecycle contract
- FutureBuilder sharp edges

## Diagram
```mermaid
flowchart TD
    A[build called] --> B[parent rebuilds]
    A --> C[inherited widget changes]
    A --> D[theme or media query changes]
    A --> E[locale changes]
    B --> F[build runs again]
    C --> F
    D --> F
    E --> F
    F --> G[pure widget output]
    F --> H[side effects repeat]
    H --> I[fetch restarts or state mutates]
```
