---
title: "2026-11-19 - Flutter - Learning Point 71"
tags:
  - learning
  - flutter
created: 2026-11-19
---

# The App Bundle, Split APKs, and What Actually Reaches a User's Phone

## English

You tap 'build release' and get an .apk or .aab file. What is in it? For a Flutter Android app, the answer is: your compiled Dart code (as `libapp.so` for ARM), the Flutter engine's native library (`libflutter.so`), the ICU data for text, your assets, the Android manifest, and a pile of Java/Kotlin bytecode. On iOS, the equivalent is a `.app` bundle with your `App.framework` and `Flutter.framework`. Understanding this composition is what lets you reason about app size, which is the number one complaint about Flutter apps from teams migrating from native.

The biggest single item is usually the Flutter engine itself, around 5–10 MB per architecture after compression. Flutter's Android target ABIs are `armeabi-v7a` (ARM 32-bit), `arm64-v8a` and `x86-64` — 32-bit x86 was never supported and has since been removed. A 'fat APK' bundles all of them, so a naive build could be 30+ MB before you added anything. The fix is Android App Bundles (`.aab`), which Google Play splits per-device: a user on an ARM64 phone downloads only the ARM64 slice, cutting the size dramatically. `flutter build apk --split-per-abi` builds one APK per ABI (still every ABI, as separate files) if you are distributing outside Play — whereas an `.aab` uploaded to Play is split per device, so a Play user downloads only their device's slice. If you have ever wondered why your local debug APK is 60 MB and your Play download is 12 MB, this is why.

Beyond the engine, size comes from three places. First, your Dart code: release builds are AOT-compiled and tree-shaken, so unused code from your own app and from packages is dropped — but only if it is truly unreachable; reflection-heavy patterns and dynamic dispatch can defeat tree shaking. Second, assets: images, fonts, and JSON. Fonts are surprisingly expensive; each weight and style of a font family is a separate file, and CJK fonts can be several megabytes each. Subsetting fonts (keeping only the glyphs you need) is a real optimization. Third, native dependencies from plugins: an analytics SDK, a maps SDK, or a camera library can each add several megabytes and their own native libraries.

On iOS, the picture is different. There are no split APKs; App Store thinning (on-demand resources and app thinning) can strip simulator slices but the engine is still shipped per-architecture. Bitcode, once a way to let Apple re-optimize your binary, has been deprecated and Flutter never really supported it. The practical iOS lever is Xcode's 'strip unused architectures' and dead-code stripping, plus making sure you are not shipping debug symbols in release.

What should you actually do? Measure first: `flutter build apk --analyze-size` and `flutter build appbundle --analyze-size` produce a JSON breakdown you can inspect in DevTools, showing exactly which packages and assets cost what. Then act: remove unused dependencies, subset fonts, prefer vector or webp images, defer large Dart code and its bundled assets with deferred components on Android (assets-only components need the `DeferredComponent` installer rather than `loadLibrary()`), and consider whether a heavy native SDK is worth its size. App size is not a vanity metric — it directly affects install conversion, especially in markets with expensive data — and it is one of the few performance numbers you can improve by deleting code.

## 中文

你按下「build release」，得到一個 .apk 或 .aab。裡面到底有什麼？對一個 Flutter Android App 來說，答案是：編譯後的 Dart 程式碼（ARM 平臺的 `libapp.so`）、Flutter 引擎的原生函式庫（`libflutter.so`）、處理文字用的 ICU 資料、你的 assets、Android manifest，以及一堆 Java/Kotlin 位元碼。在 iOS 上，對應的則是一個 `.app` bundle，內含你的 `App.framework` 與 `Flutter.framework`。理解這個組成，才能對 App 大小做出判斷——而 App 大小，正是從原生轉過來的團隊對 Flutter 最常見的抱怨。

最大的單一專案通常是 Flutter 引擎本身，壓縮後每個架構大約 5 到 10 MB。Flutter 在 Android 的目標 ABI 是 `armeabi-v7a`（ARM 32 位元）、`arm64-v8a` 與 `x86-64`——32 位元的 x86 從來沒有被支援過，後來更被移除。「胖 APK」會把全部打包進去，所以天真建置出來可能在你加任何東西之前就已 30 MB 以上。解法是 Android App Bundle（`.aab`），Google Play 會按裝置切分：ARM64 手機的使用者只下載 ARM64 那一份，大小大幅下降。若你要在 Play 之外釋出，`flutter build apk --split-per-abi` 會為每個 ABI 各建一個 APK（仍涵蓋全部 ABI，只是分成不同檔案）；而上傳到 Play 的 `.aab` 則是按裝置切分，Play 使用者只會下載自己裝置的那一片。如果你曾疑惑為何本機 debug APK 有 60 MB、而從 Play 下載只有 12 MB，原因就在這裡。

引擎之外，大小來自三個地方。第一，你的 Dart 程式碼：release 建置是 AOT 編譯並做 tree shaking，所以你自己與套件裡沒用到的程式碼會被移除——但前提是它真的無法到達；大量使用反射與動態分派的寫法會讓 tree shaking 失效。第二，assets：圖片、字型、JSON。字型貴得驚人；一個字型家族的每個字重與樣式都是獨立檔案，而中日韓字型每個動輒好幾 MB。做字型子集化（只保留用得到的字元）是實實在在的最佳化。第三，外掛帶來的原生依賴：一個分析 SDK、地圖 SDK 或相機函式庫，各自都可能加上好幾 MB 與自己的原生函式庫。

iOS 的情況不同。沒有 split APK；App Store 的 thinning（隨需資源與 app thinning）可以移除模擬器架構，但引擎仍按架構隨附。Bitcode 曾經是讓 Apple 重新最佳化你二進位檔的方法，現已棄用，而 Flutter 其實從來沒有真正支援它。iOS 實務上的槓桿是 Xcode 的「strip unused architectures」與 dead-code stripping，並確保 release 沒有夾帶 debug 符號。

那你實際該做什麼？先量測：`flutter build apk --analyze-size` 與 `flutter build appbundle --analyze-size` 會產生一份 JSON 明細，可在 DevTools 裡檢視，清楚顯示每個套件與 asset 各佔多少。然後動手：移除沒用的依賴、子集化字型、偏好向量或 webp 圖片、在 Android 上用 deferred components 延後大型 Dart 程式碼及其隨附 assets（純 assets 的 component 則要用 `DeferredComponent` 安裝工具，而不是 `loadLibrary()`），並評估一個笨重的原生 SDK 是否值得它的大小。App 大小不是虛榮指標——它直接影響安裝轉換率，尤其在資料費用昂貴的市場——而且它是少數你能靠「刪程式碼」改善的效能數字。

## Key Takeaway

App size is a composition problem: know what is in the bundle, measure it with --analyze-size, and remember that the engine is the floor and everything else is a choice.

## Related Concepts
- Android App Bundle splitting
- Tree shaking and font subsetting

## Diagram
```mermaid
flowchart TD
    A[Flutter Source Code] --> B[Release Build]
    B --> C[App Bundle aab]
    B --> D[Split APKs]
    C --> E[Play Store Splits Per Device]
    D --> F[Per ABI Slices]
    E --> G[User Downloads One Slice]
    F --> G
    G --> H[Smaller Install Size]
```
