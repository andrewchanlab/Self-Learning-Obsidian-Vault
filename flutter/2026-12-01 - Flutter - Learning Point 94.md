---
title: "2026-12-01 - Flutter - Learning Point 94"
tags:
  - learning
  - flutter
created: 2026-12-01
---

# The Golden Path of a Frame: Trace One Frame From setState to the GPU

## English

Most explanations of Flutter's rendering stop at 'build, layout, paint'. The useful mental model is a single frame budget of about 16.6 milliseconds at 60 Hz (or 8.3 ms at 120 Hz), and a precise sequence of phases that must all fit inside it. When you call `setState`, you are not drawing anything; you are marking an element dirty and scheduling a frame via `SchedulerBinding.instance.scheduleFrame()`. The engine wakes the UI thread, and the framework runs its pipeline: `handleBeginFrame` fires transient callbacks (animation tickers), then `handleDrawFrame` runs persistent callbacks, which is where `build`, `layout`, and `paint` happen.

The build phase walks the dirty element list and calls `build()` on each, producing new widgets and reconciling them against the existing element tree. Only elements whose widget changed identity or configuration are rebuilt; that is why keys and const constructors matter. After build, the framework flushes layout: `RenderObject.performLayout` runs top-down passing constraints, and sizes propagate bottom-up. Then paint: each `RenderObject` records drawing commands into a `Picture` via a `PaintingContext`, and the results are composited into layers. Layers that did not change are reused; only dirty layers are re-rasterised.

Once the layer tree is ready, the framework hands it to the engine via `SceneBuilder`, and the UI thread's job is done. The raster thread (a separate thread) then turns the layer tree into GPU commands. With Impeller, shaders are compiled ahead of time and the raster thread does more of the work itself; with Skia, the picture is rasterised and uploaded as textures. If the UI thread takes 20 ms, you drop a frame regardless of how fast the GPU is. This is why 'jank' is usually a Dart problem, not a graphics problem.

The `FrameTiming` API exposes exactly this: `SchedulerBinding.instance.addTimingsCallback` gives you `buildDuration`, `rasterDuration`, and `totalSpan` for each frame. A frame where build is 3 ms and raster is 25 ms is a GPU-bound problem (often a huge blur or shadow); a frame where build is 20 ms is your widget code. Flutter DevTools' Performance view visualises the same data as a timeline, and the 'Frame Chart' shows the three bars side by side so you can see which thread is the bottleneck at a glance.

The practical takeaway is to think in terms of which phase your change affects. Rebuilding a `const` widget costs nothing; rebuilding a large subtree every animation tick costs everything. A `RepaintBoundary` isolates a frequently repainting child into its own layer so its paint does not force siblings to repaint. An `AnimatedBuilder` scoped to a single leaf avoids rebuilding the whole page. Understanding the frame as a pipeline with a fixed budget turns vague performance advice into a checklist you can apply to any screen.

## 中文

大部分對 Flutter 渲染的解釋都停在「build、layout、paint」。真正有用的心智模型，是一個約 16.6 毫秒的單幀預算（60 Hz；120 Hz 時為 8.3 毫秒），以及一連串必須全部塞進這個預算內的明確階段。當你呼叫 `setState`，你並沒有在畫任何東西；你只是把某個 element 標記為 dirty，並透過 `SchedulerBinding.instance.scheduleFrame()` 排定一幀。引擎喚醒 UI 執行緒，框架便跑它的管線：`handleBeginFrame` 觸發 transient callback（動畫 ticker），接著 `handleDrawFrame` 執行 persistent callback，`build`、`layout`、`paint` 就是在這裡發生。

build 階段走訪 dirty element 清單，對每個呼叫 `build()`，產生新的 widget 並與既有的 element 樹對帳。只有 widget 身分或設定改變的 element 會重建；這就是 key 與 const 建構子為何重要。build 之後，框架沖刷 layout：`RenderObject.performLayout` 由上而下傳遞約束，尺寸則由下而上回傳。然後 paint：每個 `RenderObject` 透過 `PaintingContext` 把繪製指令記錄成 `Picture`，結果合成為層（layer）。沒變的層會被重用；只有 dirty 的層會重新光柵化。

層樹準備好後，框架透過 `SceneBuilder` 交給引擎，UI 執行緒的工作就結束了。光柵執行緒（獨立的一條執行緒）接著把層樹轉成 GPU 指令。用 Impeller 時，shader 預先編譯，光柵執行緒自己做更多工作；用 Skia 時，picture 被光柵化並上傳為材質。如果 UI 執行緒花了 20 毫秒，不管 GPU 多快你都會掉幀。這就是為什麼「卡頓」通常是 Dart 的問題，而不是繪圖的問題。

`FrameTiming` API 正好把這件事暴露出來：`SchedulerBinding.instance.addTimingsCallback` 會給你每一幀的 `buildDuration`、`rasterDuration` 與 `totalSpan`。一幀中 build 3 毫秒、raster 25 毫秒，是 GPU 瓶頸（常見於巨大的模糊或陰影）；build 20 毫秒，就是你的 widget 程式碼。Flutter DevTools 的 Performance 檢視把同樣的資料畫成時間軸，「Frame Chart」把三條長條並排顯示，讓你一眼看出哪條執行緒是瓶頸。

實務上的結論是：以「你的改動影響哪個階段」來思考。重建一個 `const` widget 毫無成本；每個動畫 tick 重建一大棵子樹則代價高昂。`RepaintBoundary` 把頻繁重繪的子項隔離到自己的層，讓它的 paint 不會迫使兄弟節點重繪。把 `AnimatedBuilder` 限定在單一葉節點，可避免重建整個頁面。把一幀理解為有固定預算的管線，能把模糊的效能建議變成可套用到任何畫面的檢查清單。

## Key Takeaway

A frame is a fixed-budget pipeline (build, layout, paint, raster); knowing which phase your change stresses tells you whether the fix is in Dart or in the layer tree.

## Related Concepts
- FrameTiming and SchedulerBinding
- RepaintBoundary and layer compositing

## Diagram
```mermaid
flowchart TD
    A[setState marks dirty] --> B[scheduleFrame]
    B --> C[handleBeginFrame tickers]
    C --> D[handleDrawFrame]
    D --> E[build reconcile elements]
    E --> F[layout constraints and sizes]
    F --> G[paint into layers]
    G --> H[engine raster GPU]
```
