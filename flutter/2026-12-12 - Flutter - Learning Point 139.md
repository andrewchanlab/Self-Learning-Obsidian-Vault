---
title: "2026-12-12 - Flutter - Learning Point 139"
tags:
  - learning
  - flutter
created: 2026-12-12
---

# Flutter's Rendering Backends and the Transition to Impeller

## English

For most of Flutter's history, the engine drew every pixel using Skia, a mature 2D graphics library also used by Chrome. Skia runs on the CPU and GPU and handles rasterisation, text, and blending. It works well, but it has a long-standing weakness on mobile: shader compilation jank. When your app uses a new visual effect for the first time — a blur, a shadow, a custom shader — Skia compiles a GPU shader program on the fly. That compilation can take tens of milliseconds, which is several frames' worth of budget, and the user sees a stutter exactly once, right when the effect first appears. This is why a fancy animation might hitch the first time you open a screen but be smooth thereafter.

Impeller is Flutter's newer rendering backend, designed specifically to eliminate that class of jank. Instead of compiling shaders at runtime, Impeller compiles its shaders ahead of time (AOT) when the app is built, so every shader the engine might need is already prepared before the first frame. It also uses a different architecture: rather than a single general-purpose pipeline, Impeller is built around the specific primitives Flutter needs — blurs, shadows, rounded rectangles — with specialised shaders for each. The result is more predictable frame times, especially on the first appearance of an effect.

Impeller became the default renderer on iOS in a Flutter release, and later on Android, with the older Skia path remaining available as an opt-out for a transition period. On the web, the story is different: Flutter Web compiles Dart to JavaScript or WebAssembly and renders through the browser's CanvasKit (a WebAssembly build of Skia) or the HTML renderer, so Impeller does not apply there. Desktop platforms have followed gradually. If you are debugging rendering behaviour, knowing which backend your target uses matters, because the same widget tree can produce slightly different pixel output or performance characteristics.

Why does this matter to an app developer who never touches the engine? Because it changes how you reason about performance. Under Skia, a common piece of advice was to warm up shaders or avoid certain effects on first paint. Under Impeller, that advice is largely obsolete — the cost is paid at build time instead. Conversely, Impeller's AOT shader compilation adds a small amount to build time and app size. Understanding the trade-off helps you interpret build logs and performance profiles correctly, rather than applying outdated folklore.

The backend is also selectable at runtime in some configurations, which is useful for comparison. If you suspect a rendering regression, running the same app under both backends and comparing frame timings can isolate whether the problem is in your widget tree or in the engine's rasterisation. This is a good example of how Flutter's layered architecture pays off: the framework layer is identical, so swapping the renderer is a configuration change, not a rewrite.

## 中文

在 Flutter 歷史的大部分時間裡，引擎都是用 Skia 繪製每一個畫素。Skia 是一套成熟的 2D 圖形庫，Chrome 也有使用。Skia 在 CPU 和 GPU 上執行，負責光柵化、文字和混合。它運作良好，但在流動裝置上有一個由來已久的弱點：著色器編譯卡頓。當你的應用首次使用某種新視覺效果——模糊、陰影、自訂著色器——Skia 會即時編譯一個 GPU 著色器程式。這個編譯可能耗費數十毫秒，相當於好幾個影格的預算，使用者就會在效果首次出現的那一刻看到一次卡頓。這就是為何一個華麗的動畫可能在你第一次開啟某個畫面時窒一下，之後卻順暢。

Impeller 是 Flutter 較新的渲染後端，專門為了消除這類卡頓而設計。它不在執行時編譯著色器，而是在建置應用時預先編譯（AOT），所以引擎可能需要的每個著色器都在第一格之前準備好。它亦採用不同架構：不是單一通用管線，而是圍繞 Flutter 所需的特定基本圖元——模糊、陰影、圓角矩形——為每個建立專門的著色器。結果是更可預測的影格時間，尤其是在效果首次出現時。

Impeller 在某個 Flutter 版本中成為 iOS 的預設渲染器，之後在 Android 亦然，較舊的 Skia 路徑在過渡期仍可選擇退出。在網頁上情況不同：Flutter Web 把 Dart 編譯成 JavaScript 或 WebAssembly，並透過瀏覽器的 CanvasKit（Skia 的 WebAssembly 版本）或 HTML 渲染器繪製，所以 Impeller 並不適用。桌面平臺則逐步跟進。如果你在除錯渲染行為，知道你的目標使用哪個後端很重要，因為同一棵 widget 樹在不同後端下可能產生略有差異的畫素輸出或效能特性。

對於從不觸碰引擎的應用開發者，這有何關係？因為它改變了你思考效能的方式。在 Skia 之下，常見的建議是預熱著色器或避免首次繪製時的某些效果。在 Impeller 之下，這些建議大致已過時——成本改在建置時支付。相反，Impeller 的 AOT 著色器編譯會令建置時間和應用大小略為增加。理解這個取捨有助你正確解讀建置日誌和效能剖析，而不是套用過時的道聽塗說。

在某些配置下，後端亦可在執行時選擇，這對比較很有用。如果你懷疑有渲染回歸，讓同一應用在兩個後端下執行並比較影格時間，就能分辨問題出在你的 widget 樹還是引擎的光柵化。這是 Flutter 分層架構回報的一個好例子：框架層完全相同，所以更換渲染器只是配置變更，而非重寫。

## Key Takeaway

Impeller replaces runtime shader compilation with ahead-of-time compiled shaders, trading a little build time and app size for predictable frame times.

## Related Concepts
- Shader compilation jank
- Skia vs Impeller architecture

## Diagram
```mermaid
flowchart TD
    A[App uses new visual effect] --> B[Skia compiles GPU shader at runtime]
    B --> C[Compilation takes tens of milliseconds]
    C --> D[User sees one time stutter]
    A --> E[Impeller shaders compiled ahead of time at build]
    E --> F[Specialised shaders for blurs shadows rounded rectangles]
    F --> G[Predictable frame times on first appearance]
    E --> H[Default on iOS then Android]
    G --> I[Skia path remains as opt out]
```
