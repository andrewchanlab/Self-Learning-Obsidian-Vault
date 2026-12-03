---
title: "2026-12-03 - Flutter - Learning Point 113"
tags:
  - learning
  - flutter
created: 2026-12-03
---

# RepaintBoundary and the Cost of Repainting: Separating What Changes From What Does Not

## English

Flutter's rendering pipeline has two expensive phases that beginners often conflate: building (running build() to produce widgets) and painting (rasterising the resulting RenderObjects into pixels). RepaintBoundary is a widget that addresses the second phase. It inserts a marker into the render tree telling the compositor 'this subtree can be painted into its own layer'. When something inside that subtree changes, only that layer needs repainting; the rest of the screen can be reused as a cached texture. Without a boundary, a change anywhere in a layer forces the whole layer to repaint.

The classic example is an animated spinner next to a large static list. If both live in the same repaint layer, every tick of the spinner forces the entire list to be repainted, even though the list has not changed. Wrapping the spinner in a RepaintBoundary isolates it: the spinner repaints on its own layer, and the list's layer is reused frame after frame. The same pattern applies to a progress bar over a video, a blinking cursor in a long text field, or a cursor animation on a chart. The rule of thumb: wrap things that animate independently of their surroundings.

But RepaintBoundary is not free, and overusing it is a real anti-pattern. Each boundary creates a new layer, and each layer costs memory (a texture) and a compositing operation on the GPU. If you wrap every widget in a RepaintBoundary, you end up with hundreds of layers, and the compositor spends more time merging them than it would have spent repainting. The framework already inserts boundaries automatically in some places — for example, ListView adds them around items in certain configurations, and the framework wraps the root of each route. Adding your own should be a deliberate, measured decision.

The way to measure is with DevTools' performance overlay or the `--profile` build mode. Turn on the 'Highlight repaints' option in the widget inspector to see which layers are repainting each frame; colours flash when a layer repaints. If a large static area flashes every frame, that is a signal to add a boundary. If a tiny area flashes and nothing else does, you probably do not need one. Profiling beats guessing, because the cost of a boundary depends on the size of the layer and how often it would otherwise repaint.

A related but distinct tool is `shouldRepaint` on a CustomPainter. When you use CustomPaint, the painter's `shouldRepaint(oldDelegate)` method is called before repainting, and returning false tells Flutter 'nothing changed, skip the paint'. This is the same idea at a finer grain: instead of isolating a subtree into a layer, you tell the painter itself that its output is unchanged. Combining a RepaintBoundary around a CustomPaint with a correct `shouldRepaint` implementation is the standard way to build a chart or canvas widget that animates smoothly without repainting the whole screen.

## 中文

Flutter 的算繪管線有兩個昂貴階段，初學者常把它們混為一談：建構（執行 build() 產生 widget）與繪製（把產生的 RenderObject 光柵化成畫素）。RepaintBoundary 這個 widget 處理的是第二階段。它在 render tree 中插入一個標記，告訴合成器（compositor）「這棵子樹可以畫進自己的圖層」。當該子樹內某東西改變時，只有那個圖層需要重繪；螢幕其餘部分可以當作快取的紋理重用。沒有邊界的話，圖層內任何一處改變都會逼整個圖層重繪。

經典例子是一個動畫 spinner 旁邊放著一個大型靜態清單。若兩者位於同一個重繪圖層，spinner 每一格都會逼整個清單重繪，即使清單根本沒變。把 spinner 包進 RepaintBoundary 就能隔離它：spinner 在自己的圖層重繪，清單的圖層則一幀接一幀地被重用。同樣模式適用於影片上的進度條、長文字欄中閃爍的遊標，或圖表上的遊標動畫。經驗法則是：把那些與周圍獨立動畫的東西包起來。

但 RepaintBoundary 不是免費的，過度使用是真正的反模式。每個邊界都會建立一個新圖層，而每個圖層都要花記憶體（一張紋理）與 GPU 上的一次合成操作。如果你把每個 widget 都包進 RepaintBoundary，最後會有數百個圖層，合成器花在合併它們的時間會比原本重繪還多。框架本身已在某些地方自動插入邊界——例如 ListView 在某些設定下會在專案周圍加入，框架也會在每個路由的根節點包一層。自己加邊界應該是有意識、有量測的決定。

量測方式是使用 DevTools 的效能覆蓋層，或 `--profile` 建構模式。在 widget inspector 開啟「Highlight repaints」選項，就能看到每一幀哪些圖層在重繪；圖層重繪時顏色會閃爍。若一大片靜態區域每幀都閃，那就是該加邊界的訊號。若只有一小塊在閃、其他都沒動，你大概不需要。量測勝過猜測，因為邊界的成本取決於圖層大小，以及它原本會多常重繪。

一個相關但不同的工具是 CustomPainter 上的 `shouldRepaint`。當你使用 CustomPaint 時，繪製器的 `shouldRepaint(oldDelegate)` 方法會在重繪前被呼叫，回傳 false 等於告訴 Flutter「沒東西改變，跳過繪製」。這是同一概念在更細粒度上的應用：不是把子樹隔離成圖層，而是告訴繪製器本身它的輸出沒變。在 CustomPaint 外包一層 RepaintBoundary，並正確實作 `shouldRepaint`，是打造流暢動畫圖表或畫布 widget、又不會重繪整個螢幕的標準做法。

## Key Takeaway

RepaintBoundary isolates subtrees into their own layers so unrelated animations do not force the whole screen to repaint, but it must be measured with profiling because every layer costs memory and compositing time.

## Related Concepts
- Rendering pipeline and frame budget
- CustomPaint and CustomPainter

## Diagram
```mermaid
flowchart TD
    A[Widget changes] --> B[Build phase]
    B --> C[Paint phase]
    C --> D[Repaint layer]
    D --> E{RepaintBoundary present}
    E -->|yes| F[Repaint isolated subtree only]
    E -->|no| G[Repaint whole layer]
    F --> H[Other layers reused from cache]
    G --> H
```
