---
title: "2026-11-21 - Flutter - Learning Point 75"
tags:
  - learning
  - flutter
created: 2026-11-21
---

# Adding Flutter to an Existing Native App (Add-to-App)

## English

Most Flutter material assumes Flutter owns the whole screen from launch. The reverse scenario is just as real: you have a shipping iOS or Android app, and you want one new feature written in Flutter without rewriting everything. This is called add-to-app, and it works by embedding a FlutterEngine inside a native view controller or activity. On Android you create a FlutterEngine (optionally cached so startup is instant), attach it with FlutterEngineGroup if you need several, and render it through a FlutterView wrapped in a FlutterFragment or FlutterActivity. On iOS you instantiate a FlutterEngine and a FlutterViewController, and the engine hosts a Dart isolate that runs your Flutter code. Crucially, the engine is a long-lived object: creating one costs real milliseconds because it loads the Dart VM snapshot and the rendering backend. Caching the engine across screens avoids a visible delay each time the user opens the feature.

The tricky part is the boundary between the two worlds. Your native code and Dart code communicate through the same MethodChannel mechanism used by plugins, but now you are writing both sides yourself. You also have to decide who owns navigation: if Flutter pushes a route while embedded, the native back button and the Dart Navigator must agree, otherwise you get a confusing double-back. Flutter exposes an initial route parameter when you attach the engine, and you can hand data to Dart through the channel or via route arguments. Theme is another seam: a Flutter widget dropped into a native screen will not automatically match the host app's colors or typography, so you typically pass a ThemeData built from native values.

There are also build-level consequences. Add-to-app requires the Flutter module to be built as an Android Archive (AAR) or an iOS framework and consumed by the native build system — Gradle or CocoaPods/Xcode — rather than the other way around. That means two build pipelines must agree on versions, and CI has to build the Flutter module before the native app. Debugging splits too: hot reload attaches to the running engine, but the native shell is debugged in Xcode or Android Studio separately. Crashes can originate on either side, so your crash reporting needs to capture both Dart errors and native exceptions and ideally correlate them.

A practical rule of thumb: add-to-app shines for self-contained feature islands — a checkout flow, an onboarding wizard, a settings screen — where the Flutter surface has clear entry and exit points. It is painful for deeply interleaved UI where native and Flutter views nest several levels deep, because each boundary costs a platform view and layout coordination. Also remember that memory is shared: the engine plus its isolate lives as long as you keep it, so releasing it when the feature is done is a deliberate decision, not an automatic one. Treat the engine like a service you start and stop, not a widget you show and hide.

## 中文

大部分 Flutter 教材都假設由啟動那一刻起，整個畫面都由 Flutter 擁有。但相反的情況同樣真實：你已經有一個上架的 iOS 或 Android 應用，只想用 Flutter 寫一個新功能，而不想重寫全部。這叫做 add-to-app（嵌入既有原生應用），做法是把一個 FlutterEngine 嵌入原生的 view controller 或 activity 之內。在 Android 上，你會建立 FlutterEngine（可選擇快取起來令啟動即時），需要多個時用 FlutterEngineGroup，再透過包在 FlutterFragment 或 FlutterActivity 裡的 FlutterView 顯示。在 iOS 上，你建立 FlutterEngine 和 FlutterViewController，引擎會承載一個跑你 Flutter 程式的 Dart isolate。關鍵是：引擎是長壽命的物件，建立一次要花真實的毫秒，因為它要載入 Dart VM 快照和渲染後端。把引擎跨畫面快取，就能避免每次用戶打開該功能時見到明顯延遲。

棘手之處在於兩個世界之間的邊界。你的原生程式和 Dart 程式透過與插件相同的 MethodChannel 機制溝通，但今次兩邊都要你自己寫。你亦要決定誰擁有導航：如果嵌入的 Flutter 推了一條路由，原生返回鍵和 Dart 的 Navigator 必須一致，否則會出現令人困惑的「返回兩次」。Flutter 在掛載引擎時提供 initial route 參數，你可以透過 channel 或路由參數把資料交給 Dart。主題是另一個接縫：放進原生畫面的 Flutter widget 不會自動符合宿主應用的顏色或字體，所以你通常要用原生數值建一個 ThemeData 傳進去。

建置層面亦有後果。Add-to-app 要求 Flutter module 建成 Android Archive（AAR）或 iOS framework，再由原生建置系統（Gradle 或 CocoaPods／Xcode）消費，而不是反過來。這意味著兩條建置管線要對版本達成一致，CI 必須先建 Flutter module 再建原生應用。除錯也分開了：hot reload 連上運行中的引擎，但原生外殼要在 Xcode 或 Android Studio 另外除錯。崩潰可能源自任何一邊，所以你的崩潰報告要同時捕捉 Dart 錯誤和原生例外，最好能互相關聯。

實用經驗法則：add-to-app 適合自成一體的「功能島」——結帳流程、引導精靈、設定畫面——這些 Flutter 介面有清晰的入口和出口。對於原生與 Flutter 視圖深度交錯好幾層的介面就很痛苦，因為每個邊界都要一個 platform view 和版面協調。也要記住記憶體是共享的：引擎連同它的 isolate 會一直存活，只要你保留它；功能用完後釋放它是刻意的決定，不是自動發生。把引擎當成一個你啟動和停止的服務，而不是一個你顯示和隱藏的 widget。

## Key Takeaway

Add-to-app embeds a long-lived FlutterEngine inside a native shell, so you must manage engine lifetime, navigation ownership, theming seams, and two build pipelines at once.

## Related Concepts
- FlutterEngine lifecycle
- Platform view embedding

## Diagram
```mermaid
flowchart TD
    A[Native App] --> B[Create FlutterEngine]
    B --> C[Cache Engine]
    C --> D[Attach FlutterView]
    D --> E[FlutterFragment or FlutterViewController]
    E --> F[MethodChannel Bridge]
    F --> G[Dart Isolate Runs Feature]
    G --> H[Native Back and Theme Sync]
```
