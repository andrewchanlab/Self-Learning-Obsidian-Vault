---
title: "2026-11-20 - Flutter - Learning Point 72"
tags:
  - learning
  - flutter
created: 2026-11-20
---

# Rendering Pipeline: From build() to a Frame on the GPU

## English

Every frame in Flutter is a repeatable pipeline with distinct phases, and understanding the order explains most performance surprises. When something triggers a rebuild, the framework runs build() on dirty widgets, producing new Widget descriptions. Those widgets are reconciled against the Element tree, and only elements whose configuration meaningfully changed mark their RenderObjects dirty. Then layout runs: constraints flow down, sizes flow up, and each RenderObject computes its geometry. After layout, painting produces a layer tree — a retained, cached description of what to draw — and finally compositing hands those layers to the engine, which rasterises them on the GPU.

The key insight is that these phases are not all equal in cost, and they are not all triggered together. A widget that rebuilds but produces an identical subtree stops the cascade early. A RenderObject that gets marked for paint but not layout skips the expensive constraint-solving step. A layer that only moves (a transform change) can be composited without re-rasterising anything, which is why animating a Transform or Opacity is cheaper than animating a layout property like width.

Consider a progress bar that updates every 100ms. If you rebuild the whole screen with setState at the top, you pay for build, layout, and paint across the tree. If instead you isolate the changing value behind a small widget or an AnimatedBuilder, only that subtree rebuilds, and if it is a simple painted rectangle, layout may be skipped entirely. The framework does not magically know what changed — you tell it, either by scoping rebuilds or by using mechanisms like RepaintBoundary to isolate painting.

RepaintBoundary deserves special mention: it creates a new layer, so a repainting child does not force its siblings to repaint. But layers are not free — each consumes GPU memory. Putting a RepaintBoundary around every widget is a classic anti-pattern that trades CPU savings for memory and compositing overhead. The right move is to measure first with DevTools' frame chart, which shows build, layout, paint, and raster times separately, then target the phase that is actually slow.

The mental model to keep: widgets are cheap descriptions, elements are the persistent identity, RenderObjects do the geometry, layers do the drawing, and the engine rasterises. Each boundary is a place where work can be skipped. Performance work in Flutter is largely about widening the gap between what changed and what must be recomputed.

## 中文

Flutter 每一個 frame 都是一條可重複的流水線，分為幾個明確階段；理解它們的次序，就能解釋大部分效能上的意外。當某個東西觸發重建，框架會對 dirty 的 widget 執行 build()，產生新的 Widget 描述。這些 widget 會與 Element tree 對賬（reconcile），只有設定真正改變了的 element 才會把它的 RenderObject 標記為 dirty。接著是 layout：constraints 向下流、sizes 向上回，每個 RenderObject 計算自己的幾何。layout 之後，painting 會產生一棵 layer tree——一份保留、可快取的「要畫什麼」描述——最後 compositing 把這些 layer 交給 engine，在 GPU 上 rasterise。

關鍵洞見是：這些階段的成本並不相等，也不會全部一起被觸發。一個 widget 重建了但產生完全一樣的子樹，cascade 會提早停止。一個 RenderObject 被標記為要 paint 但不用 layout，就跳過了最貴的 constraint solving。一個只是移動的 layer（transform 改變）可以純粹 composite，完全不用重新 rasterise——這就是為何動畫 Transform 或 Opacity 比動畫 width 這類 layout 屬性便宜。

設想一個每 100ms 更新的進度條。如果你在頂層用 setState 重建整個畫面，你要為整棵樹付 build、layout、paint 的代價。相反，若你把變動的值隔離在一個小 widget 或 AnimatedBuilder 後面，就只有那個子樹重建；而如果它只是一個簡單的已繪製矩形，layout 甚至可以完全跳過。框架不會神奇地知道什麼變了——是你告訴它的，方法是收窄重建範圍，或用 RepaintBoundary 之類機制隔離繪製。

RepaintBoundary 值得特別一提：它會建立一個新 layer，所以重繪的子節點不會迫使兄弟節點一併重繪。但 layer 不是免費的——每個都佔用 GPU 記憶體。把 RepaintBoundary 包住每個 widget 是經典的反模式，用記憶體和 compositing 開銷換取 CPU 節省。正確做法是先用 DevTools 的 frame chart 量度——它會分開顯示 build、layout、paint、raster 的時間——然後針對真正慢的那個階段。

要記住的心智模型：widget 是便宜的描述，element 是持久的身份，RenderObject 負責幾何，layer 負責繪製，engine 負責 rasterise。每個邊界都是一個可以跳過工作的位置。Flutter 的效能工作，很大程度上就是擴大「改變了什麼」與「必須重算什麼」之間的差距。

## Key Takeaway

A Flutter frame runs build, layout, paint, and raster as separate phases, and performance work is about making changes stop cascading as early as possible.

## Related Concepts
- Element reconciliation
- RepaintBoundary and layer caching

## Diagram
```mermaid
flowchart TD
    A[Rebuild Triggered] --> B[Build Dirty Widgets]
    B --> C[Reconcile Element Tree]
    C --> D[Mark RenderObjects Dirty]
    D --> E[Layout Constraints Down Sizes Up]
    E --> F[Paint Layer Tree]
    F --> G[Composite Layers]
    G --> H[Rasterize on GPU]
```
