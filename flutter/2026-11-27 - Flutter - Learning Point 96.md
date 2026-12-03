---
title: "2026-11-27 - Flutter - Learning Point 96"
tags:
  - learning
  - flutter
created: 2026-11-27
---

# The Engine Version Contract: How Flutter SDK and Engine Versions Stay in Lockstep

## English

Most people think of Flutter as one thing, but it is really two shipped artifacts stitched together: the Dart-facing framework (the widgets, Material, Cupertino, the rendering pipeline code you import) and the Flutter Engine (the C++ runtime that owns Skia or Impeller, the Dart VM, the platform embedders, and the text layout engine). When you install a Flutter SDK, you are not installing a framework that then downloads an engine at random. The SDK pins an exact engine revision. You can see it by running `flutter --version`, which prints both the framework version (for example 3.x.y) and an engine hash. That hash is the git commit of the engine repository the framework was tested against.

Why does this matter? Because the framework and the engine share a binary interface: the Dart code calls into the engine through dart:ui, which is a thin wrapper around engine C++ entry points. If you upgraded the framework but kept an old engine, a new dart:ui function that the framework expects might not exist, and you would get a runtime crash or a missing-symbol error. The lockstep pinning prevents that class of bug entirely. It is the same idea as a compiler and its standard library needing to match: you can upgrade both, but not one alone.

This becomes visible when you use channels. The `stable`, `beta`, and `master` channels are not just different framework versions; each channel's SDK bundles a matching engine. Switching channels (`flutter channel beta` then `flutter upgrade`) moves both together. Similarly, `flutter downgrade` moves back to the previous framework-plus-engine pair. If you ever see a message like 'Flutter engine revision mismatch' or a warning that your engine is out of date, it usually means someone hand-edited the SDK or a CI cache got corrupted.

On the build side, the engine is delivered precompiled for each target: an AOT snapshot of the engine plus the framework's kernel for debug. The `flutter precache` command downloads engine artifacts for platforms you have not built yet, and `flutter doctor -v` will tell you which engine artifacts are present. When you ship an app, the engine binary is embedded in the APK or IPA, which is why app size discussions often mention 'the engine' as a fixed cost you cannot tree-shake away.

A practical takeaway: pin your Flutter SDK version in CI (many teams use a version file or a tool like FVM that manages multiple SDKs side by side), and treat the framework version and engine hash as a single unit. Never assume you can mix a newer framework with an older engine, and never trust a build machine whose SDK was assembled by hand.

## 中文

大部分人以為 Flutter 係一件嘢，但其實佢係兩件一齊出貨嘅產物縫合而成：面向 Dart 嘅框架（你 import 嘅 widget、Material、Cupertino、渲染管執行緒式碼），同埋 Flutter Engine（用 C++ 寫嘅執行環境，掌管 Skia 或 Impeller、Dart VM、各平臺 embedder，同埋文字排版引擎）。當你安裝 Flutter SDK，你唔係裝完框架再隨機下載一個引擎。SDK 會釘死一個確切嘅引擎修訂版本。你行 `flutter --version` 就會見到框架版本（例如 3.x.y）同一個引擎 hash。嗰個 hash 就係框架測試時對應嘅引擎 repo git commit。

點解重要？因為框架同引擎共享一個二進位制介面：Dart 程式碼透過 dart:ui 呼叫引擎，而 dart:ui 只係引擎 C++ 入口點嘅薄薄一層包裝。如果你升級咗框架但保留舊引擎，框架期望嘅新 dart:ui 函式可能唔存在，你就會撞到 runtime crash 或者 missing-symbol 錯誤。鎖步釘死就完全避免咗呢類 bug。道理同編譯器同標準庫要匹配一樣：你可以兩樣一齊升，但唔可以只升一樣。

用 channel 時就會見到呢件事。`stable`、`beta`、`master` 唔單止係唔同框架版本；每個 channel 嘅 SDK 都捆綁對應引擎。切換 channel（`flutter channel beta` 再 `flutter upgrade`）會一齊移動兩樣。同樣，`flutter downgrade` 會退返去上一個框架加引擎組合。如果你見到「Flutter engine revision mismatch」或者引擎過時嘅警告，通常代表有人手改過 SDK，或者 CI cache 爛咗。

喺 build 方面，引擎係為每個目標預先編譯好交付：引擎嘅 AOT snapshot，加上 debug 時框架嘅 kernel。`flutter precache` 會下載你未 build 過嘅平臺嘅引擎 artifact，`flutter doctor -v` 會話你知邊啲引擎 artifact 已存在。當你出貨，引擎二進位制會嵌入 APK 或 IPA，所以討論 app 大小時經常提到「引擎」係一個你 tree-shake 唔走嘅固定成本。

實用結論：喺 CI 釘死你嘅 Flutter SDK 版本（好多團隊用 version file 或者 FVM 呢類並行管理多個 SDK 嘅工具），並且將框架版本同引擎 hash 當成一個整體。千祈唔好假設可以新框架配舊引擎，亦唔好信一部 SDK 被手動拼湊過嘅 build 機。

## Key Takeaway

A Flutter SDK pins an exact engine revision, so the framework and engine must always be upgraded together.

## Related Concepts
- Flutter Engine and Shell
- The Build Pipeline

## Diagram
```mermaid
flowchart TD
    SDK[Flutter SDK Install] --> FW[Framework Dart Code]
    SDK --> ENG[Engine C Runtime]
    FW --> PIN[Pinned Engine Revision]
    ENG --> PIN
    PIN --> UI[dart ui Binary Interface]
    UI --> MATCH[Versions Stay In Lockstep]
    MATCH --> CHAN[Channels Move Both Together]
    MATCH --> SAFE[Prevents Mismatch Crashes]
```
