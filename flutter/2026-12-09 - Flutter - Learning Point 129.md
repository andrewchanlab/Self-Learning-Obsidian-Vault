---
title: "2026-12-09 - Flutter - Learning Point 129"
tags:
  - learning
  - flutter
created: 2026-12-09
---

# Rendering Performance Budgets: Identifying and Fixing Jank

## English

Jank is the visible stutter that occurs when Flutter misses its frame deadline. On a 60 Hz display, each frame has roughly 16.7 milliseconds to complete both the build/layout/paint phase (on the UI thread) and the raster phase (on the raster thread). If either thread overruns, the frame is dropped and the user sees a hitch. Understanding which phase is responsible is the first step in diagnosing jank. Flutter's performance overlay, enabled via the `showPerformanceOverlay` flag in `MaterialApp` or through DevTools, shows two graphs: one for the UI thread and one for the raster thread. A spike on the UI thread usually points to expensive widget rebuilds, synchronous work in `build()`, or heavy layout calculations. A spike on the raster thread typically indicates complex painting, large images being decoded, or shader compilation.

Common UI-thread culprits include calling expensive functions inside `build()`, rebuilding large subtrees unnecessarily, and using `setState` at too high a level in the widget tree. The fix is often to move computation out of `build()`, use `const` constructors where possible, and isolate state changes to the smallest widget that needs them. The `RepaintBoundary` widget can also help by isolating parts of the tree that repaint frequently from those that do not, reducing the raster thread's workload.

On the raster side, large images that are not appropriately sized for their display slot waste GPU memory and bandwidth. Using `cacheWidth` and `cacheHeight` on `Image` widgets decodes images at the right resolution rather than at full size. Shader compilation jank, historically a problem on first-run animations, has been largely addressed by the Impeller renderer on supported platforms, which precompiles shaders ahead of time rather than compiling them on demand.

Profiling in profile mode is essential because debug mode adds significant overhead and distorts timings. The Flutter DevTools performance page provides a frame chart, a timeline view, and the ability to record and inspect individual frames. By examining the timeline, you can see exactly which functions consumed time during a slow frame, whether it was a `build()` call, a layout pass, or a paint operation.

Ultimately, performance work is about measurement, not guesswork. Establish a baseline, make one change at a time, and re-measure. The frame budget is a hard constraint, but most jank comes from a small number of patterns that are well understood and fixable once you know where to look.

## 中文

卡頓（jank）係 Flutter 錯過咗每幀截止時間時出現嘅可見停頓。喺 60 Hz 嘅螢幕上，每一幀大概有 16.7 毫秒去完成 build/layout/paint 階段（喺 UI 執行緒上）同埋 raster 階段（喺 raster 執行緒上）。如果任何一個執行緒超時，嗰幀就會被丟棄，用家就會見到一下窒。搞清楚係邊個階段出問題，係診斷卡頓嘅第一步。Flutter 嘅效能覆蓋層可以透過 `MaterialApp` 入面嘅 `showPerformanceOverlay` 旗標或者 DevTools 開啟，佢會顯示兩個圖表：一個係 UI 執行緒，一個係 raster 執行緒。UI 執行緒嘅尖峰通常代表昂貴嘅 widget 重建、`build()` 入面嘅同步工作，或者繁重嘅佈局計算。Raster 執行緒嘅尖峰就通常代表複雜嘅繪製、大型圖片解碼，或者 shader 編譯。

UI 執行緒常見嘅元兇包括喺 `build()` 入面呼叫昂貴嘅函式、不必要地重建大型子樹，以及喺 widget 樹太高位嘅地方用 `setState`。解決方法通常係將計算移出 `build()`、盡量用 `const` 建構子，同埋將狀態變更隔離到最細嘅 widget。`RepaintBoundary` widget 亦可以幫手，將經常重繪嘅部分同唔重繪嘅部分隔離開，減輕 raster 執行緒嘅負擔。

喺 raster 方面，如果大型圖片冇按顯示位置調整尺寸，就會浪費 GPU 記憶體同頻寬。喺 `Image` widget 上面用 `cacheWidth` 同 `cacheHeight`，就可以按正確解析度解碼圖片，而唔係用完整尺寸。Shader 編譯卡頓歷史上係首次執行動畫時嘅問題，喺支援嘅平臺上，Impeller 渲染器已經大致解決咗呢個問題，因為佢會預先編譯 shader，而唔係即時按需要編譯。

喺 profile 模式底下做效能分析係必須嘅，因為 debug 模式會加好多額外開銷，令時間資料失真。Flutter DevTools 嘅效能頁面提供幀圖表、時間軸檢視，同埋可以錄製同檢查個別幀。透過檢查時間軸，你可以清楚見到喺一幀慢幀入面，究竟邊個函式耗咗時間，係 `build()` 呼叫、佈局階段，定係繪製操作。

歸根究柢，效能工作係關於量度，而唔係靠估。建立基準線，一次只改一樣嘢，然後再量度。幀預算係一個硬性限制，但大部分卡頓都嚟自少數幾個為人熟悉嘅模式，一旦你知道喺邊度搵，就可以修復。

## Key Takeaway

Jank is a missed frame deadline; diagnose it by checking whether the UI thread or raster thread is the bottleneck, and always measure in profile mode.

## Related Concepts
- Frame Budget
- RepaintBoundary

## Diagram
```mermaid
flowchart TD
    A[Frame Deadline 16.7ms] --> B[UI Thread Phase]
    A --> C[Raster Thread Phase]
    B --> D[Overrun UI Thread]
    C --> E[Overrun Raster Thread]
    D --> F[Jank Visible Stutter]
    E --> F
    F --> G[Diagnose With Performance Overlay]
    G --> H[Fix Build Layout Paint Or Raster Work]
```
