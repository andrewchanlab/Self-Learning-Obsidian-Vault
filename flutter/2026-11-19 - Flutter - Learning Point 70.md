---
title: "2026-11-19 - Flutter - Learning Point 70"
tags:
  - learning
  - flutter
created: 2026-11-19
---

# Impeller, Shader Compilation Jank, and Why the First Frame Can Stutter

## English

Anyone who has shipped a Flutter app on Android has probably seen it: the very first time a new screen animates, it stutters, then every subsequent time is smooth. This is shader compilation jank, and understanding it is a rite of passage. The old Skia backend compiled GPU shaders lazily, at the moment a draw call first used them. Compiling a shader takes milliseconds — sometimes tens of milliseconds — and if that happens mid-frame, the frame misses its 16.6ms budget (at 60Hz) and you drop frames. The second time the screen runs, the shader is cached, so it's smooth. This is why 'warm up' screens and fake pre-animations were a common workaround.

SkSL warmup was the Skia-era answer: you capture with `flutter run --profile --cache-sksl`, exercise every screen, and the tool writes out a `flutter_01.sksl.json` file listing every shader variant used, which you then bundle with `flutter build apk --bundle-sksl-path flutter_01.sksl.json`. You ship that file in your assets and pass it to the engine at startup, which precompiles everything before the first frame. It works well, but it's fragile: any new UI path you forgot to exercise reintroduces jank, and the file is device/GPU-dependent enough that it wasn't a perfect fix. The Flutter team has since dropped the recommendation — it is unnecessary under Impeller — and `--bundle-sksl-path` was removed from the Flutter CLI in 3.32. The Flutter team has since dropped the recommendation — it is unnecessary under Impeller — and `--bundle-sksl-path` was removed from the Flutter CLI in 3.32.

The real fix is Impeller, Flutter's newer renderer. It is the default on iOS (where it is the only supported engine) and has been the default on Android API 29+ since the 3.27 release, with an automatic fallback to the legacy OpenGL (Skia) renderer on older or non-Vulkan devices. It became the default on macOS in 3.47; the web still uses Skia. Impeller compiles all shaders ahead of time (AOT) at engine build time, so there is no lazy compilation during runtime — the first frame and the thousandth frame have identical shader costs. It also changes the rendering model: instead of Skia's immediate-mode drawing with a global graphics context, Impeller builds a per-frame command buffer with explicit render passes, and It uses Metal on iOS and Vulkan on Android; on Android devices below API 29 or without Vulkan support, Flutter falls back to the legacy OpenGL (Skia) renderer — not to an Impeller OpenGL ES path. The result is more predictable frame times and better behavior on low-end devices.

Impeller's design has trade-offs worth knowing. Custom shaders you write yourself (via `FragmentProgram` and the `.frag` GLSL format) must be declared in pubspec.yaml under `flutter.shaders`; the Flutter tool compiles them to the backend format and bundles them like an asset, and `FragmentProgram.fromAsset()` loads them at runtime. Under Impeller these are compiled ahead of time, while under the Skia backend loading can involve runtime compilation, which is why the docs warn it may be expensive. This makes shipping predictable. It also means some Skia features that relied on runtime shader generation simply do not exist in Impeller, and the team has had to reimplement effects like blur and shadow from scratch with hand-written shaders.

For you as a developer, the practical takeaways are: profile in profile mode, not debug; do not trust debug-mode frame times because debug builds are JIT and unoptimized; if you are on an older Flutter version targeting Android, capture an SkSL warmup bundle; and if you write custom fragment shaders, test them on both backends if you support both. The broader lesson is that 'smooth' is not automatic — it is the product of a rendering pipeline that has been designed, not just assembled, and knowing which pipeline you are on tells you where the stutter will come from.

## 中文

只要在 Android 上發佈過 Flutter App，大概都見過這個現象：某個畫面第一次播放動畫時會卡一下，之後再播就順了。這就是 shader 編譯造成的卡頓（shader compilation jank），也是每個 Flutter 開發者必經的洗禮。舊的 Skia 後端是「延遲編譯」GPU shader：等到某個繪製指令第一次用到它時才編譯。編譯一個 shader 要幾毫秒、有時幾十毫秒，若剛好發生在畫面中間，就會超出每幀 16.6 毫秒的預算（60Hz 下），於是掉幀。第二次跑同一個畫面時 shader 已快取，所以就順了。這也是為什麼「暖機畫面」和假的預先動畫曾經是常見的變通做法。

