---
title: "2026-12-15 - Flutter - Learning Point 148"
tags:
  - learning
  - flutter
created: 2026-12-15
---

# Ink, Ripples, and Material's Paint Layer

## English

When you tap a Material button or a ListTile, a circular ripple expands from the touch point. That effect is not drawn by the button itself — it is painted by an InkFeature registered on the nearest Material ancestor. A Material widget owns a layer of ink effects; children that want to draw ink (InkWell, InkResponse, Ink, InkDecoration) look upward for that Material and register themselves with it. Because the Material paints all ink features in one place, ripples can spread across a whole card, under a text label, and be clipped by the Material's shape — something no child widget could do on its own.

This explains a classic Flutter gotcha: an InkWell placed inside a Container with a colour will show no ripple. The Container's decoration is painted on top of the Material, so the ink appears underneath it and is invisible. The fix is to move the colour onto the Material itself (via its color property or an Ink widget) or to use an Ink with a decoration that registers as an ink feature. Another related trap is a widget with an opaque background sitting between the InkWell and the Material — the ink still paints below it.

Ink widgets are the declarative way to paint decorations that live on the Material's ink layer rather than in the widget's own paint. Ink takes a decoration and a child and paints the decoration as an InkDecoration, so it participates in the same clipping and ordering as ripples. This matters for shapes: a rounded Material with clipBehavior set will clip its ink, giving you ripples that respect rounded corners without any extra work.

The ripple animation itself is driven by the Material's ink controller and respects the theme's splash factory — Material 3 uses different splash behaviour from Material 2, and you can supply a custom InteractiveInkFeatureFactory to change the look entirely. Ripples also respond to the platform's reduced-motion setting, and on some platforms the highlight instead of a splash is preferred. If you build a custom button from GestureDetector alone, you get none of this for free: no ripple, no focus highlight, no hover overlay, no keyboard activation semantics.

So the practical rule is simple: if a tappable surface should look like Material, let a Material ancestor exist and use InkWell, not GestureDetector. Reserve raw gesture detection for drags, long presses on non-Material surfaces, and custom hit-testing where the ink layer would get in the way.

## 中文

當你點選 Material 按鈕或 ListTile 時，一圈漣漪會從觸控點擴散開來。這個效果並不是由按鈕自己畫的 — 它是由註冊在最近一個 Material 祖先上的 InkFeature 所繪製。Material 元件擁有一層墨跡效果；想要畫墨跡的子元件（InkWell、InkResponse、Ink、InkDecoration）會往上尋找那個 Material 並向它註冊。因為 Material 在同一個地方繪製所有墨跡特徵，漣漪才能橫跨整張卡片、延伸到文字標籤底下，並被 Material 的形狀裁切 — 這是任何子元件單靠自己都做不到的事。

這解釋了一個經典的 Flutter 陷阱：放在有顏色的 Container 裡的 InkWell 不會顯示漣漪。Container 的裝飾是畫在 Material 之上的，所以墨跡出現在它下面而看不見。解法是把顏色移到 Material 本身（透過它的 color 屬性，或改用 Ink 元件），或者使用帶有裝飾、會註冊為墨跡特徵的 Ink。另一個相關的陷阱是：一個不透明背景的元件夾在 InkWell 與 Material 之間 — 墨跡仍然畫在它下方。

Ink 元件是宣告式地繪製「住在 Material 墨跡層」而非元件自身繪製層的裝飾。Ink 接受一個 decoration 與一個 child，並把該裝飾畫成 InkDecoration，因此它會與漣漪參與相同的裁切與排序。這對形狀很重要：一個設定了 clipBehavior 的圓角 Material 會裁切它的墨跡，於是漣漪自然尊重圓角，不需額外工作。

漣漪動畫本身由 Material 的墨跡控制器驅動，並尊重主題的 splash factory — Material 3 的漣漪行為與 Material 2 不同，你也可以提供自訂的 InteractiveInkFeatureFactory 徹底改變外觀。漣漪同樣會回應平臺的「減少動態效果」設定，而在某些平臺上偏好用高亮而非漣漪。如果你只用 GestureDetector 自製按鈕，這些好處你一個都拿不到：沒有漣漪、沒有焦點高亮、沒有滑鼠懸停覆蓋、也沒有鍵盤啟動的語意。

所以實務上的規則很簡單：如果一個可點選的表面應該看起來像 Material，就讓 Material 祖先存在，並使用 InkWell 而不是 GestureDetector。把原始手勢偵測留給拖曳、非 Material 表面上的長按，以及墨跡層會造成幹擾的自訂命中測試。

## Key Takeaway

Ripples are painted by the nearest Material ancestor's ink layer, so a coloured Container between an InkWell and its Material silently hides the effect.

## Related Concepts
- Material widget and elevation
- GestureDetector versus InkWell

## Diagram
```mermaid
flowchart TD
    A[Tap on InkWell] --> B[Find nearest Material ancestor]
    B --> C[Register InkFeature with Material]
    C --> D[Material ink layer paints all features]
    D --> E[Ripple expands and is clipped by Material shape]
    F[Container color between InkWell and Material] --> G[Paints on top of ink]
    G --> H[Ripple hidden underneath]
    I[Ink widget decoration] --> C
```
