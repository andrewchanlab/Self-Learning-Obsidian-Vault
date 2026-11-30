---
title: "2026-11-24 - Flutter - Learning Point 84"
tags:
  - learning
  - flutter
created: 2026-11-24
---

# Material 3 and the Design System Layer: How Flutter Expresses a Visual Language in Code

## English

Flutter ships two widget libraries out of the box: Material (Google's design language) and Cupertino (Apple's). When you write `ElevatedButton` or `AppBar`, you are not touching the engine — you are calling into a Dart package that composes lower-level widgets like `Padding`, `InkWell`, `ConstrainedBox` and `AnimatedContainer` into a pre-styled shape. This is the key mental model: Material and Cupertino are ordinary Dart packages living in the Flutter SDK, not special primitives. You could, in principle, write your own design library on top of the same building blocks, and many companies do exactly that (a 'design system package' that wraps `Text`, `Container`, `Row` and so on into branded components).

Material 3 (also called Material You) arrived as the default in recent Flutter releases and changed the visual contract significantly: pill-shaped buttons, tonal surfaces derived from a single seed colour, and a `ColorScheme` that is generated from that seed rather than hand-picked. The `ColorScheme.fromSeed(seedColor: ...)` factory computes a full palette — primary, secondary, tertiary, surface, error and their 'container' variants — using tonal-palette algorithms. That is why a single colour pick can restyle an entire app coherently. The `ThemeData` object you pass to `MaterialApp` is the configuration hub: it holds colour, typography (`TextTheme`), shape (`CardTheme`, `ButtonStyle`), elevation and component-specific overrides.

A subtle point: Material widgets read their styling from the nearest `Theme` via an `InheritedWidget` mechanism (specifically `Theme.of(context)`). That means theming is contextual, not global — you can wrap a subtree in a `Theme` widget and every Material widget beneath it will adopt new colours and text styles. This is how dark mode is typically implemented: `MaterialApp` swaps between `theme:` and `darkTheme:` based on `MediaQuery.platformBrightnessOf(context)`, and the entire tree re-themes without a single widget changing its code. It is also how you build a 'branded subsection' — a marketing splash screen with different colours, wrapped in a `Theme` and left alone.

Cupertino is a parallel library with different conventions. `CupertinoPageRoute` gives you the iOS slide-from-right transition and edge-swipe-back gesture; `CupertinoNavigationBar` renders the blurred translucent bar; `CupertinoSwitch` has the iOS pill shape. Flutter does not automatically pick Material on Android and Cupertino on iOS — that is a decision you make per-widget. Many apps use Material everywhere for consistency, some use `Platform.isIOS` checks to swap specific controls, and a few (usually consumer apps targeting iOS users) build with Cupertino wholesale. Mixing is legal but can look inconsistent, so teams usually pick a default and override per-screen.

The practical lesson is that 'Flutter apps look the same everywhere' is a myth caused by defaulting to Material on all platforms. Flutter gives you the raw material to look native on each platform — Cupertino widgets, `Platform` checks, adaptive constructors like `Switch.adaptive` — but it does not force it. Understanding that Material and Cupertino are packages, not the framework itself, is what lets you reason about design systems, theming, and how far you can push the visual identity of your app without touching the engine.

## 中文

Flutter 內建了兩套 widget 函式庫：Material（Google 的設計語言）與 Cupertino（Apple 的）。當你寫 `ElevatedButton` 或 `AppBar` 時，你其實沒有碰到引擎——你是在呼叫一個 Dart 套件，它把 `Padding`、`InkWell`、`ConstrainedBox`、`AnimatedContainer` 這些較低階的 widget 組合成一個預先設定好樣式的形狀。這是關鍵的心智模型：Material 與 Cupertino 是活在 Flutter SDK 裡的普通 Dart 套件，不是什麼特殊原語。原則上你完全可以自己用同樣的積木寫一套設計函式庫，而許多公司正是這麼做（一個「設計系統套件」，把 `Text`、`Container`、`Row` 等包裝成品牌化的元件）。

Material 3（又叫 Material You）在近期的 Flutter 版本成為預設，大幅改變了視覺契約：藥丸形按鈕、由單一種子色衍生出的色調表面，以及一個由種子色生成、而非手工挑選的 `ColorScheme`。`ColorScheme.fromSeed(seedColor: ...)` 這個工廠方法會用色調調色盤演演算法算出整套調色盤——primary、secondary、tertiary、surface、error 以及它們的 container 變體。這就是為什麼選一個顏色就能讓整個 app 一致地換裝。你傳給 `MaterialApp` 的 `ThemeData` 物件是設定樞紐：它裝著顏色、字型（`TextTheme`）、形狀（`CardTheme`、`ButtonStyle`）、高度（elevation）以及各元件的覆寫。

一個細微的重點：Material widget 是透過 `InheritedWidget` 機制（具體來說是 `Theme.of(context)`）從最近的 `Theme` 讀取樣式。這代表主題化是脈絡性的，不是全域的——你可以把一個子樹包在 `Theme` widget 裡，底下每個 Material widget 都會採用新的顏色與文字樣式。深色模式通常就是這樣實作的：`MaterialApp` 依據 `MediaQuery.platformBrightnessOf(context)` 在 `theme:` 與 `darkTheme:` 之間切換，整棵樹就重新換主題，沒有任何 widget 改動自己的程式碼。這也是你打造「品牌化子區塊」的方式——一個用不同顏色的行銷開場畫面，包在 `Theme` 裡，其餘不動。

Cupertino 是一套平行的函式庫，慣例不同。`CupertinoPageRoute` 給你 iOS 從右側滑入的轉場與邊緣滑動返回手勢；`CupertinoNavigationBar` 畫出模糊的半透明導覽列；`CupertinoSwitch` 是 iOS 的藥丸形開關。Flutter 不會在 Android 自動選 Material、在 iOS 自動選 Cupertino——那是你每個 widget 各自決定的事。很多 app 全部用 Material 求一致，有些用 `Platform.isIOS` 判斷來替換特定控制項，少數（通常是主打 iOS 使用者的消費型 app）整套用 Cupertino。混用是合法的，但可能看起來不一致，所以團隊通常選一個預設，再逐畫面覆寫。

實務上的教訓是：「Flutter app 到處長得一樣」是個迷思，成因是所有平臺都預設用 Material。Flutter 給你材料讓你在各平臺看起來原生——Cupertino widget、`Platform` 判斷、像 `Switch.adaptive` 這種自適應建構子——但它不強迫你。理解 Material 與 Cupertino 是套件而非框架本身，正是讓你能思考設計系統、主題化，以及在不碰引擎的前提下把 app 的視覺識別推到多遠的關鍵。

## Key Takeaway

Material and Cupertino are ordinary Dart packages composed from primitive widgets, not engine features, so theming, design systems, and platform-native looks are all choices you make rather than defaults Flutter enforces.

## Related Concepts
- ThemeData
- Cupertino widgets

## Diagram
```mermaid
flowchart TD
    A[Seed Color] --> B[ColorScheme fromSeed]
    B --> C[ThemeData]
    C --> D[MaterialApp]
    D --> E[Theme InheritedWidget]
    E --> F[Material Widgets]
    G[Low Level Widgets] --> F
    F --> H[Rendered UI]
```
