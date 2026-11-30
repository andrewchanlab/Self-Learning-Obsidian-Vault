---
title: "2026-11-24 - Flutter - Learning Point 85"
tags:
  - learning
  - flutter
created: 2026-11-24
---

# Widget Rebuilds and the Rebuild Boundary: Why Some Trees Rebuild and Others Do Not

## English

Every Flutter developer eventually hits this: you call `setState` on a small widget, and suddenly a whole screen flashes or a list scrolls to the top. The cause is almost always a misunderstanding of what 'rebuild' means. When a `State` object calls `setState`, Flutter marks that `StatefulElement` dirty and schedules it for rebuild on the next frame. Rebuild means `build()` runs again, producing a fresh widget description. It does not mean the render tree is thrown away — Flutter's diffing (reconciliation) compares the new widget tree against the old one, keyed by widget type and position, and only updates the `Element`s and `RenderObject`s that actually changed. The cost of a rebuild is the Dart work of calling `build()`, plus the cost of any new objects you allocate inside it. Nothing is re-laid-out or re-painted unless the diff shows a real change.

The critical skill is knowing where the rebuild boundary lies. A `StatefulWidget`'s `build()` runs when its own `State` changes, when its parent rebuilds and passes it new constructor arguments (even identical ones — Flutter does not deep-compare by default), or when an `InheritedWidget` it depends on changes. That last case is the surprising one: `Theme.of(context)`, `MediaQuery.of(context)`, `Provider.of<X>(context)` all register a dependency, so when the underlying data changes, every widget that called `.of(context)` is marked dirty — even if it does not use the value in any visible way. This is why wrapping a whole screen in a `Provider` and reading it at the top can cause the entire screen to rebuild on every model change.

The classic fix is to push the rebuild boundary down. Instead of reading `Provider.of<Cart>(context)` in the root of a screen and passing `cart.items` down through five widgets, wrap only the widget that actually displays the cart count in a `Consumer<Cart>` or `context.watch<Cart>()`, and let the rest of the tree be unaffected. Similarly, `const` constructors are a real optimisation: a `const Text('Hello')` is canonicalised at compile time, so when the parent rebuilds, the identical `const` widget short-circuits the diff and Flutter skips that subtree entirely. Marking widgets `const` where possible is one of the cheapest performance wins in Flutter.

Another lever is `RepaintBoundary`. It does not affect rebuilds — it affects painting. Wrapping a widget that animates independently (a spinner, a video, a scrolling list inside a static page) in a `RepaintBoundary` tells the compositor to give it its own layer, so repainting it does not force the rest of the screen to repaint. The two concepts are often confused: rebuild is Dart-side widget description, repaint is GPU-side pixel work. `RepaintBoundary` helps the second, `const` and `Consumer` help the first. A common bug is adding `RepaintBoundary` everywhere hoping to fix rebuild jank — it does nothing for that.

Finally, `BuildContext` matters here. Calling `.of(context)` registers a dependency on the specific `InheritedWidget` that context points at. If you accidentally pass a `BuildContext` from high in the tree into a callback that runs later, you may register a dependency on the wrong element, or worse, use a context that has been unmounted. The Flutter DevTools 'Widget Inspector' and the 'Highlight Rebuilds' option (available in debug builds) let you literally see which widgets rebuild on each frame — an invaluable tool for diagnosing 'why is this slow' problems. The mental model to internalise: rebuilds are cheap if they are small and scoped, expensive if they are wide and unnecessary, and the tools to check are always one click away in DevTools.

## 中文

每個 Flutter 開發者遲早會遇到：你在一個小 widget 上呼叫 `setState`，結果整個畫面閃一下或列表跳回頂端。原因幾乎總是對「重建」的誤解。當一個 `State` 物件呼叫 `setState` 時，Flutter 把那個 `StatefulElement` 標記為 dirty，並排進下一幀重建。重建的意思是 `build()` 再跑一次，產生新的 widget 描述。它不代表 render tree 被丟掉——Flutter 的 diff（reconciliation）會把新的 widget tree 跟舊的比對，以 widget 型別與位置為鍵，只更新真正改變的 `Element` 與 `RenderObject`。重建的成本是呼叫 `build()` 的 Dart 工作，加上你在裡面配置的新物件。除非 diff 顯示真的有變化，否則不會重新排版或重繪。

關鍵技能是知道重建邊界在哪。一個 `StatefulWidget` 的 `build()` 會在以下情況執行：自己的 `State` 改變、父層重建並傳入新的建構參數（即使參數一樣——Flutter 預設不做深度比較）、或它依賴的 `InheritedWidget` 改變。最後一種最令人意外：`Theme.of(context)`、`MediaQuery.of(context)`、`Provider.of<X>(context)` 都會註冊依賴，所以底層資料一變，每個呼叫過 `.of(context)` 的 widget 都會被標記為 dirty——即使它根本沒在畫面上用到那個值。這就是為什麼把整個畫面包在 `Provider` 裡、在最上層讀取，會讓每次 model 變動都重建整個畫面。

經典解法是把重建邊界往下推。與其在畫面根部讀 `Provider.of<Cart>(context)` 再把 `cart.items` 一層傳五層，不如只把真正顯示購物車數量的 widget 包在 `Consumer<Cart>` 或 `context.watch<Cart>()` 裡，讓樹的其餘部分不受影響。同樣地，`const` 建構子是實實在在的優化：`const Text('Hello')` 在編譯期就被正規化，所以父層重建時，相同的 `const` widget 會短路 diff，Flutter 直接跳過整棵子樹。在能用的地方標上 `const`，是 Flutter 裡最便宜的效能優化之一。

另一個槓桿是 `RepaintBoundary`。它不影響重建——它影響繪製。把一個獨立動畫的 widget（轉圈圈、影片、靜態頁面中會滾動的列表）包在 `RepaintBoundary` 裡，等於告訴合成器給它自己的圖層，重繪它就不會逼整個畫面重繪。這兩個概念常被搞混：重建是 Dart 端的 widget 描述，重繪是 GPU 端的像素工作。`RepaintBoundary` 幫的是後者，`const` 與 `Consumer` 幫的是前者。常見的錯誤是到處加 `RepaintBoundary` 想修重建造成的卡頓——那完全沒用。

最後，`BuildContext` 在這裡很重要。呼叫 `.of(context)` 會對該 context 指向的特定 `InheritedWidget` 註冊依賴。如果你不小心把樹高處的 `BuildContext` 傳進稍後執行的回呼，你可能對錯誤的 element 註冊依賴，更糟的是用了已經 unmount 的 context。Flutter DevTools 的「Widget Inspector」與「Highlight Rebuilds」選項（debug 版本可用）讓你實際看到每幀哪些 widget 重建——這是診斷「為什麼這麼慢」的無價工具。要內化的心智模型是：重建若範圍小又精準就很便宜，若範圍大又不必要就很貴，而檢查的工具永遠在 DevTools 裡點一下就有。

## Key Takeaway

Rebuilds are Dart-side widget re-description scoped by dependency and position, not full re-rendering, so pushing rebuild boundaries down with const, Consumer, and scoped context reads is the core performance discipline.

## Related Concepts
- RepaintBoundary
- InheritedWidget dependency

## Diagram
```mermaid
flowchart TD
    A[setState called] --> B[StatefulElement marked dirty]
    B --> C[build runs again]
    C --> D[New widget tree produced]
    D --> E[Reconciliation diff]
    E --> F[Changed Elements updated]
    E --> G[Unchanged subtrees kept]
    H[InheritedWidget dependency change] --> B
    H --> I[Boundary widgets rebuild]
```
