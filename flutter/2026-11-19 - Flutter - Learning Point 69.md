---
title: "2026-11-19 - Flutter - Learning Point 69"
tags:
  - learning
  - flutter
created: 2026-11-19
---

# Building a Flutter Plugin From Scratch: The Federated Package Structure

## English

Most Flutter developers consume plugins as a black box: you add `camera` or `shared_preferences` to pubspec.yaml and it just works on every platform. But the moment you want to wrap a native SDK that no one has wrapped yet, you have to understand how a plugin is actually structured. A minimal plugin is just a Dart package with a `flutter.plugin` section in its pubspec.yaml declaring which platform folders exist and which class implements each one. That simple shape hides a surprising amount of design.

The modern answer is the federated plugin architecture. Instead of one monolithic package, a federated plugin is split into an app-facing package (what users depend on), a platform interface package (a pure-Dart abstract class defining the contract), and one or more platform implementation packages (e.g. `my_plugin_android`, `my_plugin_ios`, `my_plugin_web`). The app-facing package depends on the interface and on a default set of implementations; the interface package defines abstract methods like `Future<String> getPlatformVersion()`; each implementation registers itself with the interface at startup via a registration function. This is why you can depend on `url_launcher` and get a web implementation for free, or override it with a custom one.

The registration mechanism is the part people miss. Under `flutter.plugin.platforms`, each platform declares a `pluginClass` (plus `package` on Android, `fileName` on web). `dartPluginClass` is the alternative used for **Dart-only or hybrid** platform implementations on non-web platforms, where it replaces `pluginClass`; federated platform packages are marked with `implements:`. On Android the Flutter tool generates `GeneratedPluginRegistrant.java` at build time; the engine finds that generated class via reflection and calls its static `registerWith(FlutterEngine)`, which adds each plugin to the engine, invoking `FlutterPlugin.onAttachedToEngine(...)`. A plugin's own static `registerWith(Registrar)` is the legacy v1-embedding entry point. On iOS the registrant is likewise generated at build time, and on web Flutter generates a `web_plugin_registrant.dart` that calls your Dart registration function. That generated file is why adding a plugin sometimes requires a full restart rather than hot reload — the registrant is compiled into the app.

Writing the native side is mostly boilerplate: a `MethodChannel` with a unique name like `dev.example.my_plugin/methods`, a handler on the native side that switches on the method name and returns results on the platform thread. The subtlety is threading: on Android, channel handlers run on the main thread by default, so any blocking work must be dispatched to a background executor and the result posted back. On iOS, the handler runs on the platform thread, which is the main thread; the same rule applies. Getting this wrong produces ANRs (Android's 'Application Not Responding' dialog) or dropped frames.

Finally, testing and publishing. A well-behaved plugin ships example apps per platform, integration tests that run on real devices, and a `CHANGELOG.md` that respects semantic versioning, because pub's version solver treats your plugin's constraints as hard requirements for every app downstream. The lesson: a plugin is not just a bridge, it is a versioned contract with a registration lifecycle, and understanding that lifecycle is what separates 'I can use plugins' from 'I can ship one'.

## 中文

大部分 Flutter 開發者都把外掛（plugin）當成黑盒：在 pubspec.yaml 加一行 `camera` 或 `shared_preferences`，它在每個平臺上就自動能用。但當你想包裝一個還沒有人包裝過的原生 SDK 時，就必須真正理解外掛的結構。最小可行的外掛，其實就是一個 Dart package，在 pubspec.yaml 裡有一個 `flutter.plugin` 區段，宣告有哪些平臺資料夾、每個平臺由哪個類別實作。這個簡單的外形，背後藏著不少設計考量。

現代的答案是「聯邦式外掛架構」（federated plugin architecture）。它不再是一個龐大的單一 package，而是拆成三層：面向 App 的 package（使用者真正依賴的那個）、平臺介面 package（一個純 Dart 的抽象類別，定義契約）、以及一個或多個平臺實作 package（例如 `my_plugin_android`、`my_plugin_ios`、`my_plugin_web`）。面向 App 的 package 依賴介面與一組預設實作；介面 package 定義像 `Future<String> getPlatformVersion()` 這樣的抽象方法；每個實作在啟動時透過註冊函式把自己登記到介面上。這就是為什麼你依賴 `url_launcher` 時，web 實作會自動附上，也可以用自己的實作覆蓋它。

註冊機制才是最容易被人忽略的一環。在 pubspec 的 `flutter.plugin.platforms` 下，每個平臺會宣告 `pluginClass`（Android 另外加 `package`，web 另外加 `fileName`）。`dartPluginClass` 是給**純 Dart 或混合式**平臺實作在非 web 平臺上使用的替代方案，用它取代 `pluginClass`；聯邦式平臺套件則是以 `implements:` 標示。在 Android 上，Flutter 工具會在建置時產生 `GeneratedPluginRegistrant.java`；引擎透過反射找到這個產生好的類別，呼叫其靜態的 `registerWith(FlutterEngine)`，由它把每個外掛加進引擎並觸發 `FlutterPlugin.onAttachedToEngine(...)`。外掛自己的靜態 `registerWith(Registrar)` 是舊版 v1 embedding 的入口。在 iOS 上 registrant 同樣在建置時產生；在 web 上 Flutter 會產生 `web_plugin_registrant.dart`，呼叫你的 Dart 註冊函式。這個產生的檔案，正是為什麼有時新增外掛必須完整重啟而不能只靠 hot reload——registrant 是被編譯進 App 裡的。

原生端多半是樣板程式：一個名稱唯一的方法通道（例如 `dev.example.my_plugin/methods`），原生端一個 handler 依方法名稱切換並在平臺執行緒上回傳結果。微妙之處在於執行緒：Android 上通道 handler 預設在主執行緒執行，任何阻塞工作都必須丟到背景 executor，再把結果 post 回主執行緒；iOS 上 handler 跑在平臺執行緒（也就是主執行緒），規則相同。搞錯就會出現 ANR（Android 的「應用程式無回應」對話方塊）或掉幀。

最後是測試與釋出。一個守規矩的外掛會為每個平臺附上範例 App、在真機上跑的整合測試，以及遵守語意化版本（semver）的 `CHANGELOG.md`，因為 pub 的版本解析器會把你外掛的版本約束，當成所有下游 App 的硬性要求。結論是：外掛不只是橋樑，而是一份有版本、有註冊生命週期的契約；理解這個生命週期，就是「會用外掛」和「能釋出外掛」之間的分水嶺。

## Key Takeaway

A Flutter plugin is a versioned contract with a registration lifecycle, and the federated structure is what lets one app-facing package serve every platform cleanly.

## Related Concepts
- Federated plugin architecture
- MethodChannel registration lifecycle

## Diagram
```mermaid
flowchart TD
    A[App depends on app facing package] --> B[App facing package]
    B --> C[Platform interface package]
    B --> D[Default implementations]
    C --> E[Abstract contract methods]
    D --> F[Android implementation]
    D --> G[iOS implementation]
    D --> H[Web implementation]
    F --> I[registerWith calls at startup]
    G --> I
    H --> I
    I --> C
```
