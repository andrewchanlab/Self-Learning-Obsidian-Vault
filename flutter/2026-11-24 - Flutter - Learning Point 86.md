---
title: "2026-11-24 - Flutter - Learning Point 86"
tags:
  - learning
  - flutter
created: 2026-11-24
---

# Layout Constraints in Practice: Debugging 'RenderFlex Overflowed' and the Unbounded Height Problem

## English

The Flutter layout error 'A RenderFlex overflowed by X pixels on the bottom' is the most common runtime complaint in the framework, and almost every occurrence traces back to the same misunderstanding: in Flutter, a parent passes constraints down to a child, the child picks a size within those constraints, and the parent positions it. Constraints are a `BoxConstraints` object with `minWidth`, `maxWidth`, `minHeight`, `maxHeight`. When a `Column` is placed inside an unbounded-height parent (like a `SingleChildScrollView` or a `ListView`), it receives `maxHeight: infinity`. A `Column` wants to size itself to its children's total height, but any child that tries to fill available space — `Expanded`, `Flexible`, `Spacer`, a `ListView` — cannot resolve because 'available space' is infinite. The framework throws an overflow error or an 'unbounded height' assertion.

The fix is to give the `Column` a bounded height. Options: wrap the `Column` in a `SizedBox(height: 400)`, replace the outer `SingleChildScrollView` with a `CustomScrollView` and use slivers (so the `Column` never needs to know its own height), or replace the `Column` with a `ListView` or `SliverList` that sizes children lazily. Each fix encodes a different intent. The `SizedBox` says 'I know this section is exactly 400 tall' — fine for a header. The sliver approach says 'this section grows with content and the outer scroll view handles it' — the right choice for a mixed page of fixed headers and dynamic lists. Understanding this is the difference between fighting Flutter layout and using it.

The mirror-image problem is horizontal: a `Row` inside a horizontal `ListView` or inside an unbounded-width parent will overflow if any child is `Expanded` or a `TextField` (which wants infinite width by default). The fix is `Flexible` or a fixed `SizedBox(width: ...)`, or wrapping the whole row in a `SingleChildScrollView(scrollDirection: Axis.horizontal)`. The rule of thumb: `Expanded` only works inside a `Flex` (Row/Column) that has a bounded main axis. If you find yourself adding `Expanded` and getting an overflow, the parent is usually the problem, not the child.

A related trap is `IntrinsicHeight` and `IntrinsicWidth`. These widgets ask children for their intrinsic size — the size they would take with no external constraints — and then size the parent to fit. They work, but they are expensive because they force a second layout pass, and they interact badly with lazy widgets like `ListView` (which refuses to report an intrinsic size). Use them sparingly, and prefer `Table`, `Row` with `CrossAxisAlignment.stretch`, or explicit sizing when you can. The `IntrinsicHeight` widget is a red flag in a code review; ask whether the same layout can be achieved with `CrossAxisAlignment.stretch` on a `Row`.

Debugging overflow is easier than it looks once you know the tools. In debug builds, Flutter paints a yellow-and-black striped banner on the overflowing edge, so you can see which widget overflowed. The error message names the widget and the pixel amount. `debugPaintSizeEnabled = true` (set in `main()` before `runApp`) draws layout bounds, padding, and constraints on screen — invaluable for understanding what constraints a widget actually received. The Flutter DevTools 'Layout Explorer' shows the constraint chain of any selected widget, from root to leaf. Combining these three — the yellow stripes, the error message, and the Layout Explorer — turns layout debugging from guesswork into a five-minute investigation. The mental model to build: constraints flow down, sizes flow up, and any widget that tries to size itself against an infinite constraint is the one that will break.

## 中文

