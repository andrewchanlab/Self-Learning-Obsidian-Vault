---
title: "2026-12-13 - Flutter - Learning Point 143"
tags:
  - learning
  - flutter
created: 2026-12-13
---

# Learning Flutter From Another Framework: Translating React, SwiftUI, and Android Mental Models

## English

If you arrive at Flutter from React, SwiftUI, or Android's View system, you already have most of the concepts — you just need a translation table. React's component maps to a Flutter widget; JSX maps to Dart's builder-style `build()` method; props map to constructor arguments; `useState` maps roughly to `StatefulWidget` plus `setState`. But the mapping is not exact, and the differences are where bugs and frustration live. Understanding them deliberately saves months of fighting the framework.

Start with React. In React, a component re-renders when its props or state change, and the framework reconciles a virtual DOM against the real DOM. In Flutter, the widget tree is the virtual tree, but there is no DOM — there is an element tree and a render tree, and the engine paints directly to a canvas. The consequence is that Flutter's reconciliation is much cheaper per node because widgets are immutable value objects, but also that there is no CSS: layout is expressed through widgets like `Row`, `Column`, `Padding`, and `Expanded`, and styling comes from `Theme` or explicit widget properties. There is no `className`, no cascade, no media queries in the CSS sense — `MediaQuery.of(context)` is a widget-tree lookup, not a stylesheet rule.

From SwiftUI, the resemblance is even stronger: both use declarative composition, both build a fresh tree on every state change, both rely on diffing to keep the UI in sync. The differences are subtle. SwiftUI's property wrappers (`@State`, `@Binding`, `@Environment`) have no direct Flutter equivalent; Flutter uses explicit `State` objects, `InheritedWidget`, and packages like Provider or Riverpod. SwiftUI's modifier chain (`.padding().background()`) maps to nested widgets in Flutter (`Padding(child: Container(...))`), which is more verbose but also more explicit about the tree shape. And SwiftUI's `@Environment` is closer to Flutter's `InheritedWidget` than to `BuildContext`, which is often misunderstood as a bag of services when it is really a handle to a position in the element tree.

From Android's classic View system, the shift is the biggest. There is no XML, no `findViewById`, no imperative mutation of views. You do not call `textView.setText()`; you rebuild the widget with a new string and let Flutter diff it. This feels wasteful at first but is the same trade-off React made: declarative code is easier to reason about, and the diffing is fast enough that the cost is invisible. The `Activity` and `Fragment` lifecycle has no direct analogue; `StatefulWidget` lifecycle methods (`initState`, `dispose`) are per-widget, not per-screen, and there is no configuration-change recreation by default — Flutter handles rotation by rebuilding the tree, not by destroying and recreating the screen.

Finally, the biggest adjustment for anyone coming from a native background is that Flutter does not use platform UI widgets. There is no `UIButton` underneath an `ElevatedButton`; the button is drawn by Flutter's own renderer. This is why the app looks identical on iOS and Android (unless you choose `Cupertino` widgets), and why platform-specific behaviour like text selection handles must be reimplemented rather than inherited. Once you accept that Flutter is its own UI toolkit rather than a wrapper around native ones, the rest of the framework's design decisions — its own gesture system, its own text rendering, its own accessibility tree — stop looking strange and start looking coherent.

## 中文

如果你是從 React、SwiftUI 或 Android 的 View 系統轉來 Flutter，你其實已經有大部分概念——你需要的只是一張對照表。React 的 component 對應 Flutter 的 widget；JSX 對應 Dart 的 builder 風格 `build()`；props 對應建構子引數；`useState` 大致對應 `StatefulWidget` 加 `setState`。但對應並不精確，差異正是 bug 與挫折的來源。刻意理解這些差異，能省下幾個月和框架搏鬥的時間。

先從 React 說起。React 裡 component 在 props 或 state 改變時重新渲染，框架把虛擬 DOM 與真實 DOM 對帳。Flutter 裡 widget 樹就是虛擬樹，但沒有 DOM——有的是 element 樹與 render 樹，引擎直接畫到畫布上。結果是 Flutter 每個節點的對帳成本低很多，因為 widget 是不可變的值物件；但也意味著沒有 CSS：版面靠 `Row`、`Column`、`Padding`、`Expanded` 這類 widget 表達，樣式來自 `Theme` 或明確的 widget 屬性。沒有 `className`、沒有串接、沒有 CSS 意義的 media query——`MediaQuery.of(context)` 是 widget 樹查詢，不是樣式表規則。

從 SwiftUI 來，相似度更高：兩者都是宣告式組合、都在狀態改變時建新樹、都靠 diff 保持 UI 同步。差異很細。SwiftUI 的屬性包裝器（`@State`、`@Binding`、`@Environment`）在 Flutter 沒有直接對應；Flutter 用明確的 `State` 物件、`InheritedWidget`，以及 Provider 或 Riverpod 這類套件。SwiftUI 的修飾鏈（`.padding().background()`）對應 Flutter 的巢狀 widget（`Padding(child: Container(...))`），比較囉嗦，但對樹的形狀更明確。而 SwiftUI 的 `@Environment` 其實更接近 Flutter 的 `InheritedWidget`，而不是 `BuildContext`——後者常被誤解為一堆服務的集合，其實它只是 element 樹中某個位置的把手。

從 Android 經典 View 系統轉過來，落差最大。沒有 XML、沒有 `findViewById`、沒有命令式地改動 view。你不會呼叫 `textView.setText()`；你會用新字串重建 widget，讓 Flutter 去 diff。一開始覺得浪費，但這正是 React 做過的取捨：宣告式程式碼更容易推理，而 diff 快到成本看不見。`Activity` 與 `Fragment` 的生命週期沒有直接對應；`StatefulWidget` 的生命週期方法（`initState`、`dispose`）是每個 widget 各自擁有，不是每個畫面；預設也沒有設定變更重建——Flutter 靠重建樹處理旋轉，而不是銷毀再重建畫面。

最後，對原生背景的人來說最大的調整，是 Flutter 不使用平臺的 UI widget。`ElevatedButton` 底下沒有 `UIButton`；按鈕是 Flutter 自己的渲染器畫的。這就是為什麼 App 在 iOS 與 Android 上看起來一模一樣（除非你選 `Cupertino` widget），也是為什麼文字選取把手這類平臺行為必須重新實作、無法繼承。一旦你接受 Flutter 是它自己的 UI 工具組、而不是原生工具的包裝，框架其餘的設計決定——自己的手勢系統、自己的文字渲染、自己的無障礙樹——就不再奇怪，而是自洽的。

## Key Takeaway

Mapping Flutter onto React, SwiftUI, or Android mental models works for the big ideas but breaks at the details, and knowing exactly where the mapping fails is what makes the transition fast.

## Related Concepts
- Widgets Are Immutable Descriptions
- Composition Over Configuration

## Diagram
```mermaid
flowchart TD
    A[React SwiftUI Android Mental Models] --> B[Map to Flutter Concepts]
    B --> C[Widget Tree Virtual Tree]
    C --> D[Element Tree]
    D --> E[Render Tree]
    E --> F[Engine Paints Canvas]
    B --> G[StatefulWidget and setState]
    G --> C
    B --> H[Builder Style build Method]
    H --> C
```
