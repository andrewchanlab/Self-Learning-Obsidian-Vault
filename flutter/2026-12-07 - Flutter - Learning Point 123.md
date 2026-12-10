---
title: "2026-12-07 - Flutter - Learning Point 123"
tags:
  - learning
  - flutter
created: 2026-12-07
---

# Widget Rebuilds vs Engine Repaints: Two Different Performance Budgets

## English

Flutter performance advice often mixes up two very different costs: rebuilding widgets in Dart and repainting pixels in the engine. A rebuild means Dart code runs again — build() is called, new widget objects are allocated, the element tree is diffed, and possibly layout and paint are scheduled. A repaint means the raster thread re-encodes a layer into GPU commands and draws it. These are not the same thing, and optimising one does nothing for the other. A widget can rebuild fifty times a second and never cause a repaint if its visual output is unchanged; conversely, a single animated CustomPaint can repaint every frame while its widget tree stays completely static. Understanding which cost you are paying is the difference between real optimisation and cargo-cult micro-tuning.

The signal that separates them is the frame pipeline itself. When setState fires, the framework marks the element dirty and schedules a build phase. Build produces a new widget tree, which is reconciled against the element tree. Only if the resulting RenderObject properties actually change does the framework mark that render object as needing layout or paint. Layout produces geometry; paint produces a display list (a recording of draw commands); compositing assembles layers; and rasterisation turns those layers into pixels on the GPU. Each of those stages is a separate budget, and DevTools' Performance view shows them as separate tracks: UI (Dart), Raster (GPU), and sometimes Layout/Paint sub-phases.

A concrete example: a clock that shows the current time once a second. Building a Text widget with a new string every second triggers a rebuild, layout, and paint — all three. But wrapping a static Image in an AnimatedOpacity only changes an opacity value on an existing layer, which the compositor can handle on the raster thread with no Dart build at all. That is why compositing-only animations (opacity, transform) are cheaper than layout animations (changing width or padding), which are cheaper than rebuild-heavy animations (recreating a whole subtree each frame).

Practical tools follow the same split. RepaintBoundary isolates a subtree into its own layer so that when it repaints, neighbouring subtrees do not. But a RepaintBoundary does nothing if the costly thing is rebuilds, and adding one has a memory cost (each layer is a texture). Conversely, const widgets and splitting stateful widgets so that setState does not reach a large subtree reduce rebuilds but do nothing for a subtree that is genuinely repainting every frame. The right diagnosis is: open DevTools, watch which track is red, then apply the matching fix.

So when you hear a claim like 'this widget is slow', ask: slow in build, slow in layout, slow in paint, or slow in raster? A ListView scrolling smoothly at 60fps is doing a lot of build and layout work — that is fine, because it is inside budget. A single full-screen shader that misses the 16ms frame budget is a raster problem no amount of const constructors will fix. Treating rebuilds and repaints as separate budgets is the mental model that makes Flutter profiling comprehensible.

## 中文

講 Flutter 效能嘅時候，好多人會將兩樣完全唔同嘅成本撈埋一齊講：喺 Dart 度重建 widget，同埋喺引擎度重繪像素。重建即係 Dart 程式碼再跑一次——build() 被呼叫、新嘅 widget 物件被配置、element tree 做 diff，然後可能排程 layout 同 paint。重繪就係 raster thread 將一個 layer 重新編碼成 GPU 指令再畫出嚟。呢兩樣嘢唔係同一回事，優化其中一樣對另一樣冇任何幫助。一個 widget 一秒重建五十次，只要佢嘅視覺輸出冇變，就完全唔會觸發重繪；反過來，一個自訂 CustomPaint 嘅動畫可以每幀都重繪，而佢嘅 widget tree 完全靜止。搞清楚你畀緊邊種成本，就係真正優化同盲抄微調之間嘅分別。

分辨兩者嘅訊號就喺 frame pipeline 本身。當 setState 觸發，框架會將個 element 標記為 dirty 並排程 build 階段。Build 產生新嘅 widget tree，再同 element tree 做 reconcile。只有當結果嘅 RenderObject 屬性真係有變，框架先會將嗰個 render object 標記為需要 layout 或 paint。Layout 計出幾何尺寸；paint 產生 display list（一份繪圖指令嘅記錄）；compositing 將 layer 組裝埋；rasterisation 就將啲 layer 變成 GPU 上嘅像素。每個階段都係獨立嘅預算，而 DevTools 嘅 Performance 檢視會將佢哋顯示成唔同嘅軌道：UI（Dart）、Raster（GPU），有時仲有 Layout／Paint 子階段。

舉個具體例子：一個每秒顯示當前時間嘅時鐘。每秒用新字串 build 一個 Text widget，會同時觸發重建、layout 同 paint——三樣都中。但係將一張靜態 Image 包喺 AnimatedOpacity 入面，只係改咗現有 layer 上面嘅一個透明度數值，compositor 喺 raster thread 就搞得掂，Dart 完全唔使 build。呢個就係點解只涉及 compositing 嘅動畫（透明度、變換）平過涉及 layout 嘅動畫（改闊度或者 padding），而後者又平過每幀重新建立成個子樹嘅重建式動畫。

實用工具都跟住同一個分界。RepaintBoundary 將一個子樹隔離成自己嘅 layer，咁佢重繪嘅時候隔籬嘅子樹就唔受影響。但如果真正貴嘅係重建，RepaintBoundary 就幫唔到手，而且加一個係有記憶體成本嘅（每個 layer 都係一張 texture）。反過來，const widget 同將 stateful widget 拆細令 setState 唔會波及大子樹，係減少重建，但對於一個真係每幀重繪嘅子樹就冇用。正確嘅診斷方法係：開 DevTools，睇邊條軌道變紅，然後用對應嘅方法醫。

所以當你聽到「呢個 widget 好慢」嘅時候，要問：係 build 慢、layout 慢、paint 慢，定係 raster 慢？一個以 60fps 順滑滾動嘅 ListView 其實做緊大量 build 同 layout 工作——冇問題，因為喺預算之內。一個全螢幕 shader 每幀都超咗 16 毫秒嘅預算，就係 raster 問題，加幾多 const constructor 都醫唔好。將重建同重繪當成兩個獨立預算，就係令 Flutter profiling 變得可以理解嘅心智模型。

## Key Takeaway

Rebuilds (Dart) and repaints (engine) are separate costs with separate fixes; diagnose which track is red in DevTools before optimising.

## Related Concepts
- RepaintBoundary and layers
- Frame budget and the 16ms target

## Diagram
```mermaid
flowchart TD
    A[setState fires] --> B[Element marked dirty]
    B --> C[Build phase runs]
    C --> D[Widget tree reconciled]
    D --> E{RenderObject changed}
    E -->|No| F[No layout or paint]
    E -->|Yes| G[Layout then paint]
    G --> H[Composite and rasterize]
    F --> H
```
