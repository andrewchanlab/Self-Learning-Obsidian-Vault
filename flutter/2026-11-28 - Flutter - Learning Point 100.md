---
title: "2026-11-28 - Flutter - Learning Point 100"
tags:
  - learning
  - flutter
created: 2026-11-28
---

# Impeller and the Death of Shader Compilation Jank

## English

For years, Flutter rendered with Skia, a mature 2D graphics library that translates drawing commands into GPU instructions at runtime. To draw something like a blur, a rounded rectangle with a shadow, or a gradient, Skia would compile a small GPU program (a shader) the first time it encountered that exact visual configuration. Compilation on the GPU driver is slow, sometimes tens of milliseconds, and it happened lazily during animation. The result was the infamous 'first-run jank': an animation that stutters on its first playthrough and then runs smoothly forever after, because the shader is now cached.

Impeller, Flutter's newer renderer, attacks this by compiling shaders ahead of time. Instead of generating GPU programs on demand, Impeller ships a fixed library of precompiled shaders that cover the common visual primitives, and it composes them to render arbitrary scenes. Because the shader set is known at build time, it can be compiled when the app is installed or launched rather than when a specific animation first appears. The goal is predictable frame times from the very first frame.

Impeller also rethinks how rendering is structured. It renders each frame with explicit knowledge of the previous frame's resources, which lets it avoid some of the expensive state changes and validation that plague older pipelines. On iOS, Impeller is the default; on Android it has been rolling out and maturing over several releases. The exact default depends on your Flutter version, so check the release notes rather than assuming.

There is still a category of jank that Impeller does not eliminate: a custom fragment shader you write yourself. If you use a `FragmentProgram` to draw a fancy effect, that shader must still be compiled, and it can still cause a hitch the first time it runs. The usual mitigation is to warm it up early, for example by rendering it offscreen once at startup, so the compile cost lands before the user is watching.

Understanding this distinction matters when you profile. If your animation stutters only on the first run but is smooth afterward, you are probably looking at shader compilation, not slow Dart code. If it stutters every time, the problem is more likely in your build methods, layout, or a genuinely expensive paint.

## 中文

多年來，Flutter 用 Skia 渲染，這是一套成熟的 2D 圖形函式庫，會在執行時把繪圖指令翻譯成 GPU 指令。要畫出模糊、帶陰影的圓角矩形或漸層之類的東西，Skia 會在第一次遇到那個確切的視覺配置時，編譯一支小小的 GPU 程式（shader）。在 GPU 驅動程式上編譯很慢，有時要幾十毫秒，而且是在動畫進行中懶惰地發生。結果就是惡名昭彰的「首次執行卡頓」：動畫第一次播放時會頓，之後永遠順暢，因為 shader 已經被快取了。

Impeller 是 Flutter 較新的渲染器，它靠預先編譯 shader 來對付這個問題。Impeller 不在需要時才產生 GPU 程式，而是附帶一套涵蓋常見視覺原語的固定預編譯 shader 庫，再組合它們來渲染任意場景。因為 shader 集合在建置時就已知，它可以在 App 安裝或啟動時編譯，而不是在某個特定動畫首次出現時才編譯。目標是從第一個畫格起就有可預測的畫格時間。

Impeller 也重新思考了渲染的結構方式。它渲染每個畫格時，明確知道前一個畫格用了哪些資源，這讓它能避開困擾舊管線的一些昂貴狀態切換與驗證。在 iOS 上，Impeller 是預設；在 Android 上，它已在多個版本中逐步推出並成熟。確切的預設值取決於你的 Flutter 版本，所以請查閱版本說明，不要憑假設。

仍有一類卡頓是 Impeller 無法消除的：你自己寫的自訂 fragment shader。如果你用 `FragmentProgram` 畫炫麗效果，那支 shader 仍然必須編譯，第一次執行時仍可能造成頓挫。常見的緩解方式是在啟動時先異地渲染一次來預熱，讓編譯成本發生在用戶盯著看之前。

在做效能分析時，理解這個區別很重要。如果你的動畫只在第一次執行時頓、之後順暢，你大概看到的是 shader 編譯，而不是慢的 Dart 程式碼。如果每次都頓，問題更可能出在你的 build 方法、版面配置，或真正昂貴的繪製。

## Key Takeaway

Impeller replaces runtime shader compilation with a precompiled shader library to eliminate first-run jank, but custom fragment shaders you write still need warming up.

## Related Concepts
- Skia vs Impeller
- Fragment shaders in Flutter

## Diagram
```mermaid
flowchart TD
    A[Flutter Draw Call] --> B{Renderer}
    B --> C[Skia Runtime]
    B --> D[Impeller Ahead of Time]
    C --> E[Compile Shader on Demand]
    E --> F[First Run Jank]
    D --> G[Precompiled Shader Library]
    G --> H[Predictable Frame Times]
```