SkSL warmup 是 Skia 時代的答案：用 `flutter run --profile --cache-sksl` 擷取，把每個畫面都跑一遍，工具會寫出一個 `flutter_01.sksl.json`，列出所有用到的 shader 變體，再用 `flutter build apk --bundle-sksl-path flutter_01.sksl.json` 把它打包進去。你把它放進 assets，啟動時交給引擎，引擎就會在第一幀之前全部預先編譯。這招有效，但很脆弱：任何你忘了跑過的新 UI 路徑都會重新引入卡頓，而且這個檔案對裝置與 GPU 有一定依賴，所以不算完美解。Flutter 團隊其後已不再推薦這個做法——在 Impeller 之下它並不需要——而 `--bundle-sksl-path` 也在 Flutter 3.32 從 CLI 中移除。Flutter 團隊其後已不再推薦這個做法——在 Impeller 之下它並不需要——而 `--bundle-sksl-path` 也在 Flutter 3.32 從 CLI 中移除。

真正的解法是 Impeller，也就是 Flutter 較新的渲染器。它是 iOS 的預設（而且是唯一支援的引擎），自 3.27 版起也是 Android API 29+ 的預設，在較舊或不支援 Vulkan 的裝置上會自動退回舊有的 OpenGL（Skia）渲染器。它在 3.47 成為 macOS 的預設；web 仍然使用 Skia。Impeller 在引擎建置時就把所有 shader 預先編譯（AOT），執行期完全沒有延遲編譯——第一幀與第一千幀的 shader 成本一模一樣。它同時改變了渲染模型：不再是 Skia 那種帶有全域圖形環境的即時模式繪製，而是每幀建立命令緩衝區、明確劃分 render pass，並使用 iOS 的 Metal、Android 的 Vulkan 等 API；在 API 29 以下或不支援 Vulkan 的 Android 裝置上，Flutter 會退回舊有的 OpenGL（Skia）渲染器，而不是走 Impeller 的 OpenGL ES 路徑。結果是幀時間更可預測，在低階裝置上表現也更好。

Impeller 的設計有值得知道的取捨。你自己寫的自訂 shader（透過 `FragmentProgram` 與 `.frag` GLSL 格式）必須在 pubspec.yaml 的 `flutter.shaders` 下宣告；Flutter 工具會把它們編譯成後端格式、像 asset 一樣打包，`FragmentProgram.fromAsset()` 再於執行期載入。在 Impeller 之下它們是預先編譯的，而在 Skia 後端，載入過程可能涉及執行期編譯，所以文件才會提醒這可能很昂貴。這讓發佈行為可預測。這也意味著某些依賴執行期產生 shader 的 Skia 功能在 Impeller 裡並不存在，團隊必須用手寫 shader 重新實作模糊、陰影等效果。

對開發者而言，實務上的重點是：用 profile 模式做效能分析，不要用 debug；不要相信 debug 模式的幀時間，因為 debug 建置是 JIT、未最佳化的；若你在較舊的 Flutter 版本上針對 Android，記得擷取 SkSL warmup bundle；若你寫自訂 fragment shader，而兩個後端都要支援，就要兩邊都測。更廣的教訓是：「順」不是理所當然的，它是渲染管線被設計出來的結果，而不是拼湊出來的；知道自己在哪條管線上，就知道卡頓會從哪裡來。

## Key Takeaway

Shader compilation jank is a pipeline problem, and Impeller's ahead-of-time shader compilation is the structural fix rather than a workaround.

## Related Concepts
- SkSL warmup
- Impeller renderer

## Diagram
```mermaid
flowchart TD
    A[First draw call uses shader] --> B[Skia compiles shader lazily]
    B --> C[Compilation takes milliseconds]
    C --> D[Frame misses 16.6ms budget]
    D --> E[Visible stutter on first frame]
    E --> F[Shader now cached]
    F --> G[Subsequent frames smooth]
    A --> H[Impeller compiles shaders ahead of time]
    H --> G
```
