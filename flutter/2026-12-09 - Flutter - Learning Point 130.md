---
title: "2026-12-09 - Flutter - Learning Point 130"
tags:
  - learning
  - flutter
created: 2026-12-09
---

# Widget Composition Patterns: Building Reusable, Testable UI Components

## English

One of Flutter's greatest strengths is that everything is a widget, which means you can compose small, focused widgets into larger ones just as you would compose functions. However, many developers coming from other frameworks fall into the trap of building monolithic widgets with dozens of parameters, which quickly become hard to read, test, and maintain. A better approach is to favour composition over configuration: instead of adding a new boolean flag to an existing widget, extract a new widget that wraps or extends the behaviour you need. This keeps each widget's API surface small and its responsibility clear.

A practical pattern is to create small, single-purpose widgets that accept a child or a builder callback. For example, a `CardWrapper` widget might accept a `child` and apply consistent padding, elevation, and theming. A `LoadingOverlay` widget might accept a `child` and a `isLoading` boolean, and render a spinner on top when loading. These small widgets are easy to test in isolation, easy to reuse across screens, and easy to change without affecting unrelated parts of the app. They also make the widget tree shallower and more readable, because each level of the tree has a clear, descriptive name.

Another important pattern is the use of builder callbacks, such as `LayoutBuilder`, `Builder`, or custom `WidgetBuilder` functions, to defer the construction of a subtree until it is actually needed or until some context is available. This is particularly useful when a widget needs to know its parent's constraints or inherited data before deciding what to build. Builder callbacks also help avoid rebuilding large subtrees when only a small part needs to change.

Testing is a major beneficiary of good composition. A small widget with a focused responsibility can be tested with a widget test that pumps just that widget and asserts on its output, without needing to set up the entire app. This makes tests faster, more reliable, and easier to understand. It also encourages developers to write tests in the first place, because the barrier to entry is low.

Finally, composition patterns make it easier to adopt design systems and theming. If your widgets are small and consistent, you can change the look and feel of the entire app by updating a few shared widgets or theme extensions, rather than hunting through dozens of files for hardcoded values. The result is a codebase that is more maintainable, more testable, and more enjoyable to work with.

## 中文

Flutter 最大嘅優勢之一，就係所有嘢都係 widget，即係你可以將細小、專注嘅 widget 組合成更大嘅 widget，就好似組合函數咁。不過，好多由其他框架轉過嚟嘅開發者都會跌入一個陷阱：建立有幾十個參數嘅巨型 widget，好快就會變得難讀、難測試、難維護。更好嘅做法係傾向組合而唔係配置：與其喺現有 widget 加一個新嘅布林旗標，不如抽出一個新 widget 去包裝或者擴展你需要嘅行為。咁樣每個 widget 嘅 API 表面積都會保持細小，職責清晰。

一個實用嘅模式係建立細小、單一用途嘅 widget，接受一個 child 或者 builder 回呼。例如，一個 `CardWrapper` widget 可能接受一個 `child`，然後套用一致嘅內邊距、陰影同主題。一個 `LoadingOverlay` widget 可能接受一個 `child` 同一個 `isLoading` 布林值，喺載入時喺上面顯示轉圈。呢啲細 widget 好容易獨立測試、好容易跨螢幕重用，亦好容易修改而唔影響 app 其他無關部分。佢哋亦令 widget 樹更淺、更易讀，因為樹嘅每一層都有一個清晰、描述性嘅名。

另一個重要模式係用 builder 回呼，例如 `LayoutBuilder`、`Builder`，或者自訂嘅 `WidgetBuilder` 函數，去延遲建構子樹，直到真正需要或者有某啲 context 可用為止。呢個喺 widget 需要知道父層約束或者繼承數據先決定建構咩嘅時候特別有用。Builder 回呼亦幫手避免喺只有一小部分需要改變嘅時候重建大型子樹。

測試係良好組合嘅主要受益者。一個職責專注嘅細 widget 可以用 widget 測試去測試，只需 pump 嗰個 widget 並斷言佢嘅輸出，唔需要設定成個 app。咁樣令測試更快、更可靠、更易理解。佢亦鼓勵開發者一開始就寫測試，因為入門門檻低。

最後，組合模式令採用設計系統同主題更容易。如果你嘅 widget 細小而且一致，你可以透過更新幾個共用 widget 或者主題擴展，去改變成個 app 嘅外觀同感覺，而唔需要喺幾十個檔案入面搵硬編碼值。結果係一個更易維護、更易測試、更好用嘅程式碼庫。

## Key Takeaway

Favour composition over configuration: small, single-purpose widgets with clear APIs are easier to test, reuse, and maintain than large widgets with many parameters.

## Related Concepts
- Composition Over Configuration
- Widget Testing

## Diagram
```mermaid
flowchart TD
    A[Monolithic Widget] --> B[Many Flags]
    B --> C[Hard to Read]
    B --> D[Hard to Test]
    B --> E[Hard to Maintain]
    A --> F[Composition Refactor]
    F --> G[Small Single Purpose Widgets]
    G --> H[Child and Builder Callbacks]
    H --> I[Reusable Testable UI]
```