Flutter 的版面錯誤「A RenderFlex overflowed by X pixels on the bottom」是框架裡最常見的執行期抱怨，幾乎每次發生都追溯到同一個誤解：在 Flutter 裡，父層把約束往下傳給子層，子層在約束範圍內挑一個尺寸，父層再把它擺好。約束是一個 `BoxConstraints` 物件，帶 `minWidth`、`maxWidth`、`minHeight`、`maxHeight`。當一個 `Column` 被放進高度無界的父層（例如 `SingleChildScrollView` 或 `ListView`），它收到的 `maxHeight` 是無限大。`Column` 想依子層總高度決定自己的尺寸，但任何想填滿可用空間的子層——`Expanded`、`Flexible`、`Spacer`、`ListView`——都無法計算，因為「可用空間」是無限的。框架於是丟出溢出錯誤或「unbounded height」斷言。

解法是給 `Column` 一個有界高度。選項有：把 `Column` 包進 `SizedBox(height: 400)`；把外層 `SingleChildScrollView` 換成 `CustomScrollView` 並用 sliver（這樣 `Column` 永遠不需要知道自己的高度）；或把 `Column` 換成 `ListView` 或 `SliverList`，讓子層惰性決定尺寸。每種修法都編碼了不同的意圖。`SizedBox` 說的是「我知道這段剛好 400 高」——適合頁首。sliver 的做法說的是「這段隨內容成長，外層卷動視圖負責」——混合固定頁首與動態列表的頁面就該這樣做。懂這個，就是「跟 Flutter 版面搏鬥」與「善用 Flutter 版面」的分水嶺。

鏡像問題是水平方向：一個 `Row` 放進水平 `ListView` 或寬度無界的父層，只要有任何子層是 `Expanded` 或 `TextField`（預設想要無限寬）就會溢出。解法是 `Flexible`、固定 `SizedBox(width: ...)`，或把整個 row 包進 `SingleChildScrollView(scrollDirection: Axis.horizontal)`。經驗法則是：`Expanded` 只在主軸有界的 `Flex`（Row/Column）裡有效。如果你發現自己加了 `Expanded` 卻還是溢出，通常問題在父層，不在子層。

相關的陷阱是 `IntrinsicHeight` 與 `IntrinsicWidth`。這些 widget 會向子層詢問它們的內在尺寸——在沒有外部約束時會取的尺寸——再讓父層配合。它們能用，但很貴，因為會逼出第二次排版，而且跟 `ListView` 這類惰性 widget 互動很差（後者拒絕回報內在尺寸）。少用為妙，能的話優先用 `Table`、`Row` 配 `CrossAxisAlignment.stretch`，或明確指定尺寸。`IntrinsicHeight` 在程式碼審查裡是紅旗；問問同樣的版面能不能用 `Row` 上的 `CrossAxisAlignment.stretch` 達成。

只要知道工具，除錯溢出比看起來容易。在 debug 版本，Flutter 會在溢出的邊緣畫黃黑條紋，讓你看到是哪個 widget 溢出。錯誤訊息會寫出 widget 名稱與像素數量。`debugPaintSizeEnabled = true`（在 `main()` 裡、`runApp` 之前設定）會在畫面上畫出版面邊界、padding 與約束——對理解 widget 實際收到什麼約束極有價值。Flutter DevTools 的「Layout Explorer」顯示任何選中 widget 從根到葉的約束鏈。把這三樣——黃條紋、錯誤訊息、Layout Explorer——結合起來，版面除錯就從猜謎變成五分鐘的調查。要建立的心智模型是：約束往下流，尺寸往上流，任何想對著無限大約束決定自身尺寸的 widget，就是會壞掉的那個。

## Key Takeaway

Overflow errors almost always mean a widget tried to size itself against an infinite constraint, and the fix is to bound the parent with SizedBox, slivers, or a lazy list rather than patching the child.

## Related Concepts
- BoxConstraints
- Slivers

## Diagram
```mermaid
flowchart TD
    A[Parent passes BoxConstraints down] --> B{Is maxHeight infinite}
    B -->|yes| C[Column gets unbounded height]
    C --> D[Expanded or Flexible cannot resolve]
    D --> E[RenderFlex overflowed error]
    B -->|no| F[Column sizes within bounds]
    E --> G[Fix give bounded height]
    G --> H[SizedBox or slivers or ListView]
```
