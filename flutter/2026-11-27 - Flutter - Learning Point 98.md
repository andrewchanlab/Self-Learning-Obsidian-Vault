---
title: "2026-11-27 - Flutter - Learning Point 98"
tags:
  - learning
  - flutter
created: 2026-11-27
---

# The Dart SDK Inside the Flutter SDK: Two Version Numbers You Must Not Confuse

## English

When you install Flutter, you get a Dart SDK bundled inside it. This is not the same as installing Dart separately from dart.dev. The bundled Dart SDK is the one Flutter uses to compile your app, run the analyzer, and execute `dart` commands invoked through `flutter`. Its version is determined by the Flutter SDK you installed, and it moves when you upgrade Flutter. If you also have a standalone Dart SDK on your PATH, you can end up with two Dart versions on one machine, and which one runs depends on how your PATH is ordered and whether you call `dart` or `flutter pub`/`flutter test`.

This matters because Dart's language features ship on a schedule tied to SDK versions. Null safety arrived in a specific Dart version; records and patterns arrived in another; macros and other experimental features gate on language version comments in your pubspec or source files. If your `pubspec.yaml` declares `environment: sdk: '>=3.0.0 <4.0.0'`, pub will refuse to resolve packages that require a Dart version outside that range, and the analyzer will complain if you use syntax newer than the declared minimum. The declared constraint is a contract: it tells pub and the analyzer which language version to assume.

The `flutter` command wraps the bundled Dart SDK. Running `flutter pub get` uses the bundled Dart's pub, not the standalone one. Running `dart pub get` in the same folder uses whichever `dart` is first on your PATH. If those are different versions, you can get different resolution results, different lockfile contents, and confusing analyzer errors. The fix is simple: prefer `flutter` subcommands for Flutter projects, and if you need the standalone Dart SDK for non-Flutter work, keep it in a separate directory and manage PATH deliberately, or use a version manager.

The analyzer is another place this shows up. Your IDE's Dart plugin points at a specific SDK. If it points at the standalone Dart SDK while you build with Flutter's bundled one, you may see squiggles for APIs that exist in one but not the other. The fix is to configure the IDE to use the Flutter SDK's Dart, which most Flutter IDE plugins do automatically when you open a Flutter project.

Finally, the Dart SDK version is part of your reproducibility story. `flutter --version` prints both the Flutter version and the Dart version, and `dart --version` prints only the Dart one. When you file a bug or compare CI failures, include both. A lockfile that resolves on one machine and not another is often a Dart SDK mismatch masquerading as a pub problem.

## 中文

當你安裝 Flutter，你會得到一個捆綁在入面嘅 Dart SDK。呢個同你喺 dart.dev 獨立安裝 Dart 係唔同嘅。捆綁嘅 Dart SDK 係 Flutter 用嚟編譯你嘅 app、行 analyzer、同執行透過 `flutter` 呼叫嘅 `dart` 指令嘅嗰個。佢嘅版本由你安裝嘅 Flutter SDK 決定，你升級 Flutter 時佢會跟住移動。如果你 PATH 上仲有一個獨立 Dart SDK，你就可能喺同一部機有兩個 Dart 版本，邊個會行就取決於你 PATH 嘅次序，同埋你係叫 `dart` 定係 `flutter pub`／`flutter test`。

呢件事重要，因為 Dart 嘅語言功能係按 SDK 版本時間表出貨嘅。Null safety 喺某個 Dart 版本出現；records 同 patterns 喺另一個版本出現；macros 同其他實驗性功能就 gate 喺你 pubspec 或原始碼檔入面嘅 language version 註解。如果你 `pubspec.yaml` 寫 `environment: sdk: '>=3.0.0 <4.0.0'`，pub 會拒絕解析要求 Dart 版本喺呢個範圍以外嘅 package，而 analyzer 亦會喺你用咗比宣告最低版本更新嘅語法時投訴。宣告嘅約束係一份合約：佢話俾 pub 同 analyzer 知應該假設邊個語言版本。

`flutter` 指令包住捆綁嘅 Dart SDK。行 `flutter pub get` 會用捆綁 Dart 嘅 pub，唔係獨立嗰個。喺同一個資料夾行 `dart pub get` 就會用你 PATH 上排第一嘅 `dart`。如果兩者版本唔同，你就可能得到唔同嘅解析結果、唔同嘅 lockfile 內容，同令人困惑嘅 analyzer 錯誤。修正方法好簡單：Flutter project 盡量用 `flutter` 子指令；如果你需要獨立 Dart SDK 做非 Flutter 工作，就放喺另一個目錄並刻意管理 PATH，或者用版本管理器。

Analyzer 係另一個會見到呢件事嘅地方。你 IDE 嘅 Dart plugin 指向某個特定 SDK。如果佢指向獨立 Dart SDK，而你用 Flutter 捆綁嗰個去 build，你就可能見到某啲 API 有紅色波浪線——嗰啲 API 喺其中一個存在但另一個唔存在。修正方法係配置 IDE 用 Flutter SDK 嘅 Dart，大部分 Flutter IDE plugin 喺你打開 Flutter project 時會自動咁做。

最後，Dart SDK 版本係你可重現性故事嘅一部分。`flutter --version` 會印 Flutter 版本同 Dart 版本，而 `dart --version` 只印 Dart 版本。當你報 bug 或者比較 CI 失敗，兩樣都寫埋。一個 lockfile 喺一部機解析到另一部解析唔到，好多時係 Dart SDK 唔匹配假扮成 pub 問題。

## Key Takeaway

Flutter bundles its own Dart SDK, so always use flutter subcommands for Flutter projects and report both the Flutter and Dart versions when debugging.

## Related Concepts
- The Dart Language Itself
- Pub and Version Solving

## Diagram
```mermaid
flowchart TD
    A[Flutter SDK install] --> B[Bundled Dart SDK]
    A --> C[Standalone Dart SDK optional]
    B --> D[flutter pub get]
    B --> E[flutter test]
    C --> F[dart pub get via PATH]
    D --> G[Resolution and lockfile]
    F --> G
    G --> H[Analyzer errors if versions differ]
```
