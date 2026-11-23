---
title: "2026-11-20 - Flutter - Learning Point 73"
tags:
  - learning
  - flutter
created: 2026-11-20
---

# Packages, Plugins, and the Federation Model: Extending Flutter Without Forking It

## English

A Flutter app is rarely just the framework and the SDK — it is a graph of packages. Understanding the different kinds of packages and how they compose is essential to making good architectural choices. A pure Dart package contains only Dart code with no platform-specific implementation; it can run anywhere Dart runs, including a command-line tool. A Flutter package depends on Flutter but may still be platform-agnostic (a widget library, for example). A plugin is a package that includes platform-specific code — Kotlin/Java for Android, Swift/Objective-C for iOS, C++ for desktop, and so on — exposed to Dart through a platform channel or FFI.

The federation model solves a real problem: how do you maintain a plugin that must support many platforms, often by different teams, without one giant repository that everyone must touch? A federated plugin splits into an app-facing package (the API users import) and one or more platform implementation packages (one per platform). The app-facing package declares which implementations it endorses by default, but an app can override that choice — for example, to use a community implementation on a platform the official one does not cover. This is why you sometimes see packages named like camera, camera_android, camera_avfoundation, and camera_platform_interface.

The platform interface package is the contract: it defines the abstract Dart API that every implementation must satisfy. This decoupling means an app-facing package can evolve its API while implementations catch up, and it lets the ecosystem fill gaps (say, Linux support) without waiting for the core maintainers. It also means you can write a fake implementation for tests, because the interface is just Dart.

When choosing a package, look at more than stars. Check whether it is federated (suggesting broader platform coverage and maintainability), whether the app-facing package declares its endorsed implementations, how recently the platform-specific packages were updated, and whether the package uses platform channels or FFI (FFI is often faster but limits what you can call). Also check whether it exposes a Dart-only test double — if not, your widget tests will need to mock the channel, which is more brittle.

Finally, be wary of packages that wrap native SDKs with heavy configuration. A plugin that requires editing native build files (Gradle, Podfile) can break when Flutter upgrades its toolchain. Prefer packages that keep native configuration behind pubspec options or federated implementation packages, and pin versions carefully. The goal is a dependency graph you can reason about, where the boundary between Dart and native is explicit and testable.

## 中文

一個 Flutter app 很少只有框架和 SDK——它是一張 package 圖。理解不同種類的 package 以及它們如何組合，對做出好的架構選擇至關重要。純 Dart package 只含 Dart 程式碼，沒有平臺特定實作；它在任何 Dart 能跑的地方都能跑，包括命令列工具。Flutter package 依賴 Flutter，但仍可能與平臺無關（例如一個 widget 庫）。Plugin 則是包含平臺特定程式碼的 package——Android 用 Kotlin/Java、iOS 用 Swift/Objective-C、桌面用 C++ 等等——透過 platform channel 或 FFI 暴露給 Dart。

Federation model 解決一個真實問題：如何維護一個必須支援多個平臺、往往由不同團隊負責的 plugin，而不用一個所有人都要改的巨大 repo？一個 federated plugin 會分成 app-facing package（使用者 import 的 API）和一個或多個 platform implementation package（每個平臺一個）。App-facing package 預設宣告它認可（endorse）哪些實作，但 app 可以覆寫這個選擇——例如在某個官方未覆蓋的平臺上改用社群實作。這就是為何你偶爾會見到像 camera、camera_android、camera_avfoundation、camera_platform_interface 這樣的命名。

Platform interface package 就是那份合約：它定義每個實作都必須滿足的抽象 Dart API。這種解耦讓 app-facing package 可以在實作追上之前先演進 API，也讓生態圈填補空缺（例如 Linux 支援）而不用等核心維護者。它同時意味著你可以為測試寫一個假實作，因為介面本身就只是 Dart。

選擇 package 時，不只看 star 數。看看它是否 federated（意味著更廣的平臺覆蓋與可維護性）、app-facing package 有沒有宣告它認可的實作、各平臺特定 package 有多久沒更新，以及它用 platform channel 還是 FFI（FFI 通常更快，但能呼叫的東西有限）。也要看它有沒有提供純 Dart 的測試替身——若沒有，你的 widget test 就要 mock channel，較為脆弱。

最後，要小心那些包裝原生 SDK 又需要大量設定的 package。一個需要改原生 build 檔（Gradle、Podfile）的 plugin，可能在 Flutter 升級工具鏈時壞掉。優先選把原生設定藏在 pubspec 選項或 federated 實作 package 背後的套件，並小心鎖定版本。目標是一張你能推理的依賴圖，其中 Dart 與原生的邊界清晰且可測試。

## Key Takeaway

Federated plugins split the app-facing API from per-platform implementations, giving you testable boundaries and letting the ecosystem fill platform gaps without forking.

## Related Concepts
- Platform channel design
- Dart FFI

## Diagram
```mermaid
flowchart TD
    A[App Code] --> B[App Facing Package]
    B --> C[Platform Interface]
    C --> D[Android Implementation]
    C --> E[iOS Implementation]
    C --> F[Desktop Implementation]
    C --> G[Fake Test Implementation]
    B --> H[Endorsed Defaults]
```
