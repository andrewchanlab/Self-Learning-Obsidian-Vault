---
title: "2026-12-02 - Flutter - Learning Point 108"
tags:
  - learning
  - flutter
created: 2026-12-02
---

# How Flutter Talks to the GPU: The Raster Thread and the Frame Budget

## English

Most explanations of Flutter stop at the widget tree, but the part that actually matters for smoothness happens on a thread you never write code for. Flutter splits frame work across two main threads: the UI thread (where your Dart code runs — build, layout, paint) and the raster thread (where the engine turns the recorded display list into GPU commands). When you call setState, the UI thread rebuilds widgets, lays them out, and produces a Layer Tree — a compact description of what to draw. That layer tree is handed across to the raster thread, which runs independently and converts it into actual pixels via Skia or Impeller. This split is why a slow build() on the UI thread and a slow shader on the raster thread produce different kinds of jank.

The frame budget is the core mental model. At 60Hz a frame must complete in about 16.6ms; at 120Hz it is about 8.3ms. Both the UI thread and the raster thread must each finish their share within that window. If your build() takes 12ms, you have only ~4ms left for rasterization before you miss the deadline. Miss it, and the previous frame is shown again — a dropped frame. DevTools' Performance view shows a frame chart with separate UI and Raster bars precisely so you can tell which side is over budget.

A concrete example: a ListView with 2000 items where every item does heavy text layout will blow the UI thread budget because text shaping happens during layout/paint on the UI thread. Conversely, a full-screen blur or a complex CustomPainter shader effect can blow the raster thread budget even if your widget tree is trivial. The fix differs: for UI thread, reduce work in build (const constructors, RepaintBoundary, splitting widgets); for raster thread, simplify the visual effect or enable Impeller which precompiles shaders.

RepaintBoundary is worth calling out. It creates a separate layer so a subtree that animates independently does not force the rest of the tree to repaint. If a small spinner is animating inside a large static screen, wrapping the spinner in a RepaintBoundary lets the raster thread reuse the cached layer for the static part. This is a raster-side optimization, not a UI-side one — it does not reduce build() time, only painting time.

Finally, understand that the raster thread is not something you can 'await'. You cannot block on it from Dart. Your job is to keep both threads under budget by measuring with DevTools, not guessing. The frame timeline is the ground truth: if the UI bar is red, look at your build methods; if the Raster bar is red, look at effects, images, and shaders.

## 中文

大部分人解釋 Flutter 都停在 widget tree，但真正影響流暢度嘅部分，係發生喺一條你永遠唔會寫程式碼嘅執行緒上面。Flutter 將每一格畫面嘅工作分喺兩條主要執行緒：UI 執行緒（你嘅 Dart 程式碼喺呢度跑 build、layout、paint）同埋 raster 執行緒（引擎喺呢度將記錄落嚟嘅 display list 轉成 GPU 指令）。當你呼叫 setState，UI 執行緒會重建 widget、做 layout，然後產生一棵 Layer Tree —— 一個描述「要畫啲乜」嘅精簡結構。呢棵 layer tree 會交去 raster 執行緒，佢獨立運行，透過 Skia 或 Impeller 將佢變成真正嘅像素。呢個分工就係點解 UI 執行緒上面慢嘅 build() 同 raster 執行緒上面慢嘅 shader，會產生兩種唔同嘅卡頓。

Frame budget（每格預算）係最核心嘅心智模型。喺 60Hz 之下，一格畫面要喺大約 16.6ms 之內完成；喺 120Hz 之下就係大約 8.3ms。UI 執行緒同 raster 執行緒各自都要喺呢個窗口之內完成自己嗰份。如果你嘅 build() 用咗 12ms，你就只剩返大約 4ms 俾 rasterization，過咗就趕唔上死線。趕唔上嘅話，上一格畫面就會再顯示一次 —— 即係掉格。DevTools 嘅 Performance 檢視會分開顯示 UI 同 Raster 兩條 bar，正正就係要你分得出係邊一邊爆咗預算。

舉個具體例子：一個有 2000 項嘅 ListView，如果每一項都做大量文字排版，就會爆 UI 執行緒嘅預算，因為文字 shaping 係喺 UI 執行緒上面、喺 layout 同 paint 期間發生。相反，一個全螢幕模糊效果或者複雜嘅 CustomPainter shader 效果，就算你嘅 widget tree 好簡單，都可以爆 raster 執行緒嘅預算。兩者嘅解法唔同：UI 執行緒嘅問題，就減少 build 裡面嘅工作（const constructor、RepaintBoundary、拆分 widget）；raster 執行緒嘅問題，就簡化視覺效果，或者開 Impeller，佢會預先編譯 shader。

RepaintBoundary 值得特別講。佢會建立一個獨立 layer，令一個獨立動畫嘅子樹唔會逼成棵樹重新繪製。如果一個大嘅靜態畫面裡面有個細細嘅 loading spinner 喺度轉，你用 RepaintBoundary 包住個 spinner，raster 執行緒就可以重用靜態部分嘅快取 layer。呢個係 raster 側嘅優化，唔係 UI 側 —— 佢唔會縮短 build() 時間，只會縮短繪製時間。

最後要明白，raster 執行緒唔係你可以 await 嘅嘢。你唔可以喺 Dart 裡面 block 佢。你嘅工作係用 DevTools 量度，而唔係靠估，去令兩條執行緒都喺預算之內。Frame timeline 就係事實嘅根據：如果 UI bar 紅咗，就睇你嘅 build method；如果 Raster bar 紅咗，就睇效果、圖片同 shader。

## Key Takeaway

Flutter renders frames on two threads — the UI thread (your Dart code) and the raster thread (GPU work) — and both must finish within the frame budget (about 16.6ms at 60Hz) or you drop a frame.

## Related Concepts
- Rendering Pipeline: From build() to a Frame on the GPU
- Impeller, Shader Compilation Jank, and Why the First Frame Can Stutter

## Diagram
```mermaid
flowchart TD
    A[setState called] --> B[UI thread rebuilds widgets]
    B --> C[Layout and paint]
    C --> D[Layer Tree produced]
    D --> E[Handed to raster thread]
    E --> F[Raster thread builds GPU commands]
    F --> G[Skia or Impeller draws pixels]
    G --> H[Frame budget met]
    C --> I[Slow build causes UI jank]
    F --> J[Slow shader causes raster jank]
```
