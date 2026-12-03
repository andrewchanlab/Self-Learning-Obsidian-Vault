---
title: "2026-11-29 - Flutter - Learning Point 102"
tags:
  - learning
  - flutter
created: 2026-11-29
---

# App Icons, Splash Screens, and the Native Project Files Flutter Generates

## English

When you run `flutter create`, you get a lot more than a `lib/main.dart`. The tool scaffolds an `android/` folder (Gradle build scripts, an `AndroidManifest.xml`, Kotlin or Java entry points), an `ios/` folder (an Xcode project, `Info.plist`, a Swift or Objective-C `AppDelegate`), and for other targets, `web/`, `macos/`, `linux/`, and `windows/` directories. These are not generated on every build — they are checked into your repository and edited by hand. Understanding this matters because a huge fraction of "Flutter problems" are actually native-project problems: a missing permission in `AndroidManifest.xml`, an iOS bundle identifier that collides with another app, a Gradle version that no longer matches the Android Gradle Plugin.

The launcher icon — the picture on the phone's home screen — is not something Flutter draws. It is a set of PNG files at specific sizes that the OS reads from the native project. Android expects them under `android/app/src/main/res/mipmap-*` directories, each density bucket (mdpi, hdpi, xhdpi, and so on) holding a differently sized file. iOS expects an asset catalog with many sizes plus a 1024×1024 marketing icon. Doing this by hand is tedious and error-prone, which is why the `flutter_launcher_icons` package exists: you drop a single high-resolution source image in your project, configure it in `pubspec.yaml`, and it generates every required size for every platform. The same idea applies to the splash screen — the static image shown by the OS while your Dart code is still starting — via `flutter_native_splash`.

A subtlety worth internalising: the splash screen appears *before* Flutter's engine has even finished initialising. It is rendered by Android or iOS natively, not by your widget tree. That is why the splash cannot animate or read app state — by the time your first Flutter frame is ready, the native splash is already being torn down. If you want a smooth handoff, you make the native splash background colour match your first Flutter screen's background, so the transition is invisible.

There is also the question of app identity. The bundle identifier (`com.example.myapp` on iOS, the `applicationId` in Gradle on Android) is permanent once published — you cannot change it without shipping a new app. Flutter's default `com.example.*` prefix is fine for experiments but must be replaced before release, either at `flutter create --org com.yourcompany` time or by editing the native files. Likewise, version numbers live in two places: `version:` in `pubspec.yaml` is the source of truth Flutter reads, but the native projects also carry their own version fields, and Flutter's build tooling syncs them at build time.

The practical takeaway is to treat the native folders as first-class parts of your codebase. Read the generated `AndroidManifest.xml` once, understand what `Info.plist` keys you might need (camera usage descriptions, for example — iOS will crash your app at runtime if you use the camera without one), and keep them under version control. When something breaks in a way that has nothing to do with widgets, the answer is usually in there.

## 中文

當你執行 `flutter create` 時，得到的遠不止一個 `lib/main.dart`。這個工具會替你搭建 `android/` 資料夾（Gradle 建置指令碼、`AndroidManifest.xml`、Kotlin 或 Java 的進入點）、`ios/` 資料夾（Xcode 專案、`Info.plist`、Swift 或 Objective-C 的 `AppDelegate`），以及其他目標平臺的 `web/`、`macos/`、`linux/`、`windows/` 目錄。這些檔案不是每次建置時才產生——它們會被簽入你的版本控制，並且由你手動編輯。明白這一點很重要，因為很大一部分所謂「Flutter 問題」其實是原生專案的問題：`AndroidManifest.xml` 少了某個許可權、iOS bundle identifier 跟另一個 app 撞名、Gradle 版本跟 Android Gradle Plugin 對不上。

啟動圖示——也就是手機主畫面上那張圖——並不是 Flutter 畫出來的。它是作業系統從原生專案讀取的一組特定尺寸 PNG 檔。Android 期望它們放在 `android/app/src/main/res/mipmap-*` 目錄下，每個密度桶（mdpi、hdpi、xhdpi 等等）各放一個不同尺寸的檔案。iOS 則期望一個資產目錄，內含多種尺寸再加上一張 1024×1024 的行銷圖示。手工處理這些既繁瑣又容易出錯，所以才有 `flutter_launcher_icons` 這個套件：你在專案裡放一張高解析度來源圖，在 `pubspec.yaml` 裡設定好，它就會替你產生每個平臺所需的每一個尺寸。同樣的概念也適用於啟動畫面（splash screen）——也就是 Dart 程式碼還在啟動時、由作業系統顯示的靜態圖片——可以透過 `flutter_native_splash` 處理。

有一個值得內化的細節：啟動畫面出現的時機，是在 Flutter 引擎連初始化都還沒完成之前。它是由 Android 或 iOS 原生繪製的，不是你的 widget 樹。這就是為什麼啟動畫面無法做動畫、也讀不到 app 狀態——等到你的第一個 Flutter 影格準備好時，原生啟動畫面早就開始被拆掉了。如果你想要平滑的交接，就讓原生啟動畫面的背景色跟你第一個 Flutter 畫面的背景色一致，這樣轉換就看不見了。

另外還有 app 身分認同的問題。bundle identifier（iOS 上叫 `com.example.myapp`，Android 上則是 Gradle 的 `applicationId`）一旦上架就永久固定——不重新上架一個新 app 就改不了。Flutter 預設的 `com.example.*` 字首拿來做實驗沒問題，但發布前一定要換掉，可以在 `flutter create --org com.yourcompany` 時指定，也可以事後編輯原生檔案。同樣地，版本號存在兩個地方：`pubspec.yaml` 裡的 `version:` 是 Flutter 讀取的唯一真相來源，但原生專案也各自帶有版本欄位，Flutter 的建置工具會在建置時把它們同步起來。

實務上的結論是：把原生資料夾當成程式庫的一等公民。花點時間讀一遍產生的 `AndroidManifest.xml`，搞清楚你可能會用到的 `Info.plist` 鍵（例如相機使用說明——iOS 上若沒寫卻用了相機，app 會在執行時直接崩潰），並且把它們納入版本控制。當某個問題壞得跟 widget 毫無關係時，答案通常就在那裡。

## Key Takeaway

The native project folders Flutter generates are part of your codebase, and most "Flutter" bugs that feel mysterious live in the manifest, plist, or Gradle files rather than in Dart.

## Related Concepts
- App Bundle and Split APKs
- Flavors and Environment Configuration

## Diagram
```mermaid
flowchart TD
    A[flutter create] --> B[android folder]
    A --> C[ios folder]
    A --> D[other platform folders]
    B --> E[AndroidManifest and Gradle files]
    C --> F[Info plist and AppDelegate]
    E --> G[Launcher icons and splash]
    F --> G
    G --> H[flutter_launcher_icons and flutter_native_splash]
```
