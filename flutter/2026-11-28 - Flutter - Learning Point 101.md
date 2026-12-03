---
title: "2026-11-28 - Flutter - Learning Point 101"
tags:
  - learning
  - flutter
created: 2026-11-28
---

# Platform Views: Embedding Native UI Inside a Flutter Canvas

## English

Most Flutter apps draw everything themselves, but sometimes you need a real native widget on screen: a Google Map, a WebView, a camera preview, or a video player that renders through platform-specific hardware paths. Flutter cannot paint these itself because they are not Flutter widgets; they are OS-level views with their own rendering, input handling, and lifecycle. The bridge for this is the platform view mechanism, and it is fundamentally different from the rest of Flutter's rendering.

On Android, a platform view is typically a native View inserted into the view hierarchy. Flutter's engine has to coordinate its own rendering surface with the native view's surface. Historically this involved the engine rendering into a texture that the native view could be composited with, or splitting the Flutter surface into multiple layers so the native view could sit between them. These approaches have performance trade-offs: extra texture copies, synchronization between the Flutter thread and the Android UI thread, and hit-testing that must be routed to the right layer.

On iOS, platform views use a similar idea but with UIKit views. The engine must keep the UIKit view's frame in sync with wherever Flutter decides to place it on screen, and touch events must be forwarded correctly. Because Flutter and UIKit draw on different surfaces, the compositor has to blend them, and any misalignment between the two shows up as flicker or a visible seam during scrolling or animation.

The practical consequence is that platform views are expensive compared to Flutter widgets. They can cause jank if you use many of them, and they complicate things like clipping, transforms, and opacity. A common strategy is to use them sparingly and to prefer Flutter-native alternatives when possible: a Flutter map package that draws with CustomPaint, or a Flutter video player that decodes into a texture rather than a native view. When you must use a platform view, keep it simple and avoid animating it heavily.

There is also a hybrid approach: some plugins render native content into a texture and hand that texture to Flutter as an image. This keeps everything inside Flutter's compositor and avoids the surface-splitting complications, at the cost of an extra copy and some latency. The choice between a true platform view and a texture-based one is a real engineering trade-off, and it is worth reading a plugin's documentation to know which one it uses.

## 中文

大多數 Flutter App 自己畫所有東西，但有時你需要在畫面上放一個真正的原生 widget：Google 地圖、WebView、相機預覽，或透過平臺特定硬體路徑渲染的影片播放器。Flutter 無法自己繪製這些，因為它們不是 Flutter widget；它們是作業系統層級的 view，有自己的渲染、輸入處理與生命週期。橋接它們的機制就是 platform view，而它與 Flutter 其餘的渲染方式根本不同。

在 Android 上，platform view 通常是插入 view 階層中的原生 View。Flutter 引擎必須協調自己的渲染表面與原生 view 的表面。歷史上這涉及引擎渲染到一個可與原生 view 合成的紋理，或是把 Flutter 表面分割成多層，讓原生 view 能夾在中間。這些做法有效能取捨：額外的紋理複製、Flutter 執行緒與 Android UI 執行緒之間的同步，以及必須被導向正確層級的命中測試。

在 iOS 上，platform view 用類似的概念，但用的是 UIKit view。引擎必須讓 UIKit view 的框與 Flutter 決定放在螢幕上的位置保持同步，觸控事件也必須被正確轉發。因為 Flutter 與 UIKit 畫在不同的表面上，合成器必須混合它們，而兩者之間任何錯位都會在捲動或動畫時顯現為閃爍或可見的接縫。

實務上的後果是，platform view 比 Flutter widget 昂貴得多。用很多個會造成卡頓，而且它們會讓裁切、變換與不透明度之類的事情變複雜。常見策略是節省使用，並盡量偏好 Flutter 原生的替代方案：用 CustomPaint 繪製的 Flutter 地圖套件，或解碼到紋理而非原生 view 的 Flutter 影片播放器。當你非用 platform view 不可時，保持簡單，避免對它做大量動畫。

還有一種混合做法：有些外掛把原生內容渲染到紋理，再把該紋理當成影像交給 Flutter。這讓一切留在 Flutter 的合成器內，避開表面分割的複雜性，代價是額外一次複製與一些延遲。真正的 platform view 與紋理式做法之間的選擇是真實的工程取捨，值得讀一下外掛的檔案，弄清楚它用的是哪一種。

## Key Takeaway

Platform views embed real native widgets by splitting or compositing surfaces, which is powerful but costly; prefer Flutter-native or texture-based alternatives unless the native view is unavoidable.

## Related Concepts
- Hybrid composition
- Texture-based rendering

## Diagram
```mermaid
flowchart TD
    A[Flutter App] --> B[Platform View Widget]
    B --> C[Engine Bridge]
    C --> D[Android Native View]
    C --> E[iOS UIKit View]
    D --> F[Compositor Blend]
    E --> F
    F --> G[Screen Output]
    G --> H[Performance Cost]
```
