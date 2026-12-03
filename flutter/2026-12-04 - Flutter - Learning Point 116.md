---
title: "2026-12-04 - Flutter - Learning Point 116"
tags:
  - learning
  - flutter
created: 2026-12-04
---

# The Frame Budget: What 16 Milliseconds Actually Means for Your App

## English

Flutter targets 60 frames per second on most devices, and 120 on newer high-refresh-rate phones. That means each frame has roughly 16.6 milliseconds (or 8.3 at 120Hz) to complete its entire pipeline. Miss the deadline and the frame is dropped — the user sees a stutter, which they perceive as jank. Understanding where those milliseconds go is the difference between an app that feels smooth and one that feels sluggish even though nothing is 'broken'.

The frame pipeline has several stages. First, the framework phase: Flutter runs build() on any dirty widgets, then layout, then paint. This all happens on the UI thread (the root isolate). Second, the engine phase: the resulting layer tree is handed to the raster thread, which converts it into GPU commands and submits them. Third, the GPU does its work and the display swaps the buffer. The UI thread and raster thread run in parallel across frames, so a slow raster thread and a fast UI thread can still produce a steady frame rate — but if either exceeds the budget, you drop.

What eats the UI-thread budget? Rebuilding large subtrees unnecessarily, doing expensive work inside build() (like parsing JSON or sorting a big list), synchronous layout of deeply nested widgets, and text layout of long strings. What eats the raster-thread budget? Overdraw (painting the same pixels multiple times), large shadows and blurs, opacity layers, and complex clipping. A single Opacity widget wrapping a big subtree forces an offscreen render pass — often the culprit when scrolling stutters. RepaintBoundary can help by isolating a frequently-changing widget from its static neighbours, but adding too many boundaries also costs memory and compositing work.

The way to diagnose this is the Flutter DevTools performance view, which shows a frame chart with separate UI and raster bars. If the UI bar is over budget, your problem is in Dart code — build, layout, or paint. If the raster bar is over budget, your problem is in what you are asking the GPU to draw. The widget inspector's 'Track Widget Rebuilds' and the 'Highlight Repaints' overlay are also invaluable: the latter flashes a rainbow border around any region that repaints on each frame, so you can literally see what is redrawing.

A useful mental model: the frame budget is a hard real-time deadline, not a soft target. You cannot 'catch up' next frame — the dropped frame is gone. This is why small inefficiencies compound: a 2ms unnecessary rebuild is fine at 60fps but eats a quarter of an 8ms budget at 120Hz. Profile on real mid-range hardware, not just a flagship or a simulator, because the simulator runs on your laptop's CPU and gives wildly optimistic numbers. And remember that the first frame after a navigation or a hot reload is always slower — that is not jank, that is warm-up.

## 中文

Flutter 在大多數裝置上以每秒 60 幀為目標，在較新的高更新率手機上則是 120。這意味著每一幀大約有 16.6 毫秒（120Hz 時是 8.3 毫秒）來完成整個管線。錯過期限，該幀就會被丟棄——使用者看到卡頓，感受為 jank。理解這些毫秒花在哪裡，就是「感覺順暢」和「明明沒壞卻感覺遲滯」之間的差別。

幀管線有幾個階段。第一，框架階段：Flutter 對任何髒掉的 widget 執行 build()，然後 layout，然後 paint。這全部發生在 UI 執行緒（根 isolate）上。第二，engine 階段：產生的 layer tree 交給 raster 執行緒，轉換成 GPU 指令並送出。第三，GPU 做完工作，顯示器交換緩衝區。UI 執行緒和 raster 執行緒跨幀平行執行，所以慢的 raster 執行緒配快的 UI 執行緒仍可維持穩定幀率——但只要任一邊超出預算，你就掉幀。

什麼吃掉 UI 執行緒的預算？不必要地重建大型子樹、在 build() 裡做昂貴工作（例如解析 JSON 或排序大 list）、深度巢狀 widget 的同步 layout、長字串的文字 layout。什麼吃掉 raster 執行緒的預算？過度繪製（同一畫素畫多次）、大型陰影和模糊、透明度圖層、複雜裁剪。一個包住大子樹的 Opacity widget 會強制離屏渲染通道——這往往是捲動卡頓的元兇。RepaintBoundary 可以透過把頻繁變動的 widget 與靜態鄰居隔離來幫忙，但加太多邊界也會花記憶體和合成工作。

診斷方法是 Flutter DevTools 的效能檢視，它顯示幀圖表，分別有 UI 和 raster 長條。如果 UI 長條超預算，問題在 Dart 程式碼——build、layout 或 paint。如果 raster 長條超預算，問題在你要求 GPU 畫什麼。Widget inspector 的「Track Widget Rebuilds」和「Highlight Repaints」覆蓋層也非常有價值：後者會在每一幀重繪的區域閃現彩虹邊框，你可以 literally 看到什麼在重畫。

一個有用的心智模型：幀預算是硬性即時期限，不是軟性目標。你無法在下一幀「補回來」——掉掉的幀就是掉了。這就是為什麼小效率問題會複合：2 毫秒的不必要重建在 60fps 沒問題，但在 120Hz 吃掉 8 毫秒預算的四分之一。要在真正的中階硬體上做效能分析，不只是旗艦機或模擬器，因為模擬器跑在你筆電的 CPU 上，數字會過度樂觀。也別忘了導航或 hot reload 後的第一幀永遠較慢——那不是 jank，那是暖機。

## Key Takeaway

Each frame has a hard 16.6ms deadline split between the UI thread and the raster thread, and knowing which bar overflows tells you whether to optimise Dart code or the drawing commands.

## Related Concepts
- Flutter DevTools
- RepaintBoundary

## Diagram
```mermaid
flowchart TD
    A[Frame Starts] --> B[UI Thread Build Layout Paint]
    B --> C[Layer Tree Handed to Raster Thread]
    C --> D[Raster Thread Makes GPU Commands]
    D --> E[GPU Renders and Display Swaps Buffer]
    B --> F[UI Thread Exceeds Budget]
    D --> G[Raster Thread Exceeds Budget]
    F --> H[Frame Dropped Jank]
    G --> H
```
